<script setup>
const props = defineProps({
  gameState: {
    type: String,
    default: "playing",
  },
  lastResult: {
    type: Object,
    default: null,
  },
  bestScore: {
    type: Number,
    default: 0,
  },
  attempts: {
    type: Number,
    default: 0,
  },
  successCount: {
    type: Number,
    default: 0,
  },
  currentLevel: {
    type: Number,
    default: 0,
  },
  levels: {
    type: Array,
    default: () => [],
  },
  levelBestStars: {
    type: Object,
    default: () => ({}),
  },
  autoPilot: {
    type: Boolean,
    default: false,
  },
});

const emit = defineEmits(["restart", "next-level"]);

function renderStars(count) {
  const full = "★".repeat(count);
  const empty = "☆".repeat(3 - count);
  return full + empty;
}

function getSuccessRate() {
  if (props.attempts === 0) return 0;
  return Math.round((props.successCount / props.attempts) * 100);
}
</script>

<template>
  <div class="score-panel">
    <div class="panel-section">
      <h3 class="section-title">游戏统计</h3>
      <div class="stats-grid">
        <div class="stat-item">
          <span class="stat-label">最高分</span>
          <span class="stat-value stat-highlight">{{ bestScore }}</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">尝试次数</span>
          <span class="stat-value">{{ attempts }}</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">成功次数</span>
          <span class="stat-value stat-safe">{{ successCount }}</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">成功率</span>
          <span class="stat-value">{{ getSuccessRate() }}%</span>
        </div>
      </div>
    </div>

    <div class="panel-section">
      <h3 class="section-title">关卡进度</h3>
      <div class="level-progress">
        <div
          v-for="(level, idx) in levels"
          :key="level.id"
          class="level-progress-item"
          :class="{
            active: idx === currentLevel,
            completed: (levelBestStars[idx] || 0) > 0,
          }"
        >
          <span class="level-num">{{ level.id }}</span>
          <span class="level-stars">{{
            renderStars(levelBestStars[idx] || 0)
          }}</span>
        </div>
      </div>
    </div>

    <div
      v-if="gameState === 'docked' && lastResult"
      class="result-panel result-success"
    >
      <div class="result-header">
        <span class="result-icon">✅</span>
        <span class="result-title">对接成功！</span>
      </div>
      <div class="result-stars">
        <span class="star-big">{{ renderStars(lastResult.stars.total) }}</span>
      </div>
      <div class="result-score">
        <span class="score-label">得分</span>
        <span class="score-value">{{ lastResult.score }}</span>
      </div>
      <div class="result-details">
        <div class="detail-item">
          <span class="detail-label">时间</span>
          <span class="detail-value"
            >{{ lastResult.time?.toFixed(1) }}s
            {{ renderStars(lastResult.stars?.time) }}</span
          >
        </div>
        <div class="detail-item">
          <span class="detail-label">燃料</span>
          <span class="detail-value"
            >{{ lastResult.fuelUsed?.toFixed(0) }}
            {{ renderStars(lastResult.stars?.fuel) }}</span
          >
        </div>
        <div class="detail-item">
          <span class="detail-label">速度</span>
          <span class="detail-value"
            >{{ lastResult.speed?.toFixed(2) }}
            {{ renderStars(lastResult.stars?.speed) }}</span
          >
        </div>
      </div>
      <div class="result-actions">
        <button class="btn btn-primary" @click="$emit('restart')">
          再试一次
        </button>
        <button
          v-if="currentLevel < levels.length - 1"
          class="btn btn-success"
          @click="$emit('next-level')"
        >
          下一关 →
        </button>
      </div>
    </div>

    <div
      v-if="gameState === 'crashed' && lastResult"
      class="result-panel result-fail"
    >
      <div class="result-header">
        <span class="result-icon">💥</span>
        <span class="result-title">对接失败</span>
      </div>
      <p class="fail-reason">{{ lastResult.reason || "撞击损毁" }}</p>
      <div class="result-details">
        <div class="detail-item">
          <span class="detail-label">速度</span>
          <span class="detail-value stat-danger"
            >{{ lastResult.speed?.toFixed(2) }} u/s</span
          >
        </div>
        <div class="detail-item">
          <span class="detail-label">距离</span>
          <span class="detail-value"
            >{{ lastResult.distance?.toFixed(1) }} px</span
          >
        </div>
      </div>
      <div class="result-actions">
        <button class="btn btn-primary" @click="$emit('restart')">
          🔄 重新尝试
        </button>
      </div>
    </div>

    <div v-if="gameState === 'playing'" class="playing-hint">
      <p class="hint-text">🎯 控制飞船平稳对接空间站</p>
      <p class="hint-subtext">速度低于 0.5 u/s 时方可成功对接</p>
    </div>
  </div>
