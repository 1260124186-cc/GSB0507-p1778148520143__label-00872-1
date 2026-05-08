<template>
  <div class="layout">
    <!-- 1. 导航栏效果 (Sticky & Hover) -->
    <header class="navbar">
      <div class="container navbar-content">
        <div class="logo">BeautyInsight</div>
        <nav>
          <router-link to="/app/home" class="nav-item">首页</router-link>
          <router-link to="/app/analysis" class="nav-item">竞品分析</router-link>
        </nav>
        <div class="user-actions">
          <div class="avatar-dropdown" @click.stop="toggleDropdown">
            <div class="avatar-upload">
              <!-- 16. 上传头像效果 (Visual only) -->
              <img
                src="https://ui-avatars.com/api/?name=Admin&background=E11D48&color=fff&size=72"
                alt="User Avatar"
                @error="handleImageError"
                loading="lazy"
              >
            </div>
            <!-- 下拉菜单 -->
            <transition name="dropdown">
              <div v-if="showDropdown" class="dropdown-menu" @click.stop>
                <div class="dropdown-header">
                  <div class="user-info">
                    <div class="user-name">Admin</div>
                    <div class="user-email">admin@beautyinsight.com</div>
                  </div>
                </div>
                <div class="dropdown-item" @click="logout">
                  <BaseIcon name="x" size="16" />
                  <span>退出登录</span>
                </div>
              </div>
            </transition>
          </div>
        </div>
      </div>
    </header>

    <main class="main-content">
      <router-view v-slot="{ Component }">
        <transition name="fade" mode="out-in">
          <component :is="Component" />
        </transition>
      </router-view>
    </main>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router'
import { ref, onMounted, onUnmounted } from 'vue'
import BaseIcon from './BaseIcon.vue'

const router = useRouter()
const showDropdown = ref(false)

const toggleDropdown = () => {
  showDropdown.value = !showDropdown.value
}

const logout = () => {
  showDropdown.value = false
  router.push('/login')
}

const handleImageError = (event) => {
  // 如果图片加载失败，使用占位符
  event.target.src = 'data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNzIiIGhlaWdodD0iNzIiIHZpZXdCb3g9IjAgMCA3MiA3MiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHJlY3Qgd2lkdGg9IjcyIiBoZWlnaHQ9IjcyIiBmaWxsPSIjRTExRDQ4Ii8+Cjx0ZXh0IHg9IjUwJSIgeT0iNTAlIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMjQiIGZpbGw9IndoaXRlIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkeT0iLjNlbSI+QTwvdGV4dD4KPC9zdmc+'
}

// 点击外部关闭下拉菜单
const handleClickOutside = (event) => {
  if (!event.target.closest('.avatar-dropdown')) {
    showDropdown.value = false
  }
}

onMounted(() => {
  document.addEventListener('click', handleClickOutside)
})

onUnmounted(() => {
  document.removeEventListener('click', handleClickOutside)
})
</script>

<style scoped>
.layout {
  min-height: 100vh;
  background-color: var(--bg-page);
}

.navbar {
  background: white;
  box-shadow: var(--shadow-sm);
  position: sticky;
  top: 0;
  z-index: 100;
}

.navbar-content {
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--primary);
}

nav {
  display: flex;
  gap: 24px;
}

.nav-item {
  font-weight: 500;
  color: var(--text-light);
  padding: 8px 12px;
  border-radius: var(--radius);
  transition: all 0.2s;
  position: relative;
  cursor: pointer;
}

.nav-item:hover, .nav-item.router-link-active {
  color: var(--primary);
  background: #FFF1F2;
}

.user-actions {
  display: flex;
  align-items: center;
  gap: 16px;
}

.avatar-dropdown {
  position: relative;
}

.avatar-upload {
  position: relative;
  cursor: pointer;
}

.avatar-upload img {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: 2px solid var(--border);
  transition: all 0.2s;
  object-fit: cover;
}

.avatar-upload:hover img {
  border-color: var(--primary);
  transform: scale(1.05);
  box-shadow: 0 2px 8px rgba(225, 29, 72, 0.2);
}

.dropdown-menu {
  position: absolute;
  top: calc(100% + 8px);
  right: 0;
  background: white;
  min-width: 220px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.12);
  border-radius: 8px;
  border: 1px solid var(--border);
  overflow: hidden;
  z-index: 1000;
}

.dropdown-header {
  padding: 16px;
  background: #FAFAFA;
  border-bottom: 1px solid var(--border);
}

.user-info {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.user-name {
  font-size: 14px;
  font-weight: 600;
  color: var(--text-main);
}

.user-email {
  font-size: 12px;
  color: var(--text-light);
}

.dropdown-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 16px;
  color: var(--text-main);
  cursor: pointer;
  transition: all 0.2s;
  font-size: 14px;
}

.dropdown-item:hover {
  background: var(--bg-page);
  color: var(--primary);
}

.dropdown-item svg {
  flex-shrink: 0;
}

.dropdown-enter-active,
.dropdown-leave-active {
  transition: all 0.2s cubic-bezier(0.645, 0.045, 0.355, 1);
}

.dropdown-enter-from,
.dropdown-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}

.main-content {
  padding: 24px 0;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
