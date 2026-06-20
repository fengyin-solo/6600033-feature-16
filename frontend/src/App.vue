<template>
  <div class="min-h-screen bg-slate-900 text-slate-200">
    <header class="border-b border-slate-700 px-6 py-4">
      <h1 class="text-2xl font-bold text-cyan-400">蒙特卡洛模拟与统计假设检验平台</h1>
      <p class="text-sm text-slate-500 mt-1">随机采样模拟 · 6种MC场景 · 假设检验 · 置信区间可视化</p>
    </header>
    <div class="flex flex-col lg:flex-row gap-4 p-4">
      <div class="lg:w-1/4 space-y-4">
        <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
          <h3 class="text-sm font-bold text-slate-400 mb-3">模拟场景</h3>
          <div class="space-y-1">
            <div v-for="s in SCENARIOS" :key="s.id" @click="store.setScenario(s)"
              :class="['cursor-pointer p-2 rounded border text-sm transition-all', store.currentScenario.id === s.id ? 'border-cyan-500 bg-cyan-900/30 text-cyan-400' : 'border-slate-700 text-slate-300 hover:border-slate-500']">
              <div class="font-bold">{{ s.name }}</div>
              <div class="text-xs text-slate-500 mt-0.5">{{ s.description }}</div>
            </div>
          </div>
        </div>
        <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
          <h3 class="text-sm font-bold text-slate-400 mb-3">参数控制</h3>
          <label class="text-xs text-slate-500">迭代次数: {{ store.iterations }}</label>
          <input type="range" min="100" max="5000" step="100" v-model.number="store.iterations" class="w-full mt-1 mb-3 accent-cyan-500" />
          <button @click="store.runSimulation" :disabled="store.isRunning" class="w-full py-2 bg-cyan-600 hover:bg-cyan-500 disabled:opacity-50 rounded text-sm font-bold">
            {{ store.isRunning ? '运行中...' : '▶ 开始模拟' }}
          </button>
        </div>
        <div v-if="store.result" class="bg-slate-800 rounded-lg p-4 border border-slate-700 text-sm">
          <h3 class="text-sm font-bold text-slate-400 mb-3">模拟结果</h3>
          <div class="space-y-2">
            <div class="flex justify-between"><span class="text-slate-500">估算值</span><span class="text-cyan-400 font-bold font-mono">{{ store.result.estimate.toFixed(6) }}</span></div>
            <div v-if="store.result.trueValue !== undefined" class="flex justify-between"><span class="text-slate-500">真实值</span><span class="text-green-400 font-mono">{{ store.result.trueValue.toFixed(6) }}</span></div>
            <div v-if="store.result.error !== undefined" class="flex justify-between"><span class="text-slate-500">误差</span><span class="text-orange-400 font-mono">{{ store.result.error.toFixed(6) }}</span></div>
            <div class="flex justify-between"><span class="text-slate-500">样本数</span><span class="text-slate-300">{{ store.result.iterations }}</span></div>
          </div>
        </div>
      </div>
      <div class="lg:w-3/4 space-y-4">
        <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
          <div class="flex justify-between items-center mb-3">
            <h3 class="text-sm font-bold text-slate-400">收敛过程</h3>
            <div class="flex gap-2 items-center">
              <span v-if="store.linkState.hoveredHistogramBin !== null" class="text-xs text-amber-400">
                高亮 {{ store.highlightedConvergenceIndices.length }} 个点
              </span>
              <button
                v-if="store.linkState.histogramValueStart !== null"
                @click="clearHistogramFilter"
                class="text-xs px-2 py-0.5 bg-slate-700 hover:bg-slate-600 rounded text-slate-300"
              >
                清除值筛选
              </button>
              <span v-if="store.linkState.zoomStart > 0 || store.linkState.zoomEnd < 100" class="text-xs text-cyan-400">
                区间: {{ store.zoomedSampleRange.start }} - {{ store.zoomedSampleRange.end }}
              </span>
            </div>
          </div>
          <div ref="convergenceRef" class="w-full rounded" style="height:240px;background:#0f172a;"></div>
        </div>
        <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
          <div class="flex justify-between items-center mb-3">
            <h3 class="text-sm font-bold text-slate-400">样本分布直方图</h3>
            <div class="flex gap-2 items-center">
              <span v-if="store.linkState.histogramValueStart !== null" class="text-xs text-amber-400">
                值筛选: {{ store.linkState.histogramValueStart.toFixed(2) }} - {{ store.linkState.histogramValueEnd.toFixed(2) }}
              </span>
              <button
                v-if="store.linkState.zoomStart > 0 || store.linkState.zoomEnd < 100"
                @click="store.setZoomRange(0, 100)"
                class="text-xs px-2 py-0.5 bg-slate-700 hover:bg-slate-600 rounded text-slate-300"
              >
                重置区间
              </button>
              <span v-if="store.linkState.zoomStart > 0 || store.linkState.zoomEnd < 100" class="text-xs text-cyan-400">
                同步区间: {{ store.zoomedSampleRange.start }} - {{ store.zoomedSampleRange.end }}
              </span>
            </div>
          </div>
          <div ref="histogramRef" class="w-full rounded" style="height:220px;background:#0f172a;"></div>
        </div>
        <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
          <h3 class="text-sm font-bold text-slate-400 mb-3">假设检验 (独立样本 T 检验)</h3>
          <div class="grid grid-cols-2 gap-4 mb-3">
            <div>
              <label class="text-xs text-slate-500">样本组A (逗号分隔)</label>
              <textarea v-model="group1Input" rows="2" class="w-full mt-1 bg-slate-900 border border-slate-600 rounded px-2 py-1 text-xs font-mono focus:outline-none focus:border-cyan-500 resize-none"></textarea>
            </div>
            <div>
              <label class="text-xs text-slate-500">样本组B (逗号分隔)</label>
              <textarea v-model="group2Input" rows="2" class="w-full mt-1 bg-slate-900 border border-slate-600 rounded px-2 py-1 text-xs font-mono focus:outline-none focus:border-cyan-500 resize-none"></textarea>
            </div>
          </div>
          <button @click="runTest" class="px-4 py-1.5 bg-purple-600 hover:bg-purple-500 rounded text-sm">执行T检验</button>
          <div v-if="store.testResult" class="mt-3 grid grid-cols-4 gap-3 text-sm">
            <div class="bg-slate-900 rounded p-2 text-center"><div class="text-xs text-slate-500 mb-1">统计量 t</div><div class="text-cyan-400 font-bold font-mono">{{ store.testResult.statistic }}</div></div>
            <div class="bg-slate-900 rounded p-2 text-center"><div class="text-xs text-slate-500 mb-1">p 值</div><div class="font-bold font-mono" :class="store.testResult.significant ? 'text-red-400' : 'text-green-400'">{{ store.testResult.pValue }}</div></div>
            <div class="bg-slate-900 rounded p-2 text-center"><div class="text-xs text-slate-500 mb-1">自由度 df</div><div class="text-slate-300 font-mono">{{ store.testResult.df }}</div></div>
            <div class="bg-slate-900 rounded p-2 text-center"><div class="text-xs text-slate-500 mb-1">显著性</div><div class="text-xs font-bold" :class="store.testResult.significant ? 'text-red-400' : 'text-green-400'">{{ store.testResult.significant ? '显著(p<0.05)' : '不显著' }}</div></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, watch, onMounted, onBeforeUnmount, computed } from 'vue'
