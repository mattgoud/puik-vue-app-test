<template>
  <div class="flex flex-wrap gap-4">
    <puik-card v-for="variant in variants" :key="variant" :variant="variant" class="w-48">
      <p class="puik-body-default">{{ variant }} card, not a tab stop</p>
    </puik-card>
    <puik-card tabindex="0" class="w-48">
      <p class="puik-body-default">Focusable card (tabindex="0")</p>
    </puik-card>
  </div>
</template>

<script setup lang="ts">
const variants = ['default', 'highlight', 'blue', 'purple', 'amber', 'green'] as const
</script>
