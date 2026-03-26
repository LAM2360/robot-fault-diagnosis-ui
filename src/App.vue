<script setup lang="ts">
import { ref, reactive, onMounted, nextTick, computed } from 'vue'
import { DataSet, Network } from 'vis-network/standalone'
import * as echarts from 'echarts'
import {
  ChatDotRound,
  Delete,
  Search,
  Star,
  StarFilled,
  FullScreen,
  Refresh,
  QuestionFilled,
  ArrowRight,
  Check,
  Loading,
  CopyDocument,
  RefreshRight,
  Document,
  Monitor,
  Connection,
  Cpu,
  Setting,
  ArrowDown,
  CircleCheck,
  Warning,
  ZoomIn,
  ZoomOut,
  Rank,
  Close,
  Plus,
  User
} from '@element-plus/icons-vue'
import { ElMessage, ElMessageBox } from 'element-plus'

// ============================================
// 类型定义
// ============================================
interface HistoryItem {
  id: string
  title: string
  time: string
  status: 'completed' | 'processing' | 'error'
  isFavorite: boolean
  messages: Message[]
}

interface Message {
  id: string
  type: 'user' | 'system' | 'result' | 'process'
  content: string
  timestamp: string
  processSteps?: ProcessStep[]
  diagnosisResult?: DiagnosisResult
}

interface ProcessStep {
  name: string
  status: 'pending' | 'running' | 'completed' | 'error'
  description: string
  time?: string
}

interface DiagnosisResult {
  faultLocation: string
  faultCause: string
  maintenanceSteps: string[]
  suggestions: string[]
  confidence: number
  reasoningPath: string[]
  processingTime: string
}

interface KnowledgeNode {
  id: string
  label: string
  group: string
  title?: string
}

interface KnowledgeEdge {
  from: string
  to: string
  label?: string
}

interface RetrievalResult {
  id: string
  source: string
  similarity: number
  content: string
  timestamp: string
}

// ============================================
// 状态管理
// ============================================

// 侧边栏折叠状态
const leftCollapsed = ref(false)
const rightCollapsed = ref(false)

// 当前选中的历史对话
const currentChatId = ref<string>('')

// 搜索历史关键词
const historySearch = ref('')

// 输入的问题
const inputQuestion = ref('六轴工业机器人关节2位置偏差过大，重复定位精度下降')

// 是否正在诊断
const isDiagnosing = ref(false)

// 诊断进度
const diagnosisProgress = ref(0)

// 当前模型
const currentModel = ref('Deepseek-v2')
const modelOptions = [
  { label: 'Deepseek-v2', value: 'Deepseek-v2', desc: '最强推理能力' },
  { label: 'GPT-3.5', value: 'gpt-3.5', desc: '快速响应' },
  { label: 'Claude-3', value: 'claude-3', desc: '长文本处理' }
]

// 嵌入模型
const embedModel = ref('text-embedding-3')
const embedOptions = [
  { label: 'BGE-base-zh', value: 'text-embedding-3', desc: '最新版本' },
  { label: 'BGE-base-zh', value: 'text-embedding-2', desc: '稳定版本' }
]

// 系统状态
const systemStatus = reactive({
  online: true,
  knowledgeBase: true,
  multiAgent: true
})

// 历史对话列表
const historyList = ref<HistoryItem[]>([
  {
    id: '1',
    title: '关节2位置偏差故障诊断',
    time: '2024-01-15 14:30',
    status: 'completed',
    isFavorite: true,
    messages: []
  },
  {
    id: '2',
    title: '伺服电机过热问题分析',
    time: '2024-01-15 10:25',
    status: 'completed',
    isFavorite: false,
    messages: []
  },
  {
    id: '3',
    title: '末端执行器定位异常',
    time: '2024-01-14 16:45',
    status: 'completed',
    isFavorite: false,
    messages: []
  },
  {
    id: '4',
    title: '控制系统通信中断',
    time: '2024-01-14 09:20',
    status: 'error',
    isFavorite: false,
    messages: []
  }
])

// 消息列表
const messageList = ref<Message[]>([
  {
    id: '1',
    type: 'user',
    content: '六轴工业机器人关节2位置偏差过大，重复定位精度下降',
    timestamp: '14:30:25'
  },
  {
    id: '2',
    type: 'process',
    content: '多智能体协同诊断中...',
    timestamp: '14:30:26',
    processSteps: [
      { name: '问题解析', status: 'completed', description: '提取关键故障特征', time: '0.8s' },
      { name: '子问题拆分', status: 'completed', description: '分解为3个子问题', time: '1.2s' },
      { name: '查询优化', status: 'completed', description: '生成优化查询语句', time: '0.5s' },
      { name: '知识检索', status: 'completed', description: '检索知识库与图谱', time: '2.3s' },
      { name: '故障推理', status: 'completed', description: '多智能体协同推理', time: '3.5s' },
      { name: '诊断生成', status: 'completed', description: '生成诊断报告', time: '1.0s' }
    ]
  },
  {
    id: '3',
    type: 'result',
    content: '诊断完成',
    timestamp: '14:30:35',
    diagnosisResult: {
      faultLocation: '关节2伺服电机编码器',
      faultCause: '编码器信号干扰导致位置反馈异常，可能原因：1)编码器线缆屏蔽不良 2)接地不良 3)编码器本身老化',
      maintenanceSteps: [
        '检查编码器线缆连接状态，确认无松动',
        '测量编码器信号电压，正常范围4.5-5.5V',
        '检查屏蔽层接地，确保单端接地',
        '使用示波器检测信号波形，排查干扰源',
        '如上述正常，更换编码器并重新校准'
      ],
      suggestions: [
        '建议定期清洁编码器，防止油污积累',
        '优化线缆布线，远离强电磁干扰源',
        '建立预防性维护计划，每3个月检查一次'
      ],
      confidence: 92.5,
      reasoningPath: [
        '问题特征分析 → 位置偏差+精度下降',
        '关联知识检索 → 编码器故障模式匹配',
        '多智能体验证 → 电气/机械/软件排查',
        '根因定位 → 编码器信号干扰'
      ],
      processingTime: '9.3s'
    }
  }
])

