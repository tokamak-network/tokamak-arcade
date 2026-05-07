<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import { decodeEventLog, formatEther, parseEther, type Hash } from 'viem';
  import { i18n } from '$lib/i18n.svelte';
  import { wallet, pub, anvil, shortAddr } from '$lib/wallet.svelte';
  import { CONFIG } from '$lib/config';
  import LangToggle from '$lib/components/LangToggle.svelte';
  import { jankenMascot } from '$lib/mascots';
  import {
    JANKENMAN_ABI as ABI,
    VRF_ABI,
    TX_FEES,
    HANDS,
    HAND_NAMES,
    MULTS,
    WHEEL_SEGMENTS
  } from '$lib/jankenman/abi';
  import { getSessionKey } from '$lib/jankenman/session.svelte';
  import Cabinet2D from '$lib/jankenman/Cabinet2D.svelte';

  // ─── State ────────────────────────────────────────────────────────
  let selectedHand = $state<number | null>(null);
  let betEth = $state('0.01');

  type RoundResult = {
    outcome: number;
    mult: number;
    bet: bigint;
    payout: bigint;
    pHand: number;
    hHand: number;
  };
  type HistoryRow = { result: RoundResult; hash: Hash };

  let lastResult = $state<RoundResult | null>(null);
  let history = $state<HistoryRow[]>([]);
  let randHex = $state<string>('—');

  // Display animation state
  let displayEmoji = $state<string>(HANDS[0]);
  let displayCycling = $state(true);
  let displayResultClass = $state<'' | 'result-win' | 'result-lose' | 'result-draw'>('');
  let cycleTimer: ReturnType<typeof setInterval> | null = null;

  let wheelRotation = $state(0);
  let wheelTransitionMs = $state(3800);
  // Index of the segment the wheel just landed on (0..9), or null while idle.
  let winningSegment = $state<number | null>(null);

  // Status LED
  let statusKind = $state<'' | 'win' | 'lose' | 'draw'>('');
  let statusText = $state<string>('');

  // Sidebar navigation
  let activeView = $state<'game' | 'lp' | 'leaderboard'>('game');

  // KPIs / pool
  let kpiTvl = $state('—');
  let kpiShares = $state('—');
  let kpiPrice = $state('1.0000');
  let kpiVrf = $state('—');
  let posShares = $state('—');
  let posClaimEth = $state('—');
  let posPct = $state('—');
  let poolTotal = $state('—');
  let poolYou = $state('0');
  let poolOthers = $state('0');
  let poolBarMine = $state(0);
  let depositPreview = $state('—');
  let withdrawPreview = $state('—');

  // LP form
  let lpAmount = $state('0.5');
  let lpWithdrawShares = $state('0');

  // Session strip
  let sessionActive = $state(false);
  let sessionValidUntil = $state(0n);
  let sessionCredits = $state(0n);
  let sessionGas = $state(0n);
  let sessionBadge = $derived.by(() => {
    if (sessionActive) return { text: i18n.t('janken.session.active'), cls: 'active' };
    if (sessionValidUntil > 0n) return { text: i18n.t('janken.session.expired'), cls: 'expired' };
    return { text: i18n.t('janken.session.idle'), cls: 'idle' };
  });
  let sessionRemaining = $state(0);

  // Modal
  let modalOpen = $state(false);
  let modalDeposit = $state('0.5');
  let modalGas = $state('0.02');
  let modalHours = $state('2');
  let modalSigning = $state(false);

  let busy = $state(false);
  let healthcheckMsg = $state<string | null>(null);

  // Refs / timers
  let pollPool: ReturnType<typeof setInterval> | null = null;
  let pollSession: ReturnType<typeof setInterval> | null = null;
  let pollVrf: ReturnType<typeof setInterval> | null = null;
  // Auto-reset timer — clears the cabinet back to idle a few seconds after
  // a round resolves so it's ready for the next play.
  let resetTimer: ReturnType<typeof setTimeout> | null = null;

  // Lazily resolved session key (browser-only)
  let session = $state<ReturnType<typeof getSessionKey> | null>(null);

  // ─── Display helpers ──────────────────────────────────────────────
  function startCycling(intervalMs = 140) {
    stopCycling();
    displayCycling = true;
    let i = 0;
    cycleTimer = setInterval(() => {
      i = (i + 1) % 3;
      displayEmoji = HANDS[i];
    }, intervalMs);
  }
  function stopCycling() {
    if (cycleTimer) {
      clearInterval(cycleTimer);
      cycleTimer = null;
    }
    displayCycling = false;
  }
  function lockDisplay(emoji: string, kind: '' | 'win' | 'lose' | 'draw') {
    stopCycling();
    displayEmoji = emoji;
    displayResultClass = kind ? (`result-${kind}` as const) : '';
  }

  function setStatus(kind: '' | 'win' | 'lose' | 'draw', text: string) {
    statusKind = kind;
    statusText = text;
  }

  function errorMessage(err: unknown, fallback = 'failed') {
    const e = err as {
      cause?: { shortMessage?: string };
      shortMessage?: string;
      details?: string;
      message?: string;
    };
    return e?.cause?.shortMessage || e?.shortMessage || e?.details || e?.message || fallback;
  }

  // ─── Wheel animation ──────────────────────────────────────────────
  async function spinWheel(winningMult: number) {
    const matches = WHEEL_SEGMENTS.map((s, i) => (s.m === winningMult ? i : -1)).filter(
      (i) => i >= 0
    );
    const segIdx = matches[Math.floor(Math.random() * matches.length)];
    // Cabinet2D's wheel has segment 0 centered at the top, so rotating
    // by -segIdx * 36° puts segIdx's centre directly under the pointer.
    const finalAngle = -(segIdx * 36);
    const base = Math.ceil(wheelRotation / 360) * 360;
    const target = base + 360 * 5 + finalAngle;
    wheelTransitionMs = 3600;
    wheelRotation = target;
    await new Promise((r) => setTimeout(r, 3700));
    // Light up the bulbs of the segment we just landed on.
    winningSegment = segIdx;
  }

  // ─── Healthcheck on mount ─────────────────────────────────────────
  async function healthcheck() {
    const blank = '0x0000000000000000000000000000000000000000';
    if (!CONFIG.jankenman || CONFIG.jankenman === blank) {
      return { ok: false, reason: 'CONFIG.jankenman is empty — set VITE_JANKENMAN_ADDRESS in .env' };
    }
    let chainId: number;
    try {
      chainId = await pub.getChainId();
    } catch {
      return { ok: false, reason: `RPC unreachable at ${CONFIG.rpc}` };
    }
    if (chainId !== CONFIG.chainId) {
      return {
        ok: false,
        reason: `RPC chainId=${chainId}, expected ${CONFIG.chainId}.`
      };
    }
    try {
      const code = await pub.getBytecode({ address: CONFIG.jankenman });
      if (!code || code === '0x') {
        return { ok: false, reason: `No contract at ${CONFIG.jankenman}.` };
      }
    } catch {
      return { ok: false, reason: `Could not fetch code at ${CONFIG.jankenman}.` };
    }
    return { ok: true as const };
  }

  // ─── Reads ────────────────────────────────────────────────────────
  async function refreshPool() {
    try {
      const me = wallet.account;
      const [pool, shares, myShares] = await Promise.all([
        pub.readContract({ address: CONFIG.jankenman, abi: ABI, functionName: 'lpAssets' }),
        pub.readContract({ address: CONFIG.jankenman, abi: ABI, functionName: 'totalShares' }),
        me
          ? pub.readContract({
              address: CONFIG.jankenman,
              abi: ABI,
              functionName: 'sharesOf',
              args: [me]
            })
          : Promise.resolve(0n)
      ]);
      const poolEth = Number(formatEther(pool));
      // Shares are minted at 1e18-scale on-chain (1 share-unit ≈ 1 ETH at
      // first deposit) — convert via formatEther so the UI shows them on
      // an ETH-like scale instead of dumping the raw wei integer.
      const sharesEth = Number(formatEther(shares));
      const myShareEth = Number(formatEther(myShares));
      const myClaim = shares === 0n || myShares === 0n ? 0n : (myShares * pool) / shares;
      const myClaimEth = Number(formatEther(myClaim));
      const myPct = poolEth === 0 ? 0 : (myClaimEth / poolEth) * 100;

      kpiTvl = poolEth.toFixed(4);
      kpiShares = sharesEth.toFixed(4);
      kpiPrice = sharesEth === 0 ? '1.000000' : (poolEth / sharesEth).toFixed(6);

      posShares = myShareEth.toFixed(4);
      posClaimEth = myClaimEth.toFixed(6);
      posPct = myPct.toFixed(2) + '%';

      poolTotal = poolEth.toFixed(4);
      poolYou = myClaimEth.toFixed(4);
      poolOthers = Math.max(0, poolEth - myClaimEth).toFixed(4);
      poolBarMine = Math.min(100, myPct);

      const amt = Number(lpAmount || 0);
      let depPrev = '—';
      if (amt > 0) {
        if (shares === 0n || pool === 0n) {
          depPrev = `≈ ${amt.toFixed(4)} shares (first deposit)`;
        } else {
          // shares minted = (amt * totalShares) / poolEth, expressed in
          // ETH-scale so a 0.5 ETH deposit reads as ~0.5 shares.
          depPrev = `≈ ${((amt * sharesEth) / poolEth).toFixed(4)} shares`;
        }
      }
      depositPreview = depPrev;

      // The withdraw input is now ETH-scale too — parse as a decimal.
      const wEth = Number(lpWithdrawShares || '0');
      let wdPrev = '—';
      if (wEth > 0 && sharesEth > 0) {
        // share fraction × poolEth = ETH returned
        wdPrev = `≈ ${((wEth / sharesEth) * poolEth).toFixed(6)} ETH`;
      }
      withdrawPreview = wdPrev;
    } catch (err) {
      console.error('[pool]', err);
    }
  }

  async function refreshSession() {
    if (!session) return;
    const me = wallet.account;
    if (!me) {
      sessionActive = false;
      sessionValidUntil = 0n;
      sessionCredits = 0n;
      sessionGas = 0n;
      sessionRemaining = 0;
      return;
    }
    try {
      const [validUntil, creditsBig, gasBalance] = await Promise.all([
        pub.readContract({
          address: CONFIG.jankenman,
          abi: ABI,
          functionName: 'sessionKey',
          args: [me, session.account.address]
        }),
        pub.readContract({
          address: CONFIG.jankenman,
          abi: ABI,
          functionName: 'credits',
          args: [me]
        }),
        pub.getBalance({ address: session.account.address })
      ]);
      const nowSec = BigInt(Math.floor(Date.now() / 1000));
      const isActive = validUntil > nowSec;
      sessionActive = isActive;
      sessionValidUntil = validUntil;
      sessionCredits = creditsBig;
      sessionGas = gasBalance;
      sessionRemaining = isActive ? Number(validUntil - nowSec) : 0;
    } catch (err) {
      console.warn('[session refresh]', err);
    }
  }

  async function refreshVrf() {
    try {
      const n = await pub.readContract({
        address: CONFIG.vrfAddress,
        abi: VRF_ABI,
        functionName: 'commitNonce'
      });
      kpiVrf = n.toString();
    } catch {}
  }

  // ─── Play (zero-popup, session key) ───────────────────────────────
  async function play() {
    if (selectedHand === null || !session) return;
    let betWei: bigint;
    try {
      betWei = parseEther(String(betEth || '0'));
    } catch {
      alert('Invalid bet amount');
      return;
    }
    if (betWei === 0n) return;

    const me = wallet.account;
    if (!me) {
      setStatus('lose', 'CONNECT WALLET FIRST (top right)');
      return;
    }

    let liveValidUntil = 0n,
      liveCredits = 0n,
      liveGas = 0n,
      liveLpAssets = 0n;
    try {
      [liveValidUntil, liveCredits, liveGas, liveLpAssets] = await Promise.all([
        pub.readContract({
          address: CONFIG.jankenman,
          abi: ABI,
          functionName: 'sessionKey',
          args: [me, session.account.address]
        }),
        pub.readContract({
          address: CONFIG.jankenman,
          abi: ABI,
          functionName: 'credits',
          args: [me]
        }),
        pub.getBalance({ address: session.account.address }),
        pub.readContract({
          address: CONFIG.jankenman,
          abi: ABI,
          functionName: 'lpAssets'
        })
      ]);
    } catch (err) {
      console.error('[preflight]', err);
      setStatus('lose', 'RPC unreachable — is scripts/arcade.sh running?');
      return;
    }
    const nowSec = BigInt(Math.floor(Date.now() / 1000));
    if (liveValidUntil <= nowSec) {
      setStatus('lose', 'NO ACTIVE SESSION — start a session above');
      return;
    }
    if (liveCredits < betWei) {
      setStatus(
        'lose',
        `LOW CREDITS · have ${formatEther(liveCredits)} · need ${formatEther(betWei)}`
      );
      return;
    }
    if (liveGas === 0n) {
      setStatus('lose', 'GAS BALANCE EMPTY · restart to continue');
      return;
    }
    // Mirror the on-chain PoolTooShallow guard so we surface a clear
    // message before the contract reverts. Matches `_play`:
    //   bet * 20 * 10_000 > lpAssets * MAX_PAYOUT_BPS  (MAX_PAYOUT_BPS = 1000)
    //   ⇒ bet must be ≤ lpAssets / 200
    const maxBet = liveLpAssets / 200n;
    if (betWei > maxBet) {
      setStatus(
        'lose',
        `POOL TOO SHALLOW · max bet ${formatEther(maxBet)} ETH · pool ${formatEther(liveLpAssets)} ETH`
      );
      return;
    }

    busy = true;
    // Cancel any pending reset from the previous round.
    if (resetTimer) {
      clearTimeout(resetTimer);
      resetTimer = null;
    }
    // Clear the previous round's winning bulbs before the new spin starts.
    winningSegment = null;
    lockDisplay(HANDS[0], '');
    startCycling(80);
    setStatus('', i18n.t('janken.playing'));

    try {
      await pub.simulateContract({
        account: session.account.address,
        address: CONFIG.jankenman,
        abi: ABI,
        functionName: 'playFor',
        args: [me, selectedHand, betWei]
      });

      const hash = await session.client.writeContract({
        account: session.account,
        chain: null,
        address: CONFIG.jankenman,
        abi: ABI,
        functionName: 'playFor',
        args: [me, selectedHand, betWei],
        ...TX_FEES
      });
      setStatus('', i18n.t('janken.waiting'));
      const receipt = await pub.waitForTransactionReceipt({ hash });

      type PlayedEventArgs = {
        outcome: number | bigint;
        multiplier: number | bigint;
        bet: bigint;
        payout: bigint;
        playerHand: number | bigint;
        houseHand: number | bigint;
        randomness: bigint;
      };
      let evArgs: PlayedEventArgs | null = null;
      for (const log of receipt.logs) {
        if (log.address.toLowerCase() !== CONFIG.jankenman.toLowerCase()) continue;
        try {
          const dec = decodeEventLog({ abi: ABI, data: log.data, topics: log.topics });
          if (dec.eventName === 'Played') {
            evArgs = dec.args as unknown as PlayedEventArgs;
            break;
          }
        } catch {}
      }
      if (!evArgs) throw new Error('no Played event');

      const result: RoundResult = {
        outcome: Number(evArgs.outcome),
        mult: Number(evArgs.multiplier),
        bet: evArgs.bet,
        payout: evArgs.payout,
        pHand: Number(evArgs.playerHand),
        hHand: Number(evArgs.houseHand)
      };
      lastResult = result;
      randHex = '0x' + (evArgs.randomness as bigint).toString(16).padStart(64, '0');

      // Reveal the RPS outcome immediately — lock the LED on the house's
      // hand so the player can see the matchup BEFORE the wheel spins.
      const kind = result.outcome === 2 ? 'win' : result.outcome === 1 ? 'draw' : 'lose';
      lockDisplay(HANDS[result.hHand], kind);

      if (result.outcome === 2) {
        // RPS win is decided; the wheel now spins for the payout multiplier.
        setStatus('win', `WIN! 🎲 spinning for ${result.mult}× …`);
        await spinWheel(result.mult);
        setStatus('win', `WIN ${result.mult}× · +${formatEther(result.payout)} ETH`);
      } else if (result.outcome === 1) {
        setStatus('draw', `DRAW · ${formatEther(result.bet)} ETH refunded`);
      } else {
        setStatus('lose', `LOSS · −${formatEther(result.bet)} ETH → pool`);
      }

      // Always clear the hand selection after the round resolves.
      selectedHand = null;

      history = [{ result, hash }, ...history].slice(0, 10);
      await refreshPool();
      await refreshSession();

      // Auto-reset the cabinet to idle ~3s after the result is shown so
      // the player sees the outcome briefly, then the LED returns to its
      // cycling "ready" state and the winning bulb stops blinking.
      if (resetTimer) clearTimeout(resetTimer);
      resetTimer = setTimeout(() => {
        resetTimer = null;
        lastResult = null;
        winningSegment = null;
        displayResultClass = '';
        startCycling();
        setStatus('', i18n.t('janken.ready'));
      }, 3000);
    } catch (err) {
      console.error('[play]', err);
      stopCycling();
      setStatus('lose', errorMessage(err).slice(0, 160));
    } finally {
      busy = false;
    }
  }

  function paintResult() {
    if (!lastResult) {
      startCycling();
      setStatus('', i18n.t('janken.ready'));
      return;
    }
    const { outcome, mult, bet, payout, hHand } = lastResult;
    const kind = outcome === 2 ? 'win' : outcome === 1 ? 'draw' : 'lose';
    // The LED display in the centre of the wheel is the *house's* side
    // of the game — the player's hand is shown on the cabinet's button
    // (the one they pressed), so the LED freezes on the house's hand.
    // E.g. player presses Rock and wins → the LED shows Scissors.
    lockDisplay(HANDS[hHand], kind);

    // Always clear the hand selection after the round resolves — the
    // player picks fresh next time, regardless of win / lose / draw.
    selectedHand = null;

    if (outcome === 1) {
      setStatus('draw', `DRAW · ${formatEther(bet)} ETH refunded`);
    } else if (outcome === 0) {
      setStatus('lose', `LOSS · −${formatEther(bet)} ETH → pool`);
    } else {
      setStatus('win', `WIN ${mult}× · +${formatEther(payout)} ETH`);
    }
  }

  // ─── Session lifecycle ────────────────────────────────────────────
  async function openSessionModal() {
    if (!wallet.account) {
      try {
        await wallet.connect();
      } catch {
        return;
      }
    }
    modalOpen = true;
  }

  async function startSession() {
    if (!session) return;
    if (!wallet.account) {
      try {
        await wallet.connect();
      } catch {
        return;
      }
    }
    let depositWei = 0n,
      gasFundWei = 0n,
      hours = 1;
    try {
      depositWei = parseEther(String(modalDeposit || '0'));
      gasFundWei = parseEther(String(modalGas || '0'));
      hours = Math.max(1, Math.min(24, Number(modalHours || 1)));
    } catch {
      alert('Invalid amounts');
      return;
    }
    if (depositWei + gasFundWei === 0n) return;
    const MIN_GAS = parseEther('0.005');
    if (gasFundWei < MIN_GAS) {
      alert('Session gas fund should be ≥ 0.005 ETH — bumping to minimum.');
      gasFundWei = MIN_GAS;
    }

    const validUntil = BigInt(Math.floor(Date.now() / 1000) + hours * 3600);
    const total = depositWei + gasFundWei;

    modalSigning = true;
    let timeoutHandle: ReturnType<typeof setTimeout> | null = null;
    try {
      await wallet.ensureChain();
      const walletChain = (await wallet.provider!.request({ method: 'eth_chainId' })) as string;
      const expectedChain = '0x' + CONFIG.chainId.toString(16);
      if (walletChain.toLowerCase() !== expectedChain.toLowerCase()) {
        throw new Error('CHAIN_MISMATCH');
      }
      // Simulate + estimate via the HTTP public client. Doing this through
      // the injected wallet transport occasionally returns a null block,
      // which makes viem's internal `{ gasLimit }` destructure throw.
      await pub.simulateContract({
        account: wallet.account!,
        address: CONFIG.jankenman,
        abi: ABI,
        functionName: 'startSession',
        args: [session.account.address, validUntil, gasFundWei],
        value: total
      });
      const gasEstimate = await pub.estimateContractGas({
        account: wallet.account!,
        address: CONFIG.jankenman,
        abi: ABI,
        functionName: 'startSession',
        args: [session.account.address, validUntil, gasFundWei],
        value: total
      });
      const writePromise = wallet.wallet!.writeContract({
        account: wallet.account!,
        chain: anvil,
        address: CONFIG.jankenman,
        abi: ABI,
        functionName: 'startSession',
        args: [session.account.address, validUntil, gasFundWei],
        value: total,
        gas: (gasEstimate * 12n) / 10n
      });
      const timeoutPromise = new Promise<never>((_, reject) => {
        timeoutHandle = setTimeout(() => reject(new Error('WALLET_TIMEOUT')), 60_000);
      });
      const hash = await Promise.race([writePromise, timeoutPromise]);
      if (timeoutHandle) clearTimeout(timeoutHandle);
      try {
        await pub.waitForTransactionReceipt({ hash, timeout: 30_000 });
      } catch (e) {
        if ((e as { name?: string })?.name === 'WaitForTransactionReceiptTimeoutError') {
          throw new Error('RECEIPT_TIMEOUT');
        }
        throw e;
      }
      modalOpen = false;
      await refreshSession();
      await refreshPool();
      setStatus('', i18n.t('janken.session.ready'));
    } catch (err) {
      if (timeoutHandle) clearTimeout(timeoutHandle);
      const msg = errorMessage(err);
      if (msg === 'WALLET_TIMEOUT') {
        alert(i18n.t('janken.modal.walletTimeout'));
      } else if (msg === 'RECEIPT_TIMEOUT') {
        alert(i18n.t('janken.modal.receiptTimeout'));
      } else if (msg === 'CHAIN_MISMATCH') {
        alert(i18n.t('janken.modal.chainMismatch'));
      } else {
        console.error('[startSession]', err);
        alert(msg);
      }
    } finally {
      modalSigning = false;
    }
  }

  async function topUp() {
    const raw = prompt(i18n.t('janken.session.topupPrompt'), '0.1');
    if (!raw) return;
    let amt = 0n;
    try {
      amt = parseEther(String(raw));
    } catch {
      return;
    }
    if (amt === 0n) return;
    if (!wallet.account) {
      try {
        await wallet.connect();
      } catch {
        return;
      }
    }
    try {
      const hash = await wallet.wallet!.writeContract({
        account: wallet.account!,
        chain: null,
        address: CONFIG.jankenman,
        abi: ABI,
        functionName: 'deposit',
        value: amt
      });
      await pub.waitForTransactionReceipt({ hash });
      await refreshSession();
    } catch (err) {
      alert(errorMessage(err));
    }
  }

  async function endSession() {
    if (!session) return;
    if (!confirm(i18n.t('janken.session.endConfirm'))) return;
    if (!wallet.account) {
      try {
        await wallet.connect();
      } catch {
        return;
      }
    }
    const owner = wallet.account!;
    try {
      if (sessionActive) {
        const h1 = await wallet.wallet!.writeContract({
          account: owner,
          chain: null,
          address: CONFIG.jankenman,
          abi: ABI,
          functionName: 'revokeSession',
          args: [session.account.address]
        });
        await pub.waitForTransactionReceipt({ hash: h1 });
      }
      if (sessionCredits > 0n) {
        const h2 = await wallet.wallet!.writeContract({
          account: owner,
          chain: null,
          address: CONFIG.jankenman,
          abi: ABI,
          functionName: 'withdraw'
        });
        await pub.waitForTransactionReceipt({ hash: h2 });
      }
      const keyBal = await pub.getBalance({ address: session.account.address });
      const gasCost = TX_FEES.maxFeePerGas * 21_000n;
      if (keyBal > gasCost) {
        try {
          const h3 = await session.client.sendTransaction({
            account: session.account,
            chain: null,
            to: owner,
            value: keyBal - gasCost,
            gas: 21_000n,
            maxFeePerGas: TX_FEES.maxFeePerGas,
            maxPriorityFeePerGas: TX_FEES.maxPriorityFeePerGas
          });
          await pub.waitForTransactionReceipt({ hash: h3 });
        } catch (e) {
          console.warn('[end] sweep skipped', e);
        }
      }
      await refreshSession();
      await refreshPool();
    } catch (err) {
      console.error('[end]', err);
      alert(errorMessage(err));
    }
  }

  // ─── LP actions (owner-signed) ────────────────────────────────────
  async function lpDeposit() {
    let amountWei = 0n;
    try {
      amountWei = parseEther(String(lpAmount || '0'));
    } catch {
      alert('Invalid amount');
      return;
    }
    if (amountWei === 0n) return;
    if (!wallet.account) {
      try {
        await wallet.connect();
      } catch {
        return;
      }
    }
    try {
      const hash = await wallet.wallet!.writeContract({
        account: wallet.account!,
        chain: null,
        address: CONFIG.jankenman,
        abi: ABI,
        functionName: 'depositLP',
        value: amountWei
      });
      await pub.waitForTransactionReceipt({ hash });
      await refreshPool();
    } catch (err) {
      console.error(err);
      alert(errorMessage(err));
    }
  }

  async function lpWithdraw() {
    // The input is ETH-scale (decimal, e.g. "0.5" shares). Parse it
    // back to wei-scale before calling the contract.
    let sharesBig = 0n;
    try {
      sharesBig = parseEther(String(lpWithdrawShares || '0'));
    } catch {
      alert('Invalid shares');
      return;
    }
    if (sharesBig === 0n) return;
    if (!wallet.account) {
      try {
        await wallet.connect();
      } catch {
        return;
      }
    }
    try {
      const hash = await wallet.wallet!.writeContract({
        account: wallet.account!,
        chain: null,
        address: CONFIG.jankenman,
        abi: ABI,
        functionName: 'withdrawLP',
        args: [sharesBig]
      });
      await pub.waitForTransactionReceipt({ hash });
      await refreshPool();
    } catch (err) {
      console.error(err);
      alert(errorMessage(err));
    }
  }

  async function lpMax() {
    if (!wallet.account) {
      try {
        await wallet.connect();
      } catch {
        return;
      }
    }
    const myShares = await pub.readContract({
      address: CONFIG.jankenman,
      abi: ABI,
      functionName: 'sharesOf',
      args: [wallet.account!]
    });
    // Set the input to ETH-scale (decimal) so it matches what the user sees
    // in the position card. lpWithdraw() converts back via parseEther.
    lpWithdrawShares = formatEther(myShares);
    await refreshPool();
  }

  async function onConnect() {
    if (wallet.account) return;
    try {
      await wallet.connect();
    } catch (err) {
      console.error('[connect]', err);
      alert(errorMessage(err));
    }
  }

  // ─── Derived ──────────────────────────────────────────────────────
  const betNum = $derived(Number(betEth || '0'));
  const evNum = $derived(-0.07 * betNum);
  const expectedPayoutOnWin = $derived(betNum * 1.79); // E[M|win] = 1.79
  const fmt = (x: number) => (x >= 100 ? x.toFixed(2) : x >= 10 ? x.toFixed(3) : x.toFixed(4));
  const lpPoolNum = $derived(Number(poolTotal || '0'));
  const lpYouNum = $derived(Number(poolYou || '0'));
  const lpDepositNum = $derived(Number(lpAmount || '0'));
  const lpWithdrawNum = $derived(Number(lpWithdrawShares || '0'));
  const lpMaxPayoutCap = $derived(lpPoolNum > 0 ? (lpPoolNum * 0.1).toFixed(4) : '—');
  const lpAfterDepositPct = $derived.by(() => {
    if (lpDepositNum <= 0) return '—';
    const nextPool = lpPoolNum + lpDepositNum;
    if (nextPool <= 0) return '—';
    return (((lpYouNum + lpDepositNum) / nextPool) * 100).toFixed(2) + '%';
  });
  const lpWithdrawValue = $derived.by(() => {
    const price = Number(kpiPrice || '0');
    if (lpWithdrawNum <= 0 || price <= 0) return '—';
    return (lpWithdrawNum * price).toFixed(6) + ' ETH';
  });
  const playDisabled = $derived(busy || selectedHand === null || !sessionActive);
  const sessionRemainingLabel = $derived.by(() => {
    if (!sessionActive) return '—';
    const s = sessionRemaining;
    const h = Math.floor(s / 3600);
    const m = Math.floor((s % 3600) / 60);
    return h > 0 ? `${h}h ${m}m` : `${m}m`;
  });
  const sessionKeyAddr = $derived(session ? shortAddr(session.account.address) : '—');
  const sessionKeyFull = $derived(session ? session.account.address : '—');
  const connectLabel = $derived.by(() => {
    if (wallet.connecting) return i18n.t('common.connecting');
    if (wallet.account) return shortAddr(wallet.account);
    if (!wallet.hasProvider) return i18n.t('common.noWallet');
    return i18n.t('common.connect');
  });

  function setHand(i: number) {
    selectedHand = i;
  }
  function preset(v: string) {
    betEth = v;
  }

  // ─── Mount / cleanup ──────────────────────────────────────────────
  onMount(() => {
    session = getSessionKey();
    startCycling();
    paintResult();

    healthcheck().then((h) => {
      if (!h.ok) {
        healthcheckMsg = h.reason!;
        setStatus('lose', 'SETUP: ' + h.reason!.toUpperCase());
        stopCycling();
      }
    });

    refreshPool();
    refreshSession();
    refreshVrf();

    pollPool = setInterval(refreshPool, 4000);
    pollSession = setInterval(refreshSession, 2500);
    pollVrf = setInterval(refreshVrf, 1000);
  });

  // After a refresh, the wallet store silently restores `wallet.account`
  // from MetaMask. Re-pull session state the moment the address resolves
  // so the badge flips from "idle" → "active" without waiting for the
  // 2.5s poll.
  $effect(() => {
    if (wallet.account && session) {
      void refreshSession();
    }
  });

  onDestroy(() => {
    if (cycleTimer) clearInterval(cycleTimer);
    if (pollPool) clearInterval(pollPool);
    if (pollSession) clearInterval(pollSession);
    if (pollVrf) clearInterval(pollVrf);
    if (resetTimer) clearTimeout(resetTimer);
  });

  // ─── Sidebar nav icons (inline SVG, currentColor) ─────────────────
  const navGameIcon = `
<svg viewBox="0 0 18 18" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round" stroke-linecap="round">
  <path d="M5 3 L15 9 L5 15 z" fill="currentColor"/>
</svg>`;
  const navLpIcon = `
<svg viewBox="0 0 18 18" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round" stroke-linecap="round">
  <path d="M9 2 C 5.5 6.5, 4 9, 4 11.5 a 5 5 0 0 0 10 0 C 14 9, 12.5 6.5, 9 2 z"/>
</svg>`;
  const navLbIcon = `
<svg viewBox="0 0 18 18" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round" stroke-linecap="round">
  <path d="M5 3 h8 v3 a4 4 0 0 1 -8 0 z"/>
  <path d="M3 4 h2 v2 a 2 2 0 0 1 -2 0 z M13 4 h2 v2 a 2 2 0 0 1 -2 0 z"/>
  <path d="M7 11 h4 l-0.5 4 h-3 z"/>
  <path d="M5.5 15 h7"/>
</svg>`;
</script>

