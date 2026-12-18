<script setup lang="ts">
import { ref } from 'vue'

const active = ref<number>(0)

const pillars = [
  {
    num: '01',
    title: 'For students',
    desc: 'More visibility for skills, projects and ambition.',
    color: '#4ADE80',
    glow: 'rgba(74, 222, 128, 0.22)',
    cx: 160,
    cy: 42,
    short: 'STUDENTS',
    nodeStyle: { left: '50%', top: '16.5%' },
    labelStyle: { left: '50%', top: '3.5%' },
  },
  {
    num: '02',
    title: 'For employers',
    desc: 'An easier way to discover emerging local talent.',
    color: '#2DD4BF',
    glow: 'rgba(45, 212, 191, 0.22)',
    cx: 262,
    cy: 204,
    short: 'EMPLOYERS',
    nodeStyle: { left: '81.8%', top: '80%' },
    labelStyle: { left: '81.8%', top: '93.5%' },
  },
  {
    num: '03',
    title: 'For the region',
    desc: 'Stronger connections between campus communities and industry.',
    color: '#86EFAC',
    glow: 'rgba(134, 239, 172, 0.22)',
    cx: 58,
    cy: 204,
    short: 'REGION',
    nodeStyle: { left: '18.2%', top: '80%' },
    labelStyle: { left: '18.2%', top: '93.5%' },
  },
]
</script>

