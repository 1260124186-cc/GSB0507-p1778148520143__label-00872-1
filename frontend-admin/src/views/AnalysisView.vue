<template>
  <div class="analysis-container container">
    <!-- 竞品深度分析模块 - 包含AI报告 -->
    <div class="analysis-header-card">
      <div class="header-top">
        <div class="header-title-section">
      <h2>竞品深度分析</h2>
          <p class="header-subtitle">基于AI智能分析引擎，深度挖掘市场数据价值</p>
        </div>
      <BaseButton
          variant="primary"
        @click="generateAIReport"
        :loading="isGenerating"
      >
        <template #default>
          <span v-if="!isGenerating">✨ 生成 AI 洞察报告</span>
          <span v-else>AI 正在思考中...</span>
        </template>
      </BaseButton>
    </div>

      <!-- AI报告卡片 - 整合在header模块内 -->
      <transition name="fade">
        <div v-if="aiReport" class="ai-report-section">
      <div class="report-header">
            <div class="report-icon-wrapper">
              <BaseIcon name="search" size="24" />
            </div>
            <div class="report-title-section">
        <h3>AI 市场洞察助手</h3>
              <span class="report-badge">智能分析</span>
            </div>
      </div>
      <div class="report-content">
            <p>{{ aiReport }}</p>
          </div>
          <div class="report-footer">
            <span class="report-time">生成时间: {{ reportTime }}</span>
            <span class="report-tips">💡 基于最新市场数据生成</span>
          </div>
        </div>
      </transition>
    </div>

    <!-- 数据统计卡片 -->
    <div class="stats-grid">
      <div class="stat-card">
        <div class="stat-icon" style="background: linear-gradient(135deg, #FFF1F2 0%, #FFE4E6 100%);">
          <span>📊</span>
        </div>
        <div class="stat-content">
          <div class="stat-value">156</div>
          <div class="stat-label">监控品牌数</div>
        </div>
        <div class="stat-trend trend-up">
          <span>+12</span>
          <span>本月新增</span>
        </div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background: linear-gradient(135deg, #E0F2FE 0%, #BAE6FD 100%);">
          <span>📈</span>
        </div>
        <div class="stat-content">
          <div class="stat-value">89.2%</div>
          <div class="stat-label">数据准确率</div>
        </div>
        <div class="stat-trend trend-up">
          <span>+2.3%</span>
          <span>较上月</span>
        </div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background: linear-gradient(135deg, #FEF3C7 0%, #FDE68A 100%);">
          <span>💡</span>
        </div>
        <div class="stat-content">
          <div class="stat-value">324</div>
          <div class="stat-label">分析报告</div>
        </div>
        <div class="stat-trend trend-up">
          <span>+28</span>
          <span>本周生成</span>
        </div>
      </div>
      <div class="stat-card">
        <div class="stat-icon" style="background: linear-gradient(135deg, #ECFDF5 0%, #D1FAE5 100%);">
          <span>⭐</span>
        </div>
        <div class="stat-content">
          <div class="stat-value">4.8</div>
          <div class="stat-label">用户满意度</div>
        </div>
        <div class="stat-trend trend-up">
          <span>+0.3</span>
          <span>持续提升</span>
        </div>
      </div>
    </div>

    <div class="grid-layout">
      <!-- 图表分析区域 -->
      <div class="chart-section">
        <div class="section-header">
          <h3>数据可视化分析</h3>
          <span class="section-badge">实时更新</span>
        </div>

        <SimpleChart
          title="品牌市场占有率 (2024 Q1)"
          :data="marketShareData"
          color="#FB7185"
          :description="'基于Q1季度销售数据统计，涵盖156个主流美妆品牌'"
        />

        <SimpleChart
          title="用户满意度调查"
          :data="satisfactionData"
          color="#34D399"
          :description="'基于10,000+用户反馈数据，综合评估品牌各项指标'"
        />

        <div class="trend-card">
          <div class="trend-header">
            <h4>📊 市场趋势预测</h4>
            <span class="trend-period">未来3个月</span>
          </div>
          <div class="trend-content">
            <div class="trend-item">
              <div class="trend-label">国货品牌</div>
              <div class="trend-bar">
                <div class="trend-fill" style="width: 75%; background: linear-gradient(90deg, #10B981 0%, #34D399 100%);"></div>
              </div>
              <div class="trend-value">+15%</div>
            </div>
            <div class="trend-item">
              <div class="trend-label">国际大牌</div>
              <div class="trend-bar">
                <div class="trend-fill" style="width: 45%; background: linear-gradient(90deg, #3B82F6 0%, #60A5FA 100%);"></div>
              </div>
              <div class="trend-value">+8%</div>
            </div>
            <div class="trend-item">
              <div class="trend-label">小众品牌</div>
              <div class="trend-bar">
                <div class="trend-fill" style="width: 30%; background: linear-gradient(90deg, #8B5CF6 0%, #A78BFA 100%);"></div>
              </div>
              <div class="trend-value">+5%</div>
            </div>
          </div>
        </div>
      </div>

      <!-- 交互分析区域 -->
      <div class="interaction-section">
        <div class="section-header">
          <h3>分析师工作台</h3>
          <span class="section-badge">协作分析</span>
        </div>

        <!-- 子父组件通信 -->
        <CommentBox @submit-comment="addComment" />

        <div class="comments-list">
          <div class="list-header">
            <h4>分析记录</h4>
            <span class="comment-count">{{ comments.length }} 条</span>
          </div>
          <div class="comments-scroll-container" :class="{ 'has-scroll': comments.length > 3 }">
            <div v-if="comments.length === 0" class="empty-state">
              <div class="empty-icon">📝</div>
              <p>暂无分析记录</p>
              <p class="empty-hint">开始您的第一条分析吧</p>
            </div>
            <div v-for="(c, i) in comments" :key="i" class="comment-item">
              <div class="comment-avatar">{{ c.author || 'A' }}</div>
              <div class="comment-text">
                <div class="comment-header">
                  <span class="comment-author">分析师</span>
                  <span class="time">{{ c.time }}</span>
                </div>
                <p>{{ c.text }}</p>
              </div>
            </div>
          </div>
        </div>

        <!-- 快速分析工具 -->
        <div class="quick-tools">
          <h4>快速分析</h4>
          <div class="tools-grid">
            <div class="tool-item" @click="quickAnalysis('trend')">
              <span class="tool-icon">📈</span>
              <span class="tool-label">趋势分析</span>
            </div>
            <div class="tool-item" @click="quickAnalysis('compare')">
              <span class="tool-icon">⚖️</span>
              <span class="tool-label">对比分析</span>
            </div>
            <div class="tool-item" @click="quickAnalysis('predict')">
              <span class="tool-icon">🔮</span>
              <span class="tool-label">预测分析</span>
            </div>
            <div class="tool-item" @click="quickAnalysis('export')">
              <span class="tool-icon">📥</span>
              <span class="tool-label">导出报告</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 功能开发中提示Modal -->
    <Modal v-model="showDevModal" :title="devModalTitle">
      <div class="dev-modal-content">
        <div class="dev-icon">🚧</div>
        <p>{{ devModalMessage }}</p>
      </div>
      <template #footer>
        <BaseButton variant="primary" @click="showDevModal = false">我知道了</BaseButton>
      </template>
    </Modal>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import BaseButton from '../components/BaseButton.vue'
import BaseIcon from '../components/BaseIcon.vue'
import SimpleChart from '../components/SimpleChart.vue'
import CommentBox from '../components/CommentBox.vue'
import Modal from '../components/Modal.vue'

// Data for Charts
const marketShareData = [
  { label: '欧莱雅', value: 35 },
  { label: '雅诗兰黛', value: 28 },
  { label: '花西子', value: 20 },
  { label: '其他', value: 17 }
]

const satisfactionData = [
  { label: '产品质量', value: 92 },
  { label: '包装设计', value: 85 },
  { label: '物流服务', value: 78 },
  { label: '性价比', value: 88 }
]

// Comment Logic
const comments = ref([
  { text: '欧莱雅的市场策略非常激进，值得关注。', time: '2024-06-12 10:00' }
])

const addComment = (text) => {
  comments.value.unshift({
    text,
    time: new Date().toLocaleString(),
    author: 'A'
  })
}

const reportTime = ref('')

const showDevModal = ref(false)
const devModalTitle = ref('')
const devModalMessage = ref('')

const quickAnalysis = (type) => {
  const messages = {
    trend: { title: '趋势分析', message: '趋势分析功能正在开发中，敬请期待！' },
    compare: { title: '对比分析', message: '对比分析功能正在开发中，敬请期待！' },
    predict: { title: '预测分析', message: '预测分析功能正在开发中，敬请期待！' },
    export: { title: '导出报告', message: '导出报告功能正在开发中，敬请期待！' }
  }

  const msg = messages[type] || { title: '功能开发中', message: '该功能正在开发中，敬请期待！' }
  devModalTitle.value = msg.title
  devModalMessage.value = msg.message
  showDevModal.value = true
}

// AI Innovation Logic
const isGenerating = ref(false)
const aiReport = ref('')
const isTyping = ref(false)

const generateAIReport = () => {
  if (isGenerating.value) return
  isGenerating.value = true
  aiReport.value = ''
  reportTime.value = ''

  // Simulate AI Response
  const fullText = "根据最新的市场数据显示，国货美妆品牌在 Z 世代群体中的渗透率提升了 15%。建议品牌方在下一季度重点布局短视频营销，并结合国潮元素进行产品包装升级。同时，需警惕国际大牌在高端护肤线的降价打击。预计未来3个月，国货品牌市场份额将继续增长，建议重点关注花西子、完美日记等头部品牌的营销策略变化。"

  setTimeout(() => {
    isTyping.value = true
    reportTime.value = new Date().toLocaleString()
    let i = 0
    const typeInterval = setInterval(() => {
      aiReport.value += fullText.charAt(i)
      i++
      if (i >= fullText.length) {
        clearInterval(typeInterval)
        isGenerating.value = false
        isTyping.value = false
      }
    }, 50)
  }, 1500)
}
</script>

<style scoped>
.analysis-container {
  padding-bottom: 40px;
  min-height: calc(100vh - 200px);
}

/* 竞品深度分析模块 - 包含AI报告 */
.analysis-header-card {
  background: var(--bg-card);
  border-radius: 16px;
  padding: 32px;
  margin-bottom: 32px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.06);
  border: 1px solid var(--border);
}

.header-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 24px;
}

