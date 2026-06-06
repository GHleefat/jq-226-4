<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'

const LEVELS = [
  { id: 1, name: '入门训练', distance: [150, 180], initialVelocity: 0.3, fuel: 200, targetTime: 60 },
  { id: 2, name: '标准对接', distance: [180, 240], initialVelocity: 0.8, fuel: 180, targetTime: 80 },
  { id: 3, name: '高速接近', distance: [220, 280], initialVelocity: 1.5, fuel: 160, targetTime: 100 },
  { id: 4, name: '燃料紧缺', distance: [200, 260], initialVelocity: 1.0, fuel: 100, targetTime: 90 },
  { id: 5, name: '极限挑战', distance: [260, 320], initialVelocity: 2.0, fuel: 120, targetTime: 120 }
]

const props = defineProps({
  thrust: {
    type: Object,
    default: () => ({ x: 0, y: 0 })
  },
  gameState: {
    type: String,
    default: 'playing'
  },
  autoPilot: {
    type: Boolean,
    default: false
  },
  currentLevel: {
    type: Number,
    default: 0
  }
})

const emit = defineEmits(['docked', 'crashed', 'update-stats', 'reset', 'out-of-fuel'])

const CANVAS_WIDTH = 800
const CANVAS_HEIGHT = 600
const DOCKING_DISTANCE = 30
const DOCKING_SPEED = 0.5
const CRASH_SPEED = 3.0
const MAX_SPEED = 8
const DAMPING = 0.995
const THRUST_POWER = 0.08
const FUEL_CONSUMPTION = 0.08
const AUTOPILOT_FUEL_MULTIPLIER = 2.5

const canvasRef = ref(null)
let ctx = null
let animationId = null
let lastTime = 0

const ship = ref({
  x: 0,
  y: 0,
  vx: 0,
  vy: 0,
  angle: 0
})

const station = ref({
  x: 0,
  y: 0,
  angle: 0
})

const stars = ref([])
const thrustParticles = ref([])
const fuel = ref(200)
const maxFuel = ref(200)
const elapsedTime = ref(0)
const autoPilotThrust = ref({ x: 0, y: 0 })

function initStars() {
  stars.value = []
  for (let i = 0; i < 150; i++) {
    stars.value.push({
      x: Math.random() * CANVAS_WIDTH,
      y: Math.random() * CANVAS_HEIGHT,
      size: Math.random() * 1.5 + 0.5,
      brightness: Math.random() * 0.5 + 0.5,
      twinkle: Math.random() * Math.PI * 2
    })
  }
}

function getCurrentLevel() {
  const idx = Math.min(props.currentLevel, LEVELS.length - 1)
  return LEVELS[idx]
}

function initGame() {
  const level = getCurrentLevel()
  const [minDist, maxDist] = level.distance
  const distance = minDist + Math.random() * (maxDist - minDist)
  const angle = Math.random() * Math.PI * 2

  station.value.x = CANVAS_WIDTH / 2
  station.value.y = CANVAS_HEIGHT / 2
  station.value.angle = 0

  ship.value.x = station.value.x + Math.cos(angle) * distance
  ship.value.y = station.value.y + Math.sin(angle) * distance

  const dx = station.value.x - ship.value.x
  const dy = station.value.y - ship.value.y
  const dist = Math.sqrt(dx * dx + dy * dy)
  ship.value.vx = (dx / dist) * level.initialVelocity
  ship.value.vy = (dy / dist) * level.initialVelocity
  ship.value.angle = Math.atan2(dy, dx)

  fuel.value = level.fuel
  maxFuel.value = level.fuel
  elapsedTime.value = 0
  thrustParticles.value = []
  autoPilotThrust.value = { x: 0, y: 0 }

  if (stars.value.length === 0) {
    initStars()
  }
}