// 快速模板
const quickTemplates = [
  '机器人运动轨迹偏差',
  '伺服电机异常振动',
  '末端执行器力控失效',
  '控制系统报警E-205',
  '重复定位精度超差'
]

// 检索结果
const retrievalResults = ref<RetrievalResult[]>([
  {
    id: '1',
    source: '机器人故障案例库V2.3',
    similarity: 0.94,
    content: '关节编码器故障表现为位置偏差和重复定位精度下降，常见于编码器线缆老化或屏蔽不良...',
    timestamp: '14:30:28'
  },
  {
    id: '2',
    source: '伺服系统维护手册',
    similarity: 0.89,
    content: '编码器信号干扰排查步骤：1)检查接地 2)测量信号电压 3)示波器检测波形...',
    timestamp: '14:30:29'
  },
  {
    id: '3',
    source: '工业机器人知识图谱',
    similarity: 0.85,
    content: '关节2故障模式：编码器故障(35%)、减速器磨损(28%)、电机老化(22%)...',
    timestamp: '14:30:30'
  }
])

// 知识库统计
const kbStats = reactive({
  entities: 12580,
  relations: 34200,
  documents: 5680,
  lastUpdate: '2024-01-15 08:00'
})

// 知识图谱相关
const networkContainer = ref<HTMLElement | null>(null)
let network: Network | null = null

// 当前选中的节点
const selectedNode = ref<KnowledgeNode | null>(null)

// 图谱数据
const graphData = {
  nodes: new DataSet<KnowledgeNode>([
    { id: '1', label: '关节2', group: 'component', title: '六轴机器人第二关节' },
    { id: '2', label: '伺服电机', group: 'component', title: '关节驱动电机' },
    { id: '3', label: '编码器', group: 'component', title: '位置反馈装置' },
    { id: '4', label: '位置偏差', group: 'fault', title: '定位误差超限' },
    { id: '5', label: '重复精度下降', group: 'fault', title: '重复定位精度异常' },
    { id: '6', label: '信号干扰', group: 'cause', title: '电磁干扰导致' },
    { id: '7', label: '线缆老化', group: 'cause', title: '编码器线缆问题' },
    { id: '8', label: '接地不良', group: 'cause', title: '屏蔽层接地问题' },
    { id: '9', label: '更换编码器', group: 'solution', title: '维修方案' },
    { id: '10', label: '检查接地', group: 'solution', title: '排查步骤' },
    { id: '11', label: '减速器', group: 'component', title: '关节减速装置' },
    { id: '12', label: '驱动器', group: 'component', title: '伺服驱动器' }
  ]),
  edges: new DataSet<KnowledgeEdge>([
    { from: '1', to: '2', label: '包含' },
    { from: '1', to: '3', label: '包含' },
    { from: '1', to: '11', label: '包含' },
    { from: '2', to: '3', label: '连接' },
    { from: '2', to: '12', label: '驱动' },
    { from: '3', to: '4', label: '导致' },
    { from: '3', to: '5', label: '导致' },
    { from: '6', to: '3', label: '影响' },
    { from: '7', to: '6', label: '引起' },
    { from: '8', to: '6', label: '引起' },
    { from: '9', to: '3', label: '修复' },
    { from: '10', to: '8', label: '解决' },
    { from: '4', to: '9', label: '需要' },
    { from: '5', to: '9', label: '需要' }
  ])
}

// ============================================
// 计算属性
// ============================================
const filteredHistory = computed(() => {
  if (!historySearch.value) return historyList.value
  return historyList.value.filter(h =>
    h.title.toLowerCase().includes(historySearch.value.toLowerCase())
  )
})

// ============================================
// 方法
// ============================================

// 切换历史对话
const switchChat = (item: HistoryItem) => {
  currentChatId.value = item.id
  // 模拟加载历史消息
  ElMessage.success(`已加载对话: ${item.title}`)
}

// 收藏/取消收藏
const toggleFavorite = (item: HistoryItem, event: Event) => {
  event.stopPropagation()
  item.isFavorite = !item.isFavorite
  ElMessage.success(item.isFavorite ? '已收藏' : '已取消收藏')
}

// 删除历史记录
const deleteHistory = (item: HistoryItem, event: Event) => {
  event.stopPropagation()
  const index = historyList.value.findIndex(h => h.id === item.id)
  if (index > -1) {
    historyList.value.splice(index, 1)
    ElMessage.success('已删除')
  }
}

// 清空历史
const clearAllHistory = () => {
  ElMessageBox.confirm('确定要清空所有历史记录吗？', '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(() => {
    historyList.value = []
    ElMessage.success('已清空所有历史')
  })
}

// 新建对话
const newChat = () => {
  currentChatId.value = ''
  messageList.value = []
  inputQuestion.value = ''
  ElMessage.success('新建对话')
}

// 开始诊断
const startDiagnosis = async () => {
  if (!inputQuestion.value.trim()) {
    ElMessage.warning('请输入故障问题')
    return
  }

  isDiagnosing.value = true
  diagnosisProgress.value = 0

  // 添加用户消息
  const userMessage: Message = {
    id: Date.now().toString(),
    type: 'user',
    content: inputQuestion.value,
    timestamp: new Date().toLocaleTimeString()
  }
  messageList.value.push(userMessage)

  // 模拟诊断流程
  await simulateDiagnosis()
}

