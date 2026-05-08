<template>
  <div v-if="modelValue" class="modal-overlay" @click.self="$emit('update:modelValue', false)">
    <div class="modal-content">
      <div class="modal-header">
        <h3>{{ title }}</h3>
        <button class="close-btn" @click="$emit('update:modelValue', false)">
          <BaseIcon name="x" size="20" />
        </button>
      </div>
      <div class="modal-body">
        <slot></slot>
      </div>
      <div class="modal-footer">
        <slot name="footer">
          <BaseButton variant="secondary" @click="$emit('update:modelValue', false)">关闭</BaseButton>
        </slot>
      </div>
    </div>
  </div>
</template>

<script setup>
import BaseIcon from './BaseIcon.vue'
import BaseButton from './BaseButton.vue'

defineProps({
  modelValue: Boolean,
  title: String
})

defineEmits(['update:modelValue', 'confirm'])
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  backdrop-filter: blur(4px);
}

.modal-content {
  background: white;
  border-radius: 16px;
  width: 90%;
  max-width: 560px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.2);
  animation: slideIn 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
  overflow: hidden;
}

@keyframes slideIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

.modal-header {
  padding: 20px 24px;
  border-bottom: 1px solid var(--border);
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: linear-gradient(135deg, #FFF1F2 0%, #FFFFFF 100%);
}

.modal-header h3 {
  margin: 0;
  color: var(--text-main);
  font-size: 1.25rem;
  font-weight: 600;
}

.close-btn {
  background: rgba(0, 0, 0, 0.04);
  border: none;
  cursor: pointer;
  color: var(--text-light);
  padding: 6px;
  border-radius: 6px;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.close-btn:hover {
  background: rgba(225, 29, 72, 0.1);
  color: var(--primary);
}

.modal-body {
  padding: 24px;
  color: var(--text-main);
  max-height: 70vh;
  overflow-y: auto;
}

.modal-footer {
  padding: 16px 24px;
  border-top: 1px solid var(--border);
  display: flex;
  justify-content: flex-end;
  gap: 12px;
}
</style>
