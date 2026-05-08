<template>
  <div class="home-container container">

    <!-- 2. 轮播图效果 - 自动轮播版 -->
    <section class="banner-section">
      <div class="carousel">
        <div class="carousel-track" :style="{ transform: `translateX(-${currentSlide * 100}%)` }">
          <div v-for="(slide, index) in slides" :key="index" class="carousel-slide">
            <img
              :src="slide.imageUrl"
              alt="Banner Image"
              class="slide-image"
              :class="{ 'image-loaded': slide.imageLoaded }"
            />
            <div class="slide-content">
              <div class="slide-inner">
                <div class="slide-badge">{{ slide.badge }}</div>
                <h2>{{ slide.title }}</h2>
                <p>{{ slide.desc }}</p>
                <div class="slide-features">
                  <span v-for="(feature, idx) in slide.features" :key="idx" class="feature-tag">
                    {{ feature }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
        <div class="carousel-dots">
          <span
            v-for="(_, idx) in slides"
            :key="idx"
            :class="{ active: currentSlide === idx }"
            @click="currentSlide = idx"
          ></span>
        </div>
      </div>
    </section>

    <!-- 5. 倒计时效果 - 重新布局 -->
    <div class="countdown-banner">
      <div class="countdown-card">
        <div class="countdown-left">
          <div class="countdown-icon-wrapper">
            <div class="countdown-icon">⏰</div>
          </div>
          <div class="countdown-text">
            <div class="countdown-title">新品发布倒计时</div>
            <div class="countdown-subtitle">距离618大促还有</div>
          </div>
        </div>
        <div class="countdown-right">
          <div class="timer-grid">
            <div class="timer-item">
              <div class="timer-value">{{ String(timeLeft.days).padStart(2, '0') }}</div>
              <div class="timer-label">天</div>
            </div>
            <div class="timer-separator">:</div>
            <div class="timer-item">
              <div class="timer-value">{{ String(timeLeft.hours).padStart(2, '0') }}</div>
              <div class="timer-label">时</div>
            </div>
            <div class="timer-separator">:</div>
            <div class="timer-item">
              <div class="timer-value">{{ String(timeLeft.minutes).padStart(2, '0') }}</div>
              <div class="timer-label">分</div>
            </div>
            <div class="timer-separator">:</div>
            <div class="timer-item">
              <div class="timer-value">{{ String(timeLeft.seconds).padStart(2, '0') }}</div>
              <div class="timer-label">秒</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 3. 品牌Logo墙随机展示 -->
    <section class="brands-wall">
      <div class="brands-header">
        <h3>品牌Logo墙</h3>
        <BaseButton @click="shuffleLogos" variant="secondary" size="sm">
          随机排序
        </BaseButton>
      </div>
      <div class="brands-list">
        <div v-for="brand in randomLogos" :key="brand.id" class="brand-logo-card">
          <div class="logo-wrapper">
            <img
              src="https://picsum.photos/206/160"
              alt="Brand Background"
              class="logo-background"
            />
            <div class="logo-badge">{{ brand.share }}%</div>
          </div>
          <div class="logo-info">
            <h4>{{ brand.name }}</h4>
            <p class="logo-desc">{{ brand.desc }}</p>
            <div class="logo-stats">
              <div class="stat-badge">
                <span class="stat-icon">🏆</span>
                <span class="stat-text">排名 #{{ brand.rank }}</span>
              </div>
              <div class="stat-badge" :class="brand.trend > 0 ? 'trend-up' : 'trend-down'">
                <span class="stat-icon">{{ brand.trend > 0 ? '📈' : '📉' }}</span>
                <span class="stat-text">{{ brand.trend > 0 ? '+' : '' }}{{ brand.trend }}%</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. 竞品数据监控 - 卡片式美化 -->
    <section class="data-table-section">
      <div class="table-header">
        <h3>竞品数据监控</h3>
        <!-- 7. 列表搜索效果 - Element Plus风格 -->
        <div class="table-search">
          <BaseInput
            v-model="searchQuery"
            placeholder="搜索品牌名称..."
            style="max-width: 300px; margin-bottom: 0;"
            @input="onSearchInput"
          >
            <template #prefix>
              <BaseIcon name="search" size="16" />
            </template>
          </BaseInput>
        </div>
      </div>

      <!-- 卡片式布局 -->
      <div class="data-cards" v-if="displayList.length > 0">
        <div
          v-for="(item, index) in displayList"
          :key="item.id"
          class="data-card"
          :class="{ 'even-row': index % 2 === 1 }"
        >
          <div class="card-rank">
            <span class="rank-number">{{ index + 1 }}</span>
          </div>
          <div class="card-content">
            <div class="card-main">
              <h4 class="brand-name">{{ item.name }}</h4>
              <div class="card-meta">
                <span class="meta-item">
                  <span class="meta-label">月销量</span>
                  <span class="meta-value">{{ item.sales }}</span>
                </span>
                <span class="meta-item">
                  <span class="meta-label">增长率</span>
                  <span class="meta-value" :class="item.growth > 0 ? 'growth-up' : 'growth-down'">
                    {{ item.growth > 0 ? '+' : '' }}{{ item.growth }}%
                  </span>
                </span>
              </div>
            </div>
            <div class="card-action">
              <BaseButton size="sm" variant="text" @click="openDetails(item)">
                详情
              </BaseButton>
            </div>
          </div>
        </div>
      </div>

      <!-- 搜索后无结果提示 -->
      <div class="empty-result" v-else-if="hasEverSearched && !hasSearched">
        <div class="empty-icon">🔍</div>
        <p class="empty-text">请输入搜索关键词</p>
        <p class="empty-hint">清空搜索框后暂无数据展示</p>
      </div>

      <!-- 搜索无匹配提示 -->
      <div class="empty-result" v-else-if="hasEverSearched && hasSearched">
        <div class="empty-icon">�</div>
        <p class="empty-text">未找到匹配「{{ searchQuery }}」的品牌数据</p>
        <p class="empty-hint">请尝试其他关键词搜索</p>
      </div>

      <!-- 11. 显示更多效果 -->
      <div class="load-more-container" v-if="displayCount < totalItems">
        <BaseButton variant="secondary" @click="loadMore" :loading="loadingMore">加载更多数据</BaseButton>
      </div>
    </section>

    <!-- 9. 返回顶部效果 -->
    <button
      class="back-to-top"
      :class="{ show: showBackTop }"
      @click="scrollToTop"
    >
      <BaseIcon name="chevron-up" />
    </button>

    <!-- Modal Implementation -->
    <Modal v-model="showModal" :title="selectedItem?.name || '品牌详情'">
      <div v-if="selectedItem" class="modal-detail-content">
        <div class="detail-section">
          <div class="detail-item">
            <div class="detail-label">
              <span class="label-icon">🏷️</span>
              <span>品牌名称</span>
            </div>
            <div class="detail-value">{{ selectedItem.name }}</div>
          </div>

          <div class="detail-item">
            <div class="detail-label">
              <span class="label-icon">📊</span>
              <span>月销量</span>
            </div>
            <div class="detail-value highlight">{{ selectedItem.sales }}</div>
          </div>

          <div class="detail-item">
            <div class="detail-label">
              <span class="label-icon">📈</span>
              <span>增长率</span>
            </div>
            <div class="detail-value" :class="selectedItem.growth > 0 ? 'growth-up' : 'growth-down'">
              {{ selectedItem.growth > 0 ? '+' : '' }}{{ selectedItem.growth }}%
            </div>
          </div>
        </div>

        <div class="detail-divider"></div>

        <div class="detail-section">
          <div class="section-title">
            <span class="title-icon">💡</span>
            <span>分析建议</span>
          </div>
          <div class="analysis-content">
            <p>该品牌近期增长势头<strong :class="selectedItem.growth > 0 ? 'text-success' : 'text-warning'">
              {{ selectedItem.growth > 0 ? '强劲' : '放缓' }}
            </strong>，建议关注其社媒营销策略。</p>
            <p v-if="selectedItem.growth > 0" class="tip-text">
              💡 建议：继续保持当前营销策略，可考虑扩大市场份额。
            </p>
            <p v-else class="tip-text">
              ⚠️ 建议：需要调整营销策略，重点关注用户留存和产品创新。
            </p>
          </div>
        </div>
      </div>
    </Modal>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import BaseInput from '../components/BaseInput.vue'
import BaseButton from '../components/BaseButton.vue'
import BaseIcon from '../components/BaseIcon.vue'
import Modal from '../components/Modal.vue'

// --- 轮播图 Logic ---
const currentSlide = ref(0)
const slides = ref([
  {
    title: '夏季新品大赏',
    desc: '探索2024夏季最热彩妆趋势，发现下一个爆款单品',
    badge: 'NEW',
    gradient: 'linear-gradient(135deg, #FFF1F2 0%, #FECDD3 50%, #FBCFE8 100%)',
    features: ['新品首发', '限时优惠', '热门推荐'],
    imageUrl: 'https://picsum.photos/1168/400?random=1',
    imageLoaded: false
  },
  {
    title: '国货品牌崛起',
    desc: 'TOP 10 国货品牌深度解析，见证国货美妆的强势增长',
    badge: 'HOT',
    gradient: 'linear-gradient(135deg, #E0F2FE 0%, #BAE6FD 50%, #7DD3FC 100%)',
    features: ['数据分析', '市场洞察', '趋势预测'],
    imageUrl: 'https://picsum.photos/1168/400?random=2',
    imageLoaded: false
  },

  {
    title: '抗衰老市场洞察',
    desc: '成分党最爱的抗老单品，科学护肤新趋势',
    badge: 'TREND',
    gradient: 'linear-gradient(135deg, #FEF3C7 0%, #FDE68A 50%, #FCD34D 100%)',
    features: ['成分分析', '功效对比', '用户评价'],
    imageUrl: 'https://picsum.photos/1168/400?random=3',
    imageLoaded: false
  }
])

// 预加载所有图片
const preloadImages = () => {
  slides.value.forEach(slide => {
    const img = new Image()
    img.src = slide.imageUrl
    img.onload = () => {
      slide.imageLoaded = true
    }
    img.onerror = () => {
      slide.imageLoaded = false
    }
  })
}

const nextSlide = () => currentSlide.value = (currentSlide.value + 1) % slides.value.length
let autoPlay
onMounted(() => {
  updateTimer()
  preloadImages()
  autoPlay = setInterval(nextSlide, 5000)
})
onUnmounted(() => clearInterval(autoPlay))

// --- 倒计时 Logic ---
const timeLeft = ref({ days: 0, hours: 0, minutes: 0, seconds: 0 })
const updateTimer = () => {
  const target = new Date('2026-06-18T00:00:00').getTime() // 618大促
  const now = new Date().getTime()
  const diff = target - now

  if (diff > 0) {
    timeLeft.value = {
      days: Math.floor(diff / (1000 * 60 * 60 * 24)),
      hours: Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60)),
      minutes: Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60)),
      seconds: Math.floor((diff % (1000 * 60)) / 1000)
    }
  }
}
setInterval(updateTimer, 1000)

