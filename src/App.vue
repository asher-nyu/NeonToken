<script setup lang="ts">
import { computed, onBeforeUnmount, ref } from 'vue';

const BASE_OUTLINE_DURATION = 2.2;
const DEFAULT_SPEED = 1;
const MIN_SPEED = 0.25;
const MAX_SPEED = 4;
const SPEED_STEP = 0.25;

function generateCode(): string {
  const letters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ';
  const numbers = '0123456789';
  const allChars = letters + numbers;

  let code = '';
  code += letters[Math.floor(Math.random() * letters.length)];
  code += numbers[Math.floor(Math.random() * numbers.length)];

  while (code.length < 6) {
    code += allChars[Math.floor(Math.random() * allChars.length)];
  }

  return code.split('').sort(() => 0.5 - Math.random()).join('');
}

const code = ref(generateCode());
const copied = ref(false);
const speed = ref(DEFAULT_SPEED);
let copyTimeout: ReturnType<typeof setTimeout> | undefined;

const outlineDuration = computed(() => Number((BASE_OUTLINE_DURATION / speed.value).toFixed(3)));
const speedLabel = computed(() => {
  const label = speed.value.toFixed(2).replace(/\.?0+$/, '');

  return `${label}x`;
});
const tokenStyle = computed(() => ({
  '--outline-duration': `${outlineDuration.value}s`,
}));

function copyCode(): void {
  navigator.clipboard.writeText(code.value).then(() => {
    copied.value = true;

    clearTimeout(copyTimeout);

    copyTimeout = setTimeout(() => {
      copied.value = false;
    }, 1500);
  });
}

function updateSpeed(nextSpeed: number): void {
  speed.value = Math.min(MAX_SPEED, Math.max(MIN_SPEED, Number(nextSpeed.toFixed(2))));
}

function slowBorder(): void {
  updateSpeed(speed.value - SPEED_STEP);
}

function speedUpBorder(): void {
  updateSpeed(speed.value + SPEED_STEP);
}

function refreshCode(): void {
  const previousCode = code.value;
  let nextCode = generateCode();

  while (nextCode === previousCode) {
    nextCode = generateCode();
  }

  code.value = nextCode;
  copied.value = false;
  clearTimeout(copyTimeout);
}

onBeforeUnmount(() => {
  clearTimeout(copyTimeout);
});
</script>

<template>
  <main class="stage">
    <section class="token-shell" aria-label="Neon token generator">
      <button
        class="box"
        id="randomCode"
        type="button"
        :style="tokenStyle"
        :aria-label="`Copy token ${code}`"
        @click="copyCode"
      >
        <span class="code">{{ code }}</span>
        <span class="copied" id="copiedText" :class="{ show: copied }" role="status">
          Copied!
        </span>
      </button>

      <div class="control-rail" aria-label="Token controls">
        <div class="speed-control" role="group" aria-label="Border speed">
          <button
            class="tool-button"
            type="button"
            aria-label="Slow border"
            title="Slow border"
            :disabled="speed <= MIN_SPEED"
            @click="slowBorder"
          >
            -
          </button>
          <output class="speed-readout" aria-label="Current border speed">{{ speedLabel }}</output>
          <button
            class="tool-button"
            type="button"
            aria-label="Speed up border"
            title="Speed up border"
            :disabled="speed >= MAX_SPEED"
            @click="speedUpBorder"
          >
            +
          </button>
        </div>

        <button
          class="tool-button refresh-button"
          type="button"
          aria-label="Generate new code"
          title="Generate new code"
          @click="refreshCode"
        >
          ↻
        </button>
      </div>
    </section>
  </main>
</template>

<style>
:root {
    color-scheme: dark;
    background-color: #0a0a0d;
    font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}

* {
    box-sizing: border-box;
}

html,
body,
#app {
    min-height: 100%;
}

body {
    margin: 0;
    min-height: 100vh;
    background:
            linear-gradient(135deg, rgba(255, 77, 109, 0.08), transparent 28%),
            linear-gradient(315deg, rgba(79, 172, 254, 0.1), transparent 32%),
            #0a0a0d;
    color: white;
    overflow: hidden;
    user-select: none;
    cursor: default;
    cursor: default !important;
    user-select: none !important;
    -webkit-user-select: none !important;
    -moz-user-select: none !important;
    -ms-user-select: none !important;
}

