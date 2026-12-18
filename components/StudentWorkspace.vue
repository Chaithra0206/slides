<script setup lang="ts">
import { ref } from 'vue'

const activeFilter = ref('Internship')
const filters = ['Internship', 'Full-time', 'Remote', 'Hybrid']

// 7 columns x 3 rows mini contribution heatmap intensities (0-3)
const heatmap = [
  1, 2, 0, 3, 2, 1, 3,
  2, 3, 2, 1, 3, 2, 2,
  1, 2, 3, 3, 2, 3, 1,
]
const heatColors = [
  'rgba(255, 255, 255, 0.05)',
  'rgba(74, 222, 128, 0.25)',
  'rgba(74, 222, 128, 0.55)',
  '#4ADE80',
]

const stages = [
  { label: 'Applied', done: true, current: false },
  { label: 'Review', done: true, current: false },
  { label: 'Shortlist', done: true, current: true },
  { label: 'Offer', done: false, current: false },
]
</script>

<template>
  <div class="bento-grid">
    <!-- 01: Hero Proof-of-Work Tile -->
    <div v-click="1" class="bento-card bento-hero">
      <div class="flex items-center justify-between mb-2.5">
        <div class="flex items-center gap-2">
          <span class="bento-icon">
            <lucide-folder-git-2 class="w-4 h-4 dk-green" />
          </span>
          <span class="bento-kicker">01 · PORTFOLIO</span>
        </div>
        <span class="verified-chip">
          <span class="w-1.5 h-1.5 rounded-full bg-[#4ADE80] dk-pulse" />
          DK24 Verified
        </span>
      </div>

      <h3 class="bento-title">Show What You Built</h3>
      <p class="bento-desc mb-3">Projects, GitHub repos &amp; hackathon wins.</p>

      <!-- Mini GitHub-style Proof-of-Work Snapshot -->
      <div class="pow-box">
        <div class="flex items-center justify-between mb-2">
          <span class="font-mono text-[9.5px] text-white/80 tracking-wide">SHIP ACTIVITY</span>
          <span class="font-mono text-[9px] dk-green">142 commits</span>
        </div>
        <div class="heat-grid mb-2.5">
          <span
            v-for="(level, idx) in heatmap"
            :key="idx"
            class="heat-cell"
            :style="{ background: heatColors[level] }"
          />
        </div>
        <div class="flex flex-wrap gap-1.5">
          <span class="repo-chip">hire-me-api</span>
          <span class="repo-chip">csf-voting</span>
          <span class="repo-chip">hackathon-win</span>
        </div>
      </div>
    </div>

    <!-- 02: Filter Roles Tile -->
    <div v-click="2" class="bento-card">
      <div class="flex items-center gap-2 mb-2">
        <span class="bento-icon">
          <lucide-sliders-horizontal class="w-4 h-4 dk-green" />
        </span>
        <span class="bento-kicker">02 · DISCOVERY</span>
      </div>
      <h3 class="bento-title">Filter the Right Roles</h3>
      <p class="bento-desc mb-2.5">Search by role type &amp; work model.</p>
      <div class="flex flex-wrap gap-1.5">
        <button
          v-for="f in filters"
          :key="f"
          type="button"
          class="filter-pill"
          :class="{ 'is-active': activeFilter === f }"
          @click="activeFilter = f"
        >
          {{ f }}
        </button>
      </div>
    </div>

    <!-- 03: Track Every Stage Tile -->
    <div v-click="3" class="bento-card">
      <div class="flex items-center gap-2 mb-2">
        <span class="bento-icon">
          <lucide-activity class="w-4 h-4 dk-green" />
        </span>
        <span class="bento-kicker">03 · PIPELINE</span>
      </div>
      <h3 class="bento-title">Track Every Stage</h3>
      <p class="bento-desc mb-3">No black holes — live progress at a glance.</p>
      <div class="stage-track">
        <div
          v-for="(s, idx) in stages"
          :key="s.label"
          class="stage-item"
          :class="{ 'is-done': s.done, 'is-current': s.current }"
        >
          <div class="stage-node">
            <span class="stage-dot" />
            <span v-if="idx < stages.length - 1" class="stage-line" :class="{ 'is-filled': stages[idx + 1].done }" />
          </div>
          <span class="stage-label">{{ s.label }}</span>
        </div>
      </div>
    </div>

    <!-- 04: Timely Updates Wide Bottom Tile -->
    <div v-click="4" class="bento-card bento-wide">
      <div class="flex items-center justify-between gap-4">
        <div class="min-w-0">
          <div class="flex items-center gap-2 mb-1.5">
            <span class="bento-icon">
              <lucide-bell class="w-4 h-4 dk-green" />
            </span>
            <span class="bento-kicker">04 · ALERTS</span>
          </div>
          <h3 class="bento-title">Timely Updates</h3>
          <p class="bento-desc m-0">Alerts on new roles &amp; status changes.</p>
        </div>

        <div class="toast-stack shrink-0">
          <div class="toast-item toast-front">
            <span class="w-1.5 h-1.5 rounded-full bg-[#4ADE80] shrink-0" />
            <span class="text-[10.5px] font-medium text-white whitespace-nowrap">Shortlisted · SDE Intern</span>
            <span class="font-mono text-[9px] dk-muted">now</span>
          </div>
          <div class="toast-item toast-back">
            <span class="w-1.5 h-1.5 rounded-full bg-[#2DD4BF] shrink-0" />
            <span class="text-[10px] text-white/75 whitespace-nowrap">New role · Coastal AI</span>
            <span class="font-mono text-[9px] dk-muted">2m</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.bento-grid {
  display: grid;
  grid-template-columns: repeat(12, minmax(0, 1fr));
  grid-template-rows: auto auto;
  gap: 0.85rem;
}

