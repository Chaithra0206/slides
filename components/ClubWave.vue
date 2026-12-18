<script setup lang="ts">
// 3-node HUD wave infographic for Slide 4: COSC, Sceptix, SOSC united under DK24
const clubs = [
  {
    name: 'COSC',
    logo: '/logos/cosc.jpg',
    bg: '#ffffff',
    desc: 'Open-source & engineering community building together.',
    cx: 236,
  },
  {
    name: 'Sceptix',
    logo: '/logos/spectix.jpeg',
    bg: '#e5e5e5',
    desc: 'Student tech community focused on shipping real projects.',
    cx: 420,
  },
  {
    name: 'SOSC',
    logo: '/logos/sosc.png',
    bg: '#062e1e',
    desc: 'Sahyadri Open Source Community learning in public.',
    cx: 604,
  },
]
</script>

<template>
  <div class="relative w-full max-w-[840px] mx-auto select-none">
    <!-- Top bracket header featuring DK24 -->
    <div class="flex items-center justify-center gap-4 mb-1">
      <div class="flex-1 h-px bg-gradient-to-r from-transparent via-[#4ADE80]/35 to-[#4ADE80]/60 relative">
        <span class="w-1.5 h-1.5 rounded-full bg-[#4ADE80] absolute right-0 top-1/2 -translate-y-1/2"></span>
      </div>
      <div class="flex items-center gap-2 shrink-0">
        <span class="font-mono uppercase tracking-[0.18em] text-[10px] dk-muted">United under</span>
        <img src="/dk24-logo.png" alt="DK24" class="h-4 w-auto object-contain" />
      </div>
      <div class="flex-1 h-px bg-gradient-to-l from-transparent via-[#4ADE80]/35 to-[#4ADE80]/60 relative">
        <span class="w-1.5 h-1.5 rounded-full bg-[#4ADE80] absolute left-0 top-1/2 -translate-y-1/2"></span>
      </div>
    </div>

    <!-- Alternating over-under-over wave + spinning concentric HUD rings -->
    <div class="relative w-full" style="aspect-ratio: 840 / 225;">
      <svg viewBox="0 0 840 225" class="w-full h-full overflow-visible" aria-hidden="true">
        <defs>
          <linearGradient id="clubWaveGrad" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" stop-color="#15803d" />
            <stop offset="50%" stop-color="#4ade80" />
            <stop offset="100%" stop-color="#10b981" />
          </linearGradient>
          <radialGradient id="clubHudGlow" cx="50%" cy="50%" r="50%">
            <stop offset="0%" stop-color="rgba(74, 222, 128, 0.24)" />
            <stop offset="100%" stop-color="rgba(74, 222, 128, 0)" />
          </radialGradient>
        </defs>

        <!-- Continuous alternating over-under-over emerald ribbon -->
        <path
          d="M 48 112 A 92 92 0 0 1 232 112 A 92 92 0 0 0 416 112 A 92 92 0 0 1 600 112"
          transform="translate(96, 0)"
          fill="none"
          stroke="url(#clubWaveGrad)"
          stroke-width="14"
          stroke-linecap="round"
          opacity="0.92"
        />

        <g v-for="(c, idx) in clubs" :key="c.name">
          <circle :cx="c.cx" cy="112" r="84" fill="url(#clubHudGlow)" />
          <circle :cx="c.cx" cy="112" r="76" fill="#070d0a" stroke="rgba(74,222,128,0.28)" stroke-width="1.5" />
          <circle
            :cx="c.cx"
            cy="112"
            r="67"
            fill="none"
            stroke="rgba(74,222,128,0.58)"
            stroke-width="4"
            stroke-dasharray="18 10 4 8 28 12"
            :class="idx === 1 ? 'hud-spin-rev' : 'hud-spin'"
            :style="{ transformOrigin: `${c.cx}px 112px` }"
          />
          <circle
            :cx="c.cx"
            cy="112"
            r="54"
            fill="none"
            stroke="rgba(134,239,172,0.42)"
            stroke-width="2"
            stroke-dasharray="6 7"
            :class="idx === 1 ? 'hud-spin' : 'hud-spin-rev'"
            :style="{ transformOrigin: `${c.cx}px 112px` }"
          />
          <circle :cx="c.cx" cy="112" r="42" fill="none" stroke="rgba(74,222,128,0.22)" stroke-width="1" />
        </g>
      </svg>

      <!-- Club logos centered inside each spinning HUD node -->
      <div
        v-for="c in clubs"
        :key="c.name"
        class="absolute rounded-xl overflow-hidden shadow-lg border border-[#4ADE80]/35 flex items-center justify-center"
        :style="{
          left: `${(c.cx / 840) * 100}%`,
          top: `${(112 / 225) * 100}%`,
          transform: 'translate(-50%, -50%)',
          width: '62px',
          height: '62px',
          backgroundColor: c.bg,
        }"
      >
        <img :src="c.logo" :alt="c.name" class="w-full h-full object-cover" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.hud-spin {
  animation: hudRotate 22s linear infinite;
}
.hud-spin-rev {
  animation: hudRotateRev 28s linear infinite;
}
@keyframes hudRotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
@keyframes hudRotateRev {
  from { transform: rotate(360deg); }
  to { transform: rotate(0deg); }
}
</style>