body::before {
    content: "";
    position: fixed;
    inset: 0;
    background-image:
            linear-gradient(rgba(255, 255, 255, 0.04) 1px, transparent 1px),
            linear-gradient(90deg, rgba(255, 255, 255, 0.04) 1px, transparent 1px);
    background-size: 48px 48px;
    -webkit-mask-image: linear-gradient(to bottom, transparent, black 24%, black 76%, transparent);
    mask-image: linear-gradient(to bottom, transparent, black 24%, black 76%, transparent);
    opacity: 0.36;
    pointer-events: none;
}

.stage {
    width: 100%;
    min-height: 100vh;
    display: grid;
    place-items: center;
    padding: 32px;
}

.token-shell {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 68px;
}

.box {
    width: 360px;
    height: 132px;
    border: 0;
    border-radius: 32px;
    position: relative;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 0;
    color: #fbfbff;
    font: inherit;
    font-size: 3.2rem;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
    letter-spacing: 0;
    z-index: 1;
    background: transparent;
    box-shadow:
            0 38px 110px rgba(0, 0, 0, 0.58),
            0 18px 48px rgba(0, 0, 0, 0.42),
            0 0 80px rgba(79, 172, 254, 0.1),
            inset 0 1px 0 rgba(255, 255, 255, 0.14),
            inset 0 -1px 0 rgba(255, 255, 255, 0.04);
    cursor: pointer !important;
    isolation: isolate;
    outline: none;
    transform-origin: center center;
    transform: scale(1);
    transition:
            box-shadow 180ms ease,
            transform 180ms ease,
            background-color 180ms ease;
    -webkit-tap-highlight-color: transparent;
}

.box::before {
    content: "";
    position: absolute;
    top: -3px;
    left: -3px;
    right: -3px;
    bottom: -3px;
    z-index: 0;
    background: conic-gradient(
            from var(--angle),
            #ff4d6d 0deg,
            #ffb347 22.5deg,
            #ffe066 45deg,
            #4cd964 67.5deg,
            #2afadf 90deg,
            #4facfe 112.5deg,
            #7b61ff 135deg,
            #b517ff 157.5deg,
            #ff4d6d 180deg,
            #ffb347 202.5deg,
            #ffe066 225deg,
            #4cd964 247.5deg,
            #2afadf 270deg,
            #4facfe 292.5deg,
            #7b61ff 315deg,
            #b517ff 337.5deg,
            #ff4d6d 360deg
    );
    border-radius: 35px;
}