// --- 列表 & 搜索 & 加载更多 Logic ---
const searchQuery = ref('')
const hasEverSearched = ref(false)
const displayCount = ref(5)
const loadingMore = ref(false)
const allData = ref([
  { id: 1, name: 'L\'Oreal 欧莱雅', sales: '200w+', growth: 12.5 },
  { id: 2, name: 'Estee Lauder 雅诗兰黛', sales: '150w+', growth: -2.3 },
  { id: 3, name: 'Florasis 花西子', sales: '180w+', growth: 8.9 },
  { id: 4, name: 'Perfect Diary 完美日记', sales: '120w+', growth: 5.4 },
  { id: 5, name: 'Lancome 兰蔻', sales: '190w+', growth: 15.1 },
  { id: 6, name: 'SK-II', sales: '90w+', growth: -5.0 },
  { id: 7, name: 'Colorkey', sales: '300w+', growth: 22.0 },
  { id: 8, name: 'Winona 薇诺娜', sales: '110w+', growth: 18.2 }
])

const hasSearched = computed(() => searchQuery.value.trim().length > 0)

const displayList = computed(() => {
  if (!hasEverSearched.value) return allData.value.slice(0, displayCount.value)
  if (!hasSearched.value) return []
  return allData.value
    .filter(item => item.name.toLowerCase().includes(searchQuery.value.toLowerCase().trim()))
    .slice(0, displayCount.value)
})

