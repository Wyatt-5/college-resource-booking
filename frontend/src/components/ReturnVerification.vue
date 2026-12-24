<script setup>
import { computed, onMounted, ref } from 'vue'
import { getReturnVerifications, submitReturnVerification } from '../lib/api'
import { createRequestKey } from '../lib/requestKey'
import BookingModal from './BookingModal.vue'
import { useReloadOnReturn } from '../lib/useReloadOnReturn'

const queue = ref([])
const loading = ref(false)
const error = ref('')
const banner = ref('')
const bannerType = ref('success')
const pendingDecision = ref(null)
const gallery = ref(null)
const selectedPhoto = computed(() => gallery.value?.photos[gallery.value.index])

const busyId = ref(null)
const idempotencyKeys = ref({})

function formatTime(iso) {
  return new Date(iso).toLocaleString('zh-CN', { timeZone: 'Asia/Shanghai', hour12: false })
}

// 契约里 ReturnPhoto.url 是可选项（受权限控制的图片地址），联调阶段由后端提供。
// 后端未返回 url 或图片加载失败时退回占位图，避免出现破图。
const brokenPhotos = ref(new Set())

function showableUrl(photo) {
  if (!photo.url || brokenPhotos.value.has(photo.id)) return ''
  return photo.url
}

function markBroken(photoId) {
  brokenPhotos.value = new Set(brokenPhotos.value).add(photoId)
}

function coverPhoto(photos) {
  return photos.find(showableUrl)
}

function openPhotos(photos) {
  gallery.value = { photos, index: Math.max(0, photos.findIndex(showableUrl)) }
}

function keyFor(id, decision, reason) {
  const payload = JSON.stringify({ decision, reason })
  if (idempotencyKeys.value[id]?.payload !== payload) idempotencyKeys.value[id] = { payload, key: createRequestKey() }
  return idempotencyKeys.value[id].key
}

async function loadQueue() {
  loading.value = true
  error.value = ''
  try {
    queue.value = await getReturnVerifications()
  } catch (cause) {
    queue.value = []
    error.value = cause instanceof Error ? cause.message : '读取待核验列表失败。'
  } finally {
    loading.value = false
  }
}

function requestDecision(submission, decision) {
  if (busyId.value !== null) return
  banner.value = ''
  pendingDecision.value = { submission, decision, reason: '' }
}

async function decide() {
  if (!pendingDecision.value || busyId.value !== null) return
  const { submission, decision } = pendingDecision.value
  const reason = pendingDecision.value.reason.trim()
  if (decision === 'REJECT' && !reason) return
  busyId.value = submission.id
  banner.value = ''
  try {
    await submitReturnVerification(
      submission.id,
      { decision, reason },
      { idempotencyKey: keyFor(submission.id, decision, reason) },
    )
    queue.value = queue.value.filter((entry) => entry.id !== submission.id)
    delete idempotencyKeys.value[submission.id]
    pendingDecision.value = null
    bannerType.value = 'success'
    banner.value = decision === 'ACCEPT'
      ? `「${submission.itemName}」核验通过，实物 ${submission.unitCodes.join('、')} 已恢复可借。`
      : `「${submission.itemName}」的归还已驳回，保持占用并等待用户重新提交。`
  } catch (cause) {
    bannerType.value = 'error'
    banner.value = `处理失败：${cause.message}`
  } finally {
    busyId.value = null
  }
}

onMounted(loadQueue)
useReloadOnReturn(loadQueue)
</script>

