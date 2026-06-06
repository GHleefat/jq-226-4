<script setup>
import { ref, reactive } from 'vue'
import GameCanvas from './components/GameCanvas.vue'
import ControlPanel from './components/ControlPanel.vue'
import ScorePanel from './components/ScorePanel.vue'

const LEVELS = [
  {
    id: 1,
    name: '入门训练',
    distance: [150, 180],
    initialVelocity: 0.3,
    fuel: 200,
    targetTime: 60,
    description: '近距离，低速初始状态'
  },
  {
    id: 2,
    name: '标准对接',
    distance: [180, 240],
    initialVelocity: 0.8,
    fuel: 180,
    targetTime: 80,
    description: '标准距离，中等初始速度'
  },
  {
    id: 3,
    name: '高速接近',
    distance: [220, 280],
    initialVelocity: 1.5,
    fuel: 160,
    targetTime: 100,
    description: '较远，较高初始速度'
  },
  {
    id: 4,
    name: '燃料紧缺',
    distance: [200, 260],
    initialVelocity: 1.0,
    fuel: 100,
    targetTime: 90,
    description: '燃料有限，需要精准控制'
  },
  {
    id: 5,
    name: '极限挑战',
    distance: [260, 320],
    initialVelocity: 2.0,
    fuel: 120,
    targetTime: 120,
    description: '远距离，高速，燃料紧张'
  }
]

const thrust = ref({ x: 0, y: 0 })
const gameState = ref('playing')
const lastResult = ref(null)
const stats = ref({ speed: 0, distance: 0, vx: 0, vy: 0, fuel: 100, maxFuel: 100, time: 0 })
const bestScore = ref(0)
const attempts = ref(0)
const successCount = ref(0)
const autoPilot = ref(false)
const currentLevel = ref(0)
const levelBestStars = reactive({})
const levels = ref(LEVELS)

const gameCanvasRef = ref(null)

function handleThrustChange(val) {
  thrust.value = val
}

function handleUpdateStats(val) {
  stats.value = val
}

function handleDocked(result) {
  gameState.value = 'docked'
  lastResult.value = result
  attempts.value++
  successCount.value++
  if (result.score > bestScore.value) {
    bestScore.value = result.score
  }
  const prevStars = levelBestStars[currentLevel.value] || 0
  if (result.stars.total > prevStars) {
    levelBestStars[currentLevel.value] = result.stars.total
  }
}

function handleCrashed(result) {
  gameState.value = 'crashed'
  lastResult.value = result
  attempts.value++
}

function handleRestart() {
  gameState.value = 'playing'
  lastResult.value = null
}

function handleToggleAutoPilot() {
  autoPilot.value = !autoPilot.value
}

function handleChangeLevel(idx) {
  currentLevel.value = idx
  gameState.value = 'playing'
  lastResult.value = null
}

function handleNextLevel() {
  if (currentLevel.value < levels.value.length - 1) {
    currentLevel.value++
    gameState.value = 'playing'
    lastResult.value = null
  }
}

function handleOutOfFuel() {
}
</script>

<template>
  <div class="app-container">
    <ScorePanel
      :gameState="gameState"
      :lastResult="lastResult"
      :bestScore="bestScore"
      :attempts="attempts"
      :successCount="successCount"
      :currentLevel="currentLevel"
      :levels="levels"
      :levelBestStars="levelBestStars"
      :autoPilot="autoPilot"
      @restart="handleRestart"
      @next-level="handleNextLevel"
    />

    <div class="canvas-wrapper">
      <GameCanvas
        ref="gameCanvasRef"
        :thrust="thrust"
        :gameState="gameState"
        :autoPilot="autoPilot"
        :currentLevel="currentLevel"
        @docked="handleDocked"
        @crashed="handleCrashed"
        @update-stats="handleUpdateStats"
        @out-of-fuel="handleOutOfFuel"
      />
    </div>

    <ControlPanel
      :stats="stats"
      :autoPilot="autoPilot"
      :currentLevel="currentLevel"
      :levels="levels"
      @thrust-change="handleThrustChange"
      @reset="handleRestart"
      @toggle-autopilot="handleToggleAutoPilot"
      @change-level="handleChangeLevel"
    />
  </div>
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  gap: 20px;
  padding: 20px;
  box-sizing: border-box;
  flex-wrap: wrap;
}

.canvas-wrapper {
  flex-shrink: 0;
  padding-top: 0;
}

@media (max-width: 1400px) {
  .app-container {
    flex-direction: column;
    align-items: center;
    gap: 12px;
    padding: 12px;
  }
}
</style>