<template>
  <div class="grid grid-cols-12 gap-6 items-center">
    <!-- Animated Regional Flywheel -->
    <div class="col-span-5 flex items-center justify-center">
      <div class="relative w-[320px] h-[255px]">
        <div
          class="orbit-ambient"
          :style="{ background: `radial-gradient(circle, ${pillars[active].glow} 0%, transparent 68%)` }"
        />

        <!-- Pure geometry SVG (no SVG <text> so fonts never distort) -->
        <svg viewBox="0 0 320 255" class="absolute inset-0 w-full h-full overflow-visible">
          <defs>
            <linearGradient id="edge01" x1="160" y1="42" x2="262" y2="204" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#4ADE80" stop-opacity="0.9" />
              <stop offset="100%" stop-color="#2DD4BF" stop-opacity="0.9" />
            </linearGradient>
            <linearGradient id="edge12" x1="262" y1="204" x2="58" y2="204" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#2DD4BF" stop-opacity="0.9" />
              <stop offset="100%" stop-color="#86EFAC" stop-opacity="0.9" />
            </linearGradient>
            <linearGradient id="edge20" x1="58" y1="204" x2="160" y2="42" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#86EFAC" stop-opacity="0.9" />
              <stop offset="100%" stop-color="#4ADE80" stop-opacity="0.9" />
            </linearGradient>
            <filter id="nodeGlow" x="-80%" y="-80%" width="260%" height="260%">
              <feGaussianBlur stdDeviation="3.5" result="blur" />
              <feMerge>
                <feMergeNode in="blur" />
                <feMergeNode in="SourceGraphic" />
              </feMerge>
            </filter>
          </defs>

          <!-- Outer dashed rotating ring -->
          <circle
            cx="160"
            cy="146"
            r="102"
            fill="none"
            stroke="rgba(74, 222, 128, 0.14)"
            stroke-width="1"
            stroke-dasharray="4 7"
            class="orbit-spin"
          />
          <circle
            cx="160"
            cy="146"
            r="56"
            fill="none"
            stroke="rgba(74, 222, 128, 0.12)"
            stroke-width="1"
          />

          <!-- Spokes -->
          <line
            v-for="(p, i) in pillars"
            :key="`spoke-${p.num}`"
            x1="160"
            y1="146"
            :x2="p.cx"
            :y2="p.cy"
            :stroke="active === i ? p.color : 'rgba(255,255,255,0.09)'"
            :stroke-width="active === i ? 1.5 : 1"
            stroke-dasharray="3 4"
            class="transition-all duration-300"
          />

          <!-- Triangle edges -->
          <line x1="160" y1="42" x2="262" y2="204" stroke="url(#edge01)" stroke-width="1.6" stroke-opacity="0.6" />
          <line x1="262" y1="204" x2="58" y2="204" stroke="url(#edge12)" stroke-width="1.6" stroke-opacity="0.6" />
          <line x1="58" y1="204" x2="160" y2="42" stroke="url(#edge20)" stroke-width="1.6" stroke-opacity="0.6" />

          <!-- Animated flow particles -->
          <circle r="3" fill="#4ADE80" filter="url(#nodeGlow)">
            <animateMotion dur="3.6s" repeatCount="indefinite" path="M160,42 L262,204 L58,204 Z" />
          </circle>
          <circle r="2.6" fill="#2DD4BF" filter="url(#nodeGlow)">
            <animateMotion dur="3.6s" begin="1.2s" repeatCount="indefinite" path="M160,42 L262,204 L58,204 Z" />
          </circle>
          <circle r="2.6" fill="#86EFAC" filter="url(#nodeGlow)">
            <animateMotion dur="3.6s" begin="2.4s" repeatCount="indefinite" path="M160,42 L262,204 L58,204 Z" />
          </circle>
        </svg>

        <!-- Center Hub (HTML for crisp typography) -->
        <div class="hub-badge">
          <div class="hub-ring-el" />
          <span class="hub-title">DK24</span>
          
        </div>

        <!-- Outer Nodes (HTML buttons) -->
        <button
          v-for="(p, i) in pillars"
          :key="p.num"
          type="button"
          class="orbit-node"
          :class="{ 'is-active': active === i }"
          :style="{
            ...p.nodeStyle,
            '--accent': p.color,
            '--glow': p.glow,
          }"
          @mouseenter="active = i"
          @click="active = i"
        >
          {{ p.num }}
        </button>

        <!-- Node Labels -->
        <span
          v-for="(p, i) in pillars"
          :key="`label-${p.num}`"
          class="orbit-label"
          :class="{ 'is-active': active === i }"
          :style="p.labelStyle"
        >
          {{ p.short }}
        </span>
      </div>
    </div>

    <!-- Staggered Editorial Pillar Cards -->
    <div class="col-span-7 flex flex-col gap-3">
      <div
        v-for="(p, i) in pillars"
        :key="`card-${p.num}`"
        v-click="i + 1"
        class="pillar-row cursor-pointer"
        :class="{ 'is-active': active === i, 'row-shift': i === 1 }"
        :style="{
          '--accent': p.color,
          '--glow': p.glow,
        }"
        @mouseenter="active = i"
        @click="active = i"
      >
        <div class="pillar-bar" />
        <div class="relative z-10 flex items-start gap-3 pr-14">
          <span class="pillar-badge">{{ p.num }}</span>
          <div>
            <div class="pillar-title">{{ p.title }}</div>
            <div class="pillar-desc">{{ p.desc }}</div>
          </div>
        </div>
        <div class="pillar-num">{{ p.num }}</div>
        <div class="pillar-arrow">→</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.orbit-ambient {
  position: absolute;
  inset: 0;
  border-radius: 9999px;
  filter: blur(22px);
  opacity: 0.72;
  transition: background 0.45s ease;
  pointer-events: none;
}

.orbit-spin {
  transform-origin: 160px 146px;
  animation: orbitSpin 38s linear infinite;
}

@keyframes orbitSpin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.hub-badge {
  position: absolute;
  left: 50%;
  top: 57.2%;
  transform: translate(-50%, -50%);
  width: 62px;
  height: 62px;
  border-radius: 9999px;
  background: #08110c;
  border: 1.5px solid rgba(74, 222, 128, 0.45);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1px;
  box-shadow: 0 0 24px rgba(74, 222, 128, 0.16);
}

.hub-ring-el {
  position: absolute;
  inset: -6px;
  border-radius: 9999px;
  border: 1px solid rgba(74, 222, 128, 0.22);
  animation: hubPulse 3s ease-in-out infinite;
  pointer-events: none;
}

@keyframes hubPulse {
  0%, 100% {
    transform: scale(1);
    opacity: 0.6;
  }
  50% {
    transform: scale(1.18);
    opacity: 0.08;
  }
}

.hub-title {
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 0.06em;
  color: #f3f5f4;
  line-height: 1.1;
}

