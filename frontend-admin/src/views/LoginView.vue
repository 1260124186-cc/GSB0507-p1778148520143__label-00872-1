<template>
  <div class="login-container">
    <!-- 左侧背景图区域 -->
    <div class="login-left">
      <div class="background-overlay"></div>
      <!-- 装饰性光点 -->
      <div class="decorative-dots">
        <span class="dot dot-1"></span>
        <span class="dot dot-2"></span>
        <span class="dot dot-3"></span>
        <span class="dot dot-4"></span>
        <span class="dot dot-5"></span>
      </div>
      <div class="left-content">
        <div class="brand-logo">
          <h1>Beauty Insight</h1>
          <p class="tagline">专业美妆竞品分析平台</p>
        </div>
        <div class="feature-list">
          <div class="feature-item">
            <div class="feature-icon">📊</div>
            <div class="feature-text">
              <h3>数据驱动决策</h3>
              <p>实时监控竞品动态，洞察市场趋势</p>
            </div>
          </div>
          <div class="feature-item">
            <div class="feature-icon">🎯</div>
            <div class="feature-text">
              <h3>精准分析报告</h3>
              <p>AI智能分析，生成专业竞品报告</p>
            </div>
          </div>
          <div class="feature-item">
            <div class="feature-icon">💡</div>
            <div class="feature-text">
              <h3>行业洞察</h3>
              <p>深度挖掘美妆行业数据价值</p>
            </div>
          </div>
        </div>
        <div class="stats">
          <div class="stat-item">
            <div class="stat-number">10K+</div>
            <div class="stat-label">品牌数据</div>
          </div>
          <div class="stat-item">
            <div class="stat-number">500+</div>
            <div class="stat-label">行业报告</div>
          </div>
          <div class="stat-item">
            <div class="stat-number">99%</div>
            <div class="stat-label">准确率</div>
          </div>
        </div>
      </div>
    </div>

    <!-- 右侧登录表单区域 -->
    <div class="login-right">
      <div class="login-card">
        <div class="brand-header">
          <h2>欢迎回来</h2>
          <p>{{ isLogin ? '请登录您的账号' : '创建新账号' }}</p>
        </div>

        <!-- 1. Tab切换 -->
        <div class="tabs">
          <button
            :class="{ active: isLogin }"
            @click="isLogin = true; clearForm()"
          >登录</button>
          <button
            :class="{ active: !isLogin }"
            @click="isLogin = false; clearForm()"
          >注册</button>
        </div>

        <form @submit.prevent="handleSubmit">
          <BaseInput
            v-model="form.username"
            placeholder="请输入用户名"
            :error="errors.username"
          >
            <template #prefix>
              <BaseIcon name="user" size="18" />
            </template>
          </BaseInput>

          <BaseInput
            v-model="form.password"
            :type="showPassword ? 'text' : 'password'"
            placeholder="请输入密码"
            :error="errors.password"
          >
            <template #prefix>
              <BaseIcon name="lock" size="18" />
            </template>
            <!-- 3. 密码可见 -->
            <template #suffix>
              <button type="button" class="icon-btn" @click="showPassword = !showPassword">
                <BaseIcon :name="showPassword ? 'eye' : 'eye-off'" size="18" />
              </button>
            </template>
          </BaseInput>

          <BaseInput
            v-if="!isLogin"
            v-model="form.confirmPassword"
            type="password"
            placeholder="确认密码"
            :error="errors.confirmPassword"
          >
            <template #prefix>
              <BaseIcon name="lock" size="18" />
            </template>
          </BaseInput>

          <div class="actions">
            <label v-if="isLogin" class="remember-me">
              <input type="checkbox" v-model="rememberMe"> 记住我
            </label>
            <button v-if="isLogin" type="button" class="forgot-pass" @click="handleForgotPassword">忘记密码?</button>
          </div>

          <BaseButton
            type="submit"
            class="submit-btn"
            :loading="isLoading"
          >
            {{ isLogin ? '立即登录' : '注册账号' }}
          </BaseButton>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import { useRouter } from 'vue-router'
