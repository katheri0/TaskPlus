<script setup>
import backBtn from '@/components/backBtn.vue';
import TaskList from '@/components/Tasks/TaskList.vue';
</script>

<template>
  <div class="tasks-view-wrap">
    <backBtn />
    <main>
      <TaskList />
    </main>
  </div>
</template>

<style scoped>
.tasks-view-wrap {
  max-width: 80rem;
  margin-inline: auto;
  width: 100%;
}

main {
  padding-top: 24px;
}

@media (max-width: 640px) {
  main {
    padding-top: 18px;
  }
}
</style>
