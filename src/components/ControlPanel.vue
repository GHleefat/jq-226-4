<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'

const props = defineProps({
  stats: {
    type: Object,
    default: () => ({ speed: 0, distance: 0, vx: 0, vy: 0, fuel: 100, maxFuel: 100, time: 0 })
  },
  autoPilot: {
    type: Boolean,
    default: false
  },
  currentLevel: {
    type: Number,
    default: 0
  },
  levels: {
    type: Array,
    default: () => []
  }
})

const emit = defineEmits(['thrust-change', 'reset', 'toggle-autopilot', 'change-level'])

const keys = ref({
  up: false,
  down: false,
  left: false,
  right: false
})

const joystick = ref({
  active: false,
  baseX: 0,
  baseY: 0,
  knobX: 0,
  knobY: 0,
  maxRadius: 60
})

const thrust = computed(() => {
  let x = 0
  let y = 0

  if (keys.value.left) x -= 1
  if (keys.value.right) x += 1
  if (keys.value.up) y -= 1
  if (keys.value.down) y += 1

  if (joystick.value.active) {
    const dx = joystick.value.knobX - joystick.value.baseX
    const dy = joystick.value.knobY - joystick.value.baseY
    const dist = Math.sqrt(dx * dx + dy * dy)
    if (dist > 0) {
      const normalizedDist = Math.min(dist / joystick.value.maxRadius, 1)
      x = (dx / dist) * normalizedDist
      y = (dy / dist) * normalizedDist
    }
  }

  const mag = Math.sqrt(x * x + y * y)
  if (mag > 1) {
    x /= mag
    y /= mag
  }

  return { x, y }
})

const fuelPercent = computed(() => {
  if (!props.stats.maxFuel) return 100
  return (props.stats.fuel / props.stats.maxFuel) * 100
})

const fuelStatusClass = computed(() => {
  const p = fuelPercent.value
  if (p > 50) return 'stat-safe'
  if (p > 20) return 'stat-warn'
  return 'stat-danger'
})

function handleKeyDown(e) {
  const key = e.key.toLowerCase()
  if (key === 'arrowup' || key === 'w') keys.value.up = true
  if (key === 'arrowdown' || key === 's') keys.value.down = true
  if (key === 'arrowleft' || key === 'a') keys.value.left = true
  if (key === 'arrowright' || key === 'd') keys.value.right = true
}

function handleKeyUp(e) {
  const key = e.key.toLowerCase()
  if (key === 'arrowup' || key === 'w') keys.value.up = false
  if (key === 'arrowdown' || key === 's') keys.value.down = false
  if (key === 'arrowleft' || key === 'a') keys.value.left = false
  if (key === 'arrowright' || key === 'd') keys.value.right = false
}

const joystickRef = ref(null)

function getRelativePos(e) {
  const rect = joystickRef.value.getBoundingClientRect()
  const clientX = e.touches ? e.touches[0].clientX : e.clientX
  const clientY = e.touches ? e.touches[0].clientY : e.clientY
  return {
    x: clientX - rect.left,
    y: clientY - rect.top
  }
}

function startJoystick(e) {
  e.preventDefault()
  const pos = getRelativePos(e)
  joystick.value.active = true
  joystick.value.baseX = pos.x
  joystick.value.baseY = pos.y
  joystick.value.knobX = pos.x
  joystick.value.knobY = pos.y
}

function moveJoystick(e) {
  if (!joystick.value.active) return
  e.preventDefault()
  const pos = getRelativePos(e)
  const dx = pos.x - joystick.value.baseX
  const dy = pos.y - joystick.value.baseY
  const dist = Math.sqrt(dx * dx + dy * dy)
  if (dist > joystick.value.maxRadius) {
    const ratio = joystick.value.maxRadius / dist
    joystick.value.knobX = joystick.value.baseX + dx * ratio
    joystick.value.knobY = joystick.value.baseY + dy * ratio
  } else {
    joystick.value.knobX = pos.x
    joystick.value.knobY = pos.y
  }
}

function endJoystick(e) {
  if (e) e.preventDefault()
  joystick.value.active = false
  joystick.value.knobX = joystick.value.baseX
  joystick.value.knobY = joystick.value.baseY
}