</template>

<style scoped>
.score-panel {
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
  font-family: "Courier New", monospace;
  color: #e2e8f0;
}

.stat-highlight {
  color: #f6e05e;
}

.stat-safe {
  color: #48bb78;
}

.stat-danger {
  color: #f56565;
}

.level-progress {
  display: flex;
  gap: 6px;
  justify-content: space-between;
}

.level-progress-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
  padding: 6px 4px;
  background: rgba(45, 55, 72, 0.3);
  border-radius: 6px;
  border: 1px solid transparent;
  flex: 1;
  transition: all 0.2s;
}

.level-progress-item.active {
  background: rgba(99, 179, 237, 0.15);
  border-color: #63b3ed;
}

.level-progress-item.completed {
  background: rgba(72, 187, 120, 0.1);
}

.level-num {
  font-size: 11px;
  font-weight: 700;
  color: #a0aec0;
}

.level-progress-item.active .level-num {
  color: #63b3ed;
}

.level-stars {
  font-size: 10px;
  color: #f6e05e;
}

.result-panel {
  padding: 16px;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.result-success {
  background: linear-gradient(
    145deg,
    rgba(72, 187, 120, 0.15),
    rgba(56, 161, 105, 0.1)
  );
  border: 1px solid rgba(72, 187, 120, 0.4);
}

.result-fail {
  background: linear-gradient(
    145deg,
    rgba(245, 101, 101, 0.15),
    rgba(229, 62, 62, 0.1)
  );
  border: 1px solid rgba(245, 101, 101, 0.4);
}

.result-header {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.result-icon {
  font-size: 28px;
}

.result-title {
  font-size: 18px;
  font-weight: 700;
  color: #e2e8f0;
}

.result-success .result-title {
  color: #48bb78;
}

.result-fail .result-title {
  color: #f56565;
}

.result-stars {
  text-align: center;
}

.star-big {
  font-size: 32px;
  color: #f6e05e;
  text-shadow: 0 0 10px rgba(246, 224, 94, 0.5);
  letter-spacing: 4px;
}

.result-score {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  padding: 8px;
  background: rgba(0, 0, 0, 0.3);
  border-radius: 8px;
}

.score-label {
  font-size: 10px;
  color: #718096;
  text-transform: uppercase;
}

.score-value {
  font-size: 28px;
  font-weight: 700;
  color: #f6e05e;
  font-family: "Courier New", monospace;
}

.result-details {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.detail-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 4px 8px;
  background: rgba(0, 0, 0, 0.2);
  border-radius: 4px;
}

.detail-label {
  font-size: 11px;
  color: #a0aec0;
}

.detail-value {
  font-size: 11px;
  font-weight: 600;
  color: #e2e8f0;
  font-family: "Courier New", monospace;
}

.fail-reason {
  margin: 0;
  text-align: center;
  font-size: 13px;
  color: #f56565;
  padding: 8px;
  background: rgba(245, 101, 101, 0.1);
  border-radius: 6px;
}

.result-actions {
  display: flex;
  gap: 8px;
}

.btn {
  flex: 1;
  padding: 10px 16px;
  border: none;
  border-radius: 8px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-primary {
  background: linear-gradient(145deg, #3182ce, #2c5282);
  color: #fff;
}

.btn-primary:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(49, 130, 206, 0.4);
}

.btn-success {
  background: linear-gradient(145deg, #38a169, #2f855a);
  color: #fff;
}

.btn-success:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(56, 161, 105, 0.4);
}

.playing-hint {
  padding: 12px;
  background: rgba(99, 179, 237, 0.08);
  border-radius: 8px;
  border-left: 3px solid #63b3ed;
}

.hint-text {
  margin: 0 0 4px 0;
  font-size: 12px;
  font-weight: 600;
  color: #63b3ed;
}

.hint-subtext {
  margin: 0;
  font-size: 10px;
  color: #a0aec0;
  line-height: 1.4;
}
</style>
