<script setup>
import { useNotesStore } from '@/stores/NotesStore';
import { ref, computed } from 'vue';
import { RouterLink } from 'vue-router';
import { Trash2, Pencil, Eye } from 'lucide-vue-next';

const notesStore = useNotesStore();
const props = defineProps({ note: { type: Object, required: true } });
const SHOWFDes = ref(false);

const MAX_PREVIEW_LENGTH = 110;
const isLongDescription = computed(() => (props.note.description || '').length > MAX_PREVIEW_LENGTH);

const togshowFdes = () => {
  SHOWFDes.value = !SHOWFDes.value;
};

const truncatedDes = computed(() => {
  const description = props.note.description || '';
  if (!SHOWFDes.value && isLongDescription.value) {
    return description.substring(0, MAX_PREVIEW_LENGTH).trimEnd() + '...';
  }
  return description;
});
</script>

<template>
  <article class="note-card" :class="notesStore.getStatusClass(note.status)">
    <div class="note-card__header">
      <h3 class="note-card__title">{{ note.name }}</h3>

      <div class="note-card__badges">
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
    </div>

    <p class="note-card__description">
      {{ truncatedDes }}
      <button
        v-if="isLongDescription"
        type="button"
        class="more"
        @click="togshowFdes()"
      >
        {{ SHOWFDes ? 'Less' : 'More' }}
      </button>
    </p>

    <div class="note-card__actions">
      <button
        type="button"
        class="action-btn Delete-btn"
        @click="notesStore.deleteNote(note.id)"
        aria-label="Delete note"
      >
        <Trash2 :size="15" :stroke-width="2" class="icon" aria-hidden="true" />
        <span>Delete</span>
      </button>

      <button
        type="button"
        class="action-btn Edit-btn"
        @click="notesStore.startEditNote(note.id)"
        aria-label="Edit note"
      >
        <Pencil :size="15" :stroke-width="2" class="icon" aria-hidden="true" />
        <span>Edit</span>
      </button>

      <RouterLink
        class="action-btn View-btn"
        :to="{ name: 'NoteViewing', params: { id: note.id } }"
        aria-label="View note"
      >
        <Eye :size="15" :stroke-width="2" class="icon" aria-hidden="true" />
        <span>View</span>
      </RouterLink>
    </div>
  </article>
</template>

<style scoped>
.note-card {
  display: flex;
  flex-direction: column;
  background-color: var(--surface-color);
  color: var(--text-dark);
  padding: 20px;
  border-radius: var(--radius-md);
  border: 1px solid var(--border-subtle);
  border-top: 4px solid var(--border-subtle);
  box-shadow: var(--shadow-sm);
  min-width: 0;
  min-height: 185px;
  transition: box-shadow 0.2s ease, transform 0.15s ease;
}

.note-card:hover {
  box-shadow: var(--shadow-md);
}

/* Consistent status accent bar matching badge palette */
.note-card.Unread {
  border-top-color: var(--status-unread-accent);
  background-color: var(--surface-color);
  color: var(--text-dark);
}

.note-card.Reading {
  border-top-color: var(--status-reading-accent);
  background-color: var(--surface-color);
  color: var(--text-dark);
}

.note-card.Read {
  border-top-color: var(--status-read-accent);
  background-color: var(--surface-color);
  color: var(--text-dark);
}

.note-card__header {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: flex-start;
  gap: 8px 12px;
}

.note-card__title {
  font-size: 18px;
  font-weight: 700;
  line-height: 1.3;
  color: var(--text-dark);
  flex: 1 1 140px;
  min-width: 0;
  overflow-wrap: break-word;
}

.note-card__badges {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  align-items: center;
}

.note-card__description {
  margin-top: 14px;
  margin-bottom: 20px;
  font-size: 14.5px;
  font-weight: 400;
  line-height: 1.55;
  color: var(--text-secondary);
  white-space: pre-wrap;
  overflow-wrap: break-word;
}

.more {
  background: transparent;
  cursor: pointer;
  color: var(--secondary-color);
  font-weight: 600;
  font-size: 13.5px;
  padding: 0 4px;
  text-decoration: underline;
  text-underline-offset: 2px;
}

.more:hover {
  color: var(--secondary-hover);
}

.note-card__actions {
  margin-top: auto;
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  align-items: center;
}
</style>