.bento-card {
  grid-column: span 4 / span 4;
  background: linear-gradient(155deg, rgba(16, 28, 21, 0.82) 0%, rgba(8, 14, 11, 0.92) 100%);
  border: 1px solid rgba(74, 222, 128, 0.16);
  border-radius: 0.9rem;
  padding: 0.95rem 1.05rem;
  backdrop-filter: blur(10px);
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.04),
    0 12px 26px -16px rgba(0, 0, 0, 0.8);
  transition:
    transform 0.42s cubic-bezier(0.16, 1, 0.3, 1),
    opacity 0.52s cubic-bezier(0.16, 1, 0.3, 1),
    border-color 0.35s cubic-bezier(0.16, 1, 0.3, 1),
    box-shadow 0.42s cubic-bezier(0.16, 1, 0.3, 1);
  will-change: transform, opacity;
}

.bento-card:hover {
  transform: translate3d(0, -4px, 0) scale(1.012);
  border-color: rgba(74, 222, 128, 0.4);
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.06),
    0 20px 36px -18px rgba(0, 0, 0, 0.85),
    0 0 22px -10px rgba(74, 222, 128, 0.28);
}

.bento-hero {
  grid-column: span 4 / span 4;
  grid-row: span 2 / span 2;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  background: linear-gradient(155deg, rgba(74, 222, 128, 0.09) 0%, rgba(9, 16, 12, 0.94) 65%);
  border-color: rgba(74, 222, 128, 0.3);
}

.bento-wide {
  grid-column: span 8 / span 8;
}

.bento-icon {
  width: 26px;
  height: 26px;
  border-radius: 7px;
  background: rgba(74, 222, 128, 0.11);
  border: 1px solid rgba(74, 222, 128, 0.26);
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.bento-kicker {
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 9px;
  letter-spacing: 0.1em;
  color: #9aa8a1;
}

.verified-chip {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 2px 7px;
  border-radius: 9999px;
  background: rgba(74, 222, 128, 0.12);
  border: 1px solid rgba(74, 222, 128, 0.3);
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 8.5px;
  color: #4ade80;
}

.bento-title {
  font-size: 15px;
  font-weight: 700;
  color: #f3f5f4;
  line-height: 1.2;
  margin: 0 0 3px 0;
}

.bento-desc {
  font-size: 11.5px;
  color: #9aa8a1;
  line-height: 1.4;
}

.pow-box {
  background: rgba(5, 9, 7, 0.72);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 0.65rem;
  padding: 0.65rem 0.75rem;
}

.heat-grid {
  display: grid;
  grid-template-columns: repeat(7, minmax(0, 1fr));
  gap: 4px;
}

.heat-cell {
  height: 12px;
  border-radius: 3px;
}

.repo-chip {
  padding: 2px 7px;
  border-radius: 5px;
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 9px;
  color: #d6dfda;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.filter-pill {
  padding: 4px 9px;
  border-radius: 9999px;
  font-size: 10.5px;
  font-weight: 500;
  color: #9aa8a1;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.1);
  cursor: pointer;
  transition:
    transform 0.28s cubic-bezier(0.16, 1, 0.3, 1),
    background 0.28s ease,
    border-color 0.28s ease,
    color 0.24s ease;
}

.filter-pill.is-active,
.filter-pill:hover {
  color: #06100a;
  background: #4ade80;
  border-color: #4ade80;
  font-weight: 600;
}

.stage-track {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 0;
  padding-top: 2px;
}

.stage-item {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.stage-node {
  position: relative;
  display: flex;
  align-items: center;
}

.stage-dot {
  width: 10px;
  height: 10px;
  border-radius: 9999px;
  background: rgba(255, 255, 255, 0.16);
  border: 1.5px solid rgba(255, 255, 255, 0.24);
  position: relative;
  z-index: 2;
}

.stage-item.is-done .stage-dot {
  background: #4ade80;
  border-color: #4ade80;
}

.stage-item.is-current .stage-dot {
  box-shadow: 0 0 0 4px rgba(74, 222, 128, 0.24);
}

.stage-line {
  position: absolute;
  left: 10px;
  right: 0;
  height: 2px;
  background: rgba(255, 255, 255, 0.1);
}

.stage-line.is-filled {
  background: rgba(74, 222, 128, 0.65);
}

.stage-label {
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 8.5px;
  color: #7c8b84;
}

.stage-item.is-done .stage-label {
  color: #d6dfda;
}

.stage-item.is-current .stage-label {
  color: #4ade80;
  font-weight: 700;
}

.toast-stack {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.toast-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 10px;
  border-radius: 8px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  background: rgba(6, 10, 8, 0.85);
}

.toast-front {
  border-color: rgba(74, 222, 128, 0.35);
  box-shadow: 0 8px 18px -10px rgba(74, 222, 128, 0.3);
}

.toast-back {
  opacity: 0.72;
  margin-left: 12px;
}
</style>
