<template>
  <div class="flex flex-col gap-4 max-w-sm">
    <puik-select id="select-single" v-model="single" label="Single" :options="options" />
    <puik-select id="select-searchable" v-model="searched" label="Searchable" searchable :options="options" />
    <puik-select id="select-multi" v-model="multi" label="Multi-select" multi-select :options="options" />
    <puik-select
      id="select-inline"
      v-model="inline"
      label="Inline dropdown, colored prepend icon"
      inline-dropdown
      prepend-input-icon="public"
      prepend-input-icon-class="text-blue-500"
      :options="options"
    />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// PuikSelect expects objects: plain strings render "No results matched".
const options = ['France', 'Germany', 'Italy', 'Spain', 'Portugal'].map((label) => ({ label, value: label }))
const single = ref('France')
const searched = ref('')
const multi = ref<string[]>([])
const inline = ref('Italy')
</script>