import { watch } from 'vue'
watch(thrust, (val) => {
  emit('thrust-change', val)
}, { deep: true })

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
  window.addEventListener('keyup', handleKeyUp)
  window.addEventListener('mousemove', moveJoystick)
  window.addEventListener('mouseup', endJoystick)
  window.addEventListener('touchmove', moveJoystick, { passive: false })
  window.addEventListener('touchend', endJoystick)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
  window.removeEventListener('keyup', handleKeyUp)
  window.removeEventListener('mousemove', moveJoystick)
  window.removeEventListener('mouseup', endJoystick)
  window.removeEventListener('touchmove', moveJoystick)
  window.removeEventListener('touchend', endJoystick)
})
</script>

<template>
  <div class="control-panel">
    <div class="panel-section">
      <h3 class="section-title">关卡选择</h3>
      <div class="level-selector">
        <button
          v-for="(level, idx) in levels"
          :key="level.id"
          class="level-btn"
          :class="{ active: idx === currentLevel }"
          @click="$emit('change-level', idx)"
        >
          <span class="level-num">{{ level.id }}</span>
          <span class="level-name">{{ level.name }}</span>
        </button>
      </div>
      <p v-if="levels[currentLevel]" class="level-desc">
        {{ levels[currentLevel].description }}
      </p>
    </div>

    <div class="panel-section">
      <h3 class="section-title">飞行状态</h3>
      <div class="stats-grid">
        <div class="stat-item">
          <span class="stat-label">速度</span>
          <span class="stat-value" :class="{
            'stat-safe': stats.speed < 0.5,
            'stat-warn': stats.speed >= 0.5 && stats.speed < 3,
            'stat-danger': stats.speed >= 3
          }">{{ stats.speed?.toFixed(2) }} u/s</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">距离</span>
          <span class="stat-value">{{ stats.distance?.toFixed(1) }} px</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">时间</span>
          <span class="stat-value">{{ stats.time?.toFixed(1) }} s</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">Vx / Vy</span>
          <span class="stat-value">{{ stats.vx?.toFixed(2) }} / {{ stats.vy?.toFixed(2) }}</span>
        </div>
      </div>
      <div class="fuel-bar-container">
        <div class="fuel-label">
          <span>燃料</span>
          <span :class="fuelStatusClass">
            {{ stats.fuel?.toFixed(0) }} / {{ stats.maxFuel }}
          </span>
        </div>
        <div class="fuel-bar-bg">
          <div
            class="fuel-bar-fill"
            :class="{
              'fuel-safe': fuelPercent > 50,
              'fuel-warn': fuelPercent <= 50 && fuelPercent > 20,
              'fuel-danger': fuelPercent <= 20
            }"
            :style="{ width: fuelPercent + '%' }"
          ></div>
        </div>
      </div>
    </div>

    <div class="panel-section">
      <h3 class="section-title">自动驾驶辅助</h3>
      <button
        class="autopilot-btn"
        :class="{ active: autoPilot }"
        @click="$emit('toggle-autopilot')"
      >
        <span class="autopilot-icon">{{ autoPilot ? '🤖' : '🚀' }}</span>
        <span class="autopilot-text">
          {{ autoPilot ? '自动驾驶中' : '启动自动驾驶' }}
        </span>
      </button>
      <p class="autopilot-hint">
        自动模式将消耗 <strong>2.5倍</strong> 燃料，用于教学示范
      </p>
    </div>

    <div class="panel-section">
      <h3 class="section-title">虚拟摇杆</h3>
      <div
        ref="joystickRef"
        class="joystick-container"
        @mousedown="startJoystick"
        @touchstart="startJoystick"
      >
        <div class="joystick-base">
          <div class="joystick-axis-x"></div>
          <div class="joystick-axis-y"></div>
          <div
            class="joystick-knob"
            :style="{
              left: (joystick.active ? joystick.knobX : 80) + 'px',
              top: (joystick.active ? joystick.knobY : 80) + 'px'
            }"
          ></div>
        </div>
      </div>
      <p class="hint">拖拽摇杆或使用键盘 ↑↓←→ / WASD</p>
    </div>

    <div class="panel-section">
      <h3 class="section-title">方向键控制</h3>
      <div class="direction-pad">
        <button
          class="dir-btn dir-up"
          :class="{ active: keys.up }"
          @mousedown="keys.up = true"
          @mouseup="keys.up = false"
          @mouseleave="keys.up = false"
          @touchstart.prevent="keys.up = true"
          @touchend.prevent="keys.up = false"
        >
          ▲
        </button>
        <div class="dir-row">
          <button
            class="dir-btn dir-left"
            :class="{ active: keys.left }"
            @mousedown="keys.left = true"
            @mouseup="keys.left = false"
            @mouseleave="keys.left = false"
            @touchstart.prevent="keys.left = true"
            @touchend.prevent="keys.left = false"
          >
            ◀
          </button>
          <div class="dir-center"></div>
          <button
            class="dir-btn dir-right"
            :class="{ active: keys.right }"
            @mousedown="keys.right = true"
            @mouseup="keys.right = false"
            @mouseleave="keys.right = false"
            @touchstart.prevent="keys.right = true"
            @touchend.prevent="keys.right = false"
          >
            ▶
          </button>
        </div>
        <button
          class="dir-btn dir-down"
          :class="{ active: keys.down }"
          @mousedown="keys.down = true"
          @mouseup="keys.down = false"
          @mouseleave="keys.down = false"
          @touchstart.prevent="keys.down = true"
          @touchend.prevent="keys.down = false"
        >
          ▼
        </button>
      </div>
    </div>

    <button class="reset-btn" @click="$emit('reset')">
      🔄 重新开始
    </button>
  </div>
