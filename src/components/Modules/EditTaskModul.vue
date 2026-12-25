<script setup>
import { Check } from 'lucide-vue-next';
import { useTasksStore } from '@/stores/TasksStore';
const tasksStore = useTasksStore();
</script>

<template>
    <div class="edit-task">
        <h3>Edit task</h3>
        <div class="field">
            <label for="edit-task-title">Title*</label>
            <input
                id="edit-task-title"
                v-model="tasksStore.editedTask.name"
                type="text"
                placeholder="Enter a title..."
            />
        </div>

        <div class="field">
            <label for="edit-task-description">Description*</label>
            <textarea
                id="edit-task-description"
                v-model="tasksStore.editedTask.description"
                rows="4"
                placeholder="Enter a description..."
            ></textarea>
        </div>

        <div class="btn-div">
            <button type="button" @click="tasksStore.updateTask()" class="btn submit-btn">
                <Check :size="18" :stroke-width="2.2" class="icon" aria-hidden="true" />
                <span>Save Changes</span>
            </button>
        </div>
    </div>
</template>

<style scoped>
.edit-task {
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

.edit-task input,
.edit-task textarea {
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

.edit-task input:focus,
.edit-task textarea:focus {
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
