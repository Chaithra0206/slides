<script setup lang="ts">
defineProps<{
  index: string
  tag?: string
}>()
</script>

<template>
  <div class="dk-chrome-top">
    <span class="dk-index">{{ index }}</span>
    <span v-if="tag" class="dk-tag">{{ tag }}</span>
  </div>
  <div class="dk-chrome-bottom">
    <span class="dk-url">hire.dk24.org</span>
    <span class="dk-wordmark inline-flex items-baseline gap-1.5">
      <span class="text-sm font-bold tracking-tight text-white">
        Hire Me<span class="inline-block w-1 h-1 bg-[#4ADE80] ml-[1px]"></span>
      </span>
      <span class="text-[11px] dk-muted font-normal">by</span>
      <img src="/dk24-logo.png" alt="DK24" class="h-2.5 w-auto object-contain self-center translate-y-[0.5px]" />
    </span>
  </div>
</template>