</template>

<style scoped>
.control-panel {
  width: 260px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 20px;
  background: linear-gradient(145deg, #1a1a2e, #16213e);
  border: 1px solid #2d3748;
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.4);
  max-height: 95vh;
  overflow-y: auto;
}

.panel-section {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.section-title {
  margin: 0;
  font-size: 13px;
  font-weight: 600;
  color: #63b3ed;
  text-transform: uppercase;
  letter-spacing: 1px;
  border-bottom: 1px solid #2d3748;
  padding-bottom: 6px;
}

.level-selector {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 4px;
}

.level-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  padding: 6px 2px;
  background: rgba(45, 55, 72, 0.5);
  border: 1px solid #4a5568;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.2s;
  color: #a0aec0;
}

.level-btn:hover {
  background: rgba(99, 179, 237, 0.2);
  border-color: #63b3ed;
  color: #e2e8f0;
}

.level-btn.active {
  background: linear-gradient(145deg, #3182ce, #2c5282);
  border-color: #63b3ed;
  color: #fff;
  box-shadow: 0 0 10px rgba(99, 179, 237, 0.3);
}

.level-num {
  font-size: 12px;
  font-weight: 700;
}

.level-name {
  font-size: 9px;
  text-align: center;
  line-height: 1.1;
}

.level-desc {
  margin: 0;
  font-size: 11px;
  color: #a0aec0;
  text-align: center;
  padding: 4px 8px;
  background: rgba(159, 122, 234, 0.1);
  border-radius: 4px;
  border-left: 2px solid #9f7aea;
}

.stats-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
}

.stat-item {
  display: flex;
  flex-direction: column;
  gap: 3px;
  padding: 6px 8px;
  background: rgba(45, 55, 72, 0.5);
  border-radius: 6px;
}

.stat-label {
  font-size: 10px;
  color: #718096;
  text-transform: uppercase;
}

.stat-value {
  font-size: 13px;
  font-weight: 600;
  font-family: 'Courier New', monospace;
  color: #e2e8f0;
}

.stat-safe {
  color: #48bb78;
}

.stat-warn {
  color: #ecc94b;
}

.stat-danger {
  color: #f56565;
}

.fuel-bar-container {
  display: flex;
  flex-direction: column;
  gap: 4px;
  margin-top: 4px;
}

.fuel-label {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 10px;
  color: #718096;
  text-transform: uppercase;
}

.fuel-label span:last-child {
  font-family: 'Courier New', monospace;
  font-weight: 600;
  font-size: 12px;
}