import * as echarts from 'echarts'
import { useMCStore, SCENARIOS } from './store/mc'

const store = useMCStore()
const convergenceRef = ref<HTMLDivElement | null>(null)
const histogramRef = ref<HTMLDivElement | null>(null)
const group1Input = ref('5.1,4.8,5.3,4.9,5.2,5.0,4.7,5.1,5.4,4.8')
const group2Input = ref('4.6,4.2,4.9,4.3,4.5,4.7,4.4,4.8,4.1,4.6')
let convChart: echarts.ECharts | null = null
let histChart: echarts.ECharts | null = null

const histogramTitle = computed(() => {
  const { start, end } = store.zoomedSampleRange
  let title = '样本分布直方图'
  const total = store.result?.samples.slice(0, 1000).length ?? 0
  if (start > 0 || end < total) {
    title += ` (样本区间: ${start} - ${end})`
  }
  if (store.linkState.histogramValueStart !== null && store.linkState.histogramValueEnd !== null) {
    title += ` [值筛选]`
  }
  return title
})

const convergenceTitle = computed(() => {
  if (store.linkState.histogramValueStart !== null && store.linkState.histogramValueEnd !== null) {
    return `收敛过程 (值筛选: ${store.linkState.histogramValueStart.toFixed(2)} - ${store.linkState.histogramValueEnd.toFixed(2)})`
  }
  if (store.linkState.hoveredHistogramBin !== null) {
    return `收敛过程 (高亮 ${store.highlightedConvergenceIndices.length} 个点)`
  }
  return '收敛过程'
})

