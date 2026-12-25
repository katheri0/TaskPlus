<script setup>
import { Trash2, Pencil, Eye } from 'lucide-vue-next';
</script>

<template>
    <div class="note-card Reading">
        <div class="note-card__header">
            <h3 class="note-card__title">Hosting &amp; infrastructure</h3>

            <div class="note-card__badges">
                <span class="chip Reading">Reading</span>
                <span class="chip High-priority">High priority</span>
            </div>
        </div>

        <p class="note-card__description">
            Define hosting, domain and infrastructure for the portfolio website. Keep setup notes and checklist links organized here...
        </p>

        <div class="note-card__actions">
            <button type="button" class="action-btn Delete-btn">
                <Trash2 :size="14" :stroke-width="2" class="icon" aria-hidden="true" />
                <span>Delete</span>
            </button>

            <button type="button" class="action-btn Edit-btn">
                <Pencil :size="14" :stroke-width="2" class="icon" aria-hidden="true" />
                <span>Edit</span>
            </button>

            <span class="action-btn View-btn">
                <Eye :size="14" :stroke-width="2" class="icon" aria-hidden="true" />
                <span>View</span>
            </span>
        </div>
    </div>
</template>

<style scoped>
.note-card {
    display: flex;
    flex-direction: column;
    background-color: var(--surface-color);
    color: var(--text-dark);
    padding: 18px;
    border-radius: var(--radius-lg);
    border: 1.5px solid var(--text-dark);
    border-top: 4px solid var(--status-reading-accent);
    width: 100%;
    min-width: 0;
}

.note-card.Reading {
    background-color: var(--surface-color);
    color: var(--text-dark);
}

.note-card__header {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: flex-start;
    gap: 8px 10px;
}

.note-card__title {
    font-size: 16.5px;
    font-weight: 700;
    line-height: 1.25;
    color: var(--text-dark);
    flex: 1 1 140px;
    min-width: 0;
}

.note-card__badges {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
}

.note-card__description {
    margin-top: 12px;
    margin-bottom: 16px;
    font-size: 13.5px;
    font-weight: 400;
    line-height: 1.5;
    color: var(--text-secondary);
}

.note-card__actions {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    align-items: center;
}

.action-btn {
    min-height: 32px;
    padding: 5px 10px;
    font-size: 12.5px;
}
</style>
