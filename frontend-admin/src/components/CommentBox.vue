<template>
  <div class="comment-box">
    <h4>分析师留言板</h4>
    <textarea
      v-model="content"
      placeholder="请输入您的市场洞察..."
      rows="3"
    ></textarea>
    <div class="actions">
      <span class="hint">{{ content.length }}/200 字</span>
      <BaseButton size="sm" @click="handleSubmit">提交分析</BaseButton>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import BaseButton from './BaseButton.vue'

const emit = defineEmits(['submit-comment'])
const content = ref('')

const handleSubmit = () => {
  if (!content.value.trim()) return
  emit('submit-comment', content.value)
  content.value = ''
}
</script>

<style scoped>
.comment-box {
  background: var(--bg-card);
  padding: 24px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  border: 1px solid var(--border);
}

.comment-box h4 {
  margin: 0 0 16px 0;
  font-size: 1rem;
  font-weight: 600;
  color: var(--text-main);
}

textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid var(--border);
  border-radius: 8px;
  resize: vertical;
  font-family: inherit;
  font-size: 14px;
  margin-bottom: 12px;
  transition: border-color 0.2s;
  color: var(--text-main);
  background: white;
}

textarea:focus {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 2px rgba(225, 29, 72, 0.1);
}

textarea::placeholder {
  color: #C0C4CC;
}

.actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.hint {
  font-size: 12px;
  color: var(--text-light);
}
</style>