// 模拟诊断过程
const simulateDiagnosis = async () => {
  const steps = [
    { name: '问题解析', desc: '提取关键故障特征', progress: 15 },
    { name: '子问题拆分', desc: '分解为3个子问题', progress: 30 },
    { name: '查询优化', desc: '生成优化查询语句', progress: 45 },
    { name: '知识检索', desc: '检索知识库与图谱', progress: 60 },
    { name: '故障推理', desc: '多智能体协同推理', progress: 80 },
    { name: '诊断生成', desc: '生成诊断报告', progress: 100 }
  ]

  const processMessage: Message = {
    id: (Date.now() + 1).toString(),
    type: 'process',
    content: '多智能体协同诊断中...',
    timestamp: new Date().toLocaleTimeString(),
    processSteps: steps.map(s => ({
      name: s.name,
      status: 'pending',
      description: s.desc
    }))
  }
  messageList.value.push(processMessage)

  // 模拟每一步
  for (let i = 0; i < steps.length; i++) {
    await new Promise(resolve => setTimeout(resolve, 800))
    diagnosisProgress.value = steps[i].progress

    if (processMessage.processSteps) {
      processMessage.processSteps[i].status = 'completed'
      processMessage.processSteps[i].time = (Math.random() * 2 + 0.5).toFixed(1) + 's'
    }
  }

  // 添加诊断结果
  const resultMessage: Message = {
    id: (Date.now() + 2).toString(),
    type: 'result',
    content: '诊断完成',
    timestamp: new Date().toLocaleTimeString(),
    diagnosisResult: {
      faultLocation: '关节2伺服电机编码器',
      faultCause: '编码器信号干扰导致位置反馈异常，可能原因：1)编码器线缆屏蔽不良 2)接地不良 3)编码器本身老化',
      maintenanceSteps: [
        '检查编码器线缆连接状态，确认无松动',
        '测量编码器信号电压，正常范围4.5-5.5V',
        '检查屏蔽层接地，确保单端接地',
        '使用示波器检测信号波形，排查干扰源',
        '如上述正常，更换编码器并重新校准'
      ],
      suggestions: [
        '建议定期清洁编码器，防止油污积累',
        '优化线缆布线，远离强电磁干扰源',
        '建立预防性维护计划，每3个月检查一次'
      ],
      confidence: 92.5,
      reasoningPath: [
        '问题特征分析 → 位置偏差+精度下降',
        '关联知识检索 → 编码器故障模式匹配',
        '多智能体验证 → 电气/机械/软件排查',
        '根因定位 → 编码器信号干扰'
      ],
      processingTime: '9.3s'
    }
  }
  messageList.value.push(resultMessage)

  // 添加到历史
  const newHistory: HistoryItem = {
    id: Date.now().toString(),
    title: inputQuestion.value.slice(0, 20) + '...',
    time: new Date().toLocaleString(),
    status: 'completed',
    isFavorite: false,
    messages: [...messageList.value]
  }
  historyList.value.unshift(newHistory)

  isDiagnosing.value = false
  inputQuestion.value = ''

  // 高亮知识图谱相关节点
  highlightRelatedNodes()
}

// 停止诊断
const stopDiagnosis = () => {
  isDiagnosing.value = false
  ElMessage.info('已停止诊断')
}

// 使用模板
const useTemplate = (template: string) => {
  inputQuestion.value = template
}

// 复制诊断结果
const copyResult = (result: DiagnosisResult) => {
  const text = `
故障定位: ${result.faultLocation}
故障原因: ${result.faultCause}
维修步骤:
${result.maintenanceSteps.map((s, i) => `${i + 1}. ${s}`).join('\n')}
处理建议:
${result.suggestions.map((s, i) => `${i + 1}. ${s}`).join('\n')}
诊断可信度: ${result.confidence}%
  `.trim()

  navigator.clipboard.writeText(text)
  ElMessage.success('已复制到剪贴板')
}

// 重新生成
const regenerate = () => {
  // 移除最后一条结果，重新诊断
  messageList.value.pop()
  simulateDiagnosis()
}

// 初始化知识图谱
const initKnowledgeGraph = () => {
  if (!networkContainer.value) return

  const options = {
    nodes: {
      shape: 'dot',
      size: 20,
      font: {
        size: 14,
        color: '#2A2A2A'
      },
      borderWidth: 2,
      shadow: true
    },
    edges: {
      width: 2,
      color: { color: '#E5E5E5', highlight: '#00BFFF' },
      font: { size: 12, color: '#666' },
      smooth: { type: 'continuous' }
    },
    groups: {
      component: { color: { background: '#0F4C81', border: '#0A3A63' }, font: { color: '#fff' } },
      fault: { color: { background: '#FF6B6B', border: '#EE5A5A' }, font: { color: '#fff' } },
      cause: { color: { background: '#FFA502', border: '#E69500' }, font: { color: '#fff' } },
      solution: { color: { background: '#2ED573', border: '#26BF67' }, font: { color: '#fff' } }
    },
    physics: {
      forceAtlas2Based: {
        gravitationalConstant: -50,
        centralGravity: 0.01,
        springLength: 100,
        springConstant: 0.08
      },
      maxVelocity: 50,
      solver: 'forceAtlas2Based',
      timestep: 0.35,
      stabilization: { iterations: 150 }
    },
    interaction: {
      hover: true,
      tooltipDelay: 200,
      hideEdgesOnDrag: true
    }
  }

  network = new Network(networkContainer.value, graphData, options)

  // 点击节点事件
  network.on('click', (params) => {
    if (params.nodes.length > 0) {
      const nodeId = params.nodes[0]
      const node = graphData.nodes.get(nodeId)
      selectedNode.value = node || null
    } else {
      selectedNode.value = null
    }
  })
}

// 高亮相关节点
const highlightRelatedNodes = () => {
  if (!network) return
  // 模拟高亮与当前故障相关的节点
  const relatedNodes = ['3', '4', '5', '6', '7', '8']
  network.selectNodes(relatedNodes)
}

// 缩放图谱
const zoomIn = () => {
  if (!network) return
  const scale = network.getScale() + 0.2
  network.moveTo({ scale })
}

const zoomOut = () => {
  if (!network) return
  const scale = network.getScale() - 0.2
  network.moveTo({ scale })
}

const fitGraph = () => {
  if (!network) return
  network.fit()
}

// 全屏切换
const toggleFullscreen = () => {
  if (!document.fullscreenElement) {
    document.documentElement.requestFullscreen()
  } else {
    document.exitFullscreen()
  }
}

// 刷新页面
const refreshPage = () => {
  location.reload()
}

// 显示帮助
const showHelp = () => {
  ElMessageBox.alert(
    '工业机器人故障诊断系统使用帮助：\n\n1. 在输入框中描述机器人故障现象\n2. 点击"开始诊断"启动多智能体分析\n3. 查看中间区域的诊断过程和结果\n4. 右侧知识图谱展示关联知识\n5. 左侧可管理历史诊断记录',
    '使用帮助',
    { confirmButtonText: '知道了' }
  )
}

