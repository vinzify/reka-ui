<script setup lang="ts">
import { TagsInputInput, TagsInputItem, TagsInputItemText, TagsInputRoot } from 'reka-ui'
import { ref } from 'vue'

const tags = ref<string[]>([])
</script>

<template>
  <p>Copy and paste <code>vue, reka;ui</code> below.</p>
  <TagsInputRoot v-model="tags" add-on-paste :delimiter="/([,;])\s*/" :max="3">
    <TagsInputItem v-for="tag in tags" :key="tag" :value="tag">
      <TagsInputItemText />
    </TagsInputItem>
    <TagsInputInput aria-label="Tags" />
  </TagsInputRoot>
  <pre>{{ JSON.stringify(tags) }}</pre>
</template>