.box::after {
    content: "";
    position: absolute;
    inset: 3px;
    z-index: 1;
    border-radius: 29px;
    background:
            linear-gradient(180deg, rgba(255, 255, 255, 0.12), transparent 44%),
            radial-gradient(circle at 50% 0%, rgba(255, 255, 255, 0.1), transparent 48%),
            linear-gradient(180deg, #18191d, #0f1014);
    box-shadow:
            inset 0 1px 0 rgba(255, 255, 255, 0.14),
            inset 0 -1px 0 rgba(255, 255, 255, 0.04);
    pointer-events: none;
}

@property --angle {
    syntax: '<angle>';
    initial-value: 0deg;
    inherits: false;
}

@keyframes rotate {
    to {
        --angle: 360deg;
    }
}

.box::before {
    animation: rotate var(--outline-duration, 2.2s) linear infinite;
}

.box:hover {
    transform: scale(1.008);
    box-shadow:
            0 44px 120px rgba(0, 0, 0, 0.64),
            0 24px 56px rgba(0, 0, 0, 0.46),
            0 0 96px rgba(79, 172, 254, 0.16),
            inset 0 1px 0 rgba(255, 255, 255, 0.16),
            inset 0 -1px 0 rgba(255, 255, 255, 0.04);
}

.box:active {
    transform: scale(0.99);
}

.box:focus-visible {
    box-shadow:
            0 0 0 5px rgba(42, 250, 223, 0.18),
            0 38px 110px rgba(0, 0, 0, 0.58),
            0 18px 48px rgba(0, 0, 0, 0.42),
            0 0 80px rgba(79, 172, 254, 0.1),
            inset 0 1px 0 rgba(255, 255, 255, 0.14),
            inset 0 -1px 0 rgba(255, 255, 255, 0.04);
}

.code {
    position: relative;
    z-index: 2;
    line-height: 1;
    text-shadow: 0 1px 18px rgba(255, 255, 255, 0.18);
}

.copied {
    position: absolute;
    bottom: -46px;
    left: 50%;
    z-index: 2;
    transform: translateX(-50%) translateY(4px);
    color: #8ffbf0;
    font-size: 1.05rem;
    font-weight: 650;
    letter-spacing: 0;
    opacity: 0;
    text-shadow: 0 0 20px rgba(42, 250, 223, 0.38);
    transition:
            opacity 0.24s ease,
            transform 0.24s ease;
    pointer-events: none;
}

.copied.show {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
}

.control-rail {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 8px;
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 999px;
    background:
            linear-gradient(180deg, rgba(255, 255, 255, 0.08), rgba(255, 255, 255, 0.03)),
            rgba(11, 12, 16, 0.68);
    box-shadow:
            0 18px 60px rgba(0, 0, 0, 0.34),
            inset 0 1px 0 rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(18px);
    -webkit-backdrop-filter: blur(18px);
}

.speed-control {
    display: grid;
    grid-template-columns: 42px 72px 42px;
    align-items: center;
    gap: 6px;
}

.tool-button,
.speed-readout {
    height: 42px;
    border-radius: 21px;
}

.tool-button {
    display: grid;
    place-items: center;
    width: 42px;
    border: 1px solid rgba(255, 255, 255, 0.1);
    padding: 0;
    color: #fbfbff;
    background:
            linear-gradient(180deg, rgba(255, 255, 255, 0.12), rgba(255, 255, 255, 0.03)),
            rgba(255, 255, 255, 0.04);
    box-shadow:
            inset 0 1px 0 rgba(255, 255, 255, 0.1),
            0 8px 22px rgba(0, 0, 0, 0.18);
    cursor: pointer;
    font: inherit;
    font-size: 1.2rem;
    font-weight: 700;
    line-height: 1;
    transform: scale(1);
    transition:
            border-color 160ms ease,
            background-color 160ms ease,
            box-shadow 160ms ease,
            color 160ms ease,
            opacity 160ms ease,
            transform 160ms ease;
    -webkit-tap-highlight-color: transparent;
}

.tool-button:hover:not(:disabled) {
    border-color: rgba(143, 251, 240, 0.42);
    background:
            linear-gradient(180deg, rgba(255, 255, 255, 0.16), rgba(255, 255, 255, 0.05)),
            rgba(42, 250, 223, 0.08);
    box-shadow:
            inset 0 1px 0 rgba(255, 255, 255, 0.14),
            0 0 24px rgba(42, 250, 223, 0.12),
            0 10px 24px rgba(0, 0, 0, 0.24);
    transform: scale(1.04);
}

.tool-button:active:not(:disabled) {
    transform: scale(0.96);
}

.tool-button:focus-visible {
    outline: none;
    box-shadow:
            0 0 0 4px rgba(42, 250, 223, 0.16),
            inset 0 1px 0 rgba(255, 255, 255, 0.14),
            0 10px 24px rgba(0, 0, 0, 0.24);
}

.tool-button:disabled {
    cursor: not-allowed;
    opacity: 0.38;
}

.speed-readout {
    display: grid;
    place-items: center;
    min-width: 72px;
    padding: 0 14px;
    color: #c8fbf6;
    background: rgba(255, 255, 255, 0.055);
    font-size: 0.95rem;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
    letter-spacing: 0;
    text-shadow: 0 0 18px rgba(42, 250, 223, 0.2);
}

.refresh-button {
    color: #111318;
    background:
            linear-gradient(135deg, #ff4d6d, #ffe066 46%, #2afadf);
    box-shadow:
            0 0 28px rgba(79, 172, 254, 0.18),
            inset 0 1px 0 rgba(255, 255, 255, 0.34);
}

.refresh-button:hover:not(:disabled) {
    color: #0a0a0d;
    background:
            linear-gradient(135deg, #ff5d79, #ffe680 46%, #52fff0);
}

@media (max-width: 480px) {
    .stage {
        padding: 24px;
    }

    .box {
        width: 272px;
        height: 104px;
        border-radius: 26px;
        font-size: 2.35rem;
    }

    .box::before {
        border-radius: 29px;
    }

    .box::after {
        border-radius: 23px;
    }

    .copied {
        bottom: -38px;
    }

    .control-rail {
        gap: 8px;
        padding: 7px;
    }

    .speed-control {
        grid-template-columns: 40px 64px 40px;
    }

    .tool-button,
    .speed-readout {
        height: 40px;
        border-radius: 20px;
    }

    .tool-button {
        width: 40px;
    }

    .speed-readout {
        min-width: 64px;
        font-size: 0.88rem;
    }
}

@media (prefers-reduced-motion: reduce) {
    .box,
    .box::before,
    .copied {
        animation: none;
        transition: none;
    }
}
</style>