const totalItems = computed(() => {
  if (!hasEverSearched.value) return allData.value.length
  if (!hasSearched.value) return 0
  return allData.value.filter(item => item.name.toLowerCase().includes(searchQuery.value.toLowerCase().trim())).length
})

const onSearchInput = () => {
  if (!hasEverSearched.value) hasEverSearched.value = true
}

const loadMore = () => {
  loadingMore.value = true
  setTimeout(() => {
    displayCount.value += 3
    loadingMore.value = false
  }, 800)
}

// --- 随机 Logo 墙 Logic ---
const brands = [
  {
    id: 1,
    name: 'MAC',
    share: 12,
    icon: '💄',
    desc: '专业彩妆品牌',
    rank: 3,
    trend: 8.5,
    gradient: 'linear-gradient(135deg, #F87171 0%, #EF4444 100%)'
  },
  {
    id: 2,
    name: 'Dior',
    share: 15,
    icon: '✨',
    desc: '法国奢侈品牌',
    rank: 2,
    trend: 12.3,
    gradient: 'linear-gradient(135deg, #60A5FA 0%, #3B82F6 100%)'
  },
  {
    id: 3,
    name: 'YSL',
    share: 10,
    icon: '💋',
    desc: '时尚美妆先锋',
    rank: 4,
    trend: 5.2,
    gradient: 'linear-gradient(135deg, #FBBF24 0%, #F59E0B 100%)'
  },
  {
    id: 4,
    name: 'Chanel',
    share: 18,
    icon: '🌹',
    desc: '经典奢华品牌',
    rank: 1,
    trend: 15.8,
    gradient: 'linear-gradient(135deg, #34D399 0%, #10B981 100%)'
  },
  {
    id: 5,
    name: 'Lancôme',
    share: 14,
    icon: '🌺',
    desc: '法式优雅护肤',
    rank: 2,
    trend: 9.7,
    gradient: 'linear-gradient(135deg, #F472B6 0%, #EC4899 100%)'
  },
  {
    id: 6,
    name: 'Estee Lauder',
    share: 11,
    icon: '💎',
    desc: '高端护肤专家',
    rank: 5,
    trend: 6.4,
    gradient: 'linear-gradient(135deg, #A78BFA 0%, #8B5CF6 100%)'
  }
]
const randomLogos = ref([...brands])
const shuffleLogos = () => {
  randomLogos.value = [...randomLogos.value].sort(() => Math.random() - 0.5)
}

