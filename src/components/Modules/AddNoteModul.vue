<script setup>
import { Plus } from 'lucide-vue-next';
import { useNotesStore } from '@/stores/NotesStore';
const notesStore = useNotesStore();

let newNote = { status: "Unread", priorityStatus: "Med priority" };
</script>

<template>
    <div class="add-note">
        <h3>Add a new note</h3>
        <div class="field">
            <div class="label-row">
                <label for="add-note-title">Title*</label>
                <span class="hint">Statuses start with default values — click badges to change</span>
            </div>
            <input
                id="add-note-title"
                v-model="newNote.name"
                type="text"
                name="title"
                placeholder="Enter a title..."
            />
        </div>

        <div class="field">
            <label for="add-note-description">Description*</label>
            <textarea
                id="add-note-description"
                v-model="newNote.description"
                name="description"
                rows="4"
                placeholder="Enter a description..."
            ></textarea>
        </div>

        <div class="btn-div">
            <button type="button" @click="notesStore.addNote(newNote)" class="btn submit-btn">
                <Plus :size="18" :stroke-width="2.2" class="icon" aria-hidden="true" />
                <span>Add Note</span>
            </button>
        </div>
    </div>
</template>

<style scoped>
.add-note {
    display: flex;
    flex-direction: column;
    gap: 16px;
}

.field {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.label-row {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: baseline;
    gap: 4px 12px;
}

label {
    font-size: 14px;
    font-weight: 600;
    color: var(--text-dark);
}

.hint {
    font-size: 12.5px;
    font-weight: 500;
    color: var(--status-reading-text);
}

.add-note input,
.add-note textarea {
    width: 100%;
    padding: 10px 12px;
    border: 1.5px solid var(--border-input);
    border-radius: var(--radius-sm);
    font-size: 15px;
    color: var(--text-dark);
    background-color: var(--surface-color);
    resize: vertical;
    transition: border-color 0.15s ease;
}

.add-note input:focus,
.add-note textarea:focus {
    border-color: var(--note-switch-border);
}

.submit-btn {
    width: 100%;
    max-width: 247px;
    min-height: 44px;
    background-color: var(--note-primary-bg);
    color: var(--note-primary-text);
    font-size: 16px;
    font-weight: 700;
}

.submit-btn:hover {
    background-color: var(--note-primary-hover);
}

.btn-div {
    display: flex;
    align-items: center;
    justify-content: center;
    margin-top: 4px;
}
</style>
