<script setup>
import { RouterLink } from 'vue-router';
import { ArrowRight } from 'lucide-vue-next';
import TaskCard from '@/components/Tasks/TaskCard.vue';
import NoteCard from '../NoteCard.vue';

const mockTask = {
  id: 'mock-1',
  name: 'Hosting & infrastructure',
  description: 'Define hosting, domain and infrastructure for the portfolio website.',
  status: 'Active',
  priorityStatus: 'High priority',
  completed: false,
};
</script>

<template>
  <section id="Home" class="home">
    <div class="home__container">
      <aside class="home__left">
        <h1 class="home__title">
          Level Up
          <span class="home__with">With</span>
          <span class="home__brand">TaskPlus</span>
        </h1>

        <p class="home__subtitle">Task/Note Manager</p>

        <p class="home__note">No Signup / Login — straight to work</p>

        <RouterLink to="/forward" class="btn cta-btn">
          <span>Try It Now</span>
          <ArrowRight :size="18" :stroke-width="2.2" class="icon" aria-hidden="true" />
        </RouterLink>
      </aside>

      <figure class="home__right">
        <div class="hero">
          <div class="hero-row hero-row-top">
            <NoteCard class="hero-card" />
            <div class="hero-text hero-text-right">
              make<br />a Note
            </div>
          </div>

          <img class="hero-arrow" src="/src/assets/images/Arrow 1.svg" alt="" aria-hidden="true" />

          <div class="hero-row hero-row-bottom">
            <div class="hero-text hero-text-left">
              make a<br />Task for it
            </div>
            <TaskCard :task="mockTask" class="hero-card hero-card-task" />
          </div>
        </div>
      </figure>
    </div>
  </section>
</template>

<style scoped>
.home {
  width: 100%;
  display: flex;
  justify-content: center;
}

.home__container {
  width: 100%;
  max-width: var(--container-max);
  display: grid;
  grid-template-columns: minmax(0, 0.85fr) minmax(0, 1.15fr);
  gap: clamp(1.5rem, 4vw, 2.5rem);
  align-items: center;
  padding: 12px 0;
}

.home__left {
  min-width: 0;
}

.home__title {
  font-size: clamp(2.1rem, 4.5vw, 3rem);
  line-height: 1.08;
  font-weight: 700;
  color: var(--white-color);
  margin-bottom: 12px;
  text-shadow: 0 1px 2px rgba(26, 34, 51, 0.12);
}

.home__with {
  font-weight: 500;
  display: block;
  font-size: clamp(1.7rem, 3.5vw, 2.25rem);
  color: var(--white-color);
  margin-top: 4px;
}

.home__brand {
  display: inline-block;
  font-weight: 800;
  font-size: clamp(2.3rem, 5vw, 3.1rem);
  color: var(--white-color);
  margin-top: 4px;
}

.home__subtitle {
  color: rgba(255, 255, 255, 0.96);
  font-weight: 600;
  margin: 14px 0 8px;
  font-size: clamp(1.35rem, 3vw, 2.15rem);
  line-height: 1.2;
}

.home__note {
  margin: 12px 0 22px;
  color: var(--text-dark);
  font-weight: 600;
  font-size: clamp(0.95rem, 1.5vw, 1.05rem);
}

.cta-btn {
  background: var(--secondary-color);
  color: var(--white-color);
  padding: 12px 22px;
  min-height: 46px;
  border-radius: 10px;
  font-weight: 700;
  font-size: 16px;
  box-shadow: 0 4px 0 rgba(0, 0, 0, 0.12);
}

.cta-btn:hover {
  background: var(--secondary-hover);
}

.home__right {
  width: 100%;
  min-width: 0;
  display: flex;
  justify-content: center;
}

.hero {
  width: 100%;
  max-width: 720px;
  padding: clamp(16px, 2.5vw, 24px);
  border-radius: 24px;
  background-color: var(--surface-color);
  box-shadow: var(--shadow-md);
}

.hero-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.hero-card {
  flex: 1 1 auto;
  min-width: 0;
  max-width: 440px;
}

.hero-card-task {
  border: 1.5px solid var(--text-dark);
  border-radius: var(--radius-lg);
}

.hero-text {
  font-size: clamp(1.35rem, 2.5vw, 2rem);
  font-weight: 700;
  line-height: 1.12;
  color: var(--text-dark);
  flex-shrink: 0;
}

.hero-text-right {
  text-align: left;
}

.hero-text-left {
  text-align: right;
}

.hero-arrow {
  display: block;
  margin: 8px auto;
  width: clamp(110px, 34%, 210px);
  height: auto;
}

@media (max-width: 1024px) {
  .home__container {
    grid-template-columns: 1fr;
    text-align: center;
  }

  .home__left {
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .hero {
    max-width: 660px;
  }
}

@media (max-width: 640px) {
  .hero {
    padding: 14px;
    border-radius: 18px;
  }

  .hero-row {
    flex-direction: column;
    align-items: stretch;
    gap: 10px;
  }

  .hero-row-top {
    flex-direction: column-reverse;
  }

  .hero-text {
    text-align: center;
  }

  .hero-text br {
    display: none;
  }

  .hero-card {
    max-width: 100%;
  }

  .hero-arrow {
    width: 120px;
    margin: 6px auto;
  }
}
</style>