// --- Modal Logic ---
const showModal = ref(false)
const selectedItem = ref(null)
const openDetails = (item) => {
  selectedItem.value = item
  showModal.value = true
}

// --- Back To Top Logic ---
const showBackTop = ref(false)
const handleScroll = () => {
  showBackTop.value = window.scrollY > 300
}
const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
onMounted(() => window.addEventListener('scroll', handleScroll))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))

const handleImageError = (event) => {
  // 如果图片加载失败，隐藏图片，使用渐变背景
  event.target.style.display = 'none'
}

</script>

<style scoped>
.home-container {
  padding-bottom: 40px;
}

/* Carousel - 美化版 */
.banner-section {
  margin-bottom: var(--spacing-xl);
  padding: 0;
  background: transparent;
  border: none;
  box-shadow: none;
}
.carousel {
  position: relative;
  overflow: hidden;
  border-radius: 16px;
  height: 400px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
  background: white;
}
.carousel-track {
  display: flex;
  height: 100%;
  transition: transform 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
.carousel-slide {
  min-width: 100%;
  height: 100%;
  position: relative;
}

.slide-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  z-index: 0;
  opacity: 0;
  transition: opacity 0.5s ease-in-out;
}

.slide-image.image-loaded {
  opacity: 1;
}

.image-placeholder {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

.placeholder-gradient {
  width: 100%;
  height: 100%;
  animation: shimmer 2s infinite;
}

@keyframes shimmer {
  0% {
    opacity: 0.8;
  }
  50% {
    opacity: 1;
  }
  100% {
    opacity: 0.8;
  }
}

.slide-content {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
}

.slide-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, rgba(255,255,255,0.3) 0%, rgba(0,0,0,0.2) 100%);
  z-index: 1;
}
.slide-inner {
  position: relative;
  z-index: 2;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: flex-start;
  padding: 60px;
  color: var(--text-main);
  max-width: 600px;
}
.slide-badge {
  display: inline-block;
  padding: 6px 12px;
  background: rgba(225, 29, 72, 0.1);
  color: var(--primary);
  border-radius: 20px;
  font-size: 12px;
  font-weight: 600;
  margin-bottom: 20px;
  backdrop-filter: blur(10px);
}
.slide-inner h2 {
  font-size: 2.5rem;
  font-weight: 700;
  margin: 0 0 16px 0;
  line-height: 1.2;
  color: #1F2937;
}
.slide-inner p {
  font-size: 1.125rem;
  color: #6B7280;
  margin: 0 0 24px 0;
  line-height: 1.6;
}
.slide-features {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}
.feature-tag {
  padding: 6px 14px;
  background: rgba(255, 255, 255, 0.9);
  border: 1px solid rgba(225, 29, 72, 0.2);
  border-radius: 20px;
  font-size: 13px;
  color: var(--primary);
  backdrop-filter: blur(10px);
  transition: all 0.2s;
}
.feature-tag:hover {
  background: white;
  border-color: var(--primary);
  transform: translateY(-2px);
  box-shadow: 0 2px 8px rgba(225, 29, 72, 0.15);
}
.carousel-dots {
  position: absolute;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 10px;
  z-index: 10;
  padding: 8px 16px;
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  border: 1px solid rgba(0, 0, 0, 0.06);
}
.carousel-dots span {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: rgba(96, 98, 102, 0.4);
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
}
.carousel-dots span:hover {
  background: rgba(225, 29, 72, 0.6);
  transform: scale(1.3);
}
.carousel-dots span.active {
  background: var(--primary);
  width: 24px;
  height: 8px;
  border-radius: 4px;
}