function initCharts() {
  if (convergenceRef.value) {
    convChart = echarts.init(convergenceRef.value, 'dark')
    convChart.on('mouseover', (params: any) => {
      if (params.dataIndex !== undefined) {
        store.setHoverIndex(params.dataIndex)
      }
    })
    convChart.on('mouseout', () => {
      store.setHoverIndex(null)
    })
    convChart.on('dataZoom', (params: any) => {
      if (params.batch && params.batch.length > 0) {
        const batch = params.batch[0]
        store.setZoomRange(batch.start ?? 0, batch.end ?? 100)
      } else {
        store.setZoomRange(params.start ?? 0, params.end ?? 100)
      }
    })
  }
  if (histogramRef.value) {
    histChart = echarts.init(histogramRef.value, 'dark')
    histChart.on('mouseover', (params: any) => {
      if (params.dataIndex !== undefined) {
        store.setHoveredHistogramBin(params.dataIndex)
      }
    })
    histChart.on('mouseout', () => {
      store.setHoveredHistogramBin(null)
    })
    histChart.on('brushSelected', (params: any) => {
      if (params.batch && params.batch.length > 0 && params.batch[0].areas.length > 0) {
        const brushArea = params.batch[0].areas[0]
        if (brushArea && brushArea.coordRange) {
          const [start, end] = brushArea.coordRange
          const { mn, bs } = store.histogramBinRange
          const valueStart = mn + start * bs
          const valueEnd = mn + (end + 1) * bs
          store.setHistogramValueRange(Math.min(valueStart, valueEnd), Math.max(valueStart, valueEnd))
        }
      } else {
        store.setHistogramValueRange(null, null)
      }
    })
    histChart.getZr().on('dblclick', () => {
      clearHistogramFilter()
    })
  }
}

function updateConvergenceChart() {
  if (!convChart || store.convergenceData.length === 0) return

  const lineData = store.convergenceData
  const markPointData: any[] = []

  if (store.linkState.hoverIndex !== null && store.linkState.hoverIndex >= 0 && store.linkState.hoverIndex < lineData.length) {
    markPointData.push({
      coord: lineData[store.linkState.hoverIndex],
      value: lineData[store.linkState.hoverIndex][1],
      itemStyle: { color: '#f59e0b' },
      symbolSize: 12
    })
  }

  const histogramHighlightIndices = store.highlightedConvergenceIndices
  histogramHighlightIndices.forEach((idx) => {
    if (idx !== store.linkState.hoverIndex && idx < lineData.length) {
      markPointData.push({
        coord: lineData[idx],
        value: lineData[idx][1],
        itemStyle: { color: '#f59e0b' },
        symbolSize: 8
      })
    }
  })

  const scatterData = lineData.filter((_, idx) => {
    if (store.linkState.histogramValueStart === null || store.linkState.histogramValueEnd === null) return false
    const sampleVal = store.result?.samples[idx]
    if (sampleVal === undefined) return false
    return sampleVal >= store.linkState.histogramValueStart && sampleVal <= store.linkState.histogramValueEnd
  }).map((d) => d)

  convChart.setOption({
    backgroundColor: '#0f172a',
    title: {
      text: convergenceTitle.value,
      textStyle: { color: '#94a3b8', fontSize: 12, fontWeight: 'normal' },
      left: 0,
      top: 0
    },
    grid: { top: 25, bottom: 60, left: 65, right: 20 },
    xAxis: { type: 'value', axisLabel: { color: '#94a3b8', fontSize: 10 } },
    yAxis: { type: 'value', axisLabel: { color: '#94a3b8', fontSize: 10 } },
    dataZoom: [
      {
        type: 'slider',
        show: true,
        start: store.linkState.zoomStart,
        end: store.linkState.zoomEnd,
        bottom: 10,
        height: 20,
        borderColor: '#475569',
        backgroundColor: '#1e293b',
        fillerColor: 'rgba(6,182,212,0.2)',
        handleStyle: { color: '#06b6d4' },
        textStyle: { color: '#94a3b8' }
      },
      {
        type: 'inside',
        start: store.linkState.zoomStart,
        end: store.linkState.zoomEnd
      }
    ],
    series: [
      {
        type: 'line',
        data: lineData,
        smooth: true,
        lineStyle: { color: '#06b6d4', width: 2 },
        areaStyle: { color: 'rgba(6,182,212,0.1)' },
        symbol: 'none',
        markPoint: {
          data: markPointData,
          label: { color: '#f59e0b', fontSize: 10, show: false },
          symbol: 'circle'
        }
      },
      {
        type: 'scatter',
        data: scatterData,
        symbolSize: 6,
        itemStyle: { color: '#f59e0b', opacity: 0.8 },
        zlevel: 10
      }
    ],
    tooltip: {
      trigger: 'axis',
      backgroundColor: '#1e293b',
      borderColor: '#475569',
      formatter: (params: any) => {
        if (params.length > 0) {
          const p = params[0]
          const idx = p.dataIndex
          const val = p.data[1]
          const sampleVal = store.result?.samples[idx]
          let html = `<div style="font-weight:bold;color:#06b6d4">迭代 ${idx}</div>`
          html += `<div>收敛值: ${val}</div>`
          if (sampleVal !== undefined) {
            html += `<div style="color:#f59e0b">样本值: ${Math.round(sampleVal * 100000) / 100000}</div>`
          }
          return html
        }
        return ''
      }
    }
  }, false, true)
}

