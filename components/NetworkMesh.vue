<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'

const props = withDefaults(
  defineProps<{
    opacity?: number
    nodes?: number
    maxDist?: number
    seed?: number
  }>(),
  {
    opacity: 0.92,
    nodes: 56,
    maxDist: 175,
    seed: 24,
  }
)

interface Node {
  baseX: number
  baseY: number
  x: number
  y: number
  ampX: number
  ampY: number
  speed: number
  phase: number
  radius: number
  glow: number
}

const canvasRef = ref<HTMLCanvasElement | null>(null)
let rafId = 0
let width = 0
let height = 0
let dpr = 1
let pts: Node[] = []

function mulberry32(a: number) {
  return function () {
    let t = (a += 0x6d2b79f5)
    t = Math.imul(t ^ (t >>> 15), t | 1)
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61)
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296
  }
}

function buildNodes(w: number, h: number) {
  const rand = mulberry32(props.seed)
  pts = []

  // Shape the cluster to rise diagonally from bottom-left-center toward top-right,
  // matching the glowing green plexus silhouette while keeping the left text clear.
  for (let i = 0; i < props.nodes; i++) {
    const u = Math.pow(rand(), 0.72) // bias slightly toward the right edge
    const x = w * (0.28 + u * 0.75)

    // Envelope ceiling slopes upward as x increases (low around center, peaks near right)
    const progress = Math.max(0, Math.min(1, (x - w * 0.28) / (w * 0.72)))
    const minY = h * (0.92 - Math.pow(progress, 0.85) * 0.9)
    const v = Math.pow(rand(), 0.85)
    const y = minY + v * (h * 1.08 - minY)

    pts.push({
      baseX: x,
      baseY: y,
      x,
      y,
      ampX: 3 + rand() * 8,
      ampY: 3 + rand() * 9,
      speed: 0.00032 + rand() * 0.00045,
      phase: rand() * Math.PI * 2,
      radius: 1.5 + rand() * 2.2,
      glow: 0.65 + rand() * 0.45,
    })
  }
}

function resize() {
  const canvas = canvasRef.value
  if (!canvas) return
  const rect = canvas.getBoundingClientRect()
  width = rect.width || 980
  height = rect.height || 552
  dpr = Math.min(window.devicePixelRatio || 1, 2)
  canvas.width = Math.round(width * dpr)
  canvas.height = Math.round(height * dpr)
  buildNodes(width, height)
}

function draw(now: number) {
  const canvas = canvasRef.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')
  if (!ctx) return

  ctx.save()
  ctx.scale(dpr, dpr)
  ctx.clearRect(0, 0, width, height)

  // Soft ambient emerald nebula glow behind the mesh
  const bgGlow = ctx.createRadialGradient(
    width * 0.82,
    height * 0.78,
    width * 0.05,
    width * 0.78,
    height * 0.7,
    width * 0.62
  )
  bgGlow.addColorStop(0, 'rgba(34, 197, 94, 0.28)')
  bgGlow.addColorStop(0.45, 'rgba(22, 163, 74, 0.12)')
  bgGlow.addColorStop(1, 'rgba(0, 0, 0, 0)')
  ctx.fillStyle = bgGlow
  ctx.fillRect(0, 0, width, height)

  // Update node positions smoothly
  for (const p of pts) {
    p.x = p.baseX + Math.sin(now * p.speed + p.phase) * p.ampX
    p.y = p.baseY + Math.cos(now * p.speed * 0.87 + p.phase * 1.3) * p.ampY
  }

  // Draw crisp glowing edges (additive blend creates bright intersections)
  ctx.globalCompositeOperation = 'lighter'
  const maxD = props.maxDist
  const maxD2 = maxD * maxD

  for (let i = 0; i < pts.length; i++) {
    const a = pts[i]
    for (let j = i + 1; j < pts.length; j++) {
      const b = pts[j]
      const dx = a.x - b.x
      const dy = a.y - b.y
      const d2 = dx * dx + dy * dy
      if (d2 > maxD2) continue

      const d = Math.sqrt(d2)
      const alpha = Math.pow(1 - d / maxD, 1.35) * 0.72

      // Soft outer green line glow
      ctx.strokeStyle = `rgba(34, 255, 112, ${alpha * 0.35})`
      ctx.lineWidth = 2.6
      ctx.beginPath()
      ctx.moveTo(a.x, a.y)
      ctx.lineTo(b.x, b.y)
      ctx.stroke()

      // Crisp inner filament
      ctx.strokeStyle = `rgba(110, 255, 150, ${alpha})`
      ctx.lineWidth = 0.9
      ctx.beginPath()
      ctx.moveTo(a.x, a.y)
      ctx.lineTo(b.x, b.y)
      ctx.stroke()
    }
  }

  // Draw glowing nodes with white-hot centers
  for (const p of pts) {
    const pulse = 0.86 + Math.sin(now * 0.0016 + p.phase * 2.1) * 0.14
    const r = p.radius * pulse
    const haloR = r * 7.5 * p.glow

    const g = ctx.createRadialGradient(p.x, p.y, 0, p.x, p.y, haloR)
    g.addColorStop(0, 'rgba(255, 255, 255, 0.95)')
    g.addColorStop(0.16, 'rgba(134, 255, 168, 0.9)')
    g.addColorStop(0.4, 'rgba(34, 255, 102, 0.32)')
    g.addColorStop(1, 'rgba(0, 255, 90, 0)')

    ctx.fillStyle = g
    ctx.beginPath()
    ctx.arc(p.x, p.y, haloR, 0, Math.PI * 2)
    ctx.fill()

    // Tiny bright core dot
    ctx.fillStyle = 'rgba(255, 255, 255, 0.98)'
    ctx.beginPath()
    ctx.arc(p.x, p.y, r * 0.72, 0, Math.PI * 2)
    ctx.fill()
  }

  ctx.restore()
  rafId = requestAnimationFrame(draw)
}

onMounted(() => {
  resize()
  window.addEventListener('resize', resize)
  rafId = requestAnimationFrame(draw)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', resize)
  if (rafId) cancelAnimationFrame(rafId)
})
</script>

<template>
  <canvas
    ref="canvasRef"
    class="pointer-events-none absolute inset-0 w-full h-full z-0"
    :style="{ opacity }"
    aria-hidden="true"
  />
</template>