// 问题解析
const parseQuestion = () => {
  ElMessage.success('问题解析完成：已提取3个关键特征')
}

// 问题重写
const rewriteQuestion = () => {
  inputQuestion.value = '六轴工业机器人第二关节出现位置偏差，重复定位精度异常下降，疑似编码器或伺服系统故障'
  ElMessage.success('问题已优化重写')
}

// ============================================
// 生命周期
// ============================================
onMounted(() => {
  nextTick(() => {
    initKnowledgeGraph()
  })
})
</script>

<template>
  <div class="fault-diagnosis-system">
    <!-- 全局顶部模块 -->
    <header class="global-header">
      <div class="header-left">
        <div class="logo">
          <el-icon size="24" color="#00BFFF"><Cpu /></el-icon>
          <span class="logo-text">工业机器人故障诊断系统</span>
        </div>
      </div>

      <div class="header-center">
        <!-- 模型切换 -->
        <div class="model-selector">
          <el-dropdown>
            <el-button type="primary" class="model-btn">
              <el-icon><Connection /></el-icon>
              <span>{{ modelOptions.find(m => m.value === currentModel)?.label }}</span>
              <el-icon class="el-icon--right"><ArrowDown /></el-icon>
            </el-button>
            <template #dropdown>
              <el-dropdown-menu>
                <el-dropdown-item
                  v-for="model in modelOptions"
                  :key="model.value"
                  @click="currentModel = model.value"
                >
                  <div class="model-option">
                    <span class="model-name">{{ model.label }}</span>
                    <el-tag size="small" type="info">{{ model.desc }}</el-tag>
                  </div>
                </el-dropdown-item>
              </el-dropdown-menu>
            </template>
          </el-dropdown>

          <el-dropdown>
            <el-button class="model-btn">
              <el-icon><Document /></el-icon>
              <span>{{ embedOptions.find(m => m.value === embedModel)?.label }}</span>
              <el-icon class="el-icon--right"><ArrowDown /></el-icon>
            </el-button>
            <template #dropdown>
              <el-dropdown-menu>
                <el-dropdown-item
                  v-for="model in embedOptions"
                  :key="model.value"
                  @click="embedModel = model.value"
                >
                  <div class="model-option">
                    <span class="model-name">{{ model.label }}</span>
                    <el-tag size="small" type="info">{{ model.desc }}</el-tag>
                  </div>
                </el-dropdown-item>
              </el-dropdown-menu>
            </template>
          </el-dropdown>
        </div>
      </div>

      <div class="header-right">
        <!-- 系统状态 -->
        <div class="status-indicators">
          <div class="status-item" :class="{ active: systemStatus.online }">
            <el-icon><CircleCheck /></el-icon>
            <span>联网正常</span>
          </div>
          <div class="status-item" :class="{ active: systemStatus.knowledgeBase }">
            <el-icon><Document /></el-icon>
            <span>知识库已加载</span>
          </div>
          <div class="status-item" :class="{ active: systemStatus.multiAgent }">
            <el-icon><Cpu /></el-icon>
            <span>多智能体运行中</span>
          </div>
        </div>

        <!-- 页面操作 -->
        <div class="page-actions">
          <el-tooltip content="刷新">
            <el-button circle @click="refreshPage">
              <el-icon><Refresh /></el-icon>
            </el-button>
          </el-tooltip>
          <el-tooltip content="全屏">
            <el-button circle @click="toggleFullscreen">
              <el-icon><FullScreen /></el-icon>
            </el-button>
          </el-tooltip>
          <el-tooltip content="帮助">
            <el-button circle @click="showHelp">
              <el-icon><QuestionFilled /></el-icon>
            </el-button>
          </el-tooltip>
        </div>
      </div>
    </header>

    <!-- 主体内容区域 -->
    <div class="main-container">
      <!-- 左侧栏 - 历史对话 -->
      <aside class="sidebar-left" :class="{ collapsed: leftCollapsed }">
        <div class="sidebar-header">
          <div class="sidebar-title">
            <el-icon><ChatDotRound /></el-icon>
            <span v-show="!leftCollapsed">历史对话</span>
          </div>
          <el-button
            v-show="!leftCollapsed"
            type="primary"
            size="small"
            @click="newChat"
          >
            <el-icon><Plus /></el-icon>
            新建
          </el-button>
          <el-button
            v-show="leftCollapsed"
            circle
            size="small"
            @click="newChat"
          >
            <el-icon><Plus /></el-icon>
          </el-button>
        </div>

        <div v-show="!leftCollapsed" class="sidebar-content">
          <!-- 搜索框 -->
          <div class="history-search">
            <el-input
              v-model="historySearch"
              placeholder="搜索历史记录"
              clearable
              :prefix-icon="Search"
            />
          </div>

          <!-- 历史列表 -->
          <div class="history-list">
            <div
              v-for="item in filteredHistory"
              :key="item.id"
              class="history-item"
              :class="{ active: currentChatId === item.id }"
              @click="switchChat(item)"
            >
              <div class="history-icon">
                <el-icon v-if="item.status === 'completed'" color="#67C23A"><CircleCheck /></el-icon>
                <el-icon v-else-if="item.status === 'error'" color="#F56C6C"><Warning /></el-icon>
                <el-icon v-else><Loading /></el-icon>
              </div>
              <div class="history-info">
                <div class="history-title">{{ item.title }}</div>
                <div class="history-meta">
                  <span>{{ item.time }}</span>
                </div>
              </div>
              <div class="history-actions">
                <el-icon
                  class="favorite-icon"
                  :class="{ active: item.isFavorite }"
                  @click="toggleFavorite(item, $event)"
                >
                  <StarFilled v-if="item.isFavorite" />
                  <Star v-else />
                </el-icon>
                <el-icon class="delete-icon" @click="deleteHistory(item, $event)">
                  <Delete />
                </el-icon>
              </div>
            </div>
          </div>

          <!-- 清空按钮 -->
          <div class="history-footer">
            <el-button type="danger" link @click="clearAllHistory">
              <el-icon><Delete /></el-icon>
              清空全部
            </el-button>
          </div>
        </div>

        <!-- 折叠按钮 -->
        <div class="collapse-btn left" @click="leftCollapsed = !leftCollapsed">
          <el-icon><ArrowRight v-if="leftCollapsed" /><ArrowRight v-else style="transform: rotate(180deg)" /></el-icon>
        </div>
      </aside>

      <!-- 中间主内容区 -->
      <main class="main-content">
        <!-- 顶部功能区 -->
        <div class="content-header">
          <div class="dpo-planner">
            <div class="planner-title">
              <el-icon><Setting /></el-icon>
              <span>DPO 优化规划器</span>
            </div>
            <div class="planner-input">
              <el-input
                v-model="inputQuestion"
                type="textarea"
                :rows="2"
                placeholder="请输入工业机器人故障问题描述..."
                resize="none"
              />
              <div class="planner-actions">
                <el-button type="info" plain size="small" @click="parseQuestion">
                  <el-icon><Monitor /></el-icon>
                  问题解析
                </el-button>
                <el-button type="info" plain size="small" @click="rewriteQuestion">
                  <el-icon><RefreshRight /></el-icon>
                  问题重写
                </el-button>
                <el-button
                  type="primary"
                  size="small"
                  :loading="isDiagnosing"
                  @click="startDiagnosis"
                >
                  <el-icon v-if="!isDiagnosing"><Check /></el-icon>
                  {{ isDiagnosing ? '诊断中...' : '开始诊断' }}
                </el-button>
                <el-button
                  v-if="isDiagnosing"
                  type="danger"
                  size="small"
                  @click="stopDiagnosis"
                >
                  <el-icon><Close /></el-icon>
                  停止
                </el-button>
              </div>
            </div>
          </div>

          <!-- 流程展示 -->
          <div v-if="isDiagnosing" class="process-flow">
            <el-progress :percentage="diagnosisProgress" :stroke-width="8" striped />
            <div class="flow-steps">
              <div
                v-for="(step, index) in ['问题解析', '子问题拆分', '查询优化', '知识检索', '故障推理', '诊断生成']"
                :key="index"
                class="flow-step"
                :class="{ active: diagnosisProgress >= (index + 1) * 16 }"
              >
                <div class="step-dot" />
                <span>{{ step }}</span>
                <el-icon v-if="diagnosisProgress >= (index + 1) * 16"><ArrowRight /></el-icon>
              </div>
            </div>
          </div>
        </div>

        <!-- 对话展示区 -->
        <div class="chat-container">
          <div class="chat-messages">
            <div
              v-for="message in messageList"
              :key="message.id"
              class="message-item"
              :class="message.type"
            >
              <!-- 用户消息 -->
              <template v-if="message.type === 'user'">
                <div class="message-avatar user">
                  <el-icon><User /></el-icon>
                </div>
                <div class="message-content user">
                  <div class="message-text">{{ message.content }}</div>
                  <div class="message-time">{{ message.timestamp }}</div>
                </div>
              </template>

              <!-- 系统处理消息 -->
              <template v-else-if="message.type === 'process'">
                <div class="message-avatar system">
                  <el-icon><Cpu /></el-icon>
                </div>
                <div class="message-content system">
                  <div class="process-container">
                    <div class="process-title">{{ message.content }}</div>
                    <div v-if="message.processSteps" class="process-steps">
                      <div
                        v-for="step in message.processSteps"
                        :key="step.name"
                        class="process-step-item"
                        :class="step.status"
                      >
                        <div class="step-status-icon">
                          <el-icon v-if="step.status === 'completed'"><CircleCheck /></el-icon>
                          <el-icon v-else-if="step.status === 'running'"><Loading /></el-icon>
                          <div v-else class="step-pending" />
                        </div>
                        <div class="step-info">
                          <div class="step-name">{{ step.name }}</div>
                          <div class="step-desc">{{ step.description }}</div>
                        </div>
                        <div v-if="step.time" class="step-time">{{ step.time }}</div>
                      </div>
                    </div>
                  </div>
                  <div class="message-time">{{ message.timestamp }}</div>
                </div>
              </template>

              <!-- 诊断结果消息 -->
              <template v-else-if="message.type === 'result'">
                <div class="message-avatar system">
                  <el-icon><Check /></el-icon>
                </div>
                <div class="message-content result">
                  <div v-if="message.diagnosisResult" class="diagnosis-result">
                    <div class="result-header">
                      <div class="result-title">
                        <el-icon><CircleCheck color="#67C23A" /></el-icon>
                        <span>诊断结果</span>
                      </div>
                      <div class="result-actions">
                        <el-button type="primary" link size="small" @click="copyResult(message.diagnosisResult)">
                          <el-icon><CopyDocument /></el-icon>
                          复制
                        </el-button>
                        <el-button type="primary" link size="small" @click="regenerate">
                          <el-icon><RefreshRight /></el-icon>
                          重新生成
                        </el-button>
                      </div>
                    </div>

                    <div class="result-body">
                      <div class="result-section">
                        <div class="section-title">故障定位</div>
                        <div class="section-content highlight">{{ message.diagnosisResult.faultLocation }}</div>
                      </div>

                      <div class="result-section">
                        <div class="section-title">故障原因</div>
                        <div class="section-content">{{ message.diagnosisResult.faultCause }}</div>
                      </div>

                      <div class="result-section">
                        <div class="section-title">维修步骤</div>
                        <div class="section-content">
                          <div
                            v-for="(step, index) in message.diagnosisResult.maintenanceSteps"
                            :key="index"
                            class="step-item"
                          >
                            <span class="step-number">{{ index + 1 }}</span>
                            <span>{{ step }}</span>
                          </div>
                        </div>
                      </div>

                      <div class="result-section">
                        <div class="section-title">处理建议</div>
                        <div class="section-content">
                          <el-tag
                            v-for="(suggestion, index) in message.diagnosisResult.suggestions"
                            :key="index"
                            type="success"
                            class="suggestion-tag"
                          >
                            {{ suggestion }}
                          </el-tag>
                        </div>
                      </div>

                      <div class="result-footer">
                        <div class="result-metric">
                          <span class="metric-label">诊断可信度</span>
                          <el-progress
                            :percentage="message.diagnosisResult.confidence"
                            :color="'#67C23A'"
                            :stroke-width="6"
                            class="metric-progress"
                          />
                          <span class="metric-value">{{ message.diagnosisResult.confidence }}%</span>
                        </div>
                        <div class="result-meta">
                          <span>处理耗时: {{ message.diagnosisResult.processingTime }}</span>
                        </div>
                      </div>

                      <div v-if="message.diagnosisResult.reasoningPath.length > 0" class="result-section">
                        <div class="section-title">推理路径溯源</div>
                        <div class="section-content">
                          <el-timeline>
                            <el-timeline-item
                              v-for="(path, index) in message.diagnosisResult.reasoningPath"
                              :key="index"
                              :type="index === message.diagnosisResult.reasoningPath.length - 1 ? 'primary' : 'info'"
                            >
                              {{ path }}
                            </el-timeline-item>
                          </el-timeline>
                        </div>
                      </div>
                    </div>
                  </div>
                  <div class="message-time">{{ message.timestamp }}</div>
                </div>
              </template>
            </div>
          </div>

          <!-- 底部输入区 -->
          <div class="chat-input-area">
            <div class="quick-templates">
              <span class="template-label">快捷模板:</span>
              <el-tag
                v-for="template in quickTemplates"
                :key="template"
                class="template-tag"
                effect="plain"
                @click="useTemplate(template)"
              >
                {{ template }}
              </el-tag>
            </div>
            <div class="input-box">
              <el-input
                v-model="inputQuestion"
                placeholder="请输入故障问题描述，按回车发送..."
                @keyup.enter="startDiagnosis"
              >
                <template #append>
                  <el-button type="primary" @click="startDiagnosis">
                    <el-icon><ArrowRight /></el-icon>
                  </el-button>
                </template>
              </el-input>
            </div>
          </div>
        </div>
      </main>

      <!-- 右侧栏 - 知识图谱与溯源 -->
      <aside class="sidebar-right" :class="{ collapsed: rightCollapsed }">
        <div class="collapse-btn right" @click="rightCollapsed = !rightCollapsed">
          <el-icon><ArrowRight v-if="!rightCollapsed" /><ArrowRight v-else style="transform: rotate(180deg)" /></el-icon>
        </div>

        <div v-show="!rightCollapsed" class="sidebar-content">
          <!-- 知识图谱可视化 -->
          <div class="panel">
            <div class="panel-header">
              <div class="panel-title">
                <el-icon><Connection /></el-icon>
                <span>知识图谱可视化</span>
              </div>
              <div class="panel-actions">
                <el-tooltip content="放大">
                  <el-button circle size="small" @click="zoomIn">
                    <el-icon><ZoomIn /></el-icon>
                  </el-button>
                </el-tooltip>
                <el-tooltip content="缩小">
                  <el-button circle size="small" @click="zoomOut">
                    <el-icon><ZoomOut /></el-icon>
                  </el-button>
                </el-tooltip>
                <el-tooltip content="适应屏幕">
                  <el-button circle size="small" @click="fitGraph">
                    <el-icon><Rank /></el-icon>
                  </el-button>
                </el-tooltip>
              </div>
            </div>
            <div class="panel-body">
              <div ref="networkContainer" class="graph-container" />
              <div v-if="selectedNode" class="node-info">
                <div class="node-title">{{ selectedNode.label }}</div>
                <div class="node-desc">{{ selectedNode.title }}</div>
              </div>
            </div>
          </div>

          <!-- 检索文本溯源 -->
          <div class="panel">
            <div class="panel-header">
              <div class="panel-title">
                <el-icon><Document /></el-icon>
                <span>检索文本溯源</span>
              </div>
            </div>
            <div class="panel-body">
              <el-tabs type="border-card">
                <el-tab-pane label="向量检索">
                  <div class="retrieval-list">
                    <div
                      v-for="item in retrievalResults"
                      :key="item.id"
                      class="retrieval-item"
                    >
                      <div class="retrieval-header">
                        <span class="retrieval-source">{{ item.source }}</span>
                        <el-tag size="small" type="success">{{ (item.similarity * 100).toFixed(1) }}%</el-tag>
                      </div>
                      <div class="retrieval-content">{{ item.content }}</div>
                      <div class="retrieval-time">{{ item.timestamp }}</div>
                    </div>
                  </div>
                </el-tab-pane>
                <el-tab-pane label="图谱检索">
                  <div class="retrieval-list">
                    <div class="retrieval-item">
                      <div class="retrieval-header">
                        <span class="retrieval-source">知识图谱关联</span>
                        <el-tag size="small" type="primary">关联度: 高</el-tag>
                      </div>
                      <div class="retrieval-content">
                        通过图谱推理发现：编码器故障与位置偏差、重复精度下降存在强关联关系
                      </div>
                    </div>
                  </div>
                </el-tab-pane>
              </el-tabs>
            </div>
          </div>

          <!-- 知识库管理 -->
          <div class="panel">
            <div class="panel-header">
              <div class="panel-title">
                <el-icon><Setting /></el-icon>
                <span>知识库管理</span>
              </div>
              <el-button type="primary" link size="small">
                <el-icon><Plus /></el-icon>
                新增
              </el-button>
            </div>
            <div class="panel-body">
              <div class="kb-stats">
                <div class="stat-item">
                  <div class="stat-value">{{ kbStats.entities.toLocaleString() }}</div>
                  <div class="stat-label">实体数量</div>
                </div>
                <div class="stat-item">
                  <div class="stat-value">{{ kbStats.relations.toLocaleString() }}</div>
                  <div class="stat-label">关系数量</div>
                </div>
                <div class="stat-item">
                  <div class="stat-value">{{ kbStats.documents.toLocaleString() }}</div>
                  <div class="stat-label">文档数量</div>
                </div>
              </div>
              <div class="kb-update">更新时间: {{ kbStats.lastUpdate }}</div>
            </div>
          </div>
        </div>
      </aside>
    </div>
  </div>
