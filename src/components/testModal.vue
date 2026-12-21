<template>
  <div class="flex flex-wrap gap-2">
    <puik-button @click="open = 'feedback'">Feedback, long title</puik-button>
    <puik-button @click="open = 'destructive'">Destructive, custom icon</puik-button>
    <puik-button @click="open = 'dialog'">Dialog (Escape closes it)</puik-button>
    <puik-button @click="open = 'select'">With a select inside</puik-button>

    <puik-modal
      title="A very long modal title that wraps on several lines instead of being truncated"
      title-icon="home"
      variant="feedback"
      size="small"
      main-button-text="Save"
      second-button-text="Cancel"
      :is-open="open === 'feedback'"
      @close="open = null"
      @button-main="open = null"
      @button-second="open = null"
    >
      <template #title-icon="{ fontSize }">
        <puik-icon icon="cloud" :font-size="fontSize" class="text-[#5c92aa]" />
      </template>
      <p>The title wraps; the icon and the close button stay on its first line.</p>
      <p>The title icon comes from the `title-icon` slot, colored with a Tailwind class (`text-[#5c92aa]`, the ocean-blue-700 value: the puik-theme tokens are not Tailwind colors in the app).</p>
    </puik-modal>

    <puik-modal
      title="Delete the product"
      title-icon="delete"
      variant="destructive"
      main-button-text="Delete"
      second-button-text="Cancel"
      :is-open="open === 'destructive'"
      @close="open = null"
      @button-main="open = null"
      @button-second="open = null"
    >
      <p>The destructive variant honours `titleIcon`; Cancel is a text button.</p>
    </puik-modal>

    <puik-modal
      title="Dialog"
      variant="dialog"
      main-button-text="OK"
      :is-open="open === 'dialog'"
      @close="open = null"
      @button-main="open = null"
    >
      <p>Press Escape: the dialog variant closes like the other variants.</p>
    </puik-modal>

    <puik-modal
      title="Country"
      size="small"
      main-button-text="Save"
      second-button-text="Cancel"
      content-overflow-visible
      :is-open="open === 'select'"
      @close="open = null"
      @button-main="open = null"
      @button-second="open = null"
    >
      <puik-select id="modal-country" v-model="country" label="Country" :options="countries" />
    </puik-modal>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// Escape on the open list closes the list only, not the modal around it.
const open = ref<'feedback' | 'destructive' | 'dialog' | 'select' | null>(null)
const country = ref('France')
// PuikSelect expects objects: plain strings render "No results matched".
const countries = ['France', 'Germany', 'Italy', 'Spain', 'Portugal', 'Belgium', 'Netherlands', 'Austria'].map((label) => ({ label, value: label }))
</script>