.header-title-section h2 {
  margin: 0 0 8px 0;
  font-size: 1.75rem;
  font-weight: 700;
  color: var(--text-main);
  background: linear-gradient(135deg, #E11D48 0%, #FB7185 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.header-subtitle {
  margin: 0;
  font-size: 14px;
  color: #6B7280;
  line-height: 1.5;
}

/* AI报告区域 */
.ai-report-section {
  margin-top: 24px;
  padding-top: 24px;
  border-top: 2px solid #F3F4F6;
}

.report-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}

.report-icon-wrapper {
  width: 48px;
  height: 48px;
  background: linear-gradient(135deg, #FFF1F2 0%, #FFE4E6 100%);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--primary);
  border: 2px solid rgba(225, 29, 72, 0.1);
}

.report-title-section {
  flex: 1;
  display: flex;
  align-items: center;
  gap: 12px;
}

.report-title-section h3 {
  margin: 0;
  font-size: 1.125rem;
  font-weight: 600;
  color: var(--text-main);
}

.report-badge {
  padding: 4px 10px;
  background: rgba(225, 29, 72, 0.1);
  color: var(--primary);
  border-radius: 12px;
  font-size: 11px;
  font-weight: 600;
}

.report-content {
  background: linear-gradient(135deg, #FAFAFA 0%, #FFFFFF 100%);
  border-radius: 12px;
  padding: 20px;
  border-left: 4px solid var(--primary);
  margin-bottom: 16px;
  min-height: 80px;
}

.report-content p {
  margin: 0;
  line-height: 1.8;
  color: var(--text-main);
  font-size: 14px;
}

.report-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 12px;
  color: #9CA3AF;
}

.report-tips {
  display: flex;
  align-items: center;
  gap: 4px;
}

/* 数据统计卡片 */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
  margin-bottom: 32px;
}

