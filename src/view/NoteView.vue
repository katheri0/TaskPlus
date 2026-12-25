<script setup>
import { computed } from 'vue';
import { useRoute, RouterLink } from 'vue-router';
import { Pencil, BookOpen, Check, AlertCircle } from 'lucide-vue-next';
import { useNotesStore } from '@/stores/NotesStore';
import BackBtn from '@/components/backBtn.vue';

const route = useRoute();
const notesStore = useNotesStore();

const noteId = computed(() => route.params.id);
const note = computed(() => notesStore.getNoteById(noteId.value));
</script>

<template>
  <div class="note-view-wrap">
    <BackBtn />

    <section v-if="note" class="note-view" :class="notesStore.getStatusClass(note.status)">
      <header class="note-header">
        <div class="note-title-area">
          <template v-if="!notesStore.isInlineNameEditing">
            <h1 class="note-title" @dblclick="notesStore.startInlineNameEdit(note.id)">
              {{ note.name }}
            </h1>
            <button
              type="button"
              class="icon-btn title-edit-btn"
              title="Rename note"
              aria-label="Rename note"
              @click="notesStore.startInlineNameEdit(note.id)"
            >
              <Pencil :size="16" :stroke-width="2" class="icon" aria-hidden="true" />
            </button>
          </template>

          <input
            v-else
            v-model="notesStore.editedInlineName.name"
            class="note-title-editor"
            type="text"
            aria-label="Edit note title"
            @keydown.enter.prevent="notesStore.saveInlineName()"
            @keydown.esc.prevent="notesStore.cancelInlineNameEdit()"
            @blur="notesStore.saveInlineName()"
            autofocus
          />
        </div>

        <div class="note-meta">
          <button
            type="button"
            class="chip"
            :class="notesStore.getStatusClass(note.status)"
            :title="`Reading status: ${note.status}. Click to change.`"
            @click="notesStore.toggleStatus(note.id)"
          >
            {{ note.status }}
          </button>

          <button
            type="button"
            class="chip"
            :class="notesStore.getPriorityClass(note.priorityStatus)"
            :title="`Priority: ${note.priorityStatus}. Click to change.`"
            @click="notesStore.togglPriorityeStatus(note.id)"
          >
            {{ note.priorityStatus }}
          </button>
        </div>
      </header>

      <div class="note-toolbar">
        <button
          v-if="notesStore.isEditing"
          type="button"
          class="btn save-btn"
          @click="notesStore.updateEditingNoteDescription()"
        >
          <Check :size="17" :stroke-width="2.2" class="icon" aria-hidden="true" />
          <span>Save</span>
        </button>

        <button
          v-if="!notesStore.isEditing"
          type="button"
          class="toolbar-btn"
          title="Edit note content"
          aria-label="Edit note content"
          @click="notesStore.startEditingNoteDescription(note.id)"
        >
          <Pencil :size="18" :stroke-width="2" class="icon" aria-hidden="true" />
          <span>Edit</span>
        </button>

        <button
          type="button"
          class="toolbar-btn"
          :class="{ active: !notesStore.isEditing }"
          title="Reading mode"
          aria-label="Switch to reading mode"
          @click="notesStore.stopEditingNoteDescription()"
        >
          <BookOpen :size="18" :stroke-width="2" class="icon" aria-hidden="true" />
          <span>Read</span>
        </button>
      </div>

      <article v-if="!notesStore.isEditing" class="note-content">
        {{ note.description }}
      </article>

      <div v-else class="editor-wrap">
        <textarea
          v-model="notesStore.editedNoteDescription.description"
          class="note-editor"
          aria-label="Edit note content"
          @input="$event.target.style.height = 'auto'; $event.target.style.height = $event.target.scrollHeight + 'px';"
        ></textarea>
      </div>
    </section>

    <div v-else class="not-found-note">
      <AlertCircle :size="36" :stroke-width="1.8" class="icon" aria-hidden="true" />
      <p>Note not found.</p>
      <RouterLink to="/notes" class="btn primary">Back to Notes</RouterLink>
    </div>
  </div>
</template>

<style scoped>
.note-view-wrap {
  max-width: 60rem;
  margin-inline: auto;
  width: 100%;
}

