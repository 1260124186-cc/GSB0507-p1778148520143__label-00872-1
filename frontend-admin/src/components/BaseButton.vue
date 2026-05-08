<template>
  <button
    class="base-btn"
    :class="[variant, size, { 'is-loading': loading }]"
    :disabled="disabled || loading"
  >
    <span v-if="loading" class="spinner"></span>
    <slot v-else></slot>
  </button>
</template>

<script setup>
defineProps({
  variant: {
    type: String,
    default: 'primary' // primary, secondary, outline, text
  },
  loading: Boolean,
  disabled: Boolean,
  size: {
    type: String,
    default: 'default' // default, sm, lg
  }
})
</script>

<style scoped>
.base-btn {
  padding: 12px 20px;
  border-radius: 4px;
  font-weight: 500;
  font-size: 14px;
  cursor: pointer;
  border: 1px solid transparent;
  transition: all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  line-height: 1;
  white-space: nowrap;
  vertical-align: middle;
  user-select: none;
  outline: none;
}

.base-btn.sm {
  padding: 8px 16px;
  font-size: 12px;
  height: 32px;
}

.base-btn.lg {
  padding: 14px 24px;
  font-size: 16px;
  height: 48px;
}

.base-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.base-btn:focus {
  outline: none;
}

/* Primary Button - Element Plus Style */
.primary {
  background-color: var(--primary);
  border-color: var(--primary);
  color: #FFFFFF;
}

.primary:hover:not(:disabled) {
  background-color: #F43F5E;
  border-color: #F43F5E;
}

.primary:active:not(:disabled) {
  background-color: #BE123C;
  border-color: #BE123C;
}

.primary:focus:not(:disabled) {
  box-shadow: 0 0 0 2px rgba(225, 29, 72, 0.2);
}

/* Secondary Button - Element Plus Style */
.secondary {
  background-color: #FFFFFF;
  border-color: #DCDFE6;
  color: #606266;
}

.secondary:hover:not(:disabled) {
  background-color: #ECF5FF;
  border-color: var(--primary);
  color: var(--primary);
}

.secondary:active:not(:disabled) {
  background-color: #E1F3FF;
  border-color: var(--primary);
  color: var(--primary);
}

.secondary:focus:not(:disabled) {
  box-shadow: 0 0 0 2px rgba(225, 29, 72, 0.1);
}

/* Outline Button */
.outline {
  background-color: transparent;
  border-color: var(--primary);
  color: var(--primary);
}

.outline:hover:not(:disabled) {
  background-color: var(--primary);
  border-color: var(--primary);
  color: #FFFFFF;
}

.outline:active:not(:disabled) {
  background-color: var(--primary-hover);
  border-color: var(--primary-hover);
  color: #FFFFFF;
}

.outline:focus:not(:disabled) {
  box-shadow: 0 0 0 2px rgba(225, 29, 72, 0.2);
}

/* Text Button */
.text {
  background-color: transparent;
  border-color: transparent;
  color: #606266;
  padding: 8px 12px;
}

.text:hover:not(:disabled) {
  color: var(--primary);
  background-color: rgba(225, 29, 72, 0.05);
}

.text:active:not(:disabled) {
  color: var(--primary-hover);
  background-color: rgba(225, 29, 72, 0.1);
}

.spinner {
  width: 14px;
  height: 14px;
  border: 2px solid rgba(255,255,255,0.3);
  border-radius: 50%;
  border-top-color: currentColor;
  animation: spin 0.8s linear infinite;
  display: inline-block;
}

.secondary .spinner,
.outline .spinner,
.text .spinner {
  border-color: rgba(96, 98, 102, 0.3);
  border-top-color: currentColor;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
</style>