.stat-card {
  background: var(--bg-card);
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.06);
  border: 1px solid var(--border);
  display: flex;
  align-items: center;
  gap: 16px;
  transition: all 0.3s;
  position: relative;
  overflow: hidden;
}

.stat-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 4px;
  height: 100%;
  background: var(--primary);
  opacity: 0;
  transition: opacity 0.3s;
}

.stat-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.1);
  border-color: var(--primary);
}

.stat-card:hover::before {
  opacity: 1;
}

.stat-icon {
  width: 56px;
  height: 56px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28px;
  flex-shrink: 0;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.stat-content {
  flex: 1;
}

.stat-value {
  font-size: 1.75rem;
  font-weight: 700;
  color: var(--text-main);
  line-height: 1.2;
  margin-bottom: 4px;
}

.stat-label {
  font-size: 13px;
  color: #6B7280;
  font-weight: 500;
}

.stat-trend {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 2px;
  font-size: 12px;
}

.stat-trend.trend-up span:first-child {
  color: #10B981;
  font-weight: 600;
}

.stat-trend span:last-child {
  color: #9CA3AF;
  font-size: 11px;
}

/* 区域标题 */
.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 12px;
  border-bottom: 2px solid #F3F4F6;
}

.section-header h3 {
  margin: 0;
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--text-main);
}

