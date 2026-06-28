<script setup lang="ts">
import { onBeforeUnmount, ref } from 'vue';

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
let copyTimeout: ReturnType<typeof setTimeout> | undefined;

function copyCode(): void {
  navigator.clipboard.writeText(code.value).then(() => {
    copied.value = true;

    clearTimeout(copyTimeout);

    copyTimeout = setTimeout(() => {
      copied.value = false;
    }, 1500);
  });
}

onBeforeUnmount(() => {
  clearTimeout(copyTimeout);
});
</script>

<template>
  <main class="stage">
    <button
      class="box"
      id="randomCode"
      type="button"
      :aria-label="`Copy token ${code}`"
      @click="copyCode"
    >
      <span class="code">{{ code }}</span>
      <span class="copied" id="copiedText" :class="{ show: copied }" role="status">
        Copied!
      </span>
    </button>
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
    background:
            linear-gradient(180deg, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0) 40%),
            linear-gradient(180deg, #18191d, #0f1014);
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
    z-index: -1;
    background: conic-gradient(
            from var(--angle),
            #ff4d6d,
            #ff8a3d,
            #ffe066,
            #4cd964,
            #2afadf,
            #4facfe,
            #7b61ff,
            #b517ff,
            #ff4d6d
    );
    border-radius: 35px;
    padding: 3px;
    -webkit-mask:
            linear-gradient(#fff 0 0) content-box,
            linear-gradient(#fff 0 0);
    -webkit-mask-composite: xor;
    mask-composite: exclude;
}

.box::after {
    content: "";
    position: absolute;
    inset: 2px;
    z-index: 0;
    border-radius: 30px;
    background:
            linear-gradient(180deg, rgba(255, 255, 255, 0.12), transparent 44%),
            radial-gradient(circle at 50% 0%, rgba(255, 255, 255, 0.1), transparent 48%);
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
    animation: rotate 2.2s linear infinite;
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
    z-index: 1;
    line-height: 1;
    text-shadow: 0 1px 18px rgba(255, 255, 255, 0.18);
}

.copied {
    position: absolute;
    bottom: -46px;
    left: 50%;
    z-index: 1;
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
        border-radius: 24px;
    }

    .copied {
        bottom: -38px;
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