/* Countdown - 重新布局 */
.countdown-banner {
  margin-bottom: var(--spacing-xl);
}

.countdown-card {
  background: white;
  border-radius: 16px;
  padding: 32px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 40px;
  box-shadow: 0 4px 20px rgba(225, 29, 72, 0.08);
  border: 1px solid rgba(225, 29, 72, 0.1);
  position: relative;
  overflow: hidden;
}

.countdown-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #E11D48 0%, #FB7185 50%, #E11D48 100%);
  background-size: 200% 100%;
  animation: shimmer 3s linear infinite;
}

@keyframes shimmer {
  0% { background-position: 0% 0%; }
  100% { background-position: 200% 0%; }
}

.countdown-left {
  display: flex;
  align-items: center;
  gap: 20px;
  flex: 1;
}

.countdown-icon-wrapper {
  width: 64px;
  height: 64px;
  background: linear-gradient(135deg, #FFF1F2 0%, #FFE4E6 100%);
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px solid rgba(225, 29, 72, 0.1);
}

.countdown-icon {
  font-size: 2.5rem;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.1); }
}

.countdown-text {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.countdown-title {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--text-main);
}

.countdown-subtitle {
  font-size: 0.875rem;
  color: #6B7280;
}

.countdown-right {
  flex: 1;
  display: flex;
  justify-content: flex-end;
}

.timer-grid {
  display: flex;
  align-items: center;
  gap: 12px;
}

