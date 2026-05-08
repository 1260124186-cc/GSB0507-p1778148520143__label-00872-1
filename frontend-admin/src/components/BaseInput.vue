<template>
  <div class="input-wrapper">
    <label v-if="label">{{ label }}</label>
    <div class="input-group">
      <div v-if="$slots.prefix" class="prefix">
        <slot name="prefix"></slot>
      </div>
      <input
        v-bind="$attrs"
        :value="modelValue"
        @input="$emit('update:modelValue', $event.target.value)"
        :type="type"
        :placeholder="placeholder"
      >
      <div v-if="$slots.suffix" class="suffix">
        <slot name="suffix"></slot>
      </div>
    </div>
    <span v-if="error" class="error-text">{{ error }}</span>
  </div>
</template>

<script setup>
defineProps({
  label: String,
  modelValue: String,
  type: {
    type: String,
    default: 'text'
  },
  placeholder: String,
  error: String
})

defineEmits(['update:modelValue'])
</script>

<style scoped>
.input-wrapper {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 20px;
  text-align: left;
}

label {
  font-size: 14px;
  font-weight: 500;
  color: #606266;
  margin-bottom: 0;
  line-height: 1.5;
}

.input-group {
  position: relative;
  display: flex;
  align-items: center;
  width: 100%;
}

.input-group:has(input:disabled) {
  cursor: not-allowed;
}

input {
  width: 100%;
  padding: 11px 15px;
  border: 1px solid #DCDFE6;
  border-radius: 4px;
  font-size: 14px;
  color: #606266;
  background-color: #FFFFFF;
  transition: border-color 0.2s cubic-bezier(0.645, 0.045, 0.355, 1), box-shadow 0.2s;
  outline: none;
  height: 40px;
  line-height: 40px;
}

input::placeholder {
  color: #C0C4CC;
}

input:hover {
  border-color: #C0C4CC;
}

input:focus {
  border-color: var(--primary);
  outline: none;
  box-shadow: 0 0 0 2px rgba(225, 29, 72, 0.1);
}

input:disabled {
  background-color: #F5F7FA;
  border-color: #E4E7ED;
  color: #C0C4CC;
  cursor: not-allowed;
}

.prefix, .suffix {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  align-items: center;
  justify-content: center;
  color: #909399;
  z-index: 1;
  transition: color 0.2s;
}

.prefix {
  left: 12px;
  width: 20px;
  height: 20px;
}

.suffix {
  right: 12px;
  width: 20px;
  height: 20px;
}

.input-group:focus-within .prefix,
.input-group:focus-within .suffix {
  color: var(--primary);
}

.input-group:has(.prefix) input {
  padding-left: 40px;
}

.input-group:has(.suffix) input {
  padding-right: 40px;
}

.error-text {
  font-size: 12px;
  color: #F56C6C;
  line-height: 1.5;
  padding-top: 4px;
}

.input-wrapper:has(.error-text) .input-group input {
  border-color: #F56C6C;
}

.input-wrapper:has(.error-text) .input-group input:focus {
  border-color: #F56C6C;
  box-shadow: 0 0 0 2px rgba(245, 108, 108, 0.1);
}
</style>