import BaseInput from '../components/BaseInput.vue'
import BaseButton from '../components/BaseButton.vue'
import BaseIcon from '../components/BaseIcon.vue'

const router = useRouter()
const isLogin = ref(true)
const showPassword = ref(false)
const isLoading = ref(false)
const rememberMe = ref(false)

const form = reactive({
  username: '',
  password: '',
  confirmPassword: ''
})

const errors = reactive({
  username: '',
  password: '',
  confirmPassword: ''
})

const clearForm = () => {
  form.username = ''
  form.password = ''
  form.confirmPassword = ''
  errors.username = ''
  errors.password = ''
  errors.confirmPassword = ''
}

const handleForgotPassword = () => {
  alert('忘记密码功能：请联系管理员重置密码，或使用测试账号 admin/123456')
}

// 2. 表单验证 & 4. 跳转
const handleSubmit = async () => {
  // Simple Validation
  let isValid = true
  errors.username = ''
  errors.password = ''

  if (!form.username) {
    errors.username = '用户名不能为空'
    isValid = false
  }

  if (!form.password) {
    errors.password = '密码不能为空'
    isValid = false
  } else if (form.password.length < 6) {
    errors.password = '密码长度不能少于6位'
    isValid = false
  }

  if (!isLogin.value && form.password !== form.confirmPassword) {
    errors.confirmPassword = '两次输入密码不一致'
    isValid = false
  }

  if (!isValid) return

  isLoading.value = true

  // Simulate API
  setTimeout(() => {
    isLoading.value = false
    if (isLogin.value) {
      if (form.username === 'admin' && form.password === '123456') {
        router.push('/app/home')
      } else {
        alert('测试账号: admin / 123456')
      }
    } else {
      alert('注册成功，请登录')
      isLogin.value = true
    }
  }, 1000)
}
</script>

<style scoped>
.login-container {
  min-height: 100vh;
  display: flex;
  overflow: hidden;
}

/* 左侧背景图区域 - 淡粉色主题 */
.login-left {
  flex: 1;
  position: relative;
  background: linear-gradient(135deg, #FFF1F2 0%, #FFE4E6 30%, #FECDD3 60%, #FBCFE8 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 60px;
  overflow: hidden;
}

/* 流动背景光效 */
.login-left::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -20%;
  width: 800px;
  height: 800px;
  background: radial-gradient(circle, rgba(225, 29, 72, 0.15) 0%, transparent 70%);
  border-radius: 50%;
  animation: float 20s ease-in-out infinite;
}

.login-left::after {
  content: '';
  position: absolute;
  bottom: -30%;
  left: -10%;
  width: 600px;
  height: 600px;
  background: radial-gradient(circle, rgba(251, 113, 133, 0.12) 0%, transparent 70%);
  border-radius: 50%;
  animation: float 15s ease-in-out infinite reverse;
}

@keyframes float {
  0%, 100% {
    transform: translate(0, 0) rotate(0deg) scale(1);
    opacity: 0.6;
  }
  50% {
    transform: translate(50px, -50px) rotate(180deg) scale(1.1);
    opacity: 0.8;
  }
}

/* 背景粒子效果 */
.background-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-image:
    radial-gradient(circle at 20% 30%, rgba(225, 29, 72, 0.08) 0%, transparent 40%),
    radial-gradient(circle at 80% 70%, rgba(251, 113, 133, 0.06) 0%, transparent 40%),
    radial-gradient(circle at 50% 50%, rgba(244, 114, 182, 0.05) 0%, transparent 50%);
  opacity: 1;
  animation: pulse 8s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.left-content {
  position: relative;
  z-index: 1;
  color: #1F2937;
  max-width: 500px;
  animation: fadeInUp 1s ease-out;
}

/* 装饰性光点效果 */
.left-content::before {
  content: '';
  position: absolute;
  top: -20px;
  right: -20px;
  width: 120px;
  height: 120px;
  background: radial-gradient(circle, rgba(225, 29, 72, 0.1) 0%, transparent 70%);
  border-radius: 50%;
  animation: twinkle 4s ease-in-out infinite;
  pointer-events: none;
}