.timer-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 60px;
  padding: 12px 16px;
  background: linear-gradient(135deg, #FFF1F2 0%, #FFE4E6 100%);
  border-radius: 12px;
  border: 1px solid rgba(225, 29, 72, 0.1);
}

.timer-value {
  font-size: 2rem;
  font-weight: 700;
  color: var(--primary);
  line-height: 1.2;
  font-variant-numeric: tabular-nums;
  margin-bottom: 4px;
}

.timer-label {
  font-size: 12px;
  color: #6B7280;
  font-weight: 500;
}

.timer-separator {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--primary);
  padding: 0 4px;
}

@media (max-width: 768px) {
  .countdown-card {
    flex-direction: column;
    gap: 24px;
    padding: 24px;
  }

  .countdown-left {
    width: 100%;
    justify-content: center;
  }

  .countdown-right {
    width: 100%;
    justify-content: center;
  }

  .timer-grid {
    flex-wrap: wrap;
    justify-content: center;
  }
}

/* Brands Wall - Logo墙随机展示 */
.brands-wall {
  background: var(--bg-card);
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  border: 1px solid var(--border);
  margin-bottom: var(--spacing-xl);
}

.brands-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
}

.brands-header h3 {
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--text-main);
  margin: 0;
}

.brands-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 20px;
}

.brand-logo-card {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  transition: all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
  border: 1px solid var(--border);
  cursor: pointer;
  display: flex;
  flex-direction: column;
}

.brand-logo-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.12);
  border-color: var(--primary);
}

.logo-wrapper {
  height: 160px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}

.logo-background {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  z-index: 0;
}

.logo-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
  opacity: 0.6;
  transition: opacity 0.3s;
}

.brand-logo-card:hover .logo-overlay {
  opacity: 0.4;
}

.brand-logo {
  font-size: 5rem;
  z-index: 2;
  filter: drop-shadow(0 4px 12px rgba(0,0,0,0.2));
  transition: transform 0.3s;
  position: relative;
}

.brand-logo-card:hover .brand-logo {
  transform: scale(1.15) rotate(8deg);
}

.logo-badge {
  position: absolute;
  top: 12px;
  right: 12px;
  background: rgba(255, 255, 255, 0.95);
  color: var(--primary);
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 13px;
  font-weight: 700;
  backdrop-filter: blur(10px);
  box-shadow: 0 2px 8px rgba(0,0,0,0.15);
  border: 1px solid rgba(225, 29, 72, 0.2);
}

.logo-info {
  padding: 16px;
  border-top: 1px solid #F3F4F6;
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.logo-info h4 {
  font-size: 1rem;
  font-weight: 600;
  color: var(--text-main);
  margin: 0;
}

.logo-desc {
  font-size: 0.75rem;
  color: #9CA3AF;
  margin: 0;
  line-height: 1.4;
}

.logo-stats {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  margin-top: auto;
  padding-top: 12px;
  border-top: 1px solid #F3F4F6;
}

.stat-badge {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 4px 10px;
  background: #F9FAFB;
  border-radius: 12px;
  font-size: 11px;
  font-weight: 600;
  color: #6B7280;
  border: 1px solid #E5E7EB;
}

.stat-badge.trend-up {
  background: #ECFDF5;
  color: #10B981;
  border-color: #A7F3D0;
}

.stat-badge.trend-down {
  background: #FEF2F2;
  color: #EF4444;
  border-color: #FECACA;
}

.stat-icon {
  font-size: 12px;
}

.stat-text {
  font-size: 11px;
}

/* 竞品数据监控 - 卡片式美化 */
.data-table-section {
  background: var(--bg-card);
  padding: 24px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  border: 1px solid var(--border);
}

.table-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
  flex-wrap: wrap;
  gap: 16px;
}

.table-header h3 {
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--text-main);
  margin: 0;
}

.table-search {
  display: flex;
  align-items: center;
}