<template>
  <section class="return-verify">
    <BookingModal v-if="gallery" title="归还现场照片" @close="gallery = null">
      <img
        v-if="showableUrl(selectedPhoto)"
        :key="selectedPhoto.id"
        class="photo-lightbox"
        :src="showableUrl(selectedPhoto)"
        :alt="selectedPhoto.fileName || '归还现场照片'"
        @error="markBroken(selectedPhoto.id)"
      >
      <p v-else class="state-card">这张照片暂不可用。</p>
      <div v-if="gallery.photos.length > 1" class="gallery-controls">
        <button type="button" class="refresh-button" :disabled="gallery.index === 0" @click="gallery.index--">上一张</button>
        <span aria-live="polite">{{ gallery.index + 1 }} / {{ gallery.photos.length }}</span>
        <button type="button" class="refresh-button" :disabled="gallery.index === gallery.photos.length - 1" @click="gallery.index++">下一张</button>
      </div>
    </BookingModal>
    <BookingModal v-if="pendingDecision" :title="pendingDecision.decision === 'ACCEPT' ? '确认通过核验' : '驳回归还申请'" compact :busy="busyId !== null" @close="pendingDecision = null">
      <form @submit.prevent="decide">
        <div class="decision-summary">
          <strong>{{ pendingDecision.submission.itemName }}</strong>
          <p>实物编号：<span class="unit-code">{{ pendingDecision.submission.unitCodes.join('、') }}</span></p>
          <p v-if="pendingDecision.decision === 'ACCEPT'">通过后，本次借还将完成，以上实物立即恢复可借。</p>
          <template v-else>
            <p>驳回后实物继续保持占用，用户需补拍并重新提交。</p>
            <label class="verify-reason" for="return-reject-reason">驳回理由（必填）</label>
            <textarea
              id="return-reject-reason"
              v-model="pendingDecision.reason"
              class="reject-reason"
              rows="3"
              maxlength="200"
              placeholder="例如：缺少配件，请补齐后重新提交"
              :disabled="busyId !== null"
              required
              autofocus
            ></textarea>
          </template>
        </div>
        <p v-if="bannerType === 'error' && banner" class="error-card" role="alert">{{ banner }}</p>
        <div class="decision-actions">
          <button type="button" class="refresh-button" :disabled="busyId !== null" @click="pendingDecision = null">返回检查</button>
          <button type="submit" :class="pendingDecision.decision === 'ACCEPT' ? 'primary-button' : 'danger-button'" :disabled="busyId !== null || (pendingDecision.decision === 'REJECT' && !pendingDecision.reason.trim())">
            {{ busyId !== null ? '处理中…' : (pendingDecision.decision === 'ACCEPT' ? '确认通过并恢复库存' : '确认驳回') }}
          </button>
        </div>
      </form>
    </BookingModal>
    <div class="section-heading">
      <div>

        <h2>归还核验</h2>
        <p class="section-sub">逐张核对现场照片和备注；通过后库存立即恢复，驳回后等待用户补拍。</p>
      </div>
    </div>

    <p v-if="banner && !pendingDecision" :class="bannerType === 'error' ? 'state-card error-card' : 'success-banner'" :role="bannerType === 'error' ? 'alert' : 'status'">{{ banner }}</p>

    <p v-if="loading" class="state-card" role="status">正在读取待核验的归还申请…</p>
    <div v-else-if="error" class="state-card error-card" role="alert">
      <strong>暂时无法显示待核验列表</strong>
      <p>{{ error }}</p>
      <button type="button" class="retry-button" @click="loadQueue">重试</button>
    </div>
    <p v-else-if="queue.length === 0" class="state-card">当前没有待核验的归还申请。</p>

    <div class="verify-grid">
      <article v-for="submission in queue" :key="submission.id" class="item-card return-card">
        <button
          v-if="submission.photos.length"
          type="button"
          class="item-photo return-cover"
          :aria-label="`查看 ${submission.itemName} 的 ${submission.photos.length} 张归还照片`"
          @click="openPhotos(submission.photos)"
        >
          <img
            v-if="coverPhoto(submission.photos)"
            :key="coverPhoto(submission.photos).id"
            class="item-cover"
            :src="coverPhoto(submission.photos).url"
            alt=""
            loading="lazy"
            decoding="async"
            @error="markBroken(coverPhoto(submission.photos).id)"
          >
          <span v-else class="cover-placeholder">照片暂不可用</span>
          <span class="photo-count">{{ submission.photos.length }} 张照片</span>
        </button>
        <div v-else class="item-photo cover-placeholder">暂无归还照片</div>

        <div class="item-body">
          <div class="item-title-row">
            <h3>{{ submission.itemName }}</h3>
            <span class="status-badge badge-pending">待核验</span>
          </div>
          <p class="verify-meta">借用人：{{ submission.borrower }}</p>
          <p class="verify-meta">实物编号：<span class="unit-code">{{ submission.unitCodes.join('、') }}</span></p>
          <p class="verify-meta">提交时间：{{ formatTime(submission.submittedAt) }}</p>
          <p v-if="submission.remark" class="verify-remark">备注：{{ submission.remark }}</p>
        </div>

        <div class="return-actions">
          <button type="button" class="primary-button" :disabled="busyId !== null" @click="requestDecision(submission, 'ACCEPT')">通过核验</button>
          <button type="button" class="danger-button" :disabled="busyId !== null" @click="requestDecision(submission, 'REJECT')">驳回</button>
        </div>
      </article>
    </div>
  </section>
</template>

<style scoped>
.verify-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(100%, 260px), 1fr));
  gap: 16px;
}
.return-card { display: flex; flex-direction: column; min-width: 0; overflow-wrap: anywhere; }
.return-cover { width: 100%; border: 0; padding: 0; cursor: zoom-in; }
.return-cover:focus-visible { outline: 3px solid #5a4691; outline-offset: -3px; }
.cover-placeholder { color: #665b7e; font-size: 14px; }
.item-title-row { margin-bottom: 10px; }
.verify-remark { margin-top: 10px; line-height: 1.6; }
.return-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  flex-wrap: wrap;
  margin: auto 16px 0;
  padding: 12px 0 16px;
  border-top: 1px solid #ede9f6;
}
.photo-lightbox { display: block; width: 100%; max-height: 65dvh; object-fit: contain; border-radius: 10px; background: #f5f2f9; }
.gallery-controls { display: flex; align-items: center; justify-content: center; gap: 12px; margin-top: 14px; }
.decision-summary { display: grid; gap: 9px; overflow-wrap: anywhere; }
.decision-summary > strong { font-size: 17px; color: #2f2350; }
.decision-summary p { margin: 0; color: #5d5478; line-height: 1.65; }
.decision-summary .verify-reason { margin: 5px 0 0; }
.reject-reason {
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
.reject-reason:focus-visible { outline: 2px solid #5a4691; outline-offset: 1px; }
.decision-actions { display: flex; justify-content: flex-end; gap: 10px; margin-top: 20px; flex-wrap: wrap; }
</style>
