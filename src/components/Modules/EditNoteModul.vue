<script setup>
import { Check } from 'lucide-vue-next';
import { useNotesStore } from '@/stores/NotesStore';
const notesStore = useNotesStore();
</script>

<template>
    <div class="edit-note">
        <h3>Edit note</h3>
        <div class="field">
            <label for="edit-note-title">Title*</label>
            <input
                id="edit-note-title"
                v-model="notesStore.editedNote.name"
                type="text"
                placeholder="Enter a title..."
            />
        </div>

        <div class="field">
            <label for="edit-note-description">Description*</label>
            <textarea
                id="edit-note-description"
                v-model="notesStore.editedNote.description"
                rows="4"
                placeholder="Enter a description..."
            ></textarea>
        </div>

        <div class="btn-div">
            <button type="button" @click="notesStore.updateNote()" class="btn submit-btn">
                <Check :size="18" :stroke-width="2.2" class="icon" aria-hidden="true" />
                <span>Save Changes</span>
            </button>
        </div>
    </div>
</template>

<style scoped>
.edit-note {
    display: flex;
    flex-direction: column;
    gap: 16px;
}

.field {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

label {
    font-size: 14px;
    font-weight: 600;
    color: var(--text-dark);
}

.edit-note input,
.edit-note textarea {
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

.edit-note input:focus,
.edit-note textarea:focus {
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