/* 卡片式布局 */
.data-cards {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.data-card {
  background: white;
  border-radius: 12px;
  padding: 20px;
  display: flex;
  align-items: center;
  gap: 20px;
  border: 1px solid var(--border);
  transition: all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
  cursor: pointer;
}

.data-card:hover {
  transform: translateX(4px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  border-color: var(--primary);
}

.data-card.even-row {
  background: #FAFAFA;
}

.card-rank {
  flex-shrink: 0;
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #FFF1F2 0%, #FFE4E6 100%);
  border-radius: 12px;
  border: 2px solid rgba(225, 29, 72, 0.1);
}

.rank-number {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--primary);
}

.card-content {
  flex: 1;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
}

.card-main {
  flex: 1;
}

.brand-name {
  font-size: 1.125rem;
  font-weight: 600;
  color: var(--text-main);
  margin: 0 0 12px 0;
}

.card-meta {
  display: flex;
  gap: 24px;
  flex-wrap: wrap;
}

.meta-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.meta-label {
  font-size: 12px;
  color: #9CA3AF;
  font-weight: 500;
}

.meta-value {
  font-size: 14px;
  font-weight: 600;
  color: var(--text-main);
}

.meta-value.growth-up {
  color: #10B981;
}

.meta-value.growth-down {
  color: #EF4444;
}

.card-action {
  flex-shrink: 0;
}

.load-more-container {
  margin-top: 16px;
  text-align: center;
}

.empty-result {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 48px 24px;
  background: white;
  border-radius: 12px;
  border: 1px dashed var(--border);
}

.empty-icon {
  font-size: 3rem;
  margin-bottom: 16px;
  opacity: 0.6;
}

.empty-text {
  font-size: 1rem;
  font-weight: 600;
  color: var(--text-main);
  margin: 0 0 8px 0;
}

.empty-hint {
  font-size: 0.875rem;
  color: #9CA3AF;
  margin: 0;
}

/* Back To Top */
.back-to-top {
  position: fixed;
  bottom: 32px;
  right: 32px;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: var(--primary);
  color: white;
  border: none;
  cursor: pointer;
  box-shadow: var(--shadow-lg);
  opacity: 0;
  transition: opacity 0.3s;
  pointer-events: none;
  display: flex;
  align-items: center;
  justify-content: center;
}
.back-to-top.show {
  opacity: 1;
  pointer-events: auto;
}

.back-to-top:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 20px -4px rgba(225, 29, 72, 0.4);
}

/* Modal Detail Content Styles */
.modal-detail-content {
  display: flex;
  flex-direction: column;
  gap: 0;
}

.detail-section {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.detail-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 0;
  border-bottom: 1px solid #F3F4F6;
}

.detail-item:last-child {
  border-bottom: none;
}

.detail-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: #6B7280;
  font-weight: 500;
}

.label-icon {
  font-size: 18px;
}

.detail-value {
  font-size: 15px;
  font-weight: 600;
  color: var(--text-main);
}

.detail-value.highlight {
  color: var(--primary);
  font-size: 16px;
}

.detail-value.growth-up {
  color: #10B981;
  font-size: 16px;
}

.detail-value.growth-down {
  color: #EF4444;
  font-size: 16px;
}

.detail-divider {
  height: 1px;
  background: linear-gradient(90deg, transparent 0%, #E5E7EB 50%, transparent 100%);
  margin: 24px 0;
}

.section-title {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 16px;
  font-weight: 600;
  color: var(--text-main);
  margin-bottom: 16px;
}

.title-icon {
  font-size: 20px;
}

.analysis-content {
  background: linear-gradient(135deg, #F9FAFB 0%, #FFFFFF 100%);
  border-radius: 12px;
  padding: 20px;
  border-left: 4px solid var(--primary);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
}

.analysis-content p {
  margin: 0 0 12px 0;
  line-height: 1.7;
  font-size: 14px;
  color: #374151;
}

.analysis-content p:last-child {
  margin-bottom: 0;
}

.text-success {
  color: #10B981;
  font-weight: 600;
}

.text-warning {
  color: #F59E0B;
  font-weight: 600;
}

.tip-text {
  margin-top: 12px;
  padding: 12px 16px;
  background: white;
  border-radius: 8px;
  font-size: 13px;
  color: #6B7280;
  border: 1px solid #E5E7EB;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
}
</style>