.note-view {
  width: 100%;
  padding: 28px 32px;
  background-color: var(--surface-color);
  color: var(--text-dark);
  border-radius: var(--radius-lg);
  border: 1px solid var(--border-subtle);
  border-top: 5px solid var(--border-subtle);
  box-shadow: var(--shadow-md);
  margin-top: 20px;
}

/* Status accent bar matching NoteCard */
.note-view.Unread {
  border-top-color: var(--status-unread-accent);
  background-color: var(--surface-color);
  color: var(--text-dark);
}

.note-view.Reading {
  border-top-color: var(--status-reading-accent);
  background-color: var(--surface-color);
  color: var(--text-dark);
}

.note-view.Read {
  border-top-color: var(--status-read-accent);
  background-color: var(--surface-color);
  color: var(--text-dark);
}

.note-header {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: flex-start;
  gap: 14px 20px;
  padding-bottom: 18px;
  border-bottom: 1px solid var(--border-subtle);
}

.note-title-area {
  display: flex;
  align-items: center;
  gap: 10px;
  flex: 1 1 240px;
  min-width: 0;
}

.note-title {
  font-size: clamp(1.4rem, 3.5vw, 2rem);
  font-weight: 700;
  line-height: 1.25;
  color: var(--text-dark);
  cursor: pointer;
  overflow-wrap: break-word;
  min-width: 0;
}

.icon-btn {
  width: 34px;
  height: 34px;
  border-radius: var(--radius-sm);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background-color: transparent;
  color: var(--text-muted);
  cursor: pointer;
  flex-shrink: 0;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.icon-btn:hover {
  background-color: var(--surface-muted);
  color: var(--text-dark);
}

.note-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  align-items: center;
}

.note-meta .chip {
  font-size: 13.5px;
  padding: 6px 12px;
  min-height: 34px;
}

.note-toolbar {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  align-items: center;
  gap: 8px;
  margin-top: 16px;
}

.toolbar-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  min-height: 38px;
  padding: 6px 12px;
  border-radius: var(--radius-sm);
  background-color: var(--surface-muted);
  color: var(--text-secondary);
  border: 1px solid var(--border-subtle);
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.toolbar-btn:hover {
  background-color: #e6ecf5;
  color: var(--text-dark);
}

.toolbar-btn.active {
  background-color: var(--note-switch-bg);
  color: var(--note-switch-text);
  border-color: var(--note-switch-border);
}

.save-btn {
  background-color: var(--note-primary-bg);
  color: var(--note-primary-text);
  font-weight: 700;
  min-height: 38px;
}

.save-btn:hover {
  background-color: var(--note-primary-hover);
}

.note-content {
  white-space: pre-wrap;
  overflow-wrap: break-word;
  margin-top: 16px;
  font-size: 1rem;
  line-height: 1.75;
  color: var(--text-dark);
  padding: 12px 4px;
}

.editor-wrap {
  margin-top: 16px;
}

.note-editor {
  width: 100%;
  min-height: 360px;
  font-family: inherit;
  font-size: 1rem;
  line-height: 1.75;
  color: var(--text-dark);
  padding: 16px;
  border: 1.5px solid var(--border-input);
  border-radius: var(--radius-sm);
  background-color: var(--surface-muted);
  resize: vertical;
  white-space: pre-wrap;
  overflow-wrap: break-word;
}

.note-editor:focus {
  border-color: var(--note-switch-border);
  background-color: var(--surface-color);
}

.note-title-editor {
  font: inherit;
  font-weight: 700;
  font-size: clamp(1.35rem, 3vw, 1.85rem);
  line-height: 1.25;
  width: 100%;
  color: var(--text-dark);
  background: var(--surface-muted);
  padding: 4px 10px;
  border-radius: var(--radius-sm);
  border-bottom: 2px solid var(--note-switch-border);
}

.not-found-note {
  background-color: var(--surface-color);
  border-radius: var(--radius-lg);
  padding: 48px 24px;
  margin-top: 20px;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 14px;
  color: var(--text-secondary);
  box-shadow: var(--shadow-md);
}

@media (max-width: 640px) {
  .note-view {
    padding: 20px 16px;
  }

  .note-editor {
    min-height: 260px;
    padding: 12px;
  }

  .note-toolbar {
    justify-content: flex-start;
  }
}
</style>
