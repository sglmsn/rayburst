<script setup lang="ts">
/** @fileoverview Picks a saved proxy for the global proxy or a single task. */
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'
import { NSelect } from 'naive-ui'
import type { ProxyProfile } from '@shared/types'
import { findMatchingProxyProfile } from '@shared/utils/proxy'

const props = defineProps<{
  profiles: ProxyProfile[]
  server?: string
  username?: string
  password?: string
  disabled?: boolean
}>()

const emit = defineEmits<{ select: [profile: ProxyProfile] }>()
const { t } = useI18n()

const options = computed(() =>
  props.profiles.map((profile) => ({
    label: profile.name.trim() || profile.server,
    value: profile.id,
    disabled: !profile.enabled,
  })),
)

const matchedId = computed(
  () =>
    findMatchingProxyProfile(props.profiles, {
      server: props.server,
      username: props.username,
      password: props.password,
    })?.id ?? null,
)

function handleSelect(profileId: string) {
  const profile = props.profiles.find((item) => item.id === profileId)
  if (profile) emit('select', profile)
}
</script>

<template>
  <NSelect
    :value="matchedId"
    :options="options"
    :disabled="disabled || options.length === 0"
    :placeholder="t('task.proxy-saved')"
    :aria-label="t('task.proxy-saved')"
    size="small"
    class="saved-proxy-select"
    @update:value="handleSelect"
  />
</template>

<style scoped>
.saved-proxy-select {
  width: 100%;
}
</style>
