<script setup lang="ts">
import { onBeforeUnmount, ref } from 'vue'
import api, { getApiErrorMessage } from '@/api'
import BaseButton from '@/components/ui/BaseButton.vue'

interface CaptureFlow {
  id: string
  codeCaptured: boolean
  proxy: { running: boolean, error?: string }
  publicInfo: { host: string, mitmPort: number, certificateUrl: string }
}
const emit = defineEmits<{
  captured: [result: { code: string, platform: 'qq' | 'wx' }]
}>()
const platform = ref<'qq' | 'wx'>('qq')
const flow = ref<CaptureFlow | null>(null)
const busy = ref(false)
const error = ref('')
let disposed = false
let generation = 0
let timer: ReturnType<typeof setTimeout> | undefined

async function deleteSession(id: string) {
  await api.delete(`/api/capture/sessions/${id}`)
}

async function stop() {
  generation++
  clearTimeout(timer)
  const current = flow.value
  if (!current)
    return
  try {
    await deleteSession(current.id)
    if (flow.value?.id === current.id)
      flow.value = null
  }
  catch (cause) {
    error.value = getApiErrorMessage(cause, '停止抓取失败，请重试')
  }
}

async function poll(id: string, version: number) {
  if (disposed || generation !== version)
    return
  try {
    const { data } = await api.get(`/api/capture/sessions/${id}`)
    if (disposed || generation !== version)
      return
    if (!data?.ok)
      throw new Error(data?.error || '查询抓取状态失败')
    flow.value = data.data
    if (data.data.codeCaptured) {
      const result = await api.post(`/api/capture/sessions/${id}/complete`)
      if (disposed || generation !== version)
        return
      if (!result.data?.ok || !result.data.data?.code)
        throw new Error(result.data?.error || '获取 Code 失败')
      flow.value = null
      emit('captured', result.data.data)
      return
    }
    if (!data.data.proxy?.running)
      throw new Error(data.data.proxy?.error || '代理已停止，请重新开始抓取')
    timer = setTimeout(() => void poll(id, version), 1500)
  }
  catch (cause) {
    if (!disposed && generation === version)
      error.value = getApiErrorMessage(cause, '抓取失败')
  }
}

async function start() {
  if (busy.value)
    return
  busy.value = true
  error.value = ''
  const version = ++generation
  try {
    const { data } = await api.post('/api/capture/sessions', { platform: platform.value }, { timeout: 30000 })
    if (!data?.ok)
      throw new Error(data?.error || '启动抓取失败')
    if (disposed || generation !== version) {
      await deleteSession(data.data.id)
      return
    }
    flow.value = data.data
    timer = setTimeout(() => void poll(data.data.id, version), 1500)
  }
  catch (cause) {
    if (!disposed)
      error.value = getApiErrorMessage(cause, '启动抓取失败')
  }
  finally {
    busy.value = false
  }
}

onBeforeUnmount(() => {
  disposed = true
  void stop()
})
</script>

<template>
  <div class="space-y-4">
    <div class="flex gap-4">
      <label><input v-model="platform" type="radio" value="qq" :disabled="busy || !!flow"> QQ</label>
      <label><input v-model="platform" type="radio" value="wx" :disabled="busy || !!flow"> 微信</label>
    </div>
    <BaseButton v-if="!flow" :loading="busy" @click="start">开始抓取</BaseButton>
    <div v-else class="space-y-3 text-sm">
      <p>代理地址 {{ flow.publicInfo.host }}</p>
      <p>代理端口 {{ flow.publicInfo.mitmPort }}</p>
      <a :href="flow.publicInfo.certificateUrl" target="_blank" rel="noopener noreferrer" class="underline">下载代理证书</a>
      <p>手机安装并信任证书，将 Wi-Fi 代理设为以上地址和端口，再打开农场。获取后会自动填入 Code 登录页。</p>
      <BaseButton variant="outline" @click="stop">停止抓取</BaseButton>
    </div>
    <p v-if="error" class="text-sm text-red-500">{{ error }}</p>
  </div>
</template>
