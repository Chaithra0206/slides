<script setup lang="ts">
// Clean 3-into-1 curved ribbon merge graphic for COSC, Sceptix, SOSC -> DK24
</script>

<template>
  <div class="relative w-full max-w-[820px] mx-auto select-none" style="aspect-ratio: 880 / 280;">
    <svg
      viewBox="0 0 880 280"
      class="w-full h-full overflow-visible"
      role="img"
      aria-label="COSC, Sceptix, and SOSC merging into DK24"
    >
      <defs>
        <linearGradient id="laneTop" x1="0%" y1="0%" x2="100%" y2="0%">
          <stop offset="0%" stop-color="rgba(16, 48, 33, 0.92)" />
          <stop offset="70%" stop-color="rgba(22, 101, 52, 0.72)" />
          <stop offset="100%" stop-color="rgba(21, 128, 61, 0.55)" />
        </linearGradient>
        <linearGradient id="laneMid" x1="0%" y1="0%" x2="100%" y2="0%">
          <stop offset="0%" stop-color="rgba(13, 56, 41, 0.92)" />
          <stop offset="70%" stop-color="rgba(21, 128, 61, 0.72)" />
          <stop offset="100%" stop-color="rgba(22, 163, 74, 0.55)" />
        </linearGradient>
        <linearGradient id="laneBot" x1="0%" y1="0%" x2="100%" y2="0%">
          <stop offset="0%" stop-color="rgba(10, 46, 39, 0.92)" />
          <stop offset="70%" stop-color="rgba(16, 118, 78, 0.72)" />
          <stop offset="100%" stop-color="rgba(21, 128, 61, 0.55)" />
        </linearGradient>
        <linearGradient id="mergeHead" x1="0%" y1="0%" x2="100%" y2="0%">
          <stop offset="0%" stop-color="rgba(14, 34, 24, 0.96)" />
          <stop offset="100%" stop-color="rgba(10, 26, 18, 0.96)" />
        </linearGradient>
        <radialGradient id="softGlow" cx="50%" cy="50%" r="50%">
          <stop offset="0%" stop-color="rgba(74, 222, 128, 0.22)" />
          <stop offset="100%" stop-color="rgba(74, 222, 128, 0)" />
        </radialGradient>
        <linearGradient id="edgeStroke" x1="0%" y1="0%" x2="100%" y2="0%">
          <stop offset="0%" stop-color="rgba(74, 222, 128, 0.35)" />
          <stop offset="100%" stop-color="rgba(74, 222, 128, 0.85)" />
        </linearGradient>
      </defs>

      <!-- Soft seamless ambient radial glow -->
      <ellipse cx="660" cy="140" rx="220" ry="110" fill="url(#softGlow)" />

      <!-- Bottom curved ribbon (SOSC) -->
      <path
        d="M 10 206 L 235 206 C 355 206 390 108 510 108 L 535 108 L 535 172 L 510 172 C 425 172 390 266 235 266 L 10 266 L 34 236 Z"
        fill="url(#laneBot)"
        stroke="rgba(74, 222, 128, 0.38)"
        stroke-width="1.6"
        stroke-linejoin="round"
      />

      <!-- Middle straight ribbon (Sceptix) -->
      <path
        d="M 10 110 L 535 110 L 535 170 L 10 170 L 34 140 Z"
        fill="url(#laneMid)"
        stroke="rgba(74, 222, 128, 0.42)"
        stroke-width="1.6"
        stroke-linejoin="round"
      />

      <!-- Top curved ribbon (COSC) -->
      <path
        d="M 10 14 L 235 14 C 355 14 390 108 510 108 L 535 108 L 535 172 L 510 172 C 425 172 390 74 235 74 L 10 74 L 34 44 Z"
        fill="url(#laneTop)"
        stroke="rgba(74, 222, 128, 0.45)"
        stroke-width="1.6"
        stroke-linejoin="round"
      />

      <!-- Animated flowing dashes inside the 3 paths -->
      <path
        d="M 245 44 C 345 44 385 140 508 140"
        fill="none"
        stroke="rgba(134, 239, 172, 0.55)"
        stroke-width="2.5"
        stroke-linecap="round"
        stroke-dasharray="5 14"
        class="flow-line"
      />
      <path
        d="M 245 140 L 508 140"
        fill="none"
        stroke="rgba(134, 239, 172, 0.55)"
        stroke-width="2.5"
        stroke-linecap="round"
        stroke-dasharray="5 14"
        class="flow-line flow-mid"
      />
      <path
        d="M 245 236 C 345 236 385 140 508 140"
        fill="none"
        stroke="rgba(134, 239, 172, 0.55)"
        stroke-width="2.5"
        stroke-linecap="round"
        stroke-dasharray="5 14"
        class="flow-line flow-bot"
      />

      <!-- Seamless dark-emerald merged arrow head (no vertical seam box) -->
      <path
        d="M 505 102 L 808 102 L 866 140 L 808 178 L 505 178 Z"
        fill="url(#mergeHead)"
        stroke="url(#edgeStroke)"
        stroke-width="2"
        stroke-linejoin="round"
      />
    </svg>

    <!-- HTML overlay labels so typography scales with exact CSS sizes -->
    <div class="absolute flex items-center gap-3" style="left: 5.5%; top: 15.7%; transform: translateY(-50%);">
      <img src="/logos/cosc.jpg" alt="COSC" class="w-10 h-10 rounded-lg object-cover bg-white shrink-0 shadow" />
      <span class="text-white font-bold tracking-wide" style="font-size: 1.25rem; line-height: 1;">COSC</span>
    </div>

    <div class="absolute flex items-center gap-3" style="left: 5.5%; top: 50%; transform: translateY(-50%);">
      <img src="/logos/spectix.jpeg" alt="Sceptix" class="w-10 h-10 rounded-lg object-cover bg-[#e5e5e5] shrink-0 shadow" />
      <span class="text-white font-bold tracking-wide" style="font-size: 1.25rem; line-height: 1;">Sceptix</span>
    </div>

    <div class="absolute flex items-center gap-3" style="left: 5.5%; top: 84.3%; transform: translateY(-50%);">
      <img src="/logos/sosc.png" alt="SOSC" class="w-10 h-10 rounded-lg object-cover shrink-0 shadow" />
      <span class="text-white font-bold tracking-wide" style="font-size: 1.25rem; line-height: 1;">SOSC</span>
    </div>

    <!-- DK24 logo cleanly inside the merged arrow with no box -->
    <div class="absolute flex items-center justify-center" style="left: 60%; right: 8%; top: 50%; transform: translateY(-50%);">
      <img src="/dk24-logo.png" alt="DK24" class="h-9 w-auto object-contain" />
    </div>
  </div>
</template>

<style scoped>
.flow-line {
  animation: ribbonFlow 1.8s linear infinite;
}
.flow-mid {
  animation-delay: -0.6s;
}
.flow-bot {
  animation-delay: -1.1s;
}
@keyframes ribbonFlow {
  from {
    stroke-dashoffset: 38;
  }
  to {
    stroke-dashoffset: 0;
  }
}
</style>
