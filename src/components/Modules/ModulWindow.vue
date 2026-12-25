<script setup>
import ModulCloseBtn from './ModulCloseBtn.vue';
import { useModulStore } from '@/stores/ModulStore';
const ModulStore = useModulStore();
</script>

<template>
    <div class="modal-wrapper" tabindex="-1" role="dialog" aria-modal="true" @click.self="ModulStore.closeModule()">
        <div class="inner">
            <ModulCloseBtn @click="ModulStore.closeModule()" />
            <slot></slot>
        </div>
    </div>
</template>

<style scoped lang="scss">
.modal-wrapper {
    position: fixed;
    inset: 0;
    z-index: 500;
    padding: 16px;
    background: rgba(15, 23, 42, 0.45);
    display: grid;
    place-items: center;
    color: var(--text-dark);
    overflow-y: auto;
}

.modal-wrapper .inner {
    background-color: var(--surface-color);
    padding: 28px 30px;
    border-radius: var(--radius-lg);
    display: flex;
    flex-direction: column;
    position: relative;
    max-width: 560px;
    width: 100%;
    max-height: calc(100dvh - 32px);
    overflow-y: auto;
    box-shadow: var(--shadow-lg);
}

.modal-wrapper .inner :deep(.close-btn) {
    position: absolute;
    top: 14px;
    right: 14px;
}

.modal-wrapper .inner :deep(h3) {
    font-size: 20px;
    font-weight: 700;
    line-height: 1.3;
    padding-right: 40px;
    color: var(--text-dark);
}

@media (max-width: 640px) {
    .modal-wrapper {
        padding: 12px;
    }

    .modal-wrapper .inner {
        padding: 22px 18px;
        border-radius: var(--radius-md);
    }
}
</style>
