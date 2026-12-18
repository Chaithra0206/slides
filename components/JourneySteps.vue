<script setup lang="ts">
// Ascending 4-step journey staircase with mathematically aligned connector wave
</script>

<template>
  <div class="relative w-full select-none">
    <!-- Top-left editorial header -->
    <div class="relative z-20 mb-5 max-w-md">
      <h1 class="text-4xl font-bold leading-[1.05] tracking-tight text-white m-0 mb-2">
        From Sign-in to<br />
        <span class="dk-green italic relative inline-block pr-1">
          Opportunity.
          <svg
            viewBox="0 0 210 14"
            class="absolute -bottom-1.5 left-0 w-full h-3 overflow-visible"
            aria-hidden="true"
          >
            <path
              d="M 2 9 Q 95 1 206 8"
              fill="none"
              stroke="#4ADE80"
              stroke-width="2.6"
              stroke-linecap="round"
              opacity="0.95"
            />
          </svg>
        </span>
      </h1>
      <div class="text-xs text-[#b5c4bc] leading-relaxed max-w-xs">
        A simple journey to showcase, verify, and get hired for what you build.
      </div>
    </div>

    <!-- Ascending 4-card track -->
    <div class="relative w-full" style="height: 265px;">
      <!-- Glowing wave SVG mathematically passing through all 4 dot centers -->
      <svg
        viewBox="0 0 868 265"
        preserveAspectRatio="none"
        class="pointer-events-none absolute inset-0 w-full h-full overflow-visible z-0"
        aria-hidden="true"
      >
        <defs>
          <linearGradient id="jLine" x1="0%" y1="100%" x2="100%" y2="0%">
            <stop offset="0%" stop-color="rgba(74,222,128,0.22)" />
            <stop offset="20%" stop-color="#4ADE80" />
            <stop offset="85%" stop-color="#4ADE80" />
            <stop offset="100%" stop-color="rgba(134,239,172,0.45)" />
          </linearGradient>
          <filter id="jGlow" x="-10%" y="-40%" width="120%" height="180%">
            <feGaussianBlur stdDeviation="4.5" result="blur" />
            <feMerge>
              <feMergeNode in="blur" />
              <feMergeNode in="SourceGraphic" />
            </feMerge>
          </filter>
        </defs>
        <!-- Exact centers: (102.5,125) -> (323.5,95) -> (544.5,65) -> (765.5,35) -->
        <path
          d="M 10 137 C 48 137, 64 125, 102.5 125 C 180 125, 246 95, 323.5 95 C 401 95, 467 65, 544.5 65 C 622 65, 688 35, 765.5 35 C 812 35, 836 22, 862 18"
          fill="none"
          stroke="url(#jLine)"
          stroke-width="2.2"
          filter="url(#jGlow)"
        />
      </svg>

      <!-- 4 staggered cards aligned precisely to the curve -->
      <div class="relative z-10 grid grid-cols-4 gap-4 h-full items-start">
        <!-- STEP 01 -->
        <div
          v-motion
          :initial="{ opacity: 0, y: 18 }"
          :enter="{ opacity: 1, y: 0, transition: { duration: 440, delay: 70 } }"
          class="flex flex-col items-center"
          style="margin-top: 72px;"
        >
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-[#163626] to-[#0a1610] border border-[#4ADE80]/35 flex items-center justify-center shadow-[0_8px_22px_-6px_rgba(74,222,128,0.4)] mb-2 -rotate-6">
            <lucide-user class="w-4 h-4 dk-green" />
          </div>
          <span class="w-2.5 h-2.5 rounded-full bg-[#4ADE80] shadow-[0_0_12px_2px_rgba(74,222,128,0.8)] -mb-1.5 relative z-20"></span>
          <div class="w-full rounded-xl bg-gradient-to-b from-[#112219]/95 to-[#09120d]/95 border border-[#4ADE80]/22 p-3.5 shadow-[0_18px_36px_-18px_rgba(0,0,0,0.9)] flex flex-col gap-2.5">
            <div class="flex items-center gap-2">
              <span class="px-1.5 py-0.5 rounded bg-[#4ADE80]/15 border border-[#4ADE80]/35 font-mono text-[10px] font-bold dk-green leading-none">01</span>
              <span class="text-sm font-bold text-white leading-none">Sign In</span>
            </div>
            <div class="text-[11px] text-[#a7b5ae] leading-[1.35]">
              Continue with Google and choose your role.
            </div>
            <div class="flex items-center justify-center gap-2 rounded-lg bg-[#0d1913] border border-white/10 py-1.5 px-2 text-[10px] font-medium text-white mt-0.5">
              <span class="w-3.5 h-3.5 rounded-full bg-white text-[#060a08] font-extrabold flex items-center justify-center text-[9px] leading-none">G</span>
              <span>Continue with Google</span>
            </div>
          </div>
        </div>

        <!-- STEP 02 -->
        <div
          v-motion
          :initial="{ opacity: 0, y: 18 }"
          :enter="{ opacity: 1, y: 0, transition: { duration: 440, delay: 160 } }"
          class="flex flex-col items-center"
          style="margin-top: 42px;"
        >
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-[#163626] to-[#0a1610] border border-[#4ADE80]/35 flex items-center justify-center shadow-[0_8px_22px_-6px_rgba(74,222,128,0.4)] mb-2 -rotate-3">
            <lucide-layers class="w-4 h-4 dk-green" />
          </div>
          <span class="w-2.5 h-2.5 rounded-full bg-[#4ADE80] shadow-[0_0_12px_2px_rgba(74,222,128,0.8)] -mb-1.5 relative z-20"></span>
          <div class="w-full rounded-xl bg-gradient-to-b from-[#112219]/95 to-[#09120d]/95 border border-[#4ADE80]/22 p-3.5 shadow-[0_18px_36px_-18px_rgba(0,0,0,0.9)] flex flex-col gap-2.5">
            <div class="flex items-center gap-2">
              <span class="px-1.5 py-0.5 rounded bg-[#4ADE80]/15 border border-[#4ADE80]/35 font-mono text-[10px] font-bold dk-green leading-none">02</span>
              <span class="text-sm font-bold text-white leading-none">Build Profile</span>
            </div>
            <div class="text-[11px] text-[#a7b5ae] leading-[1.35]">
              Showcase your skills, projects and wins.
            </div>
            <div class="rounded-lg bg-[#0d1913] border border-white/10 p-2 flex flex-col gap-1.5 mt-0.5">
              <div class="flex items-center gap-2">
                <span class="w-4.5 h-4.5 rounded-full bg-[#4ADE80]/20 border border-[#4ADE80]/40 flex items-center justify-center shrink-0">
                  <lucide-user class="w-2.5 h-2.5 dk-green" />
                </span>
                <div class="flex-1 flex flex-col gap-1">
                  <span class="h-1.5 w-4/5 rounded-full bg-white/25 block"></span>
                  <span class="h-1 w-1/2 rounded-full bg-white/10 block"></span>
                </div>
              </div>
              <div class="flex items-center justify-between pt-1 border-t border-white/5">
                <lucide-github class="w-3 h-3 text-white/70" />
                <lucide-code-2 class="w-3 h-3 dk-green" />
                <lucide-external-link class="w-3 h-3 text-white/55" />
              </div>
            </div>
          </div>
        </div>

        <!-- STEP 03 -->
        <div
          v-motion
          :initial="{ opacity: 0, y: 18 }"
          :enter="{ opacity: 1, y: 0, transition: { duration: 440, delay: 250 } }"
          class="flex flex-col items-center"
          style="margin-top: 12px;"
        >
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-[#163626] to-[#0a1610] border border-[#4ADE80]/45 flex items-center justify-center shadow-[0_8px_26px_-6px_rgba(74,222,128,0.55)] mb-2 rotate-3">
            <lucide-shield-check class="w-4 h-4 dk-green" />
          </div>
          <span class="w-2.5 h-2.5 rounded-full bg-[#4ADE80] shadow-[0_0_14px_2px_rgba(74,222,128,0.9)] -mb-1.5 relative z-20"></span>
          <div class="w-full rounded-xl bg-gradient-to-b from-[#132a1d]/95 to-[#0a140f]/95 border border-[#4ADE80]/45 p-3.5 shadow-[0_18px_40px_-16px_rgba(74,222,128,0.32)] flex flex-col gap-2.5">
            <div class="flex items-center gap-2">
              <span class="px-1.5 py-0.5 rounded bg-[#4ADE80]/20 border border-[#4ADE80]/45 font-mono text-[10px] font-bold dk-green leading-none">03</span>
              <span class="text-sm font-bold text-white leading-none">Get Verified</span>
            </div>
            <div class="text-[11px] text-[#cfd9d4] leading-[1.35]">
              Submit your USN for DK24 membership check.
            </div>
            <div class="flex items-center justify-center gap-1.5 rounded-lg bg-[#4ADE80]/12 border border-[#4ADE80]/45 py-1.5 px-2 shadow-[0_0_18px_-6px_rgba(74,222,128,0.55)] mt-0.5">
              <lucide-badge-check class="w-3.5 h-3.5 dk-green shrink-0" />
              <span class="text-xs font-semibold text-white">DK24 Verified</span>
            </div>
          </div>
        </div>

        <!-- STEP 04 -->
        <div
          v-motion
          :initial="{ opacity: 0, y: 18 }"
          :enter="{ opacity: 1, y: 0, transition: { duration: 440, delay: 340 } }"
          class="flex flex-col items-center"
          style="margin-top: -18px;"
        >
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-[#163626] to-[#0a1610] border border-[#4ADE80]/35 flex items-center justify-center shadow-[0_8px_22px_-6px_rgba(74,222,128,0.4)] mb-2 rotate-6">
            <lucide-briefcase class="w-4 h-4 dk-green" />
          </div>
          <span class="w-2.5 h-2.5 rounded-full bg-[#4ADE80] shadow-[0_0_12px_2px_rgba(74,222,128,0.8)] -mb-1.5 relative z-20"></span>
          <div class="w-full rounded-xl bg-gradient-to-b from-[#112219]/95 to-[#09120d]/95 border border-[#4ADE80]/25 p-3.5 shadow-[0_18px_36px_-18px_rgba(0,0,0,0.9)] flex flex-col gap-2.5">
            <div class="flex items-center gap-2">
              <span class="px-1.5 py-0.5 rounded bg-[#4ADE80]/15 border border-[#4ADE80]/35 font-mono text-[10px] font-bold dk-green leading-none">04</span>
              <span class="text-sm font-bold text-white leading-none">Apply or Hire</span>
            </div>
            <div class="text-[11px] text-[#a7b5ae] leading-[1.35]">
              Apply for roles or hire talent directly.
            </div>
            <div class="rounded-lg bg-[#0d1913] border border-white/10 p-2 flex flex-col gap-1.5 mt-0.5">
              <div class="flex items-center gap-1.5">
                <span class="w-4.5 h-4.5 rounded bg-[#4ADE80]/15 flex items-center justify-center shrink-0">
                  <lucide-briefcase class="w-2.5 h-2.5 dk-green" />
                </span>
                <span class="text-[10px] font-semibold text-white truncate">Software Intern</span>
              </div>
              <div class="flex items-center justify-between">
                <span class="h-1 w-10 rounded-full bg-white/15 block"></span>
                <span class="px-2.5 py-0.5 rounded bg-[#4ADE80] text-[#060a08] font-bold text-[9px] leading-tight">Apply</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