function computeAutoPilotThrust() {
  const dx = station.value.x - ship.value.x
  const dy = station.value.y - ship.value.y
  const dist = Math.sqrt(dx * dx + dy * dy)

  if (dist < 1) {
    autoPilotThrust.value = { x: 0, y: 0 }
    return
  }

  const dirX = dx / dist
  const dirY = dy / dist

  const speed = Math.sqrt(ship.value.vx ** 2 + ship.value.vy ** 2)
  const closingSpeed = ship.value.vx * dirX + ship.value.vy * dirY

  let targetSpeed = 0
  if (dist > 150) {
    targetSpeed = Math.min(2.0, dist * 0.02)
  } else if (dist > DOCKING_DISTANCE) {
    targetSpeed = Math.max(0.1, (dist - DOCKING_DISTANCE) * 0.02)
  }

  const speedDiff = targetSpeed - closingSpeed

  const desiredAx = dirX * speedDiff * 0.5
  const desiredAy = dirY * speedDiff * 0.5

  const perpX = -dirY
  const perpY = dirX
  const perpSpeed = ship.value.vx * perpX + ship.value.vy * perpY

  const thrustX = desiredAx - perpSpeed * perpX * 0.3
  const thrustY = desiredAy - perpSpeed * perpY * 0.3

  const mag = Math.sqrt(thrustX ** 2 + thrustY ** 2)
  if (mag > 1) {
    autoPilotThrust.value = { x: thrustX / mag, y: thrustY / mag }
  } else {
    autoPilotThrust.value = { x: thrustX, y: thrustY }
  }
}

function updatePhysics(dt) {
  if (props.gameState !== 'playing') return

  let thrustX = props.thrust.x
  let thrustY = props.thrust.y
  let fuelMultiplier = 1

  if (props.autoPilot) {
    computeAutoPilotThrust()
    thrustX = autoPilotThrust.value.x
    thrustY = autoPilotThrust.value.y
    fuelMultiplier = AUTOPILOT_FUEL_MULTIPLIER
  }

  const thrustMag = Math.sqrt(thrustX ** 2 + thrustY ** 2)

  if (thrustMag > 0 && fuel.value > 0) {
    ship.value.vx += thrustX * THRUST_POWER
    ship.value.vy += thrustY * THRUST_POWER
    fuel.value -= FUEL_CONSUMPTION * thrustMag * fuelMultiplier * dt
    if (fuel.value < 0) fuel.value = 0

    spawnThrustParticle(thrustX, thrustY)
  }

  if (fuel.value <= 0 && thrustMag > 0) {
    emit('out-of-fuel')
  }

  ship.value.vx *= DAMPING
  ship.value.vy *= DAMPING

  const speed = Math.sqrt(ship.value.vx ** 2 + ship.value.vy ** 2)
  if (speed > MAX_SPEED) {
    ship.value.vx = (ship.value.vx / speed) * MAX_SPEED
    ship.value.vy = (ship.value.vy / speed) * MAX_SPEED
  }

  ship.value.x += ship.value.vx * dt
  ship.value.y += ship.value.vy * dt

  if (speed > 0.01) {
    ship.value.angle = Math.atan2(ship.value.vy, ship.value.vx)
  }

  elapsedTime.value += dt / 60

  const dist = getDistanceToPort()
  const currentSpeed = Math.sqrt(ship.value.vx ** 2 + ship.value.vy ** 2)

  emit('update-stats', {
    speed: currentSpeed,
    distance: dist,
    vx: ship.value.vx,
    vy: ship.value.vy,
    fuel: fuel.value,
    maxFuel: maxFuel.value,
    time: elapsedTime.value
  })

  if (dist < DOCKING_DISTANCE) {
    checkDocking()
  }

  if (ship.value.x < -50 || ship.value.x > CANVAS_WIDTH + 50 ||
      ship.value.y < -50 || ship.value.y > CANVAS_HEIGHT + 50) {
    const result = calculateScore(dist, currentSpeed)
    emit('crashed', { ...result, reason: '飞离区域' })
  }
}

function getDistanceToPort() {
  const dx = ship.value.x - station.value.x
  const dy = ship.value.y - station.value.y
  return Math.sqrt(dx * dx + dy * dy)
}

function checkDocking() {
  const speed = Math.sqrt(ship.value.vx ** 2 + ship.value.vy ** 2)
  const dist = getDistanceToPort()

  if (speed <= DOCKING_SPEED && dist <= DOCKING_DISTANCE) {
    const result = calculateScore(dist, speed)
    emit('docked', result)
  } else if (speed > CRASH_SPEED) {
    const result = calculateScore(dist, speed)
    emit('crashed', { ...result, reason: '撞击速度过快' })
  }
}

