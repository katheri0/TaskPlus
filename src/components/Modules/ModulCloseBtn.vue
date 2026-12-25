<script setup>
import { X } from 'lucide-vue-next';
</script>

<template>
    <button type="button" class="close-btn" aria-label="Close modal">
        <X :size="20" :stroke-width="2" class="icon" aria-hidden="true" />
    </button>
</template>

<style scoped>
.close-btn {
    width: 36px;
    height: 36px;
    border-radius: var(--radius-sm);
    display: inline-flex;
    align-items: center;
    justify-content: center;
    background-color: transparent;
    color: var(--text-secondary);
    cursor: pointer;
    transition: background-color 0.15s ease, color 0.15s ease;
}

.close-btn:hover {
    background-color: var(--surface-muted);
    color: var(--text-dark);
}
</style>
