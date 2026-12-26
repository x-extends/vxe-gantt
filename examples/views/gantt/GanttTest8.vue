<template>
  <div>
    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGanttProps } from '../../../types'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  height: 500,
  columnConfig: {
    resizable: true
  },
  toolbarConfig: {
    custom: true
  },
  customConfig: {
    immediate: true
  },
  taskBarConfig: {
    showProgress: true, // 是否显示进度条
    showContent: true, // 是否在任务条显示内容
    moveable: true, // 是否允许拖拽任务移动日期
    barStyle: {
      round: true,
      bgColor: '#fca60b',
      completedBgColor: '#65c16f'
    }
  },
  taskViewConfig: {
    tableStyle: {
      width: 480
    }
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'title', title: '任务名称' },
    {
      field: 'group1',
      title: '分组1',
      children: [
        { field: 'start', title: '开始时间', width: 100 },
        { field: 'end', title: '结束时间', width: 100 }
      ]
    }
  ],
  data: [
    { id: 10001, title: '需求调研', start: '2026-03-02', end: '2026-03-06', progress: 100 },
    { id: 10002, title: '竞品分析', start: '2026-03-04', end: '2026-03-07', progress: 95 },
    { id: 10003, title: '产品原型设计', start: '2026-03-09', end: '2026-03-13', progress: 90 },
    { id: 10004, title: 'UI 视觉设计', start: '2026-03-09', end: '2026-03-13', progress: 85 },
    { id: 10005, title: '交互评审', start: '2026-03-09', end: '2026-03-16', progress: 80 },
    { id: 10006, title: '前端架构搭建', start: '2026-03-17', end: '2026-03-20', progress: 75 },
    { id: 10007, title: '后端服务开发', start: '2026-03-16', end: '2026-03-27', progress: 70 },
    { id: 10008, title: '数据库设计', start: '2026-03-11', end: '2026-03-18', progress: 92 },
    { id: 10009, title: '接口联调', start: '2026-03-23', end: '2026-03-27', progress: 88 },
    { id: 10010, title: '单元测试', start: '2026-03-24', end: '2026-03-30', progress: 78 },
    { id: 10011, title: '集成测试', start: '2026-03-31', end: '2026-04-03', progress: 96 },
    { id: 10012, title: '性能压测', start: '2026-04-06', end: '2026-04-10', progress: 82 },
    { id: 10013, title: '安全审计', start: '2026-04-07', end: '2026-04-09', progress: 100 },
    { id: 10014, title: '用户验收测试', start: '2026-04-13', end: '2026-04-17', progress: 95 },
    { id: 10015, title: '上线部署', start: '2026-04-20', end: '2026-04-22', progress: 90 }
  ]
})
</script>