</template>

<style scoped>
/* ============================================
   全局样式变量
   ============================================ */
.fault-diagnosis-system {
  --primary-color: #0F4C81;
  --primary-dark: #0A3A63;
  --accent-color: #00BFFF;
  --bg-dark: #2A2A2A;
  --bg-light: #E5E5E5;
  --text-primary: #2A2A2A;
  --text-secondary: #666;
  --border-color: #DCDFE6;
  --success-color: #67C23A;
  --warning-color: #E6A23C;
  --danger-color: #F56C6C;

  width: 100vw;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #f5f7fa;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

/* ============================================
   全局顶部模块
   ============================================ */
.global-header {
  height: 60px;
  background: linear-gradient(135deg, var(--primary-color) 0%, var(--primary-dark) 100%);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 24px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.15);
  z-index: 100;
}

.header-left .logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-text {
  font-size: 18px;
  font-weight: 600;
  color: #fff;
  letter-spacing: 0.5px;
}

.header-center {
  display: flex;
  align-items: center;
  gap: 16px;
}

.model-selector {
  display: flex;
  gap: 12px;
}

.model-btn {
  background: rgba(255, 255, 255, 0.15);
  border: 1px solid rgba(255, 255, 255, 0.3);
  color: #fff;
}

.model-btn:hover {
  background: rgba(255, 255, 255, 0.25);
}

