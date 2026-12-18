<script setup lang="ts">
/** @fileoverview Edits the saved proxy servers offered by the global proxy and task dialogs. */
import { useI18n } from 'vue-i18n'
import { NButton, NIcon, NInput, NSwitch, NText } from 'naive-ui'
import { AddOutline, TrashOutline } from '@vicons/ionicons5'
import type { ProxyProfile } from '@shared/types'
import { isValidAria2ProxyUrl } from '@shared/utils/proxy'

const props = defineProps<{ value: ProxyProfile[] }>()
const emit = defineEmits<{ 'update:value': [value: ProxyProfile[]] }>()
const { t } = useI18n()

function update(index: number, patch: Partial<ProxyProfile>) {
  emit(
    'update:value',
    props.value.map((profile, position) => (position === index ? { ...profile, ...patch } : profile)),
  )
}

function add() {
  emit('update:value', [
    ...props.value,
    { id: crypto.randomUUID(), name: '', enabled: true, server: '', username: '', password: '' },
  ])
}

function remove(index: number) {
  emit(
    'update:value',
    props.value.filter((_, position) => position !== index),
  )
}
</script>

<template>
  <div class="proxy-profiles">
    <div v-for="(profile, index) in value" :key="profile.id" class="proxy-profile">
      <div class="proxy-profile__row">
        <NSwitch
          :value="profile.enabled"
          size="small"
          :aria-label="t('task.use-proxy')"
          @update:value="(enabled: boolean) => update(index, { enabled })"
        />
        <NInput
          :value="profile.name"
          size="small"
          class="proxy-profile__name"
          :placeholder="t('preferences.proxy-profile-name')"
          @update:value="(name: string) => update(index, { name })"
        />
        <NInput
          :value="profile.server"
          size="small"
          class="proxy-profile__server"
          placeholder="http://host:port"
          :status="profile.server.trim() && !isValidAria2ProxyUrl(profile.server) ? 'error' : undefined"
          @update:value="(server: string) => update(index, { server })"
        />
        <NButton quaternary circle size="small" :aria-label="t('app.delete')" @click="remove(index)">
          <template #icon>
            <NIcon><TrashOutline /></NIcon>
          </template>
        </NButton>
      </div>
      <div class="proxy-profile__row proxy-profile__row--credentials">
        <NInput
          :value="profile.username"
          size="small"
          :placeholder="t('preferences.proxy-username')"
          @update:value="(username: string) => update(index, { username })"
        />
        <NInput
          :value="profile.password"
          size="small"
          type="password"
          show-password-on="click"
          :placeholder="t('preferences.proxy-password')"
          @update:value="(password: string) => update(index, { password })"
        />
      </div>
    </div>
    <div class="proxy-profiles__footer">
      <NButton size="small" dashed @click="add">
        <template #icon>
          <NIcon><AddOutline /></NIcon>
        </template>
        {{ t('preferences.proxy-profile-add') }}
      </NButton>
      <NText depth="3" class="proxy-profiles__hint">{{ t('preferences.proxy-profile-hint') }}</NText>
    </div>
  </div>
</template>

<style scoped>
.proxy-profiles {
  display: flex;
  flex-direction: column;
  gap: 8px;
  width: 100%;
}
.proxy-profile {
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding: 8px;
  border: 1px solid color-mix(in srgb, var(--m3-outline-variant) 62%, transparent);
  border-radius: var(--radius-md);
  background: color-mix(in srgb, var(--m3-surface-container-low) 54%, transparent);
}
.proxy-profile__row {
  display: flex;
  align-items: center;
  gap: 6px;
}
.proxy-profile__name {
  width: 180px;
  flex-shrink: 0;
}
.proxy-profile__server {
  flex: 1;
  min-width: 0;
}
.proxy-profiles__footer {
  display: flex;
  align-items: center;
  gap: 10px;
}
.proxy-profiles__hint {
  font-size: var(--font-size-sm);
}
</style>
