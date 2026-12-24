<template>
  <section class="content-section">
    <div class="section-heading">
      <div><h1>审核工作台</h1></div>
      <div class="approval-header-actions">
        <button v-if="canViewLogs" class="refresh-button" type="button" @click="showLog = true">预约日志</button>

      </div>
    </div>
    <BookingModal v-if="showLog" title="预约日志" @close="showLog = false"><BookingLog in-modal /></BookingModal>
    <BookingModal v-if="decisionTarget" :title="isRejecting ? '驳回预约申请' : '确认批准预约'" compact :busy="savingId !== null" @close="decisionTarget = null">
      <form @submit.prevent="decide">
        <p class="approval-confirm-name">{{ decisionTarget.request.itemName }}</p>
        <p>{{ formatTime(decisionTarget.request.startAt) }} 至 {{ formatTime(decisionTarget.request.endAt) }}</p>
        <template v-if="isRejecting">
          <label class="field" for="approval-reject-reason">
            <span>驳回理由（必填）</span>
            <textarea id="approval-reject-reason" v-model="decisionTarget.reason" class="approval-reason" rows="3" maxlength="300" placeholder="请说明驳回这条申请的原因" required autofocus :disabled="savingId !== null"></textarea>
          </label>
        </template>
        <template v-else>
          <p>批准后将占用相应时段容量，提交时系统会再次检查是否可用。</p>
          <p v-if="decisionTarget.request.competingPending > 0">同时段还有 {{ decisionTarget.request.competingPending }} 条待审申请，批准本单可能影响其他申请的可用容量。</p>
        </template>
        <p v-if="decisionError" class="error-card" role="alert">{{ decisionError }}</p>
        <div class="approval-confirm-actions">
          <button type="button" class="refresh-button" :disabled="savingId !== null" @click="decisionTarget = null">返回检查</button>
          <button type="submit" :class="isRejecting ? 'danger-button' : 'primary-button'" :disabled="savingId !== null || (isRejecting && !decisionTarget.reason.trim())">
            {{ savingId !== null ? '处理中…' : isRejecting ? '确认驳回' : '确认批准' }}
          </button>
        </div>
      </form>
    </BookingModal>
    <p class="section-sub">审核贵重物品与地点预约申请，处理结果会记录到预约日志。</p>
    <p v-if="error" class="state-card error-card" role="alert">{{ error }}</p>
    <p v-else-if="loading" class="state-card" role="status">正在读取待审申请…</p>
    <p v-else-if="!requests.length" class="state-card">当前没有待审申请。</p>
    <div v-else class="items-grid approval-grid">
      <article v-for="request in requests" :key="request.id" class="item-card approval-entry">
        <div class="item-photo approval-photo">
          <img
            v-if="coverUrls[coverKey(request)]"
            class="item-cover"
            :src="coverUrls[coverKey(request)]"
            :alt="`${request.itemName}的展示照片`"
            loading="lazy"
            decoding="async"
            @error="coverUrls[coverKey(request)] = ''"
          >
          <span v-else>暂无照片</span>
        </div>
        <div class="item-body">
          <div class="item-title-row">
            <h3>{{ request.itemName }}</h3>
            <span class="status-badge badge-pending">待审核</span>
          </div>
          <div class="applicant-line"><span>申请人：</span><UserAvatar :user-id="request.applicantId" :name="request.applicantName" /><span>{{ request.applicantName || ('账号 ' + request.applicantId) }}</span></div>
          <p class="approval-time">{{ formatTime(request.startAt) }} 至 {{ formatTime(request.endAt) }}</p>
          <p>{{ request.resourceType === 'SPACE' ? '地点预约' : `物品预约 · ${request.quantity} 件` }}</p>
          <p>用途：{{ request.purpose }}</p>
          <p v-if="request.competingPending > 0" class="competing-hint">同时段还有 {{ request.competingPending }} 条待审申请。</p>
        </div>
        <div class="approval-footer">
          <button class="primary-button" type="button" :disabled="!canDecide(request)" @click="askDecision(request, 'APPROVE')">批准</button>
          <button class="danger-button" type="button" :disabled="!canDecide(request)" @click="askDecision(request, 'REJECT')">驳回</button>
        </div>
      </article>
    </div>
    <p v-if="message" class="notice" role="status">{{ message }}</p>
    <nav v-if="total > size" class="pagination-bar" aria-label="审核分页">
      <button class="refresh-button" :disabled="page === 0 || loading" @click="page--; load()">上一页</button>
      <span>共 {{ total }} 条 · 第 {{ page + 1 }} 页</span>
      <button class="refresh-button" :disabled="(page + 1) * size >= total || loading" @click="page++; load()">下一页</button>
    </nav>
  </section>
</template>