.model-option {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 4px 0;
}

.model-name {
  font-weight: 500;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 24px;
}

.status-indicators {
  display: flex;
  gap: 20px;
}

.status-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  color: rgba(255, 255, 255, 0.6);
  transition: color 0.3s;
}

.status-item.active {
  color: #fff;
}

.status-item .el-icon {
  font-size: 14px;
}

.page-actions {
  display: flex;
  gap: 8px;
}

.page-actions .el-button {
  background: rgba(255, 255, 255, 0.15);
  border: none;
  color: #fff;
}

.page-actions .el-button:hover {
  background: rgba(255, 255, 255, 0.25);
}

/* ============================================
   主体内容区域
   ============================================ */
.main-container {
  flex: 1;
  display: flex;
  overflow: hidden;
}

/* ============================================
   左侧栏 - 历史对话
   ============================================ */
.sidebar-left {
  width: 260px;
  background: #fff;
  border-right: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  position: relative;
  transition: width 0.3s ease;
}

.sidebar-left.collapsed {
  width: 60px;
}

.sidebar-header {
  height: 56px;
  padding: 0 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid var(--border-color);
}

.sidebar-title {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 600;
  color: var(--text-primary);
}

.sidebar-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.history-search {
  padding: 12px 16px;
  border-bottom: 1px solid var(--border-color);
}