<svelte:head>
  <title>{i18n.t('janken.title')}</title>
</svelte:head>

<div class="gmx-shell">
  <aside class="sb">
    <button class="sb-brand" type="button" onclick={() => (activeView = 'game')}>
      <span class="sb-mark">{@html jankenMascot({ size: 26 })}</span>
      <span class="sb-name">Jankenman</span>
    </button>

    <nav class="sb-nav">
      <button
        class="sb-item"
        class:active={activeView === 'game'}
        onclick={() => (activeView = 'game')}
      >
        <span class="sb-icon">{@html navGameIcon}</span>
        <span>{i18n.t('janken.nav.game')}</span>
      </button>
      <button
        class="sb-item"
        class:active={activeView === 'lp'}
        onclick={() => (activeView = 'lp')}
      >
        <span class="sb-icon">{@html navLpIcon}</span>
        <span>{i18n.t('janken.nav.lp')}</span>
      </button>
      <button
        class="sb-item"
        class:active={activeView === 'leaderboard'}
        onclick={() => (activeView = 'leaderboard')}
      >
        <span class="sb-icon">{@html navLbIcon}</span>
        <span>{i18n.t('janken.nav.leaderboard')}</span>
      </button>
    </nav>

    <div class="sb-foot">
      <LangToggle />
      <a class="sb-back" href="/">←</a>
    </div>
  </aside>

  <div class="gmx-main">
    <header class="topbar">
      <div class="topbar-metrics">
        <div class="metric">
          <span class="m-k">POOL TVL</span>
          <span class="m-v">{kpiTvl}<span class="m-u">ETH</span></span>
        </div>
        <div class="metric vrf-metric">
          <span class="m-k">VRF</span>
          <span class="m-v">#{kpiVrf}</span>
        </div>
      </div>

      <button
        class="connect"
        disabled={wallet.connecting}
        onclick={onConnect}
      >
        {connectLabel}
      </button>
    </header>

    <main class="content">
      {#if activeView === 'game'}
        <section class="game-grid">
          <!-- LEFT: 2D Korean-arcade cabinet (the "chart" area) -->
          <div class="board-panel">
            <div class="cabinet-host">
              <Cabinet2D
                targetRotationDeg={wheelRotation}
                {displayEmoji}
                resultKind={(displayResultClass.replace('result-', '') || '') as
                  | ''
                  | 'win'
                  | 'lose'
                  | 'draw'}
                cycling={displayCycling}
                {selectedHand}
                {busy}
                {winningSegment}
                onSelectHand={setHand}
              />
              <div class="status-line {statusKind}">
                <span class="status-dot"></span>
                <span class="status-text">{statusText || i18n.t('janken.ready')}</span>
              </div>
            </div>
          </div>

          <!-- RIGHT: bet slip -->
          <aside class="slip-panel">
            <!-- Session strip -->
            <div class="session-row">
              <span class="badge {sessionBadge.cls}">{sessionBadge.text}</span>
              <span class="credits">
                {Number(formatEther(sessionCredits)).toFixed(4)} ETH
              </span>
              <span class="exp">⏱ {sessionRemainingLabel}</span>
              <div class="actions">
                {#if !sessionActive}
                  <button class="s-btn primary" onclick={openSessionModal}>
                    {i18n.t('janken.session.start')}
                  </button>
                {:else}
                  <button class="s-btn" onclick={topUp}>
                    {i18n.t('janken.session.topup')}
                  </button>
                {/if}
                {#if sessionActive || sessionCredits > 0n}
                  <button class="s-btn warn" onclick={endSession} aria-label="end session">⨯</button>
                {/if}
              </div>
            </div>

            <!-- Hand toggle (Long/Short/Swap equivalent) -->
            <div class="hand-toggle" role="tablist">
              <button
                class="ht-btn rock"
                class:active={selectedHand === 0}
                disabled={busy}
                onclick={() => setHand(0)}
              >
                <span class="ht-cap">✊</span>
                <span class="ht-tab">{i18n.t('janken.rock')}</span>
              </button>
              <button
                class="ht-btn paper"
                class:active={selectedHand === 1}
                disabled={busy}
                onclick={() => setHand(1)}
              >
                <span class="ht-cap">✋</span>
                <span class="ht-tab">{i18n.t('janken.paper')}</span>
              </button>
              <button
                class="ht-btn sci"
                class:active={selectedHand === 2}
                disabled={busy}
                onclick={() => setHand(2)}
              >
                <span class="ht-cap">✌️</span>
                <span class="ht-tab">{i18n.t('janken.scissors')}</span>
              </button>
            </div>

            <!-- Bet input -->
            <div class="slip-field">
              <div class="slip-field-head">
                <span>{i18n.t('janken.betAmount')}</span>
                <span class="slip-field-tag">ETH</span>
              </div>
              <div class="slip-input">
                <input type="number" min="0.001" step="0.001" bind:value={betEth} />
                <span class="unit">ETH</span>
              </div>
              <div class="preset-row">
                {#each ['0.001', '0.01', '0.05', '0.1', '0.5'] as p}
                  <button class="preset" onclick={() => preset(p)}>{p}</button>
                {/each}
              </div>
            </div>

            <!-- Multiplier distribution -->
            <div class="mult-grid">
              {#each MULTS as { m, p }}
                <div class="mult">
                  <span class="mm">{m}×</span>
                  <span class="mp">{p}%</span>
                </div>
              {/each}
            </div>

            <!-- Play CTA -->
            <button
              class="big-cta"
              disabled={playDisabled}
              onclick={play}
            >
              {#if !wallet.account}
                {i18n.t('common.connect')}
              {:else if !sessionActive}
                {i18n.t('janken.session.start')}
              {:else if selectedHand === null}
                {i18n.t('janken.ready')}
              {:else}
                {i18n.t('janken.playBtn')}
              {/if}
            </button>

          </aside>
        </section>
      {:else if activeView === 'lp'}
        <section class="lp-grid">
          <div class="lp-card lp-vault">
            <header class="card-head lp-vault-head">
              <div>
                <span class="card-kicker">{i18n.t('janken.lp.vaultKicker')}</span>
                <h3>{i18n.t('janken.lp.vaultTitle')}</h3>
              </div>
              <span class="card-tag proof-tag">depositLP / withdrawLP</span>
            </header>

            <div class="lp-hero-metrics">
              <div class="lp-main-value">
                <span class="m-k">{i18n.t('janken.lp.poolAssets')}</span>
                <strong>{poolTotal}<span>ETH</span></strong>
                <small>{i18n.t('janken.lp.poolAssetsHint')}</small>
              </div>
              <div class="lp-stat-stack">
                <div class="kpi-item">
                  <span class="m-k">{i18n.t('janken.lp.sharePrice')}</span>
                  <span class="m-v">{kpiPrice}<span class="m-u">ETH</span></span>
                </div>
                <div class="kpi-item">
                  <span class="m-k">{i18n.t('janken.lp.totalShares')}</span>
                  <span class="m-v">{kpiShares}</span>
                  <span class="m-sub">{i18n.t('janken.lp.totalSharesHint')}</span>
                </div>
              </div>
            </div>

            <div class="lp-flow-map" aria-label={i18n.t('janken.lp.flow')}>
              <div class="flow-node player">
                <span class="flow-label">{i18n.t('janken.lp.playerBets')}</span>
                <strong>{i18n.t('janken.lp.lossesIn')}</strong>
              </div>
              <div class="flow-arrow in">→</div>
              <div class="flow-node vault">
                <span class="flow-label">Jankenman</span>
                <strong>{i18n.t('janken.lp.vault')}</strong>
              </div>
              <div class="flow-arrow out">→</div>
              <div class="flow-node payout">
                <span class="flow-label">{i18n.t('janken.lp.winPayouts')}</span>
                <strong>{i18n.t('janken.lp.poolPays')}</strong>
              </div>
            </div>

            <div class="pool-bar-wrap">
              <div class="pool-bar-head">
                <span>{i18n.t('janken.lp.ownership')}</span>
                <span>{posPct}</span>
              </div>
              <div class="pool-bar">
                <div class="mine" style="width: {poolBarMine}%"></div>
                <div class="rest" style="width: {100 - poolBarMine}%"></div>
              </div>
              <div class="pool-bar-foot">
                <span>you {poolYou} ETH</span>
                <span>others {poolOthers} ETH</span>
              </div>
            </div>

            <div class="lp-risk-grid">
              <div class="risk-card edge">
                <span>{i18n.t('janken.lp.edge')}</span>
                <strong>+7%</strong>
                <small>{i18n.t('janken.lp.edgeHint')}</small>
              </div>
              <div class="risk-card cap">
                <span>{i18n.t('janken.lp.maxPayout')}</span>
                <strong>{lpMaxPayoutCap}<em>ETH</em></strong>
                <small>{i18n.t('janken.lp.maxPayoutHint')}</small>
              </div>
              <div class="risk-card vrf">
                <span>{i18n.t('janken.lp.randomness')}</span>
                <strong>VRF</strong>
                <small>{i18n.t('janken.lp.randomnessHint')}</small>
              </div>
            </div>

            <div class="defi-note">{@html i18n.t('janken.defiNote')}</div>
          </div>

          <aside class="lp-card slim">
            <header class="card-head">
              <div>
                <span class="card-kicker">{i18n.t('janken.yourPos')}</span>
                <h3>{i18n.t('janken.manage')}</h3>
              </div>
              <span class="card-tag">{posPct}</span>
            </header>

            <div class="lp-position-card">
              <div>
                <span>{i18n.t('janken.myClaim')}</span>
                <strong>{posClaimEth}<em>ETH</em></strong>
              </div>
              <div>
                <span>{i18n.t('janken.myShares')}</span>
                <strong>{posShares}</strong>
              </div>
            </div>

            <div class="lp-form">
              <div class="lp-section deposit">
                <div class="lp-section-head">
                  <span class="lp-action-badge">{i18n.t('janken.lp.mint')}</span>
                  <span class="lp-hint">{i18n.t('janken.depositLabel')}</span>
                </div>
                <div class="slip-input">
                  <input type="number" min="0.001" step="0.001" bind:value={lpAmount} />
                  <span class="unit">ETH</span>
                </div>
                <div class="lp-preview-grid">
                  <span>{i18n.t('janken.lp.mintedShares')} <b>{depositPreview}</b></span>
                  <span>{i18n.t('janken.lp.afterDeposit')} <b>{lpAfterDepositPct}</b></span>
                </div>
                <button class="big-cta success" onclick={lpDeposit}>
                  {i18n.t('janken.lpDeposit')}
                </button>
              </div>

              <div class="lp-divider"></div>

              <div class="lp-section withdraw">
                <div class="lp-section-head">
                  <span class="lp-action-badge burn">{i18n.t('janken.lp.burn')}</span>
                  <span class="lp-hint">{i18n.t('janken.withdrawLabel')}</span>
                </div>
                <div class="slip-input">
                  <input
                    type="number"
                    min="0"
                    step="0.0001"
                    placeholder="shares"
                    bind:value={lpWithdrawShares}
                  />
                  <button class="preset inline" onclick={lpMax}>{i18n.t('janken.max')}</button>
                </div>
                <div class="lp-preview-grid">
                  <span>{i18n.t('janken.lp.withdrawValue')} <b>{lpWithdrawValue}</b></span>
                  <span>{i18n.t('janken.lp.contractPreview')} <b>{withdrawPreview}</b></span>
                </div>
                <button class="big-cta danger" onclick={lpWithdraw}>
                  {i18n.t('janken.lpWithdraw')}
                </button>
              </div>
            </div>
          </aside>
        </section>
      {:else}
        <section class="lb-empty">
          <div class="lb-card">
            <span class="card-tag">{i18n.t('janken.leaderboard.tag')}</span>
            <h3>{i18n.t('janken.leaderboard.title')}</h3>
            <p>{i18n.t('janken.leaderboard.soon')}</p>
            <table class="pos-table">
              <thead>
                <tr>
                  <th>{i18n.t('janken.leaderboard.col.rank')}</th>
                  <th>{i18n.t('janken.leaderboard.col.player')}</th>
                  <th>{i18n.t('janken.leaderboard.col.pnl')}</th>
                  <th>{i18n.t('janken.leaderboard.col.rounds')}</th>
                  <th>{i18n.t('janken.leaderboard.col.best')}</th>
                </tr>
              </thead>
              <tbody>
                <tr class="empty"><td colspan="5">indexer offline · check back soon</td></tr>
              </tbody>
            </table>
          </div>
        </section>
      {/if}

      <!-- Bottom positions panel — recent rounds. Hidden in the LP view
           since liquidity providers don't need the play history here. -->
      {#if activeView !== 'lp'}
      <section class="positions-panel">
        <header class="pos-head">
          <div class="pos-tabs">
            <button class="pt-btn active">
              {i18n.t('janken.recent')} <span class="pt-count">{history.length}</span>
            </button>
          </div>
          <div class="pos-raw">
            <span class="raw-label">{i18n.t('common.raw')}</span>
            <code>{randHex.slice(0, 18)}{randHex.length > 18 ? '…' : ''}</code>
          </div>
        </header>
        <div class="pos-table-wrap">
          <table class="pos-table">
            <thead>
              <tr>
                <th>{i18n.t('janken.col.outcome')}</th>
                <th>{i18n.t('janken.col.hand')}</th>
                <th>{i18n.t('janken.col.bet')}</th>
                <th>{i18n.t('janken.col.payout')}</th>
                <th>{i18n.t('janken.col.tx')}</th>
              </tr>
            </thead>
            <tbody>
              {#if history.length === 0}
                <tr class="empty">
                  <td colspan="5">{i18n.t('janken.noRounds')}</td>
                </tr>
              {:else}
                {#each history as { result: r, hash } (hash)}
                  <tr>
                    <td>
                      <span
                        class="outcome-pill {r.outcome === 2
                          ? 'win'
                          : r.outcome === 1
                            ? 'draw'
                            : 'lose'}"
                      >
                        {r.outcome === 2 ? `WIN ${r.mult}×` : r.outcome === 1 ? 'DRAW' : 'LOSE'}
                      </span>
                    </td>
                    <td>
                      {HAND_NAMES[r.pHand]}
                      <span class="muted">vs</span>
                      {HAND_NAMES[r.hHand]}
                    </td>
                    <td>{formatEther(r.bet)}</td>
                    <td
                      class:pos={r.outcome === 2}
                      class:neg={r.outcome === 0}
                    >
                      {r.outcome === 2
                        ? `+${formatEther(r.payout)}`
                        : r.outcome === 1
                          ? '±0'
                          : `−${formatEther(r.bet)}`}
                    </td>
                    <td><span class="hash mono">{hash.slice(0, 10)}…</span></td>
                  </tr>
                {/each}
              {/if}
            </tbody>
          </table>
        </div>
      </section>
      {/if}
    </main>
  </div>
</div>

{#if modalOpen}
  <div
    class="modal-backdrop"
    onclick={() => (modalOpen = false)}
    onkeydown={(e) => e.key === 'Escape' && (modalOpen = false)}
    role="presentation"
  >
    <div
      class="modal"
      onclick={(e) => e.stopPropagation()}
      onkeydown={(e) => e.stopPropagation()}
      role="dialog"
      tabindex="-1"
    >
      <h3>{i18n.t('janken.modal.title')}</h3>
      <p class="sub">{@html i18n.t('janken.modal.sub')}</p>

      <div class="modal-field">
        <label for="m-deposit">{i18n.t('janken.modal.deposit')}</label>
        <div class="slip-input">
          <input id="m-deposit" type="number" min="0.001" step="0.01" bind:value={modalDeposit} />
          <span class="unit">ETH</span>
        </div>
      </div>

      <div class="modal-field">
        <label for="m-gas">{i18n.t('janken.modal.gas')}</label>
        <div class="slip-input">
          <input id="m-gas" type="number" min="0.005" step="0.005" bind:value={modalGas} />
          <span class="unit">ETH</span>
        </div>
        <span class="hint">{i18n.t('janken.modal.gasHint')}</span>
      </div>

      <div class="modal-field">
        <label for="m-hours">{i18n.t('janken.modal.duration')}</label>
        <div class="slip-input">
          <input id="m-hours" type="number" min="1" max="24" step="1" bind:value={modalHours} />
          <span class="unit">hours</span>
        </div>
      </div>

      <div class="modal-field">
        <label for="m-key">{i18n.t('janken.modal.key')}</label>
        <span class="hint mono" id="m-key">{sessionKeyFull}</span>
      </div>

      <div class="modal-actions">
        <button class="s-btn" onclick={() => (modalOpen = false)}>
          {i18n.t('janken.modal.cancel')}
        </button>
        <button class="s-btn primary" disabled={modalSigning} onclick={startSession}>
          {modalSigning ? i18n.t('janken.modal.signing') : i18n.t('janken.modal.confirm')}
        </button>
      </div>
    </div>
  </div>
{/if}

<style>
  /* ═══════════════════════════════════════════════════════════════
     GMX-inspired tokens, scoped to Jankenman page.
     ═══════════════════════════════════════════════════════════════ */
  .gmx-shell {
    /* Re-use the landing's tokamak.css tokens — keep visual continuity
       across pages. Only the layout shape (sidebar + topbar + slip)
       comes from the GMX skeleton; colors, type, radii match landing. */
    --gmx-bg: var(--cream);
    --gmx-surface: var(--paper);
    --gmx-card: var(--paper-2);
    --gmx-card-2: #243049;
    --gmx-line: var(--line-1);
    --gmx-line-2: var(--line-2);
    --gmx-line-3: var(--line-3);
    --gmx-primary: var(--tk-blue);
    --gmx-primary-hover: #3d85f0;
    --gmx-primary-soft: var(--glow-soft);
    --gmx-primary-glow: var(--glow);
    --gmx-text: var(--ink);
    --gmx-text-2: var(--ink-soft);
    --gmx-text-3: var(--ink-faint);
    --gmx-success: var(--success);
    --gmx-success-soft: rgba(0, 204, 102, 0.14);
    --gmx-error: var(--error);
    --gmx-error-soft: rgba(255, 77, 94, 0.14);
    --gmx-warn: var(--warn);
    --gmx-warn-soft: rgba(255, 200, 87, 0.14);
    --r-sm: var(--radius-sm);
    --r-md: var(--radius-md);
    --r-lg: var(--radius-lg);
    --r-xl: var(--radius-xl);

    display: grid;
    grid-template-columns: 220px minmax(0, 1fr);
    min-height: 100vh;
    background: var(--gmx-bg);
    color: var(--gmx-text);
    font-family: var(--font-sans);
    letter-spacing: -0.005em;
  }

  /* ─── Sidebar ──────────────────────────────────────────────── */
  .sb {
    background: var(--gmx-surface);
    border-right: 1px solid var(--gmx-line);
    display: flex;
    flex-direction: column;
    padding: 14px 12px 12px;
    gap: 4px;
    position: sticky;
    top: 0;
    height: 100vh;
  }
  .sb-brand {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    width: 100%;
    padding: 8px 10px 18px;
    appearance: none;
    border: 0;
    background: transparent;
    font: inherit;
    text-decoration: none;
    color: var(--gmx-text);
    cursor: pointer;
  }
  .sb-brand:hover {
    color: var(--gmx-text);
    text-decoration: none;
  }
  .sb-mark {
    width: 26px;
    height: 26px;
    display: grid;
    place-items: center;
  }
  .sb-mark :global(svg) {
    width: 100%;
    height: 100%;
  }
  .sb-name {
    font-weight: 700;
    font-size: 15px;
    letter-spacing: -0.02em;
  }

  .sb-nav {
    display: flex;
    flex-direction: column;
    gap: 2px;
  }
  .sb-item {
    appearance: none;
    border: 0;
    background: transparent;
    color: var(--gmx-text-2);
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 10px 12px;
    border-radius: var(--r-md);
    font: inherit;
    font-size: 13.5px;
    font-weight: 500;
    cursor: pointer;
    text-align: left;
    transition:
      background 0.15s ease,
      color 0.15s ease;
  }
  .sb-item:hover {
    background: rgba(255, 255, 255, 0.04);
    color: var(--gmx-text);
  }
  .sb-item.active {
    background: var(--gmx-primary-soft);
    color: var(--gmx-primary);
  }
  .sb-icon {
    width: 18px;
    height: 18px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  .sb-foot {
    margin-top: auto;
    padding: 12px 4px 4px;
    border-top: 1px solid var(--gmx-line);
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .sb-back {
    color: var(--gmx-text-3);
    text-decoration: none;
    font-size: 14px;
    padding: 4px 8px;
    border-radius: var(--r-sm);
  }
  .sb-back:hover {
    color: var(--gmx-text);
    background: rgba(255, 255, 255, 0.04);
    text-decoration: none;
  }

  /* ─── Main column ──────────────────────────────────────────── */
  .gmx-main {
    display: flex;
    flex-direction: column;
    min-width: 0;
  }

  /* ─── Topbar ───────────────────────────────────────────────── */
  .topbar {
    display: flex;
    align-items: center;
    gap: 28px;
    padding: 12px 24px;
    border-bottom: 1px solid var(--gmx-line);
    min-height: 64px;
    background: var(--gmx-bg);
    position: sticky;
    top: 0;
    z-index: 10;
  }
  .topbar-metrics {
    display: flex;
    gap: 32px;
    flex: 1;
    min-width: 0;
    overflow-x: auto;
    scrollbar-width: none;
  }
  .topbar-metrics::-webkit-scrollbar {
    display: none;
  }
  .metric {
    display: flex;
    flex-direction: column;
    gap: 2px;
    flex-shrink: 0;
  }
  .metric .m-k {
    font-size: 10.5px;
    color: var(--gmx-text-2);
    text-transform: uppercase;
    letter-spacing: 0.08em;
    font-weight: 500;
  }
  .metric .m-v {
    font-size: 15px;
    font-weight: 600;
    color: var(--gmx-text);
    font-variant-numeric: tabular-nums;
    letter-spacing: -0.01em;
  }
  .metric .m-u {
    font-size: 11.5px;
    color: var(--gmx-text-2);
    font-weight: 500;
    margin-left: 4px;
  }
  .metric.vrf-metric .m-v {
    color: var(--gmx-primary);
    text-shadow: 0 0 12px var(--gmx-primary-glow);
  }

  .connect {
    appearance: none;
    background: var(--gmx-primary);
    color: white;
    border: 0;
    border-radius: var(--r-md);
    padding: 9px 18px;
    font: inherit;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    letter-spacing: -0.005em;
    flex-shrink: 0;
    transition: background 0.15s ease;
  }
  .connect:hover:not(:disabled) {
    background: var(--gmx-primary-hover);
  }
  .connect:disabled {
    opacity: 0.7;
    cursor: not-allowed;
  }

  /* ─── Content scaffold ─────────────────────────────────────── */
  .content {
    padding: 20px 24px 40px;
    display: flex;
    flex-direction: column;
    gap: 16px;
    min-width: 0;
  }

  /* ─── Game grid (chart + slip) ─────────────────────────────── */
  .game-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 460px;
    gap: 16px;
  }
  @media (max-width: 980px) {
    .game-grid {
      grid-template-columns: 1fr;
    }
  }

  .board-panel,
  .slip-panel {
    background: var(--gmx-surface);
    border: 1px solid var(--gmx-line);
    border-radius: var(--r-lg);
    padding: 16px;
  }
  .slip-panel {
    padding: 20px;
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  /* ─── 3D arcade cabinet host ─────────────────────────────── */
  .cabinet-host {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .status-line {
    position: relative;
    z-index: 3;
    margin-top: 16px;
    background: #000;
    border: 1px solid rgba(0, 186, 114, 0.3);
    border-radius: 6px;
    padding: 9px 14px;
    font-size: 11.5px;
    font-weight: 600;
    color: var(--gmx-success);
    letter-spacing: 0.1em;
    text-transform: uppercase;
    text-shadow: 0 0 10px currentColor;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    min-height: 36px;
    text-align: center;
    font-family: var(--font-mono);
    font-variant-numeric: tabular-nums;
  }
  .status-line .status-dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: currentColor;
    box-shadow: 0 0 10px currentColor;
    animation: dot-blink 1s infinite;
    flex-shrink: 0;
  }
  @keyframes dot-blink {
    50% { opacity: 0.25; }
  }
  .status-line.win {
    color: var(--gmx-success);
    border-color: rgba(0, 186, 114, 0.5);
  }
  .status-line.lose {
    color: var(--gmx-error);
    border-color: rgba(255, 92, 92, 0.5);
  }
  .status-line.draw {
    color: var(--gmx-warn);
    border-color: rgba(255, 200, 87, 0.5);
  }

  /* ─── Session row (slip top strip) ─────────────────────────── */
  .session-row {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 10px 12px;
    background: var(--gmx-bg);
    border: 1px solid var(--gmx-line);
    border-radius: var(--r-md);
    font-size: 13.5px;
    flex-wrap: wrap;
  }
  .session-row .badge {
    padding: 4px 9px;
    border-radius: 999px;
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.06em;
  }
  .session-row .badge.idle {
    background: var(--gmx-warn-soft);
    color: var(--gmx-warn);
  }
  .session-row .badge.active {
    background: var(--gmx-success-soft);
    color: var(--gmx-success);
  }
  .session-row .badge.expired {
    background: var(--gmx-error-soft);
    color: var(--gmx-error);
  }
  .session-row .credits {
    font-weight: 600;
    color: var(--gmx-text);
    font-variant-numeric: tabular-nums;
  }
  .session-row .exp {
    color: var(--gmx-text-2);
    font-variant-numeric: tabular-nums;
    font-size: 13px;
  }
  .session-row .actions {
    margin-left: auto;
    display: flex;
    gap: 4px;
  }

  /* ─── Hand toggle (Long/Short/Swap equivalent) ─────────────── */
  .hand-toggle {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 4px;
    background: var(--gmx-bg);
    border: 1px solid var(--gmx-line);
    border-radius: var(--r-md);
    padding: 4px;
  }
  .ht-btn {
    appearance: none;
    border: 0;
    background: transparent;
    color: var(--gmx-text-2);
    padding: 11px 8px;
    border-radius: 6px;
    font: inherit;
    font-weight: 600;
    font-size: 14px;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    transition:
      background 0.15s ease,
      color 0.15s ease;
  }
  .ht-btn:hover:not(:disabled):not(.active) {
    color: var(--gmx-text);
    background: rgba(255, 255, 255, 0.03);
  }
  .ht-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
  .ht-btn.active {
    background: var(--gmx-primary);
    color: white;
  }
  /* Active slip toggle colors mirror the cabinet button caps:
     Rock=yellow, Paper=green, Scissors=red. */
  .ht-btn.active.rock {
    background: #ffc83c;
    color: #1a1a1a;
  }
  .ht-btn.active.paper {
    background: #3fb95f;
    color: white;
  }
  .ht-btn.active.sci {
    background: #e84a4a;
    color: white;
  }
  .ht-cap {
    font-size: 20px;
    line-height: 1;
  }

  /* ─── Slip field ───────────────────────────────────────────── */
  .slip-field {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  .slip-field-head {
    display: flex;
    justify-content: space-between;
    font-size: 12px;
    text-transform: uppercase;
    color: var(--gmx-text-2);
    letter-spacing: 0.08em;
    font-weight: 500;
  }
  .slip-field-tag {
    color: var(--gmx-text-3);
  }
  .slip-input {
    display: flex;
    align-items: center;
    background: var(--gmx-bg);
    border: 1px solid var(--gmx-line);
    border-radius: var(--r-md);
    padding: 10px 12px;
    transition: border-color 0.15s ease;
  }
  .slip-input:focus-within {
    border-color: var(--gmx-line-3);
  }
  .slip-input input {
    flex: 1;
    background: transparent;
    border: 0;
    outline: 0;
    color: var(--gmx-text);
    font: inherit;
    font-size: 22px;
    font-weight: 600;
    font-variant-numeric: tabular-nums;
    letter-spacing: -0.01em;
    min-width: 0;
  }
  .slip-input .unit {
    color: var(--gmx-text-2);
    font-size: 14px;
    font-weight: 500;
  }
  .preset-row {
    display: flex;
    gap: 6px;
  }
  .preset {
    appearance: none;
    background: var(--gmx-card);
    border: 1px solid var(--gmx-line);
    color: var(--gmx-text-2);
    padding: 6px 12px;
    border-radius: 999px;
    font: inherit;
    font-size: 12.5px;
    font-weight: 500;
    cursor: pointer;
    font-variant-numeric: tabular-nums;
    transition:
      color 0.15s ease,
      border-color 0.15s ease,
      background 0.15s ease;
  }
  .preset:hover {
    color: var(--gmx-text);
    border-color: var(--gmx-line-2);
  }
  .preset.inline {
    margin-left: 4px;
  }

  /* ─── Mult grid ────────────────────────────────────────────── */
  .mult-grid {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 4px;
  }
  .mult {
    background: var(--gmx-bg);
    border: 1px solid var(--gmx-line);
    border-radius: 6px;
    padding: 9px 4px;
    text-align: center;
    display: flex;
    flex-direction: column;
    gap: 3px;
  }
  .mult .mm {
    color: var(--gmx-text);
    font-weight: 600;
    font-size: 14.5px;
    font-variant-numeric: tabular-nums;
  }
  .mult .mp {
    color: var(--gmx-text-3);
    font-size: 11.5px;
    font-variant-numeric: tabular-nums;
  }

  /* ─── Big CTA ──────────────────────────────────────────────── */
  .big-cta {
    appearance: none;
    width: 100%;
    background: var(--gmx-primary);
    color: white;
    border: 0;
    border-radius: var(--r-md);
    padding: 16px;
    font: inherit;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    letter-spacing: -0.005em;
    transition: background 0.15s ease;
  }
  .big-cta:not(:disabled):hover {
    background: var(--gmx-primary-hover);
  }
  .big-cta:disabled {
    background: var(--gmx-card);
    color: var(--gmx-text-3);
    cursor: not-allowed;
  }
  .big-cta.success {
    background: var(--gmx-success);
  }
  .big-cta.success:hover {
    background: #00d181;
  }
  .big-cta.danger {
    background: transparent;
    border: 1px solid var(--gmx-error);
    color: var(--gmx-error);
  }
  .big-cta.danger:hover {
    background: var(--gmx-error-soft);
  }

  .mono {
    font-family: var(--font-mono);
    font-feature-settings: 'tnum';
  }

  /* ─── Small button (s-btn) ─────────────────────────────────── */
  .s-btn {
    appearance: none;
    background: var(--gmx-card);
    border: 1px solid var(--gmx-line);
    color: var(--gmx-text);
    padding: 6px 12px;
    border-radius: var(--r-md);
    font: inherit;
    font-size: 11.5px;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.15s ease;
  }
  .s-btn:hover:not(:disabled) {
    background: var(--gmx-card-2);
  }
  .s-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
  .s-btn.primary {
    background: var(--gmx-primary);
    border-color: var(--gmx-primary);
    color: white;
  }
  .s-btn.primary:hover:not(:disabled) {
    background: var(--gmx-primary-hover);
  }
  .s-btn.warn {
    background: transparent;
    border-color: var(--gmx-error);
    color: var(--gmx-error);
    width: 28px;
    padding: 6px;
  }
  .s-btn.warn:hover {
    background: var(--gmx-error-soft);
  }

  /* ─── LP grid ──────────────────────────────────────────────── */
  .lp-grid {
    display: grid;
    grid-template-columns: minmax(0, 1.2fr) 380px;
    gap: 16px;
  }
  @media (max-width: 980px) {
    .lp-grid {
      grid-template-columns: 1fr;
    }
  }
  .lp-card {
    background: var(--gmx-surface);
    border: 1px solid var(--gmx-line);
    border-radius: var(--r-lg);
    padding: 18px;
  }
  .lp-card.slim {
    padding: 18px;
  }
  .card-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 14px;
  }
  .card-head h3 {
    font-size: 14px;
    font-weight: 700;
    letter-spacing: -0.01em;
    color: var(--gmx-text);
  }
  .card-tag {
    font-size: 11px;
    color: var(--gmx-text-2);
    font-variant-numeric: tabular-nums;
    font-weight: 500;
  }
  .kpi-item {
    display: flex;
    flex-direction: column;
    gap: 4px;
    background: var(--gmx-bg);
    border: 1px solid var(--gmx-line);
    border-radius: var(--r-md);
    padding: 10px 12px;
  }
  .kpi-item .m-k {
    font-size: 10px;
    color: var(--gmx-text-2);
    text-transform: uppercase;
    letter-spacing: 0.08em;
    font-weight: 500;
  }
  .kpi-item .m-v {
    font-size: 15px;
    font-weight: 600;
    color: var(--gmx-text);
    font-variant-numeric: tabular-nums;
    letter-spacing: -0.01em;
  }
  .kpi-item .m-u {
    font-size: 11.5px;
    color: var(--gmx-text-2);
    margin-left: 4px;
    font-weight: 500;
  }

  .pool-bar-wrap {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  .pool-bar-head,
  .pool-bar-foot {
    display: flex;
    justify-content: space-between;
    font-size: 11px;
    color: var(--gmx-text-2);
    font-variant-numeric: tabular-nums;
  }
  .pool-bar-head {
    text-transform: uppercase;
    letter-spacing: 0.06em;
  }
  .pool-bar {
    height: 8px;
    border-radius: 999px;
    background: var(--gmx-card);
    overflow: hidden;
    display: flex;
  }
  .pool-bar .mine {
    background: var(--gmx-primary);
  }
  .pool-bar .rest {
    background: var(--gmx-card-2);
  }

  .defi-note {
    font-size: 12px;
    color: var(--gmx-text-2);
    line-height: 1.6;
    padding: 10px 12px;
    border-left: 2px solid var(--gmx-primary);
    background: var(--gmx-primary-soft);
    border-radius: 0 var(--r-md) var(--r-md) 0;
    margin-top: 14px;
  }
  .defi-note :global(b) {
    color: var(--gmx-text);
  }
  .defi-note :global(code) {
    background: rgba(42, 114, 229, 0.18);
    color: var(--gmx-text);
    padding: 1px 6px;
    border-radius: var(--r-sm);
    font-size: 0.92em;
    font-family: inherit;
    font-variant-numeric: tabular-nums;
  }

  .lp-form {
    display: flex;
    flex-direction: column;
    gap: 14px;
  }
  .lp-section {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  .lp-hint {
    font-size: 11px;
    color: var(--gmx-text-2);
  }
  .lp-divider {
    height: 1px;
    background: var(--gmx-line);
  }

  /* ─── Leaderboard placeholder ──────────────────────────────── */
  .lb-empty {
    display: flex;
  }
  .lb-card {
    flex: 1;
    background: var(--gmx-surface);
    border: 1px solid var(--gmx-line);
    border-radius: var(--r-lg);
    padding: 24px;
  }
  .lb-card h3 {
    font-size: 18px;
    font-weight: 700;
    letter-spacing: -0.02em;
    margin: 6px 0 6px;
  }
  .lb-card p {
    font-size: 13px;
    color: var(--gmx-text-2);
    line-height: 1.55;
    max-width: 60ch;
    margin-bottom: 18px;
  }

  /* ─── Bottom positions panel ───────────────────────────────── */
  .positions-panel {
    background: var(--gmx-surface);
    border: 1px solid var(--gmx-line);
    border-radius: var(--r-lg);
    overflow: hidden;
  }
  .pos-head {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0 16px;
    border-bottom: 1px solid var(--gmx-line);
    flex-wrap: wrap;
    gap: 10px;
  }
  .pos-tabs {
    display: flex;
  }
  .pt-btn {
    appearance: none;
    border: 0;
    background: transparent;
    color: var(--gmx-text-2);
    padding: 12px 0;
    margin-right: 18px;
    font: inherit;
    font-size: 12.5px;
    font-weight: 500;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    gap: 6px;
    border-bottom: 2px solid transparent;
    margin-bottom: -1px;
    transition:
      color 0.15s ease,
      border-color 0.15s ease;
  }
  .pt-btn:hover {
    color: var(--gmx-text);
  }
  .pt-btn.active {
    color: var(--gmx-text);
    border-bottom-color: var(--gmx-primary);
  }
  .pt-count {
    background: var(--gmx-card);
    color: var(--gmx-text-2);
    font-size: 10.5px;
    padding: 1px 7px;
    border-radius: 999px;
    font-variant-numeric: tabular-nums;
  }
  .pos-raw {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 11px;
    color: var(--gmx-text-3);
    padding: 8px 0;
  }
  .pos-raw .raw-label {
    text-transform: uppercase;
    letter-spacing: 0.08em;
  }
  .pos-raw code {
    color: var(--gmx-text-2);
    background: var(--gmx-card);
    padding: 3px 7px;
    border-radius: var(--r-sm);
    font-size: 10.5px;
    font-family: var(--font-mono);
    font-variant-numeric: tabular-nums;
  }
  .pos-table-wrap {
    overflow-x: auto;
  }
  .pos-table {
    width: 100%;
    border-collapse: collapse;
    font-variant-numeric: tabular-nums;
  }
  .pos-table th {
    text-align: left;
    padding: 10px 16px;
    font-size: 10.5px;
    color: var(--gmx-text-3);
    font-weight: 500;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    background: var(--gmx-bg);
    border-bottom: 1px solid var(--gmx-line);
  }
  .pos-table td {
    padding: 12px 16px;
    border-top: 1px solid var(--gmx-line);
    font-size: 13px;
    color: var(--gmx-text);
  }
  .pos-table tr.empty td {
    text-align: center;
    color: var(--gmx-text-3);
    padding: 36px 16px;
    font-size: 12.5px;
  }
  .pos-table .muted {
    color: var(--gmx-text-3);
    margin: 0 4px;
    font-size: 11px;
  }
  .pos-table .pos {
    color: var(--gmx-success);
    font-weight: 600;
  }
  .pos-table .neg {
    color: var(--gmx-error);
    font-weight: 600;
  }
  .pos-table .hash {
    color: var(--gmx-primary);
    font-size: 11.5px;
  }
  .outcome-pill {
    display: inline-block;
    padding: 3px 8px;
    border-radius: var(--r-sm);
    font-size: 10.5px;
    font-weight: 700;
    letter-spacing: 0.06em;
    line-height: 1.4;
  }
  .outcome-pill.win {
    background: var(--gmx-success-soft);
    color: var(--gmx-success);
  }
  .outcome-pill.draw {
    background: var(--gmx-warn-soft);
    color: var(--gmx-warn);
  }
  .outcome-pill.lose {
    background: var(--gmx-error-soft);
    color: var(--gmx-error);
  }

  /* ─── Modal ────────────────────────────────────────────────── */
  .modal-backdrop {
    /* Modal renders outside .gmx-shell, so re-map the GMX tokens here
       — otherwise the modal/inputs lose their background and borders. */
    --gmx-bg: var(--cream);
    --gmx-surface: var(--paper);
    --gmx-card: var(--paper-2);
    --gmx-line: var(--line-1);
    --gmx-line-2: var(--line-2);
    --gmx-line-3: var(--line-3);
    --gmx-text: var(--ink);
    --gmx-text-2: var(--ink-soft);
    --gmx-text-3: var(--ink-faint);
    --gmx-primary: var(--tk-blue);
    --r-md: var(--radius-md);
    --r-xl: var(--radius-xl);

    position: fixed;
    inset: 0;
    background: rgba(5, 8, 16, 0.7);
    backdrop-filter: blur(4px);
    display: grid;
    place-items: center;
    padding: 20px;
    z-index: 100;
    color: var(--gmx-text);
    font-family: var(--font-sans);
  }
  .modal {
    background: var(--gmx-surface);
    border: 1px solid var(--gmx-line-2);
    border-radius: var(--r-xl);
    padding: 24px;
    max-width: 440px;
    width: 100%;
    box-shadow: 0 30px 80px rgba(0, 0, 0, 0.6);
  }
  .modal h3 {
    font-size: 18px;
    font-weight: 700;
    letter-spacing: -0.02em;
    margin-bottom: 6px;
  }
  .modal .sub {
    font-size: 12.5px;
    color: var(--gmx-text-2);
    line-height: 1.55;
    margin-bottom: 18px;
  }
  .modal-field {
    display: flex;
    flex-direction: column;
    gap: 6px;
    margin-bottom: 12px;
  }
  .modal-field label {
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--gmx-text-2);
    font-weight: 500;
  }
  .modal .hint {
    font-size: 11px;
    color: var(--gmx-text-3);
    font-family: inherit;
  }
  .modal-actions {
    display: flex;
    justify-content: flex-end;
    gap: 8px;
    margin-top: 18px;
  }

  /* ─── Mobile collapse ──────────────────────────────────────── */
  @media (max-width: 720px) {
    .gmx-shell {
      grid-template-columns: 1fr;
    }
    .sb {
      position: static;
      height: auto;
      flex-direction: row;
      align-items: center;
      padding: 8px 12px;
      flex-wrap: wrap;
    }
    .sb-brand {
      padding: 4px 8px 4px 0;
    }
    .sb-nav {
      flex-direction: row;
      flex: 1;
    }
    .sb-item {
      padding: 8px 10px;
    }
    .sb-item span:not(.sb-icon) {
      display: none;
    }
    .sb-foot {
      margin: 0;
      padding: 0;
      border: 0;
    }
    .topbar {
      padding: 12px 16px;
      gap: 16px;
      flex-wrap: wrap;
    }
    .content {
      padding: 16px 12px 32px;
    }
  }

  /* Proof Arcade skin for the play terminal. */
  .gmx-shell {
    --gmx-bg: var(--ds-bg-base);
    --gmx-surface: var(--ds-surface-1);
    --gmx-card: var(--ds-surface-2);
    --gmx-card-2: var(--ds-surface-3);
    --gmx-line: var(--ds-border-subtle);
    --gmx-line-2: var(--ds-border-default);
    --gmx-line-3: var(--ds-border-strong);
    --gmx-primary: var(--button-primary-bg);
    --gmx-primary-hover: var(--button-primary-hover);
    --gmx-primary-soft: var(--ds-glow-play-soft);
    --gmx-primary-glow: var(--ds-glow-play);
    --gmx-text: var(--ink);
    --gmx-text-2: var(--ink-soft);
    --gmx-text-3: var(--ink-faint);
    --gmx-success: var(--ds-accent-led);
    --gmx-success-soft: color-mix(in srgb, var(--ds-accent-led) 13%, transparent);
    --gmx-error: var(--ds-accent-danger);
    --gmx-error-soft: color-mix(in srgb, var(--ds-accent-danger) 14%, transparent);
    --gmx-warn: var(--ds-accent-warn);
    --gmx-warn-soft: var(--ds-glow-warn-soft);
    grid-template-columns: 236px minmax(0, 1fr);
    background:
      var(--verifier-grid),
      linear-gradient(135deg, var(--ds-bg-base) 0%, var(--ds-bg-raised) 52%, var(--color-carbon-990) 100%);
    background-size: 42px 42px, 42px 42px, auto;
  }

  .gmx-main {
    position: relative;
    overflow: hidden;
  }

  .topbar,
  .content {
    position: relative;
    z-index: 1;
  }

  .sb {
    background: var(--ticket-stripe), var(--ds-bg-raised);
    border-right: 1px solid var(--ds-border-default);
    box-shadow: 16px 0 38px rgba(0, 0, 0, 0.28);
  }

  .sb-brand {
    min-height: 72px;
    gap: 12px;
    padding: 10px 14px;
    border: 1px solid var(--ds-border-default);
    background: color-mix(in srgb, var(--ds-bg-base) 72%, transparent);
    border-radius: 12px;
    margin-bottom: 10px;
  }

  .sb-mark {
    flex: 0 0 auto;
    width: 36px;
    height: 36px;
    border-radius: 50%;
    background: var(--button-primary-bg);
    border: var(--border-bold) solid var(--button-primary-border);
    box-shadow: 3px 3px 0 var(--color-carbon-990);
    padding: 4px;
  }

  .sb-name {
    font-family: var(--font-display);
    font-size: 20px;
    line-height: 1;
    letter-spacing: 0;
    text-align: center;
  }

  .sb-nav {
    gap: 8px;
  }

  .sb-item {
    border: 1px solid transparent;
    border-radius: 10px;
    font-weight: 700;
    letter-spacing: 0;
  }

  .sb-item:hover {
    border-color: rgba(255, 247, 223, 0.12);
    background: rgba(255, 247, 223, 0.06);
  }

  .sb-item.active {
    background: var(--button-primary-bg);
    border-color: var(--button-primary-border);
    color: var(--button-primary-text);
    box-shadow: 4px 4px 0 var(--color-carbon-990);
  }

  .sb-foot {
    border-top-color: var(--ds-border-default);
  }

  .sb-back {
    color: var(--ds-accent-play);
    border: 1px solid var(--ds-border-default);
    background: color-mix(in srgb, var(--ds-bg-base) 50%, transparent);
  }

  .topbar {
    min-height: 76px;
    padding: 14px 28px;
    background:
      repeating-linear-gradient(
        90deg,
        color-mix(in srgb, var(--ds-accent-play) 8%, transparent) 0 16px,
        transparent 16px 34px
      ),
      color-mix(in srgb, var(--ds-bg-base) 92%, transparent);
    border-bottom: 1px solid var(--ds-border-default);
    backdrop-filter: blur(14px) saturate(130%);
    -webkit-backdrop-filter: blur(14px) saturate(130%);
  }

  .topbar-metrics {
    gap: 12px;
  }

  .metric {
    min-width: 150px;
    padding: 8px 12px;
    border: 1px solid var(--ds-border-subtle);
    border-radius: 9px;
    background: color-mix(in srgb, var(--ds-surface-1) 82%, transparent);
  }

  .metric .m-k,
  .slip-field-head,
  .pos-table th,
  .pos-raw .raw-label,
  .kpi-item .m-k,
  .modal-field label {
    letter-spacing: 0;
  }

  .metric .m-v,
  .kpi-item .m-v {
    font-family: var(--font-mono);
    font-weight: 700;
  }

  .metric.vrf-metric .m-v {
    color: var(--ds-accent-led);
    text-shadow: 0 0 14px var(--ds-glow-led);
  }

  .connect {
    background: var(--button-primary-bg);
    border: 1px solid var(--button-primary-border);
    color: var(--button-primary-text);
    border-radius: 8px;
    box-shadow: 4px 4px 0 var(--color-carbon-990);
    font-weight: 800;
    letter-spacing: 0;
  }

  .connect:hover:not(:disabled) {
    background: var(--button-primary-hover);
  }

  .content {
    padding: 26px 28px 44px;
    gap: 18px;
  }

  .game-grid {
    grid-template-columns: minmax(420px, 1fr) minmax(360px, 440px);
    gap: 18px;
    align-items: start;
  }

  .board-panel,
  .slip-panel,
  .lp-card,
  .lb-card,
  .positions-panel,
  .modal {
    border-radius: var(--panel-radius);
    border: 1px solid var(--panel-border);
    background: var(--panel-bg);
    box-shadow: var(--panel-shadow);
  }

  .board-panel {
    position: relative;
    padding: 22px;
    overflow: hidden;
  }

  .cabinet-host {
    gap: 16px;
  }

  .status-line {
    border-radius: 8px;
    background:
      linear-gradient(90deg, rgba(45, 240, 165, 0.08) 0 1px, transparent 1px),
      var(--color-carbon-990);
    background-size: 10px 100%;
    border-color: color-mix(in srgb, var(--ds-accent-led) 32%, transparent);
    color: var(--ds-accent-led);
    letter-spacing: 0;
  }

  .slip-panel {
    padding: 18px;
    gap: 18px;
  }

  .session-row,
  .hand-toggle,
  .slip-input,
  .mult,
  .kpi-item,
  .pos-raw code,
  .pt-count {
    background: color-mix(in srgb, var(--ds-bg-base) 72%, transparent);
    border-color: var(--ds-border-subtle);
  }

  .session-row {
    border-style: dashed;
  }

  .session-row .badge {
    border-radius: 6px;
    letter-spacing: 0;
  }

  .session-row .badge.active {
    color: #07150e;
    background: var(--ds-accent-led);
  }

  .session-row .badge.idle {
    color: var(--button-primary-text);
    background: var(--button-primary-bg);
  }

  .hand-toggle {
    padding: 5px;
    gap: 5px;
  }

  .ht-btn {
    border-radius: 7px;
    letter-spacing: 0;
  }

  .ht-btn.active {
    border: 1px solid var(--button-primary-border);
    box-shadow: 3px 3px 0 var(--color-carbon-990);
  }

  .slip-input {
    border-radius: 10px;
  }

  .slip-input input {
    font-family: var(--font-mono);
    letter-spacing: 0;
  }

  .preset {
    border-radius: 7px;
    letter-spacing: 0;
  }

  .preset:hover {
    border-color: var(--ds-border-strong);
    color: var(--ds-accent-play);
  }

  .mult-grid {
    gap: 6px;
  }

  .mult {
    border-radius: 8px;
  }

  .mult .mm {
    color: var(--ds-accent-play);
    font-family: var(--font-mono);
  }

  .big-cta {
    border-radius: 8px;
    background: var(--button-primary-bg);
    border: 1px solid var(--button-primary-border);
    color: var(--button-primary-text);
    box-shadow: 5px 5px 0 var(--color-carbon-990);
    font-weight: 800;
    letter-spacing: 0;
  }

  .big-cta:not(:disabled):hover {
    background: var(--button-primary-hover);
  }

  .big-cta:disabled {
    border-color: var(--ds-border-subtle);
    box-shadow: none;
  }

  .big-cta.success {
    background: var(--ds-accent-led);
    color: #07150e;
  }

  .big-cta.danger {
    background: transparent;
    border-color: var(--ds-accent-danger);
    color: var(--ds-accent-danger);
    box-shadow: none;
  }

  .s-btn {
    border-radius: 7px;
    letter-spacing: 0;
  }

  .s-btn.primary {
    background: var(--button-primary-bg);
    border-color: var(--button-primary-border);
    color: var(--button-primary-text);
  }

  .s-btn.primary:hover:not(:disabled) {
    background: var(--button-primary-hover);
  }

  .s-btn.warn {
    color: var(--ds-accent-danger);
    border-color: color-mix(in srgb, var(--ds-accent-danger) 45%, transparent);
  }

  .card-head h3,
  .lb-card h3 {
    font-family: var(--font-display);
    letter-spacing: 0;
  }

  .card-tag {
    border: 1px solid var(--ds-border-default);
    border-radius: 6px;
    padding: 4px 8px;
    background: color-mix(in srgb, var(--ds-accent-play) 8%, transparent);
    color: var(--ds-accent-play);
  }

  .lp-grid {
    grid-template-columns: minmax(0, 1.45fr) minmax(340px, 420px);
    align-items: start;
  }

  .lp-vault {
    position: relative;
    overflow: hidden;
    min-height: 620px;
  }

  .lp-vault-head {
    align-items: flex-start;
  }

  .card-kicker {
    display: block;
    margin-bottom: 4px;
    color: var(--ds-accent-led);
    font-family: var(--font-mono);
    font-size: 10px;
    font-weight: 800;
    text-transform: uppercase;
  }

  .proof-tag {
    color: var(--ds-accent-proof);
    border-color: color-mix(in srgb, var(--ds-accent-proof) 35%, transparent);
    background: color-mix(in srgb, var(--ds-accent-proof) 10%, transparent);
    font-family: var(--font-mono);
    white-space: nowrap;
  }

  .lp-hero-metrics {
    display: grid;
    grid-template-columns: minmax(0, 1.15fr) minmax(240px, 0.85fr);
    gap: 14px;
    margin-bottom: 16px;
  }

  .lp-main-value {
    border: 1px solid var(--ds-border-default);
    border-radius: 14px;
    background:
      linear-gradient(135deg, color-mix(in srgb, var(--ds-accent-led) 12%, transparent), transparent 58%),
      color-mix(in srgb, var(--ds-bg-base) 70%, transparent);
    padding: 22px;
    min-height: 164px;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
  }

  .lp-main-value .m-k,
  .flow-label,
  .risk-card span,
  .lp-position-card span {
    color: var(--ds-text-secondary);
    font-size: 10.5px;
    font-weight: 800;
    text-transform: uppercase;
  }

  .lp-main-value strong {
    color: var(--ds-text-primary);
    font-family: var(--font-mono);
    font-size: clamp(34px, 5vw, 58px);
    line-height: 0.95;
    letter-spacing: -0.04em;
  }

  .lp-main-value strong span,
  .risk-card strong em,
  .lp-position-card strong em {
    margin-left: 6px;
    color: var(--ds-text-secondary);
    font-family: var(--font-sans);
    font-size: 0.34em;
    font-style: normal;
    letter-spacing: 0;
  }

  .lp-main-value small,
  .risk-card small,
  .kpi-item .m-sub {
    color: var(--ds-text-muted);
    font-size: 11px;
    line-height: 1.4;
  }

  .lp-stat-stack {
    display: grid;
    gap: 10px;
  }

  .lp-stat-stack .kpi-item {
    min-height: 77px;
  }

  .lp-flow-map {
    display: grid;
    grid-template-columns: 1fr auto 1.1fr auto 1fr;
    gap: 8px;
    align-items: stretch;
    margin: 14px 0 18px;
  }

  .flow-node {
    border: 1px solid var(--ds-border-subtle);
    border-radius: 12px;
    background: color-mix(in srgb, var(--ds-bg-base) 74%, transparent);
    padding: 14px;
    min-height: 92px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }

  .flow-node strong {
    color: var(--ds-text-primary);
    font-family: var(--font-display);
    font-size: 20px;
    line-height: 1.05;
  }

  .flow-node.vault {
    border-color: color-mix(in srgb, var(--ds-accent-led) 38%, transparent);
    background:
      linear-gradient(180deg, color-mix(in srgb, var(--ds-accent-led) 12%, transparent), transparent),
      color-mix(in srgb, var(--ds-bg-base) 80%, transparent);
  }

  .flow-node.player {
    border-color: color-mix(in srgb, var(--ds-accent-danger) 28%, transparent);
  }

  .flow-node.payout {
    border-color: color-mix(in srgb, var(--ds-accent-play) 30%, transparent);
  }

  .flow-arrow {
    align-self: center;
    color: var(--ds-accent-play);
    font-family: var(--font-mono);
    font-weight: 900;
  }

  .flow-arrow.out {
    color: var(--ds-accent-danger);
  }

  .lp-risk-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
    margin-top: 16px;
  }

  .risk-card {
    min-height: 120px;
    border: 1px solid var(--ds-border-subtle);
    border-radius: 12px;
    background: color-mix(in srgb, var(--ds-bg-base) 68%, transparent);
    padding: 14px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }

  .risk-card strong {
    color: var(--ds-accent-play);
    font-family: var(--font-mono);
    font-size: 30px;
    line-height: 1;
  }

  .risk-card.edge strong,
  .risk-card.vrf strong {
    color: var(--ds-accent-led);
  }

  .lp-position-card {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-bottom: 16px;
  }

  .lp-position-card > div {
    border: 1px solid var(--ds-border-subtle);
    border-radius: 12px;
    background: color-mix(in srgb, var(--ds-bg-base) 72%, transparent);
    padding: 14px;
  }

  .lp-position-card strong {
    display: block;
    margin-top: 8px;
    color: var(--ds-text-primary);
    font-family: var(--font-mono);
    font-size: 17px;
    line-height: 1;
  }

  .lp-section-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
  }

  .lp-action-badge {
    flex-shrink: 0;
    border-radius: 6px;
    border: 1px solid color-mix(in srgb, var(--ds-accent-led) 42%, transparent);
    background: color-mix(in srgb, var(--ds-accent-led) 12%, transparent);
    color: var(--ds-accent-led);
    padding: 4px 8px;
    font-family: var(--font-mono);
    font-size: 10px;
    font-weight: 800;
    text-transform: uppercase;
  }

  .lp-action-badge.burn {
    border-color: color-mix(in srgb, var(--ds-accent-danger) 42%, transparent);
    background: color-mix(in srgb, var(--ds-accent-danger) 12%, transparent);
    color: var(--ds-accent-danger);
  }

  .lp-preview-grid {
    display: grid;
    gap: 6px;
    border-radius: 10px;
    background: color-mix(in srgb, var(--ds-bg-base) 58%, transparent);
    border: 1px dashed var(--ds-border-subtle);
    padding: 10px;
  }

  .lp-preview-grid span {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    color: var(--ds-text-secondary);
    font-size: 11px;
  }

  .lp-preview-grid b {
    color: var(--ds-text-primary);
    font-family: var(--font-mono);
    font-weight: 700;
    text-align: right;
  }

  .pool-bar {
    height: 16px;
    border-radius: 6px;
    border: 1px solid var(--ds-border-subtle);
    background: var(--ds-bg-base);
  }

  .pool-bar .mine {
    background: var(--ds-accent-led);
  }

  .pool-bar .rest {
    background: repeating-linear-gradient(
      90deg,
      color-mix(in srgb, var(--ds-accent-play) 18%, transparent) 0 12px,
      color-mix(in srgb, var(--ds-accent-play) 6%, transparent) 12px 24px
    );
  }

  .defi-note {
    border-left-color: var(--ds-accent-play);
    background: color-mix(in srgb, var(--ds-accent-play) 8%, transparent);
    border-radius: 0 8px 8px 0;
  }

  .positions-panel {
    overflow: hidden;
  }

  .pos-head {
    background:
      repeating-linear-gradient(
        90deg,
        color-mix(in srgb, var(--ds-accent-play) 6%, transparent) 0 18px,
        transparent 18px 36px
      ),
      color-mix(in srgb, var(--ds-bg-base) 54%, transparent);
    border-bottom-color: var(--ds-border-subtle);
  }

  .pt-btn {
    letter-spacing: 0;
  }

  .pt-btn.active {
    border-bottom-color: var(--ds-accent-play);
  }

  .pos-table th {
    background: color-mix(in srgb, var(--ds-bg-base) 78%, transparent);
  }

  .pos-table td,
  .pos-table th {
    border-color: color-mix(in srgb, var(--ds-accent-play) 11%, transparent);
  }

  .outcome-pill {
    border-radius: 5px;
    letter-spacing: 0;
  }

  .outcome-pill.win {
    color: #07150e;
    background: var(--ds-accent-led);
  }

  .outcome-pill.draw {
    color: var(--button-primary-text);
    background: var(--button-primary-bg);
  }

  .outcome-pill.lose {
    color: #fff7df;
    background: var(--ds-accent-danger);
  }

  .modal-backdrop {
    --gmx-bg: var(--ds-bg-base);
    --gmx-surface: var(--ds-surface-1);
    --gmx-card: var(--ds-surface-2);
    --gmx-line: var(--ds-border-subtle);
    --gmx-line-2: var(--ds-border-default);
    --gmx-line-3: var(--ds-border-strong);
    --gmx-text: var(--ink);
    --gmx-text-2: var(--ink-soft);
    --gmx-text-3: var(--ink-faint);
    --gmx-primary: var(--button-primary-bg);
    background: rgba(5, 5, 4, 0.76);
    backdrop-filter: blur(8px) saturate(130%);
  }

  .modal {
    background:
      repeating-linear-gradient(
        135deg,
        color-mix(in srgb, var(--ds-accent-play) 7%, transparent) 0 12px,
        transparent 12px 26px
      ),
      var(--ds-surface-1);
  }

  .modal h3 {
    font-family: var(--font-display);
    letter-spacing: 0;
  }

  @media (max-width: 1100px) {
    .game-grid {
      grid-template-columns: 1fr;
    }

    .lp-grid,
    .lp-hero-metrics {
      grid-template-columns: 1fr;
    }
  }

  @media (max-width: 720px) {
    .gmx-shell {
      grid-template-columns: 1fr;
    }

    .gmx-main::before {
      display: none;
    }

    .sb {
      background: var(--ds-bg-raised);
      border-right: 0;
      border-bottom: 1px solid rgba(255, 216, 77, 0.18);
    }

    .sb-brand {
      width: auto;
      justify-content: flex-start;
      padding: 4px 8px 4px 0;
      min-height: auto;
      margin-bottom: 0;
      border: 0;
      background: transparent;
    }

    .sb-mark {
      width: 30px;
      height: 30px;
      box-shadow: 2px 2px 0 var(--color-carbon-990);
    }

    .topbar {
      min-height: auto;
      padding: 12px;
    }

    .metric {
      min-width: 126px;
      padding: 7px 9px;
    }

    .content {
      padding: 14px 12px 32px;
    }

    .board-panel,
    .slip-panel,
    .lp-card,
    .lb-card,
    .positions-panel {
      border-radius: 12px;
    }

    .game-grid {
      grid-template-columns: minmax(0, 1fr);
    }

    .lp-flow-map {
      grid-template-columns: 1fr;
    }

    .flow-arrow {
      transform: rotate(90deg);
      justify-self: center;
    }

    .lp-risk-grid,
    .lp-position-card {
      grid-template-columns: 1fr;
    }

    .lp-main-value {
      min-height: 140px;
      padding: 18px;
    }
  }
</style>