function calculateStars(time, fuelUsed, speed, level) {
  const targetTime = level.targetTime

  let timeStars = 3
  if (time > targetTime * 0.7) timeStars = 2
  if (time > targetTime) timeStars = 1
  if (time > targetTime * 1.5) timeStars = 0

  const fuelRatio = fuelUsed / maxFuel.value
  let fuelStars = 3
  if (fuelRatio > 0.4) fuelStars = 2
  if (fuelRatio > 0.6) fuelStars = 1
  if (fuelRatio > 0.8) fuelStars = 0

  let speedStars = 3
  if (speed > 0.3) speedStars = 2
  if (speed > 0.4) speedStars = 1
  if (speed > 0.45) speedStars = 0

  const total = Math.round((timeStars + fuelStars + speedStars) / 3)

  return { time: timeStars, fuel: fuelStars, speed: speedStars, total }
}

function calculateScore(distance, speed) {
  const level = getCurrentLevel()
  const fuelUsed = maxFuel.value - fuel.value
  const time = elapsedTime.value

  let baseScore = 1000
  const timePenalty = Math.max(0, time - level.targetTime) * 5
  const fuelPenalty = (fuelUsed / maxFuel.value) * 300
  const distancePenalty = distance * 2
  const speedPenalty = speed * 100

  const score = Math.max(0, Math.round(baseScore - timePenalty - fuelPenalty - distancePenalty - speedPenalty))
  const stars = calculateStars(time, fuelUsed, speed, level)

  return {
    score,
    stars,
    time,
    fuelUsed,
    distance,
    speed,
    level: level.name,
    levelId: level.id
  }
}

function spawnThrustParticle(thrustX, thrustY) {
  const mag = Math.sqrt(thrustX ** 2 + thrustY ** 2)
  if (mag < 0.1) return

  const nx = -thrustX / mag
  const ny = -thrustY / mag

  thrustParticles.value.push({
    x: ship.value.x + nx * 12,
    y: ship.value.y + ny * 12,
    vx: nx * (2 + Math.random() * 2) + (Math.random() - 0.5) * 0.5,
    vy: ny * (2 + Math.random() * 2) + (Math.random() - 0.5) * 0.5,
    life: 1,
    size: 2 + Math.random() * 3
  })
}

function updateThrustParticles() {
  for (let i = thrustParticles.value.length - 1; i >= 0; i--) {
    const p = thrustParticles.value[i]
    p.x += p.vx
    p.y += p.vy
    p.life -= 0.03
    p.size *= 0.97
    if (p.life <= 0) {
      thrustParticles.value.splice(i, 1)
    }
  }
}

function drawBackground() {
  const gradient = ctx.createRadialGradient(
    CANVAS_WIDTH / 2, CANVAS_HEIGHT / 2, 0,
    CANVAS_WIDTH / 2, CANVAS_HEIGHT / 2, CANVAS_WIDTH * 0.7
  )
  gradient.addColorStop(0, '#0a0a1a')
  gradient.addColorStop(1, '#000005')
  ctx.fillStyle = gradient
  ctx.fillRect(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT)

  const time = Date.now() / 1000
  stars.value.forEach(star => {
    const twinkle = 0.5 + 0.5 * Math.sin(time * 2 + star.twinkle)
    ctx.fillStyle = `rgba(255, 255, 255, ${star.brightness * twinkle})`
    ctx.beginPath()
    ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2)
    ctx.fill()
  })
}

function drawStation() {
  ctx.save()
  ctx.translate(station.value.x, station.value.y)

  ctx.strokeStyle = 'rgba(99, 179, 237, 0.15)'
  ctx.lineWidth = 2
  ctx.setLineDash([5, 5])
  ctx.beginPath()
  ctx.arc(0, 0, DOCKING_DISTANCE, 0, Math.PI * 2)
  ctx.stroke()
  ctx.setLineDash([])

  ctx.rotate(station.value.angle)

  ctx.fillStyle = '#4a5568'
  ctx.strokeStyle = '#718096'
  ctx.lineWidth = 2
  ctx.fillRect(-35, -12, 70, 24)
  ctx.strokeRect(-35, -12, 70, 24)

  ctx.fillStyle = '#2d3748'
  ctx.fillRect(-50, -6, 12, 12)
  ctx.fillRect(38, -6, 12, 12)

  ctx.fillStyle = '#63b3ed'
  ctx.shadowColor = '#63b3ed'
  ctx.shadowBlur = 10
  ctx.beginPath()
  ctx.arc(0, 0, 5, 0, Math.PI * 2)
  ctx.fill()
  ctx.shadowBlur = 0

  ctx.fillStyle = '#a0aec0'
  ctx.font = 'bold 10px monospace'
  ctx.textAlign = 'center'
  ctx.fillText('PORT', 0, -18)

  ctx.restore()
}

