<script setup>
import { ArrowLeft } from 'lucide-vue-next';

function goBack() {
  window.history.back();
}
</script>

<template>
  <button
    type="button"
    class="btn back-btn"
    @click="goBack"
    aria-label="Go back to previous page"
  >
    <ArrowLeft :size="18" :stroke-width="2" class="icon" aria-hidden="true" />
    <span>Back</span>
  </button>
</template>

<style scoped>
.back-btn {
  background-color: var(--surface-color);
  color: var(--text-dark);
  border: 1px solid var(--border-subtle);
  box-shadow: var(--shadow-sm);
  padding-inline: 14px;
  min-height: 40px;
}

.back-btn:hover {
  background-color: var(--surface-muted);
}
</style>