.history-list {
  flex: 1;
  overflow-y: auto;
  padding: 8px;
}

.history-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
  margin-bottom: 4px;
}

.history-item:hover {
  background: #f5f7fa;
}

.history-item.active {
  background: rgba(15, 76, 129, 0.1);
  border-left: 3px solid var(--primary-color);
}

.history-icon {
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f5f7fa;
  border-radius: 8px;
  flex-shrink: 0;
}

.history-info {
  flex: 1;
  min-width: 0;
}

.history-title {
  font-size: 14px;
  font-weight: 500;
  color: var(--text-primary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.history-meta {
  font-size: 12px;
  color: var(--text-secondary);
  margin-top: 4px;
}

.history-actions {
  display: flex;
  gap: 8px;
  opacity: 0;
  transition: opacity 0.3s;
}

.history-item:hover .history-actions {
  opacity: 1;
}

.favorite-icon {
  cursor: pointer;
  color: var(--text-secondary);
  transition: color 0.3s;
}

.favorite-icon.active,
.favorite-icon:hover {
  color: #E6A23C;
}

.delete-icon {
  cursor: pointer;
  color: var(--text-secondary);
  transition: color 0.3s;
}

.delete-icon:hover {
  color: var(--danger-color);
}

.history-footer {
  padding: 12px 16px;
  border-top: 1px solid var(--border-color);
  text-align: center;
}

.collapse-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 20px;
  height: 60px;
  background: #fff;
  border: 1px solid var(--border-color);
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 10;
  transition: all 0.3s;
}

.collapse-btn:hover {
  background: var(--primary-color);
  color: #fff;
}

.collapse-btn.left {
  right: -20px;
  border-radius: 0 4px 4px 0;
  border-left: none;
}

/* ============================================
   中间主内容区
   ============================================ */
.main-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  min-width: 0;
}

.content-header {
  background: #fff;
  border-bottom: 1px solid var(--border-color);
  padding: 16px 24px;
}

.dpo-planner {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.planner-title {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 600;
  color: var(--primary-color);
  font-size: 14px;
}

.planner-input {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.planner-actions {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
}

.process-flow {
  margin-top: 16px;
  padding-top: 16px;
  border-top: 1px dashed var(--border-color);
}

.flow-steps {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 12px;
  padding: 0 20px;
}

.flow-step {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  color: var(--text-secondary);
}

.flow-step.active {
  color: var(--primary-color);
  font-weight: 500;
}

.step-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--border-color);
}

.flow-step.active .step-dot {
  background: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(15, 76, 129, 0.2);
}

