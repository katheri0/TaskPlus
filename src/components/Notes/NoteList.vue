<script setup>
import { Plus, StickyNote } from 'lucide-vue-next';
import NoteCard from '@/components/Notes/NoteCard.vue';
import Filter from '@/components/Filter.vue';
import ModalWindow from '@/components/Modules/ModulWindow.vue';
import EditNoteModul from '@/components/Modules/EditNoteModul.vue';
import AddNoteModul from '@/components/Modules/AddNoteModul.vue';
import SwitchBtn from '../switchBtn.vue';
import { useModulStore } from '@/stores/ModulStore';
import { useNotesStore } from '@/stores/NotesStore';

const notesStore = useNotesStore();
const modalStore = useModulStore();
</script>

<template>
    <div class="notes-page">
        <header class="header">
            <div class="header-side">
                <h1>TaskPlus - Notes Manager</h1>
            </div>
            <div class="header-side">
                <button type="button" class="btn N-btn" @click="modalStore.openAddModule()">
                    <Plus :size="18" :stroke-width="2.4" class="icon" aria-hidden="true" />
                    <span>Add a Note</span>
                </button>
            </div>
        </header>

        <div class="toolbar">
            <SwitchBtn />
        </div>

        <Filter
            :filter-value="notesStore.filterByReadingStatus"
            :options="[
                { label: 'Unread', value: 'Unread' },
                { label: 'Reading', value: 'Reading' },
                { label: 'Read', value: 'Read' }
            ]"
            :on-select="notesStore.setFilterStatus"
            :on-clear="() => notesStore.setFilterStatus('')"
        />

        <section v-if="notesStore.filteredNotes.length" class="notes">
            <NoteCard v-for="note in notesStore.filteredNotes" :key="note.id" :note="note" />
        </section>

        <div v-else class="empty-state">
            <StickyNote :size="36" :stroke-width="1.6" class="icon empty-icon" aria-hidden="true" />
            <p v-if="notesStore.filterByReadingStatus">
                No notes match the "{{ notesStore.filterByReadingStatus }}" filter.
            </p>
            <p v-else>No notes yet. Create your first note to get started.</p>
        </div>

        <ModalWindow v-if="modalStore.isActive">
            <AddNoteModul v-if="modalStore.activeModule === 'add'" />
            <EditNoteModul v-if="modalStore.activeModule === 'edit'" />
        </ModalWindow>
    </div>
</template>

<style scoped>
.notes-page {
    max-width: 80rem;
    margin-inline: auto;
    width: 100%;
}

.header {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 14px;
}

.header .header-side {
    display: flex;
    align-items: center;
}

.header .header-side h1 {
    font-size: clamp(1.6rem, 4vw, 2.5rem);
    font-weight: 700;
    line-height: 1.15;
    color: var(--white-color);
    text-shadow: 0 1px 2px rgba(26, 34, 51, 0.12);
}

.toolbar {
    margin-top: 16px;
}

.N-btn {
    background-color: var(--note-primary-bg);
    color: var(--note-primary-text);
    box-shadow: var(--shadow-sm);
    font-weight: 700;
}

.N-btn:hover {
    background-color: var(--note-primary-hover);
}

.notes {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 20px;
}

.empty-state {
    background-color: rgba(255, 255, 255, 0.72);
    border: 1px dashed var(--border-input);
    border-radius: var(--radius-md);
    padding: 40px 20px;
    text-align: center;
    color: var(--text-secondary);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 12px;
}

.empty-icon {
    color: var(--note-switch-text);
    opacity: 0.75;
}

@media (max-width: 1024px) {
    .notes {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

@media (max-width: 640px) {
    .notes {
        grid-template-columns: 1fr;
        gap: 14px;
    }

    .header .header-side:last-child {
        width: 100%;
    }

    .N-btn {
        width: 100%;
    }
}
</style>
