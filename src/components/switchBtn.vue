<script setup>
import { useRoute, RouterLink } from 'vue-router';
import { StickyNote, CheckSquare } from 'lucide-vue-next';

const route = useRoute();
</script>

<template>
    <div v-if="route.name && String(route.name).includes('tasks')" class="switch-wrap">
        <RouterLink class="switch-btn note-btn" to="/notes">
            <StickyNote :size="16" :stroke-width="2" class="icon" aria-hidden="true" />
            <span>Switch to Notes</span>
        </RouterLink>
    </div>
    <div v-else-if="route.name && String(route.name).includes('notes')" class="switch-wrap">
        <RouterLink class="switch-btn task-btn" to="/tasks">
            <CheckSquare :size="16" :stroke-width="2" class="icon" aria-hidden="true" />
            <span>Switch to Tasks</span>
        </RouterLink>
    </div>
</template>

<style scoped>
.switch-wrap {
    display: inline-flex;
}

.switch-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 7px;
    min-height: 38px;
    padding: 7px 14px;
    border-radius: 10px;
    font-size: 14px;
    font-weight: 700;
    text-align: center;
    text-decoration: none;
    cursor: pointer;
    transition: filter 0.15s ease, transform 0.1s ease;
}

.switch-btn:hover {
    filter: brightness(0.96);
}

.switch-btn:active {
    transform: scale(0.98);
}

.note-btn {
    background-color: var(--note-switch-bg);
    color: var(--note-switch-text);
    border: 1.5px solid var(--note-switch-border);
}

.task-btn {
    background-color: var(--task-switch-bg);
    color: var(--task-switch-text);
    border: 1.5px solid var(--task-switch-border);
}
</style>
