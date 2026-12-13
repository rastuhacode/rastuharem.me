<script setup lang="ts">
const props = defineProps<{
  locale: NuxtLocale;
}>();

const { locale: currentLocale } = useI18n();

const label = computed(() => LocaleLabels[props.locale]);
const isCurrent = computed(() => props.locale === currentLocale.value);
</script>

<template>
  <SwitchLocalePathLink
    :locale="locale"
    :lang="locale"
    :aria-current="isCurrent ? 'true' : undefined"
    class="flex gap-2 items-center"
  >
    <span class="w-6 font-mono text-xs font-bold" aria-hidden="true">{{ label.code }}</span>
    <span>{{ label.name }}</span>
    <Icon
      v-if="isCurrent"
      name="lucide:check"
      class="ml-auto size-4"
      aria-hidden="true"
    />
  </SwitchLocalePathLink>
</template>