.hub-sub {
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 7px;
  font-weight: 600;
  letter-spacing: 0.12em;
  color: #4ade80;
  line-height: 1.1;
}

.orbit-node {
  position: absolute;
  transform: translate(-50%, -50%);
  width: 34px;
  height: 34px;
  border-radius: 9999px;
  background: #07100b;
  border: 1.5px solid var(--accent);
  color: var(--accent);
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 11px;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition:
    transform 0.4s cubic-bezier(0.16, 1, 0.3, 1),
    box-shadow 0.4s cubic-bezier(0.16, 1, 0.3, 1),
    border-width 0.28s ease;
  will-change: transform;
}

.orbit-node.is-active,
.orbit-node:hover {
  transform: translate(-50%, -50%) scale(1.12);
  border-width: 2px;
  box-shadow: 0 0 0 6px var(--glow), 0 0 18px var(--glow);
}

.orbit-label {
  position: absolute;
  transform: translate(-50%, -50%);
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 9px;
  font-weight: 600;
  letter-spacing: 0.14em;
  color: #9aa8a1;
  white-space: nowrap;
  pointer-events: none;
  transition: color 0.28s ease;
}

.orbit-label.is-active {
  color: #ffffff;
}

.pillar-row {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.85rem 1.15rem 0.85rem 1.1rem;
  border-radius: 0.85rem;
  border: 1px solid rgba(255, 255, 255, 0.09);
  background: linear-gradient(110deg, rgba(16, 28, 21, 0.78) 0%, rgba(9, 15, 12, 0.9) 100%);
  overflow: hidden;
  backdrop-filter: blur(10px);
  transition:
    transform 0.42s cubic-bezier(0.16, 1, 0.3, 1),
    opacity 0.52s cubic-bezier(0.16, 1, 0.3, 1),
    border-color 0.35s ease,
    box-shadow 0.42s cubic-bezier(0.16, 1, 0.3, 1),
    background 0.35s ease;
  will-change: transform, opacity;
}

.pillar-bar {
  position: absolute;
  left: 0;
  top: 10px;
  bottom: 10px;
  width: 3px;
  border-radius: 0 3px 3px 0;
  background: var(--accent);
  box-shadow: 0 0 10px var(--glow);
}

.row-shift {
  margin-left: 1.1rem;
}

.pillar-row.is-active,
.pillar-row:hover {
  border-color: color-mix(in srgb, var(--accent) 55%, transparent);
  background: linear-gradient(110deg, color-mix(in srgb, var(--accent) 12%, #0c1610) 0%, rgba(9, 15, 12, 0.94) 100%);
  box-shadow: 0 12px 28px -16px var(--glow);
  transform: translateX(3px);
}

.pillar-badge {
  width: 24px;
  height: 24px;
  border-radius: 6px;
  border: 1px solid color-mix(in srgb, var(--accent) 45%, transparent);
  background: color-mix(in srgb, var(--accent) 14%, transparent);
  color: var(--accent);
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 10px;
  font-weight: 700;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  margin-top: 2px;
}

.pillar-title {
  font-size: 15px;
  font-weight: 700;
  color: #f3f5f4;
  line-height: 1.25;
  margin-bottom: 2px;
}

.pillar-desc {
  font-size: 12px;
  color: #9aa8a1;
  line-height: 1.45;
}

.pillar-num {
  position: absolute;
  right: 2.35rem;
  top: 50%;
  transform: translateY(-50%);
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 2.5rem;
  font-weight: 800;
  line-height: 1;
  color: var(--accent);
  opacity: 0.08;
  letter-spacing: -0.04em;
  pointer-events: none;
  user-select: none;
  transition: opacity 0.28s ease;
}

.pillar-row.is-active .pillar-num,
.pillar-row:hover .pillar-num {
  opacity: 0.16;
}

.pillar-arrow {
  position: relative;
  z-index: 10;
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 14px;
  color: var(--accent);
  opacity: 0.45;
  flex-shrink: 0;
  transition: transform 0.28s ease, opacity 0.28s ease;
}

.pillar-row.is-active .pillar-arrow,
.pillar-row:hover .pillar-arrow {
  opacity: 1;
  transform: translateX(3px);
}
</style>