.left-content::after {
  content: '';
  position: absolute;
  bottom: -30px;
  left: -30px;
  width: 80px;
  height: 80px;
  background: radial-gradient(circle, rgba(251, 113, 133, 0.08) 0%, transparent 70%);
  border-radius: 50%;
  animation: twinkle 5s ease-in-out infinite reverse;
  pointer-events: none;
}

@keyframes twinkle {
  0%, 100% {
    opacity: 0.4;
    transform: scale(1) rotate(0deg);
  }
  50% {
    opacity: 0.8;
    transform: scale(1.2) rotate(180deg);
  }
}

/* 装饰性光点 */
.decorative-dots {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  pointer-events: none;
  z-index: 0;
}

.dot {
  position: absolute;
  width: 6px;
  height: 6px;
  background: rgba(225, 29, 72, 0.4);
  border-radius: 50%;
  animation: dotFloat 6s ease-in-out infinite;
}

.dot-1 {
  top: 15%;
  left: 20%;
  animation-delay: 0s;
}

.dot-2 {
  top: 35%;
  right: 25%;
  animation-delay: 1s;
  width: 8px;
  height: 8px;
  background: rgba(251, 113, 133, 0.35);
}

.dot-3 {
  bottom: 25%;
  left: 15%;
  animation-delay: 2s;
  width: 5px;
  height: 5px;
  background: rgba(244, 114, 182, 0.3);
}

.dot-4 {
  top: 60%;
  right: 20%;
  animation-delay: 1.5s;
  width: 7px;
  height: 7px;
}

.dot-5 {
  bottom: 15%;
  right: 30%;
  animation-delay: 0.5s;
  width: 6px;
  height: 6px;
  background: rgba(225, 29, 72, 0.3);
}