/* 对话容器 */
.chat-container {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.chat-messages {
  flex: 1;
  overflow-y: auto;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.message-item {
  display: flex;
  gap: 16px;
  max-width: 90%;
}

.message-item.user {
  align-self: flex-end;
  flex-direction: row-reverse;
}

.message-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.message-avatar.user {
  background: var(--primary-color);
  color: #fff;
}

.message-avatar.system {
  background: var(--accent-color);
  color: #fff;
}

.message-content {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.message-content.user {
  align-items: flex-end;
}

.message-text {
  background: var(--primary-color);
  color: #fff;
  padding: 12px 16px;
  border-radius: 12px 12px 4px 12px;
  font-size: 14px;
  line-height: 1.6;
}

.message-content.system,
.message-content.result {
  flex: 1;
  background: #fff;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  border: 1px solid var(--border-color);
}

.message-time {
  font-size: 12px;
  color: var(--text-secondary);
}

/* 处理流程样式 */
.process-container {
  width: 100%;
}

.process-title {
  font-weight: 600;
  color: var(--primary-color);
  margin-bottom: 16px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.process-steps {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.process-step-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  background: #f5f7fa;
  border-radius: 8px;
  transition: all 0.3s;
}

.process-step-item.completed {
  background: rgba(103, 194, 58, 0.1);
}

.process-step-item.running {
  background: rgba(0, 191, 255, 0.1);
}

.step-status-icon {
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--success-color);
}

.step-pending {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  border: 2px solid var(--border-color);
}

.step-info {
  flex: 1;
}

.step-name {
  font-weight: 500;
  color: var(--text-primary);
  font-size: 14px;
}

.step-desc {
  font-size: 12px;
  color: var(--text-secondary);
  margin-top: 2px;
}

.step-time {
  font-size: 12px;
  color: var(--text-secondary);
  font-family: monospace;
}

/* 诊断结果样式 */
.diagnosis-result {
  width: 100%;
}

.result-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
  padding-bottom: 16px;
  border-bottom: 2px solid var(--border-color);
}

.result-title {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 18px;
  font-weight: 600;
  color: var(--text-primary);
}

.result-actions {
  display: flex;
  gap: 8px;
}

.result-section {
  margin-bottom: 20px;
}

.section-title {
  font-weight: 600;
  color: var(--primary-color);
  margin-bottom: 10px;
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 6px;
}

.section-content {
  color: var(--text-primary);
  line-height: 1.8;
  font-size: 14px;
}

.section-content.highlight {
  background: rgba(0, 191, 255, 0.1);
  padding: 12px 16px;
  border-radius: 8px;
  border-left: 4px solid var(--accent-color);
  font-weight: 500;
}

.step-item {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  margin-bottom: 10px;
}

.step-number {
  width: 24px;
  height: 24px;
  background: var(--primary-color);
  color: #fff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: 600;
  flex-shrink: 0;
}

.suggestion-tag {
  margin-right: 8px;
  margin-bottom: 8px;
}

.result-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px;
  background: #f5f7fa;
  border-radius: 8px;
  margin-top: 20px;
}

.result-metric {
  display: flex;
  align-items: center;
  gap: 12px;
}

.metric-label {
  font-size: 13px;
  color: var(--text-secondary);
}

.metric-progress {
  width: 120px;
}

.metric-value {
  font-weight: 600;
  color: var(--success-color);
  font-size: 16px;
}

.result-meta {
  font-size: 13px;
  color: var(--text-secondary);
}

/* 底部输入区 */
.chat-input-area {
  background: #fff;
  border-top: 1px solid var(--border-color);
  padding: 16px 24px;
}

.quick-templates {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
  flex-wrap: wrap;
}

.template-label {
  font-size: 13px;
  color: var(--text-secondary);
}

.template-tag {
  cursor: pointer;
  transition: all 0.3s;
}

.template-tag:hover {
  background: var(--primary-color);
  color: #fff;
  border-color: var(--primary-color);
}

.input-box {
  display: flex;
  gap: 12px;
}

/* ============================================
   右侧栏 - 知识图谱与溯源
   ============================================ */
.sidebar-right {
  width: 380px;
  background: #fff;
  border-left: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  position: relative;
  transition: width 0.3s ease;
}

.sidebar-right.collapsed {
  width: 20px;
}

.sidebar-right .sidebar-content {
  padding: 16px;
  gap: 16px;
  overflow-y: auto;
}

.collapse-btn.right {
  left: -20px;
  border-radius: 4px 0 0 4px;
  border-right: none;
}

.panel {
  background: #fff;
  border: 1px solid var(--border-color);
  border-radius: 8px;
  overflow: hidden;
}

.panel-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 16px;
  background: #f5f7fa;
  border-bottom: 1px solid var(--border-color);
}

.panel-title {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 600;
  color: var(--text-primary);
  font-size: 14px;
}

.panel-actions {
  display: flex;
  gap: 4px;
}

.panel-body {
  padding: 16px;
}

.graph-container {
  height: 250px;
  border: 1px solid var(--border-color);
  border-radius: 4px;
  background: #fafafa;
}

.node-info {
  margin-top: 12px;
  padding: 12px;
  background: rgba(0, 191, 255, 0.1);
  border-radius: 4px;
  border-left: 3px solid var(--accent-color);
}

.node-title {
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 4px;
}

.node-desc {
  font-size: 13px;
  color: var(--text-secondary);
}

/* 检索结果样式 */
.retrieval-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.retrieval-item {
  padding: 12px;
  background: #f5f7fa;
  border-radius: 6px;
  border-left: 3px solid var(--accent-color);
}

.retrieval-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 8px;
}

.retrieval-source {
  font-weight: 500;
  color: var(--primary-color);
  font-size: 13px;
}

.retrieval-content {
  font-size: 13px;
  color: var(--text-primary);
  line-height: 1.6;
  margin-bottom: 8px;
}

.retrieval-time {
  font-size: 12px;
  color: var(--text-secondary);
}

/* 知识库统计 */
.kb-stats {
  display: flex;
  justify-content: space-around;
  margin-bottom: 12px;
}

.stat-item {
  text-align: center;
}

.stat-value {
  font-size: 20px;
  font-weight: 600;
  color: var(--primary-color);
}

.stat-label {
  font-size: 12px;
  color: var(--text-secondary);
  margin-top: 4px;
}

.kb-update {
  text-align: center;
  font-size: 12px;
  color: var(--text-secondary);
  padding-top: 12px;
  border-top: 1px solid var(--border-color);
}

/* 响应式适配 */
@media (max-width: 1400px) {
  .sidebar-right {
    width: 320px;
  }
}

@media (max-width: 1200px) {
  .sidebar-left {
    width: 220px;
  }
}

/* 滚动条样式 */
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}

::-webkit-scrollbar-track {
  background: #f1f1f1;
}

::-webkit-scrollbar-thumb {
  background: #c1c1c1;
  border-radius: 3px;
}

::-webkit-scrollbar-thumb:hover {
  background: #a8a8a8;
}
</style>
