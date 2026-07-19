# Liz<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Liz</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@600;700;800&family=Quicksand:wght@500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --teal: #1f9e8f;
    --teal-deep: #147a6e;
    --coral: #ff6f61;
    --gold: #ffc857;
    --cream: #fffaf0;
    --ink: #2b2b2b;
  }

  * { box-sizing: border-box; }

  html, body {
    margin: 0;
    padding: 0;
    height: 100%;
    overflow: hidden;
    font-family: 'Quicksand', sans-serif;
    background: radial-gradient(ellipse at 50% 15%, #fff3d6, var(--teal) 90%);
  }

  #stage {
    position: relative;
    width: 100vw;
    height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .screen {
    position: absolute;
    inset: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 20px 20px 32px;
    overflow-y: auto;
    transition: opacity 0.6s ease;
  }

  .screen.hidden { opacity: 0; pointer-events: none; }

  h1 {
    font-family: 'Baloo 2', cursive;
    font-weight: 800;
    color: var(--cream);
    font-size: clamp(1.9rem, 7vw, 3.2rem);
    margin: 0 0 0.3rem 0;
    text-shadow: 0 3px 0 var(--teal-deep);
  }

  .hint {
    color: var(--cream);
    font-weight: 600;
    font-size: clamp(0.9rem, 3vw, 1.05rem);
    opacity: 0.9;
    margin-bottom: 1.6rem;
  }

  .cake {
    position: relative;
    width: min(72vw, 260px);
    padding-top: 50px;
  }

  .plate {
    width: 100%;
    height: 16px;
    background: linear-gradient(180deg, #fff, #e8e2d6);
    border-radius: 50%;
    box-shadow: 0 8px 10px rgba(0,0,0,0.15);
  }

  .tier {
    width: 94%;
    margin: 0 auto;
    position: relative;
    background: linear-gradient(180deg, #ffe3c2, #f7c98f);
    box-shadow: inset 0 -6px 10px rgba(0,0,0,0.12);
  }

  .tier.bottom {
    height: 58px;
    width: 100%;
    border-radius: 6px 6px 4px 4px;
  }

  .tier.top {
    height: 44px;
    width: 76%;
    margin-top: -6px;
    border-radius: 6px 6px 4px 4px;
  }

  .frosting {
    position: absolute;
    top: -14px;
    left: 0;
    right: 0;
    height: 22px;
    background: var(--cream);
    border-radius: 50% 50% 8px 8% / 60% 60% 10% 10%;
    box-shadow: 0 2px 3px rgba(0,0,0,0.08);
  }

  .frosting::before, .frosting::after {
    content: '';
    position: absolute;
    bottom: -10px;
    width: 14px;
    height: 16px;
    background: var(--cream);
    border-radius: 0 0 50% 50%;
  }

  .frosting::before { left: 14%; }
  .frosting::after { left: 60%; }

  .drip {
    position: absolute;
    bottom: -9px;
    width: 10px;
    height: 14px;
    background: var(--coral);
    border-radius: 0 0 50% 50%;
    opacity: 0.9;
  }

  .candles {
    display: flex;
    justify-content: center;
    gap: 20px;
    position: relative;
    z-index: 3;
    margin-bottom: 2px;
  }

  .candle {
    width: 7px;
    height: 32px;
    background: repeating-linear-gradient(0deg, var(--gold), var(--gold) 6px, #fff2cf 6px, #fff2cf 9px);
    border-radius: 3px;
    position: relative;
    cursor: pointer;
  }

  .wick {
    position: absolute;
    top: -6px;
    left: 50%;
    transform: translateX(-50%);
    width: 2px;
    height: 6px;
    background: #6b4a2f;
  }

  .flame {
    width: 13px;
    height: 18px;
    background: radial-gradient(circle at 50% 75%, #fff9d6, #ffb020 55%, #ff5a1f);
    border-radius: 50% 50% 50% 50% / 65% 65% 35% 35%;
    position: absolute;
    top: -22px;
    left: 50%;
    transform: translateX(-50%);
    transition: opacity 0.25s ease, transform 0.25s ease;
    animation: flicker 0.7s ease-in-out infinite alternate;
    box-shadow: 0 0 10px 2px rgba(255, 176, 32, 0.5);
  }

  @keyframes flicker {
    from { transform: translateX(-50%) scale(1); }
    to { transform: translateX(-50%) scale(0.85); }
  }

  .candle.out .flame {
    opacity: 0;
    transform: translateX(-50%) scale(0.2);
  }

  .smoke {
    position: absolute;
    top: -16px;
    left: 50%;
    width: 4px;
    height: 4px;
    background: rgba(255,255,255,0.5);
    border-radius: 50%;
    opacity: 0;
  }

  .candle.out .smoke {
    animation: puff 1s ease-out forwards;
  }

  @keyframes puff {
    0% { opacity: 0.7; transform: translate(-50%, 0) scale(1); }
    100% { opacity: 0; transform: translate(-50%, -30px) scale(3); }
  }

  .tap-msg {
    color: var(--cream);
    font-weight: 600;
    font-size: 0.9rem;
    margin-top: 1.6rem;
    opacity: 0.85;
  }

  .heart-field, .confetti-field {
    position: absolute;
    inset: 0;
    pointer-events: none;
    overflow: hidden;
  }

  .confetti {
    position: absolute;
    top: -10%;
    width: 10px;
    height: 14px;
    animation: fall linear forwards;
    opacity: 0.95;
  }

  @keyframes fall {
    to { transform: translateY(115vh) rotate(540deg); opacity: 0.3; }
  }

  #celebrate p {
    color: var(--cream);
    font-weight: 600;
    font-size: clamp(1rem, 3.2vw, 1.2rem);
    max-width: 420px;
  }

  @media (prefers-reduced-motion: reduce) {
    .flame, .confetti, .screen { animation: none; transition: none; }
  }
</style>
</head>
<body>

<div id="stage">
  <div class="confetti-field" id="confettiField"></div>

  <div class="screen" id="ask">
    <h1>Happy Birthday, Liz!</h1>
    <div class="hint">Tap each candle to blow it out 🕯️</div>

    <div class="cake">
      <div class="candles" id="candles">
        <div class="candle" data-i="0"><div class="flame"></div><div class="smoke"></div></div>
        <div class="candle" data-i="1"><div class="flame"></div><div class="smoke"></div></div>
        <div class="candle" data-i="2"><div class="flame"></div><div class="smoke"></div></div>
      </div>
      <div class="tier top"></div>
      <div class="tier bottom"></div>
      <div class="plate"></div>
    </div>

    <div class="tap-msg" id="tapMsg">3 candles left</div>
  </div>

  <div class="screen hidden" id="celebrate">
    <h1>🎉 Yay, Liz! 🎉</h1>
    <p>Wishing you the happiest birthday — hope this year brings you just as much joy as you bring everyone else.</p>
  </div>
</div>

<script>
  const candles = document.querySelectorAll('.candle');
  const tapMsg = document.getElementById('tapMsg');
  let remaining = candles.length;

  candles.forEach(candle => {
    candle.addEventListener('click', blowOut);
    candle.addEventListener('touchstart', function(e) { e.preventDefault(); blowOut.call(candle); });
  });

  function blowOut() {
    if (this.classList.contains('out')) return;
    this.classList.add('out');
    remaining--;
    tapMsg.textContent = remaining > 0 ? remaining + ' candle' + (remaining > 1 ? 's' : '') + ' left' : 'Make a wish!';

    if (remaining === 0) {
      setTimeout(() => {
        spawnConfetti(50);
        document.getElementById('ask').classList.add('hidden');
        setTimeout(() => {
          document.getElementById('celebrate').classList.remove('hidden');
        }, 300);
      }, 700);
    }
  }

  function spawnConfetti(count) {
    const field = document.getElementById('confettiField');
    const colors = ['#ff6f61', '#ffc857', '#1f9e8f', '#fff', '#e8556b'];
    for (let i = 0; i < count; i++) {
      const c = document.createElement('div');
      c.className = 'confetti';
      c.style.left = Math.random() * 100 + 'vw';
      c.style.background = colors[Math.floor(Math.random() * colors.length)];
      c.style.animationDuration = (2.5 + Math.random() * 2.5) + 's';
      c.style.animationDelay = (Math.random() * 1) + 's';
      field.appendChild(c);
      setTimeout(() => c.remove(), 6000);
    }
  }
</script>

</body>
</html>
