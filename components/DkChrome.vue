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
</template>
