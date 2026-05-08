<template>
  <div class="chart-container">
    <div class="chart-header">
      <h4>{{ title }}</h4>
      <p v-if="description" class="chart-description">{{ description }}</p>
    </div>
    <div class="bars">
      <div
        v-for="item in data"
        :key="item.label"
        class="bar-wrapper"
      >
        <div class="bar-label">
          <span class="label-text">{{ item.label }}</span>
        </div>
        <div class="bar-track">
          <div
            class="bar-fill"
            :style="{ width: item.value + '%', background: color }"
          ></div>
        </div>
        <div class="bar-value">{{ item.value }}%</div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  data: Array,
  color: {
    type: String,
    default: '#E11D48'
  },
  description: String
})
</script>

<style scoped>
.chart-container {
  background: var(--bg-card);
  padding: 24px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  border: 1px solid var(--border);
}

.chart-header {
  margin-bottom: 24px;
  padding-bottom: 16px;
  border-bottom: 1px solid #F3F4F6;
}

.chart-container h4 {
  margin: 0 0 8px 0;
  font-size: 1.125rem;
  font-weight: 600;
  color: var(--text-main);
}

.chart-description {
  margin: 0;
  font-size: 12px;
  color: #9CA3AF;
  line-height: 1.5;
}

.bars {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.bar-wrapper {
  display: flex;
  align-items: center;
  gap: 16px;
  font-size: 14px;
}

.bar-label {
  width: 100px;
  font-weight: 500;
  color: var(--text-main);
  flex-shrink: 0;
}

.bar-track {
  flex: 1;
  height: 10px;
  background: #F3F4F6;
  border-radius: 5px;
  overflow: hidden;
  position: relative;
}

.bar-fill {
  height: 100%;
  border-radius: 5px;
  transition: width 1s ease-out;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.15);
  position: relative;
  overflow: hidden;
}

.bar-fill::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(90deg, transparent 0%, rgba(255,255,255,0.3) 50%, transparent 100%);
  animation: shimmer 2s infinite;
}

@keyframes shimmer {
  0% { transform: translateX(-100%); }
  100% { transform: translateX(100%); }
}

.bar-value {
  width: 50px;
  text-align: right;
  font-weight: 600;
  color: var(--text-main);
  flex-shrink: 0;
}
</style>