function updateHistogramChart() {
  if (!histChart) return
  let histData = store.zoomedHistogramData.xAxis.length > 0 ? store.zoomedHistogramData : store.histogramData
  if (histData.xAxis.length === 0) return

  let highlightedBins = new Set<number>([...store.highlightedHistogramBins])
  if (store.linkState.hoveredHistogramBin !== null) {
    highlightedBins.add(store.linkState.hoveredHistogramBin)
  }
  const barData = histData.data.map((val, idx) => ({
    value: val,
    itemStyle: highlightedBins.has(idx)
      ? { color: '#f59e0b', borderColor: '#fbbf24', borderWidth: 2 }
      : { color: '#8b5cf6' }
  }))

  histChart.setOption({
    backgroundColor: '#0f172a',
    title: {
      text: histogramTitle.value,
      textStyle: { color: '#94a3b8', fontSize: 12, fontWeight: 'normal' },
      left: 0,
      top: 0
    },
    brush: {
      toolbox: ['rect', 'clear'],
      xAxisIndex: 0,
      brushStyle: {
        borderWidth: 1,
        borderColor: 'rgba(245,158,11,0.8)',
        color: 'rgba(245,158,11,0.2)'
      }
    },
    grid: { top: 35, bottom: 50, left: 55, right: 15 },
    xAxis: {
      type: 'category',
      data: histData.xAxis,
      axisLabel: { color: '#94a3b8', fontSize: 9, rotate: 30 }
    },
    yAxis: { type: 'value', axisLabel: { color: '#94a3b8', fontSize: 10 } },
    series: [{
      type: 'bar',
      data: barData,
      emphasis: { itemStyle: { color: '#a78bfa' } }
    }],
    tooltip: {
      trigger: 'axis',
      backgroundColor: '#1e293b',
      borderColor: '#475569',
      axisPointer: { type: 'shadow' },
      formatter: (params: any) => {
        if (params.length > 0) {
          const p = params[0]
          const binIdx = p.dataIndex
          const binStart = histData.xAxis[binIdx]
          const count = p.data
          let html = `<div style="font-weight:bold;color:#8b5cf6">区间 ${binStart}</div>`
          html += `<div>样本数: ${count}</div>`
          if (store.linkState.histogramValueStart !== null && store.linkState.histogramValueEnd !== null) {
            html += `<div style="color:#94a3b8;font-size:10px;margin-top:4px">双击或点击工具栏清除筛选</div>`
          }
          return html
        }
        return ''
      }
    }
  }, false, true)
}

function updateCharts() {
  updateConvergenceChart()
  updateHistogramChart()
}

function runTest() {
  const g1 = group1Input.value.split(',').map(s => parseFloat(s.trim())).filter(n => !isNaN(n))
  const g2 = group2Input.value.split(',').map(s => parseFloat(s.trim())).filter(n => !isNaN(n))
  if (g1.length > 1 && g2.length > 1) store.runTest(g1, g2)
}

function handleResize() {
  convChart?.resize()
  histChart?.resize()
}

function clearHistogramFilter() {
  store.setHistogramValueRange(null, null)
  if (histChart) {
    histChart.dispatchAction({
      type: 'brush',
      areas: [],
      command: 'clear'
    })
  }
}

onMounted(() => {
  initCharts()
  store.runSimulation()
  window.addEventListener('resize', handleResize)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', handleResize)
  convChart?.dispose()
  histChart?.dispose()
})

watch(() => store.result, () => {
  store.setZoomRange(0, 100)
  store.setHoveredHistogramBin(null)
  store.setHistogramValueRange(null, null)
  updateCharts()
}, { deep: true })

watch(() => [store.linkState.hoverIndex, store.linkState.zoomStart, store.linkState.zoomEnd, store.linkState.hoveredHistogramBin, store.linkState.histogramValueStart, store.linkState.histogramValueEnd], () => {
  updateCharts()
}, { deep: true })
</script>
