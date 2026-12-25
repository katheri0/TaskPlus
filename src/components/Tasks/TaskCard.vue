<script setup>
import { ref, computed } from 'vue';
import { Trash2, Pencil, Check } from 'lucide-vue-next';

const props = defineProps({
  task: {
    type: Object,
    required: true,
    default: () => ({})
  }
});

const emit = defineEmits([
  'toggleStatus',
  'togglePriority',
  'delete',
  'edit',
  'toggleCompleted'
]);

const SHOWFDes = ref(false);
const MAX_PREVIEW_LENGTH = 100;
const isLongDescription = computed(() => (props.task.description || '').length > MAX_PREVIEW_LENGTH);

const togshowFdes = () => {
  SHOWFDes.value = !SHOWFDes.value;
};

const truncatedDes = computed(() => {
  const description = props.task.description || '';
  if (!SHOWFDes.value && isLongDescription.value) {
    return description.substring(0, MAX_PREVIEW_LENGTH).trimEnd() + '...';
  }
  return description;
});

function getStatusClassPriority(statusText) {
  if (statusText === 'High priority') return 'High-priority';
  if (statusText === 'Med priority') return 'Med-priority';
  if (statusText === 'Low priority') return 'Low-priority';
  return '';
}

function getStatusClass(statusText) {
  if (statusText === 'Active') return 'Active';
  if (statusText === 'Inactive') return 'Inactive';
  return '';
}
</script>

<template>
  <article class="task" :class="{ 'is-completed': task.completed }">
    <div class="task__header">
      <h3 class="task__title">{{ task.name }}</h3>
      <div class="task__badges">
        <button
          type="button"
          class="chip"
          :class="getStatusClass(task.status)"
          :title="`Status: ${task.status}. Click to change.`"
          @click="emit('toggleStatus', task.id)"
        >
          {{ task.status }}
        </button>
        <button
          type="button"
          class="chip"
          :class="getStatusClassPriority(task.priorityStatus)"
          :title="`Priority: ${task.priorityStatus}. Click to change.`"
          @click="emit('togglePriority', task.id)"
        >
          {{ task.priorityStatus }}
        </button>
      </div>
    </div>

    <p class="task__description">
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

    <div class="task__footer">
      <div class="task__actions">
        <button
          type="button"
          @click="emit('delete', task.id)"
          class="action-btn Delete-btn"
          aria-label="Delete task"
        >
          <Trash2 :size="15" :stroke-width="2" class="icon" aria-hidden="true" />
          <span>Delete</span>
        </button>

        <button
          type="button"
          @click="emit('edit', task.id)"
          class="action-btn Edit-btn"
          aria-label="Edit task"
        >
          <Pencil :size="15" :stroke-width="2" class="icon" aria-hidden="true" />
          <span>Edit</span>
        </button>
      </div>

      <label class="task-check">
        <input
          type="checkbox"
          class="sr-checkbox"
          :checked="task.completed"
          @change="emit('toggleCompleted', task.id)"
        />
        <span class="checkbox-visual" aria-hidden="true">
          <Check v-if="task.completed" :size="12" :stroke-width="3" />
        </span>
        <span class="checkbox-label">{{ task.completed ? 'Done' : 'To-Do' }}</span>
      </label>
    </div>
  </article>
</template>

<style scoped>
.task {
  display: flex;
  flex-direction: column;
  background-color: var(--surface-color);
  color: var(--text-dark);
  padding: 20px;
  border-radius: var(--radius-md);
  border: 1px solid var(--border-subtle);
  box-shadow: var(--shadow-sm);
  min-width: 0;
  transition: box-shadow 0.2s ease, opacity 0.15s ease;
}

.task:hover {
  box-shadow: var(--shadow-md);
}

.task.is-completed .task__title {
  text-decoration: line-through;
  color: var(--text-muted);
}

.task__header {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: flex-start;
  gap: 8px 12px;
}

.task__title {
  font-size: 18px;
  font-weight: 700;
  line-height: 1.3;
  color: var(--text-dark);
  flex: 1 1 140px;
  min-width: 0;
  overflow-wrap: break-word;
}

.task__badges {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  align-items: center;
}

.task__description {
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

.task__footer {
  margin-top: auto;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.task__actions {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  align-items: center;
}

.task-check {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  cursor: pointer;
  min-height: 36px;
  padding: 4px 8px;
  border-radius: var(--radius-sm);
  user-select: none;
  position: relative;
}

.task-check:hover {
  background-color: var(--surface-muted);
}

.sr-checkbox {
  position: absolute;
  opacity: 0;
  width: 1px;
  height: 1px;
}

.checkbox-visual {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  border: 1.5px solid var(--border-input);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background-color: var(--surface-color);
  color: var(--white-color);
  transition: background-color 0.15s ease, border-color 0.15s ease;
}

.sr-checkbox:checked + .checkbox-visual {
  background-color: var(--secondary-color);
  border-color: var(--secondary-color);
}

.sr-checkbox:focus-visible + .checkbox-visual {
  outline: 2px solid var(--focus-ring);
  outline-offset: 2px;
}

.checkbox-label {
  font-size: 13.5px;
  font-weight: 600;
  color: var(--text-dark);
}
</style>