<script setup>
import { computed, onActivated, onMounted, ref } from 'vue'
import BookingModal from '../../components/BookingModal.vue'
import UserAvatar from '../../components/UserAvatar.vue'
import BookingLog from '../admin/BookingLog.vue'
import { getItemImages, getPendingReviews, getSpaces, reviewReservation } from '../../lib/api'

const props = defineProps({ currentUser: { type: Object, default: null } })
const canViewLogs = computed(() => props.currentUser?.roles?.some(role => ['SYSTEM_ADMIN', 'COUNSELOR_ADMIN', 'RESOURCE_MANAGER', 'REVIEWER'].includes(role)))
const showLog = ref(false)
const requests = ref([])
const coverUrls = ref({})
let loadVersion = 0
const page = ref(0)
const size = 20
const total = ref(0)
const loading = ref(false)
const savingId = ref(null)
const decisionTarget = ref(null)
const isRejecting = computed(() => decisionTarget.value?.decision === 'REJECT')
const decisionError = ref('')
const error = ref('')
const message = ref('')
const formatTime = value => new Date(value).toLocaleString('zh-CN', { timeZone: 'Asia/Shanghai', hour12: false })

const coverKey = request => `${request.resourceType}:${request.resourceId}`
const canDecide = request => savingId.value === null && request.applicantId !== props.currentUser?.id

async function loadCovers(entries, version) {
  const resources = [...new Map(entries.map(request => [coverKey(request), request])).values()]
  const hasSpaces = resources.some(request => request.resourceType === 'SPACE')
  const spaces = hasSpaces ? getSpaces().catch(() => []) : Promise.resolve([])
  await Promise.all(resources.map(async request => {
    const key = coverKey(request)
    const url = request.resourceType === 'SPACE'
      ? (await spaces).find(space => space.id === request.resourceId)?.imageUrl
      : (await getItemImages(request.resourceId).catch(() => []))[0]?.url
    if (version === loadVersion && url) coverUrls.value[key] = `${url}?thumbnail=true`
  }))
}

async function load() {
  const version = ++loadVersion
  loading.value = true
  error.value = ''
  try {
    const result = await getPendingReviews({ page: page.value, size })
    if (version !== loadVersion) return
    requests.value = result.content
    total.value = result.totalElements
    coverUrls.value = {}
    void loadCovers(result.content, version)
  } catch (cause) {
    if (version === loadVersion) error.value = cause.message || '读取审核队列失败。'
  } finally {
    if (version === loadVersion) loading.value = false
  }
}
function askDecision(request, decision) {
  if (!canDecide(request)) return
  decisionError.value = ''
  message.value = ''
  decisionTarget.value = { request, decision, reason: '' }
}
async function decide() {
  if (!decisionTarget.value) return
  const { request, decision, reason } = decisionTarget.value
  if (!canDecide(request) || (decision === 'REJECT' && !reason.trim())) return
  savingId.value = request.id
  decisionError.value = ''
  try {
    const saved = await reviewReservation(request.id, { decision, reason: reason.trim() })
    decisionTarget.value = null
    message.value = `申请已${saved.status === 'CONFIRMED' ? '批准' : '驳回'}。`
    if (requests.value.length === 1 && page.value > 0) page.value--
    await load()
  } catch (cause) {
    decisionError.value = cause.message || '审核失败，请稍后重试。'
  } finally {
    savingId.value = null
  }
}
let activatedOnce = false
onActivated(() => { if (activatedOnce) load(); activatedOnce = true })
onMounted(load)
</script>

<style scoped>
.approval-entry { display: flex; flex-direction: column; min-width: 0; overflow-wrap: anywhere; }
.approval-photo { color: #665b7e; font-size: 14px; }
.approval-entry p { margin: 6px 0 0; font-size: 13px; line-height: 1.6; }
.applicant-line { display: flex; align-items: center; flex-wrap: wrap; gap: 8px; margin: 10px 0 6px; }
.approval-time { color: #776d94; }
.competing-hint { padding: 8px 10px; border-radius: 9px; background: #fff6e6; color: #8a5a17; }
.approval-footer {
  display: flex;
  justify-content: flex-end;
  flex-wrap: wrap;
  gap: 10px;
  margin: auto 16px 0;
  padding: 12px 0 16px;
  border-top: 1px solid #ede9f6;
}
.approval-confirm-name { font-weight: 700; }
.approval-confirm-actions { display: flex; justify-content: flex-end; gap: 10px; margin-top: 18px; flex-wrap: wrap; }
.approval-reason {
  box-sizing: border-box;
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #d3cbe8;
  border-radius: 9px;
  background: #fbfaff;
  color: #241b3d;
  font: inherit;
  font-size: 16px;
  resize: vertical;
}
.approval-reason:focus-visible { outline: 2px solid #5a4691; outline-offset: 1px; }
</style>