@keyframes dotFloat {
  0%, 100% {
    transform: translate(0, 0) scale(1);
    opacity: 0.3;
  }
  25% {
    transform: translate(20px, -20px) scale(1.2);
    opacity: 0.6;
  }
  50% {
    transform: translate(-15px, 15px) scale(0.9);
    opacity: 0.4;
  }
  75% {
    transform: translate(10px, -10px) scale(1.1);
    opacity: 0.5;
  }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.brand-logo h1 {
  font-size: 3rem;
  font-weight: 700;
  margin: 0 0 12px 0;
  background: linear-gradient(135deg, #E11D48 0%, #FB7185 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  animation: gradientShift 3s ease-in-out infinite;
}

@keyframes gradientShift {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}

.tagline {
  font-size: 1.25rem;
  color: #6B7280;
  margin-bottom: 48px;
  animation: fadeInUp 1s ease-out 0.2s both;
}

.feature-list {
  margin-bottom: 48px;
}

.feature-item {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  margin-bottom: 24px;
  padding: 16px;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(10px);
  transition: all 0.3s ease;
  animation: fadeInUp 1s ease-out both;
}

.feature-item:nth-child(1) { animation-delay: 0.3s; }
.feature-item:nth-child(2) { animation-delay: 0.5s; }
.feature-item:nth-child(3) { animation-delay: 0.7s; }

.feature-item:hover {
  transform: translateX(8px);
  background: rgba(255, 255, 255, 0.8);
  box-shadow: 0 4px 12px rgba(225, 29, 72, 0.1);
}

.feature-icon {
  font-size: 2rem;
  flex-shrink: 0;
  animation: bounce 2s ease-in-out infinite;
  display: inline-block;
}

.feature-item:nth-child(2) .feature-icon {
  animation-delay: 0.3s;
}

.feature-item:nth-child(3) .feature-icon {
  animation-delay: 0.6s;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

.feature-text h3 {
  font-size: 1.125rem;
  font-weight: 600;
  margin: 0 0 4px 0;
  color: #1F2937;
}

.feature-text p {
  font-size: 0.95rem;
  color: #6B7280;
  margin: 0;
}

.stats {
  display: flex;
  gap: 32px;
  padding-top: 32px;
  border-top: 2px solid rgba(225, 29, 72, 0.1);
  animation: fadeInUp 1s ease-out 0.9s both;
}

.stat-item {
  text-align: center;
  flex: 1;
  padding: 16px;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.5);
  backdrop-filter: blur(10px);
  transition: all 0.3s ease;
}

.stat-item:hover {
  transform: translateY(-4px);
  background: rgba(255, 255, 255, 0.7);
  box-shadow: 0 4px 12px rgba(225, 29, 72, 0.15);
}

.stat-number {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 4px;
  background: linear-gradient(135deg, #E11D48 0%, #FB7185 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  animation: countUp 1.5s ease-out;
}

@keyframes countUp {
  from {
    opacity: 0;
    transform: translateY(20px) scale(0.8);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.stat-label {
  font-size: 0.875rem;
  color: #6B7280;
  font-weight: 500;
}

/* 右侧登录表单区域 */
.login-right {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #FAFAFA;
  padding: 40px;
}

.login-card {
  background: white;
  padding: 48px;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.08);
  width: 100%;
  max-width: 420px;
}

.brand-header {
  text-align: left;
  margin-bottom: 32px;
}

.brand-header h2 {
  font-size: 1.75rem;
  font-weight: 600;
  color: var(--text-main);
  margin: 0 0 8px 0;
}

.brand-header p {
  font-size: 0.95rem;
  color: var(--text-light);
  margin: 0;
}

.tabs {
  display: flex;
  margin-bottom: 32px;
  border-bottom: 1px solid var(--border);
}

.tabs button {
  flex: 1;
  background: none;
  border: none;
  padding: 12px 16px;
  font-size: 1rem;
  font-weight: 500;
  color: var(--text-light);
  cursor: pointer;
  position: relative;
  transition: color 0.2s;
}

.tabs button:hover {
  color: var(--primary);
}

.tabs button.active {
  color: var(--primary);
}

.tabs button.active::after {
  content: '';
  position: absolute;
  bottom: -1px;
  left: 0;
  width: 100%;
  height: 2px;
  background: var(--primary);
}

.icon-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  color: var(--text-light);
  display: flex;
  align-items: center;
  transition: color 0.2s;
}

.icon-btn:hover {
  color: var(--primary);
}

.submit-btn {
  width: 100%;
  margin-top: 24px;
  height: 44px;
  font-size: 1rem;
}

.actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.875rem;
  margin-bottom: 24px;
  color: var(--text-light);
}

.remember-me {
  display: flex;
  align-items: center;
  gap: 6px;
  cursor: pointer;
}

.remember-me input[type="checkbox"] {
  width: 16px;
  height: 16px;
  cursor: pointer;
  accent-color: var(--primary);
}

.forgot-pass {
  background: none;
  border: none;
  color: var(--primary);
  cursor: pointer;
  font-size: inherit;
  padding: 0;
  transition: opacity 0.2s;
}

.forgot-pass:hover {
  opacity: 0.8;
  text-decoration: underline;
}

.divider {
  display: flex;
  align-items: center;
  margin: 24px 0;
  text-align: center;
}

.divider::before,
.divider::after {
  content: '';
  flex: 1;
  height: 1px;
  background: var(--border);
}

.divider span {
  padding: 0 16px;
  color: var(--text-light);
  font-size: 0.875rem;
}

.social-login {
  display: flex;
  gap: 12px;
}

.social-btn {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 10px 16px;
  border: 1px solid var(--border);
  border-radius: var(--radius);
  background: white;
  color: var(--text-main);
  cursor: pointer;
  font-size: 0.875rem;
  transition: all 0.2s;
}

.social-btn:hover {
  border-color: var(--primary);
  color: var(--primary);
  background: var(--bg-page);
}

.social-btn svg {
  flex-shrink: 0;
}

/* 响应式设计 */
@media (max-width: 1024px) {
  .login-left {
    display: none;
  }

  .login-right {
    flex: 1;
  }
}

@media (max-width: 768px) {
  .login-right {
    padding: 20px;
  }

  .login-card {
    padding: 32px 24px;
  }

  .brand-logo h1 {
    font-size: 2rem;
  }

  .stats {
    gap: 24px;
  }
}
</style>
