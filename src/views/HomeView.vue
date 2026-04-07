<script setup lang="ts">
import { Monitor } from '@element-plus/icons-vue'
import { onMounted, ref } from 'vue'
import { useAppStore } from '@/stores/app'
import { useBreakpoint } from '@/composables/useBreakpoint'
import StepProgress from '@/components/StepProgress.vue'
import RealtimeConsole from '@/components/RealtimeConsole.vue'
import DeviceInfoStep from '@/components/steps/DeviceInfoStep.vue'
import SpeedTestStep from '@/components/steps/SpeedTestStep.vue'
import RemoveLimitStep from '@/components/steps/RemoveLimitStep.vue'

const store = useAppStore()
const { isWide } = useBreakpoint()
const drawerOpen = ref(false)

const stepTitles = ['设备信息检测', '网速诊断', '一键去除限速']

onMounted(() => {
  store.welcome()
})

function primaryNextLabel(): string {
  if (store.currentStep === 0) return '下一步'
  if (store.currentStep === 1) return '下一步'
  return '完成'
}

function canNext(): boolean {
  if (store.currentStep === 0) return store.step0Done
  if (store.currentStep === 1) return store.step1Done
  return false
}
</script>

<template>
  <div class="home-view">
    <main class="main">
      <section class="flow-pane">
        <StepProgress />
        <h2 class="flow-title">{{ stepTitles[store.currentStep] }}</h2>
        <transition name="flow-fade" mode="out-in">
          <DeviceInfoStep v-if="store.currentStep === 0" key="s0" />
          <SpeedTestStep v-else-if="store.currentStep === 1" key="s1" />
          <RemoveLimitStep v-else key="s2" />
        </transition>
        <div class="flow-footer">
          <el-button :disabled="store.currentStep === 0" @click="store.prevStep">上一步</el-button>
          <el-button v-if="store.currentStep < 2" type="primary" :disabled="!canNext()" @click="store.nextStep">
            {{ primaryNextLabel() }}
          </el-button>
        </div>
      </section>

      <aside v-if="isWide" class="console-pane">
        <RealtimeConsole />
      </aside>
    </main>

    <el-drawer
      v-if="!isWide"
      v-model="drawerOpen"
      direction="btt"
      size="52%"
      title="实时控制台"
      destroy-on-close
      class="console-drawer"
    >
      <div class="drawer-console-host">
        <RealtimeConsole class="console-in-drawer" />
      </div>
    </el-drawer>

    <el-button v-if="!isWide" class="fab-console" type="primary" :icon="Monitor" circle @click="drawerOpen = true" />
  </div>
</template>

<style scoped>
.home-view {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-height: 0;
}
.main {
  flex: 1;
  display: grid;
  grid-template-columns: minmax(0, 1fr) 380px;
  gap: 16px;
  padding: 16px 20px 24px;
  max-width: 1480px;
  margin: 0 auto;
  width: 100%;
  box-sizing: border-box;
}
@media (max-width: 1199px) {
  .main {
    grid-template-columns: 1fr;
    padding-bottom: 72px;
  }
}
.flow-title {
  margin: 0 0 12px;
  font-size: 18px;
  font-weight: 600;
}
.flow-footer {
  display: flex;
  gap: 12px;
  margin-top: 20px;
  padding-top: 8px;
  border-top: 1px solid var(--mifi-border);
}
.console-pane {
  min-height: 0;
  align-self: start;
  width: 100%;
}
.drawer-console-host {
  height: calc(52vh - 72px);
  min-height: 220px;
  max-height: min(72vh, 640px);
  overflow: hidden;
  display: flex;
  flex-direction: column;
}
.console-drawer :deep(.el-drawer__body) {
  padding-top: 8px;
}
.flow-pane {
  min-width: 0;
}
.fab-console {
  position: fixed;
  right: 20px;
  bottom: 20px;
  z-index: 20;
  box-shadow: var(--el-box-shadow);
}
</style>
