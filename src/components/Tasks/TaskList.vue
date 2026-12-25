<script setup>
import { Plus, CheckSquare } from 'lucide-vue-next';
import TaskCard from '@/components/Tasks/TaskCard.vue';
import Filter from '@/components/Filter.vue';
import ModulWindow from '@/components/Modules/ModulWindow.vue';
import AddTaskModul from '@/components/Modules/AddTaskModul.vue';
import EditTaskModul from '@/components/Modules/EditTaskModul.vue';
import SwitchBtn from '../switchBtn.vue';
import { useModulStore } from '@/stores/ModulStore';
import { useTasksStore } from '@/stores/TasksStore';

const taskStore = useTasksStore();
const ModulStore = useModulStore();
</script>

<template>
  <div class="tasks-page">
    <header class="header">
      <div class="header-side">
        <h1>TaskPlus - Tasks Manager</h1>
      </div>
      <div class="header-side">
        <button type="button" @click="ModulStore.openAddModule()" class="btn secondary">
          <Plus :size="18" :stroke-width="2.4" class="icon" aria-hidden="true" />
          <span>Add a Task</span>
        </button>
      </div>
    </header>

    <div class="toolbar">
      <SwitchBtn />
    </div>

    <Filter
      :filter-value="taskStore.filterBY"
      :options="[
        { label: 'To-Do', value: 'To-Do' },
        { label: 'Done', value: 'Done' }
      ]"
      :on-select="taskStore.setFilter"
      :on-clear="() => taskStore.setFilter('')"
    />

    <div v-if="taskStore.filteredTasks.length" class="tasks">
      <TaskCard
        v-for="task in taskStore.filteredTasks"
        :key="task.id"
        :task="task"
        @toggle-status="taskStore.toggleStatus"
        @toggle-priority="taskStore.togglPriorityeStatus"
        @delete="taskStore.deleteTask"
        @edit="taskStore.startEditTask"
        @toggle-completed="taskStore.toggleCompleted"
      />
    </div>

    <div v-else class="empty-state">
      <CheckSquare :size="36" :stroke-width="1.6" class="icon empty-icon" aria-hidden="true" />
      <p v-if="taskStore.filterBY">
        No tasks match the "{{ taskStore.filterBY }}" filter.
      </p>
      <p v-else>No tasks yet. Create your first task to get started.</p>
    </div>

    <ModulWindow v-if="ModulStore.isActive">
      <AddTaskModul v-if="ModulStore.activeModule === 'add'" />
      <EditTaskModul v-if="ModulStore.activeModule === 'edit'" />
    </ModulWindow>
  </div>
</template>

<style scoped>
.tasks-page {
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

.tasks {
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
  color: var(--secondary-color);
  opacity: 0.75;
}

@media (max-width: 1024px) {
  .tasks {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .tasks {
    grid-template-columns: 1fr;
    gap: 14px;
  }

  .header .header-side:last-child {
    width: 100%;
  }

  .header .btn {
    width: 100%;
  }
}
</style>