function drawShip() {
  ctx.save()
  ctx.translate(ship.value.x, ship.value.y)
  ctx.rotate(ship.value.angle)

  const thrustMag = props.autoPilot
    ? Math.sqrt(autoPilotThrust.value.x ** 2 + autoPilotThrust.value.y ** 2)
    : Math.sqrt(props.thrust.x ** 2 + props.thrust.y ** 2)

  if (thrustMag > 0.1 && fuel.value > 0) {
    const flameLength = 10 + thrustMag * 15
    const gradient = ctx.createLinearGradient(-15, 0, -15 - flameLength, 0)
    gradient.addColorStop(0, 'rgba(255, 200, 100, 0.9)')
    gradient.addColorStop(0.5, 'rgba(255, 100, 50, 0.6)')
    gradient.addColorStop(1, 'rgba(255, 50, 0, 0)')

    ctx.fillStyle = gradient
    ctx.beginPath()
    ctx.moveTo(-12, -5)
    ctx.lineTo(-15 - flameLength, 0)
    ctx.lineTo(-12, 5)
    ctx.closePath()
    ctx.fill()
  }

  ctx.fillStyle = '#e2e8f0'
  ctx.strokeStyle = '#a0aec0'
  ctx.lineWidth = 1.5
  ctx.beginPath()
  ctx.moveTo(18, 0)
  ctx.lineTo(-12, -10)
  ctx.lineTo(-8, 0)
  ctx.lineTo(-12, 10)
  ctx.closePath()
  ctx.fill()
  ctx.stroke()

  ctx.fillStyle = '#63b3ed'
  ctx.beginPath()
  ctx.arc(5, 0, 4, 0, Math.PI * 2)
  ctx.fill()

  ctx.restore()
}

function drawThrustParticles() {
  thrustParticles.value.forEach(p => {
    const alpha = p.life
    ctx.fillStyle = `rgba(255, ${Math.floor(150 + 100 * p.life)}, ${Math.floor(50 * p.life)}, ${alpha})`
    ctx.beginPath()
    ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2)
    ctx.fill()
  })
}

function drawAutoPilotIndicator() {
  if (!props.autoPilot) return

  const time = Date.now() / 500
  const pulse = 0.6 + 0.4 * Math.sin(time * Math.PI * 2)

  ctx.save()
  ctx.translate(ship.value.x, ship.value.y)
  ctx.strokeStyle = `rgba(159, 122, 234, ${0.5 + 0.3 * pulse})`
  ctx.lineWidth = 2
  ctx.setLineDash([4, 4])
  ctx.beginPath()
  ctx.arc(0, 0, 25 + pulse * 5, 0, Math.PI * 2)
  ctx.stroke()
  ctx.setLineDash([])

  ctx.fillStyle = `rgba(159, 122, 234, ${0.2 + 0.1 * pulse})`
  ctx.beginPath()
  ctx.arc(0, 0, 25 + pulse * 5, 0, Math.PI * 2)
  ctx.fill()

  ctx.restore()
}

function drawDockingLine() {
  const dx = station.value.x - ship.value.x
  const dy = station.value.y - ship.value.y
  const dist = Math.sqrt(dx * dx + dy * dy)

  ctx.strokeStyle = dist < DOCKING_DISTANCE * 2
    ? 'rgba(99, 179, 237, 0.4)'
    : 'rgba(99, 179, 237, 0.15)'
  ctx.lineWidth = 1
  ctx.setLineDash([3, 5])
  ctx.beginPath()
  ctx.moveTo(ship.value.x, ship.value.y)
  ctx.lineTo(station.value.x, station.value.y)
  ctx.stroke()
  ctx.setLineDash([])
}

