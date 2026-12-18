<template>
  <div class="w-full flex flex-col items-center">
    <!-- Tier 1: 2 Guides -->
    <div
      v-motion
      :initial="{ opacity: 0, y: -8 }"
      :enter="{ opacity: 1, y: 0, transition: { duration: 420 } }"
      class="w-full max-w-lg grid grid-cols-2 gap-4"
    >
      <div class="dk-card dk-card-accent py-2 px-4 flex items-center justify-between rounded-xl">
        <span class="text-[10px] font-mono dk-green uppercase">Guide</span>
        <span class="text-sm font-semibold text-white">Deveesh Shetty</span>
      </div>
      <div class="dk-card dk-card-accent py-2 px-4 flex items-center justify-between rounded-xl">
        <span class="text-[10px] font-mono dk-green uppercase">Guide</span>
        <span class="text-sm font-semibold text-white">Aditya Punja</span>
      </div>
    </div>

    <!-- Animated Connector: 2 Guides -> 2 Leads -->
    <svg viewBox="0 0 560 22" class="w-full max-w-2xl h-5 overflow-visible pointer-events-none" fill="none">
      <path d="M180 0 L180 10 M380 0 L380 10 M135 10 L425 10 M135 10 L135 22 M425 10 L425 22" stroke="rgba(74, 222, 128, 0.28)" stroke-width="1.4" />
      <path d="M180 0 L180 10 L135 10 L135 22" stroke="#4ADE80" stroke-width="1.7" stroke-linecap="round" class="dk-flow" />
      <path d="M380 0 L380 10 L425 10 L425 22" stroke="#4ADE80" stroke-width="1.7" stroke-linecap="round" class="dk-flow dk-flow-d1" />
    </svg>

    <!-- Tier 2: 2 Leads -->
    <div
      v-motion
      :initial="{ opacity: 0, y: -6 }"
      :enter="{ opacity: 1, y: 0, transition: { duration: 420, delay: 120 } }"
      class="w-full max-w-2xl grid grid-cols-2 gap-4"
    >
      <div class="dk-card dk-card-accent py-2 px-4 flex items-center justify-between rounded-xl">
        <span class="text-[10px] font-mono dk-green uppercase">Frontend Lead</span>
        <span class="text-sm font-bold text-white">Chaithra S</span>
      </div>
      <div class="dk-card dk-card-accent py-2 px-4 flex items-center justify-between rounded-xl">
        <span class="text-[10px] font-mono dk-green uppercase">Backend Lead</span>
        <span class="text-sm font-bold text-white">Kaushik H S</span>
      </div>
    </div>

    <!-- Connector: 2 Leads -> Member Groups -->
    <svg viewBox="0 0 560 18" class="w-full max-w-2xl h-4 overflow-visible pointer-events-none" fill="none">
      <path d="M135 0 L135 18 M425 0 L425 18" stroke="rgba(74, 222, 128, 0.32)" stroke-width="1.4" />
    </svg>
  </div>
</template>

<style scoped>
.dk-flow {
  stroke-dasharray: 16 110;
  stroke-dashoffset: 126;
  animation: dkTierFlow 2.1s linear infinite;
}
.dk-flow-d1 {
  animation-delay: 0.45s;
}
@keyframes dkTierFlow {
  to {
    stroke-dashoffset: 0;
  }
}
</style>