.section-badge {
  padding: 4px 12px;
  background: rgba(225, 29, 72, 0.1);
  color: var(--primary);
  border-radius: 12px;
  font-size: 11px;
  font-weight: 600;
}

.grid-layout {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 24px;
  align-items: start;
}

@media (max-width: 1024px) {
  .grid-layout {
    grid-template-columns: 1fr;
  }
}

.chart-section {
  display: flex;
  flex-direction: column;
  gap: 24px;
  background: linear-gradient(135deg, #FAFBFC 0%, #FFFFFF 100%);
  padding: 24px;
  border-radius: 16px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
  border: 1px solid #E5E7EB;
  align-self: start;
  height: fit-content;
}

/* 趋势预测卡片 */
.trend-card {
  background: var(--bg-card);
  padding: 24px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  border: 1px solid var(--border);
}

.trend-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 12px;
  border-bottom: 1px solid #F3F4F6;
}

.trend-header h4 {
  margin: 0;
  font-size: 1rem;
  font-weight: 600;
  color: var(--text-main);
}

.trend-period {
  font-size: 12px;
  color: #9CA3AF;
  padding: 4px 10px;
  background: #F9FAFB;
  border-radius: 12px;
}

.trend-content {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.trend-item {
  display: flex;
  align-items: center;
  gap: 12px;
}

.trend-label {
  width: 100px;
  font-size: 13px;
  color: var(--text-main);
  font-weight: 500;
  flex-shrink: 0;
}

.trend-bar {
  flex: 1;
  height: 12px;
  background: #F3F4F6;
  border-radius: 6px;
  overflow: hidden;
}

.trend-fill {
  height: 100%;
  border-radius: 6px;
  transition: width 1s ease-out;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.trend-value {
  width: 50px;
  text-align: right;
  font-size: 13px;
  font-weight: 600;
  color: var(--text-main);
  flex-shrink: 0;
}

.ai-report-card {
  background: linear-gradient(135deg, #FFF1F2 0%, #FFFFFF 100%);
  border: 1px solid #FECDD3;
  padding: 24px;
  border-radius: 12px;
  margin-bottom: 24px;
  box-shadow: 0 4px 12px rgba(225, 29, 72, 0.1);
  animation: fadeIn 0.5s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.report-header {
  display: flex;
  align-items: center;
  gap: 10px;
  color: var(--primary);
  margin-bottom: 16px;
}

.report-header h3 {
  margin: 0;
  font-size: 1.125rem;
  font-weight: 600;
}

.report-content {
  line-height: 1.8;
  color: var(--text-main);
  min-height: 60px;
  font-size: 14px;
}

.cursor {
  display: inline-block;
  width: 2px;
  height: 16px;
  background-color: var(--primary);
  margin-left: 2px;
  vertical-align: middle;
  animation: blink 1s infinite;
}

@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}

.interaction-section {
  display: flex;
  flex-direction: column;
  gap: 24px;
  background: linear-gradient(135deg, #FFF9F9 0%, #FFFFFF 100%);
  padding: 24px;
  border-radius: 16px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
  border: 1px solid #FECDD3;
  align-self: start;
}

.interaction-section::-webkit-scrollbar {
  width: 6px;
}

.interaction-section::-webkit-scrollbar-track {
  background: #F9FAFB;
  border-radius: 3px;
}

.interaction-section::-webkit-scrollbar-thumb {
  background: #D1D5DB;
  border-radius: 3px;
}

.interaction-section::-webkit-scrollbar-thumb:hover {
  background: #9CA3AF;
}

.comments-list {
  background: var(--bg-card);
  padding: 24px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  border: 1px solid var(--border);
  display: flex;
  flex-direction: column;
}

.list-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  padding-bottom: 12px;
  border-bottom: 1px solid #F3F4F6;
  flex-shrink: 0;
}

.comments-scroll-container {
  flex: 1;
  overflow-y: visible;
  overflow-x: hidden;
  padding-right: 8px;
  margin-right: -8px;
  min-height: 0;
}

.comments-scroll-container.has-scroll {
  overflow-y: scroll;
  max-height: 280px;
}

.comments-scroll-container::-webkit-scrollbar {
  width: 6px;
}

.comments-scroll-container::-webkit-scrollbar-track {
  background: #F9FAFB;
  border-radius: 3px;
}

.comments-scroll-container::-webkit-scrollbar-thumb {
  background: #D1D5DB;
  border-radius: 3px;
  transition: background 0.2s;
}

.comments-scroll-container::-webkit-scrollbar-thumb:hover {
  background: #9CA3AF;
}

.list-header h4 {
  margin: 0;
  font-size: 1rem;
  font-weight: 600;
  color: var(--text-main);
}

.comment-count {
  font-size: 12px;
  color: #9CA3AF;
  padding: 4px 10px;
  background: #F9FAFB;
  border-radius: 12px;
}

.empty-state {
  text-align: center;
  padding: 60px 20px;
  color: var(--text-light);
}

.empty-icon {
  font-size: 3rem;
  margin-bottom: 12px;
  opacity: 0.5;
}

.empty-state p {
  margin: 8px 0;
  font-size: 14px;
}

.empty-hint {
  font-size: 12px !important;
  color: #9CA3AF !important;
}

.comment-item {
  display: flex;
  gap: 12px;
  padding: 16px;
  border-radius: 12px;
  margin-bottom: 12px;
  background: #FAFAFA;
  border: 1px solid #F3F4F6;
  transition: all 0.2s;
  flex-shrink: 0;
  word-wrap: break-word;
  overflow-wrap: break-word;
}

.comment-item:hover {
  background: white;
  border-color: var(--primary);
  box-shadow: 0 2px 8px rgba(225, 29, 72, 0.1);
}

.comment-item:last-child {
  margin-bottom: 0;
}

.comment-avatar {
  width: 40px;
  height: 40px;
  background: linear-gradient(135deg, #FFF1F2 0%, #FFE4E6 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--primary);
  font-weight: 700;
  font-size: 16px;
  flex-shrink: 0;
  border: 2px solid rgba(225, 29, 72, 0.15);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.comment-text {
  flex: 1;
  min-width: 0;
  overflow: hidden;
}

.comment-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
  flex-wrap: wrap;
  gap: 8px;
}

.comment-author {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-main);
}

.time {
  font-size: 11px;
  color: #9CA3AF;
}

.comment-text p {
  margin: 0;
  font-size: 14px;
  color: var(--text-main);
  line-height: 1.6;
  word-wrap: break-word;
  overflow-wrap: break-word;
  white-space: pre-wrap;
}

/* 快速分析工具 */
.quick-tools {
  background: var(--bg-card);
  padding: 24px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  border: 1px solid var(--border);
}

.quick-tools h4 {
  margin: 0 0 16px 0;
  font-size: 1rem;
  font-weight: 600;
  color: var(--text-main);
}

.tools-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
}

.tool-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  padding: 16px;
  background: #FAFAFA;
  border-radius: 12px;
  border: 1px solid #F3F4F6;
  cursor: pointer;
  transition: all 0.2s;
}

.tool-item:hover {
  background: linear-gradient(135deg, #FFF1F2 0%, #FFFFFF 100%);
  border-color: var(--primary);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(225, 29, 72, 0.1);
}

.tool-icon {
  font-size: 24px;
}

.tool-label {
  font-size: 12px;
  color: var(--text-main);
  font-weight: 500;
}

/* 功能开发中Modal样式 */
.dev-modal-content {
  text-align: center;
  padding: 20px 0;
}

.dev-icon {
  font-size: 4rem;
  margin-bottom: 16px;
  animation: bounce 2s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}

.dev-modal-content p {
  margin: 0;
  font-size: 15px;
  color: var(--text-main);
  line-height: 1.6;
}

/* 动画 */
.fade-enter-active,
.fade-leave-active {
  transition: all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1);
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