function drawHUD() {
  const level = getCurrentLevel()
  const speed = Math.sqrt(ship.value.vx ** 2 + ship.value.vy ** 2)
  const dist = getDistanceToPort()
  const fuelPercent = (fuel.value / maxFuel.value) * 100
  const speedPercent = (speed / MAX_SPEED) * 100

  ctx.fillStyle = 'rgba(0, 0, 0, 0.6)'
  ctx.fillRect(10, 10, 220, 140)
  ctx.strokeStyle = 'rgba(99, 179, 237, 0.3)'
  ctx.lineWidth = 1
  ctx.strokeRect(10, 10, 220, 140)

  ctx.fillStyle = '#63b3ed'
  ctx.font = 'bold 14px sans-serif'
  ctx.textAlign = 'left'
  ctx.fillText(`关卡 ${level.id}: ${level.name}`, 20, 32)

  ctx.font = '12px monospace'
  ctx.fillStyle = speed < DOCKING_SPEED ? '#48bb78' : speed < CRASH_SPEED ? '#ecc94b' : '#f56565'
  ctx.fillText(`速度: ${speed.toFixed(2)} u/s`, 20, 52)

  ctx.fillStyle = '#e2e8f0'
  ctx.fillText(`距离: ${dist.toFixed(1)} px`, 20, 70)
  ctx.fillText(`时间: ${elapsedTime.value.toFixed(1)} s`, 20, 88)

  ctx.fillStyle = '#a0aec0'
  ctx.font = '10px sans-serif'
  ctx.fillText('燃料', 20, 108)
  ctx.fillStyle = '#2d3748'
  ctx.fillRect(60, 100, 160, 10)
  const fuelColor = fuelPercent > 50 ? '#48bb78' : fuelPercent > 20 ? '#ecc94b' : '#f56565'
  ctx.fillStyle = fuelColor
  ctx.fillRect(60, 100, 160 * (fuelPercent / 100), 10)
  ctx.fillStyle = '#a0aec0'
  ctx.font = '10px monospace'
  ctx.textAlign = 'right'
  ctx.fillText(`${fuel.value.toFixed(0)}/${maxFuel.value}`, 215, 109)

  ctx.font = '10px sans-serif'
  ctx.textAlign = 'left'
  ctx.fillStyle = '#a0aec0'
  ctx.fillText('速度', 20, 130)
  ctx.fillStyle = '#2d3748'
  ctx.fillRect(60, 122, 160, 10)
  const speedColor = speedPercent < 10 ? '#48bb78' : speedPercent < 40 ? '#ecc94b' : '#f56565'
  ctx.fillStyle = speedColor
  ctx.fillRect(60, 122, 160 * Math.min(speedPercent / 100, 1), 10)

  if (props.autoPilot) {
    ctx.fillStyle = 'rgba(159, 122, 234, 0.8)'
    ctx.font = 'bold 12px sans-serif'
    ctx.textAlign = 'center'
    ctx.fillText('🤖 自动驾驶', CANVAS_WIDTH / 2, 35)
  }
}

function draw() {
  drawBackground()
  drawDockingLine()
  drawStation()
  drawThrustParticles()
  drawShip()
  drawAutoPilotIndicator()
  drawHUD()
}

function gameLoop(currentTime) {
  if (!lastTime) lastTime = currentTime
  const dt = Math.min((currentTime - lastTime) / 16.67, 3)
  lastTime = currentTime

  updatePhysics(dt)
  updateThrustParticles()
  draw()

  animationId = requestAnimationFrame(gameLoop)
}

watch(() => props.gameState, (newState) => {
  if (newState === 'playing') {
    initGame()
  }
})

watch(() => props.currentLevel, () => {
  initGame()
})

onMounted(() => {
  const canvas = canvasRef.value
  if (!canvas) return
  ctx = canvas.getContext('2d')
  initStars()
  initGame()
  animationId = requestAnimationFrame(gameLoop)
})

onUnmounted(() => {
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
})
</script>

<template>
  <canvas
    ref="canvasRef"
    :width="CANVAS_WIDTH"
    :height="CANVAS_HEIGHT"
    class="game-canvas"
  />
</template>

<style scoped>
.game-canvas {
  display: block;
  border-radius: 12px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.5);
  border: 2px solid #2d3748;
  background: #000;
}
</style>
