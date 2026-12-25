<script setup>
import { Plus } from 'lucide-vue-next';
import { useTasksStore } from '@/stores/TasksStore';
const taskstore = useTasksStore();

let newTask = { status: "Active", priorityStatus: "Med priority", completed: false };
</script>

<template>
    <div class="add-task">
        <h3>Add a new task</h3>
        <div class="field">
            <div class="label-row">
                <label for="add-task-title">Title*</label>
                <span class="hint">Statuses start with default values — click badges to change</span>
            </div>
            <input
                id="add-task-title"
                v-model="newTask.name"
                type="text"
                name="title"
                placeholder="Enter a title..."
            />
        </div>

        <div class="field">
            <label for="add-task-description">Description*</label>
            <textarea
                id="add-task-description"
                v-model="newTask.description"
                name="description"
                rows="4"
                placeholder="Enter a description..."
            ></textarea>
        </div>

        <div class="btn-div">
            <button type="button" @click="taskstore.addTask(newTask)" class="btn submit-btn">
                <Plus :size="18" :stroke-width="2.2" class="icon" aria-hidden="true" />
                <span>Add Task</span>
            </button>
        </div>
    </div>
</template>

<style scoped>
.add-task {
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
    color: var(--text-secondary);
}

.add-task input,
.add-task textarea {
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

.add-task input:focus,
.add-task textarea:focus {
    border-color: var(--secondary-color);
}

.submit-btn {
    width: 100%;
    max-width: 247px;
    min-height: 44px;
    background-color: var(--secondary-color);
    color: var(--white-color);
    font-size: 16px;
    font-weight: 700;
}

.submit-btn:hover {
    background-color: var(--secondary-hover);
}

.btn-div {
    display: flex;
    align-items: center;
    justify-content: center;
    margin-top: 4px;
}
</style>