.fuel-bar-bg {
  height: 10px;
  background: rgba(45, 55, 72, 0.8);
  border-radius: 5px;
  overflow: hidden;
  border: 1px solid #4a5568;
}

.fuel-bar-fill {
  height: 100%;
  border-radius: 5px;
  transition: width 0.1s linear;
}

.fuel-safe {
  background: linear-gradient(90deg, #38a169, #48bb78);
}

.fuel-warn {
  background: linear-gradient(90deg, #d69e2e, #ecc94b);
}

.fuel-danger {
  background: linear-gradient(90deg, #e53e3e, #f56565);
  animation: pulse-danger 0.8s ease-in-out infinite;
}

@keyframes pulse-danger {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.6; }
}

.autopilot-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px 16px;
  border: 2px solid #4a5568;
  border-radius: 10px;
  background: linear-gradient(145deg, #2d3748, #1a202c);
  color: #a0aec0;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.autopilot-btn:hover {
  border-color: #9f7aea;
  color: #e2e8f0;
}

.autopilot-btn.active {
  background: linear-gradient(145deg, #6b46c1, #553c9a);
  border-color: #9f7aea;
  color: #fff;
  box-shadow: 0 0 15px rgba(159, 122, 234, 0.4);
}

.autopilot-icon {
  font-size: 18px;
}

.autopilot-hint {
  margin: 0;
  font-size: 10px;
  color: #a0aec0;
  text-align: center;
  line-height: 1.4;
  padding: 6px 8px;
  background: rgba(159, 122, 234, 0.08);
  border-radius: 6px;
}

.autopilot-hint strong {
  color: #9f7aea;
}

.joystick-container {
  display: flex;
  justify-content: center;
  user-select: none;
  touch-action: none;
}

.joystick-base {
  position: relative;
  width: 140px;
  height: 140px;
  border-radius: 50%;
  background: radial-gradient(circle, #2d3748 0%, #1a202c 100%);
  border: 2px solid #4a5568;
  box-shadow: inset 0 0 20px rgba(0, 0, 0, 0.5);
}

.joystick-axis-x,
.joystick-axis-y {
  position: absolute;
  background: rgba(99, 179, 237, 0.3);
}

.joystick-axis-x {
  top: 50%;
  left: 10%;
  right: 10%;
  height: 1px;
  transform: translateY(-50%);
}

.joystick-axis-y {
  left: 50%;
  top: 10%;
  bottom: 10%;
  width: 1px;
  transform: translateX(-50%);
}

.joystick-knob {
  position: absolute;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: radial-gradient(circle at 30% 30%, #63b3ed, #3182ce);
  border: 2px solid #90cdf4;
  transform: translate(-50%, -50%);
  box-shadow: 0 4px 12px rgba(99, 179, 237, 0.4);
  cursor: grab;
  transition: box-shadow 0.2s;
}

.joystick-knob:hover {
  box-shadow: 0 6px 20px rgba(99, 179, 237, 0.6);
}

.hint {
  margin: 0;
  font-size: 10px;
  color: #718096;
  text-align: center;
}

.direction-pad {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
}

.dir-row {
  display: flex;
  gap: 3px;
}

.dir-btn {
  width: 44px;
  height: 44px;
  border: 2px solid #4a5568;
  border-radius: 8px;
  background: linear-gradient(145deg, #2d3748, #1a202c);
  color: #a0aec0;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.1s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.dir-btn:hover {
  border-color: #63b3ed;
  color: #e2e8f0;
}

.dir-btn.active {
  background: linear-gradient(145deg, #3182ce, #2c5282);
  border-color: #63b3ed;
  color: #fff;
  box-shadow: 0 0 12px rgba(99, 179, 237, 0.4);
  transform: scale(0.95);
}

.dir-center {
  width: 44px;
  height: 44px;
  border-radius: 8px;
  background: rgba(45, 55, 72, 0.3);
}

.reset-btn {
  padding: 12px 16px;
  border: 2px solid #c05621;
  border-radius: 10px;
  background: linear-gradient(145deg, #dd6b20, #c05621);
  color: #fff;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.reset-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(221, 107, 32, 0.4);
}

.reset-btn:active {
  transform: translateY(0);
}
</style>
