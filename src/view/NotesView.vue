<script setup>
import BackButton from '@/components/backBtn.vue';
import NoteList from '@/components/Notes/NoteList.vue';
</script>

<template>
  <div class="notes-view-wrap">
    <BackButton />
    <main>
      <NoteList />
    </main>
  </div>
</template>

<style scoped>
.notes-view-wrap {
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
