<script setup>
import { X } from 'lucide-vue-next';

defineProps({
    filterValue: {
        type: String,
        required: true,
    },
    options: {
        type: Array,
        required: true,
    },
    onSelect: {
        type: Function,
        required: true,
    },
    onClear: {
        type: Function,
        required: true,
    }
});
</script>

<template>
    <div class="filters">
        <p>Filter by state</p>

        <div class="badges" role="group" aria-label="Filter by state">
            <button
                v-for="option in options"
                :key="option.value"
                type="button"
                class="badge"
                :class="{ selected: filterValue === option.value }"
                :aria-pressed="filterValue === option.value"
                @click="onSelect(option.value)"
            >
                {{ option.label }}
            </button>

            <button
                v-if="filterValue"
                type="button"
                class="clear"
                @click="onClear"
                aria-label="Clear filter"
            >
                <X :size="14" :stroke-width="2.2" class="icon" aria-hidden="true" />
                <span>Clear</span>
            </button>
        </div>
    </div>
</template>

<style scoped>
.filters {
    display: flex;
    flex-direction: column;
    margin: 24px 0;
}

.filters p {
    font-size: 14px;
    font-weight: 600;
    line-height: 1.4;
    color: var(--text-dark);
    margin-bottom: 10px;
}

.filters .badges {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    align-items: center;
}

.filters .clear {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    min-height: 36px;
    padding: 6px 12px;
    border-radius: var(--radius-sm);
    background-color: rgba(255, 255, 255, 0.7);
    color: var(--text-dark);
    font-size: 13.5px;
    font-weight: 600;
    cursor: pointer;
    transition: background-color 0.15s ease;
}

.filters .clear:hover {
    background-color: var(--surface-color);
}

.badge {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 36px;
    padding: 7px 14px;
    background-color: var(--surface-color);
    color: var(--text-dark);
    border: 1px solid var(--border-subtle);
    font-size: 13.5px;
    font-weight: 600;
    line-height: 1.2;
    border-radius: var(--radius-sm);
    cursor: pointer;
    user-select: none;
    box-shadow: var(--shadow-sm);
    transition: background-color 0.15s ease, color 0.15s ease, border-color 0.15s ease;
}

.badge:hover {
    background-color: var(--surface-muted);
}

.badge.selected {
    background-color: var(--secondary-color);
    color: var(--white-color);
    border-color: var(--secondary-color);
}

@media (max-width: 640px) {
    .filters {
        margin: 18px 0;
    }
}
</style>
