<script setup>
import { RouterLink } from 'vue-router';
import { StickyNote, CheckSquare, ArrowRight } from 'lucide-vue-next';
import BackBtn from '@/components/backBtn.vue';
</script>

<template>
    <div class="forward-page">
        <BackBtn />

        <main id="features" class="forward-content">
            <h1>Welcome To TaskPlus Manager</h1>
            <p class="subtitle">Choose where you want to start</p>

            <div class="mockup">
                <div class="side note-side">
                    <span class="badge-glyph noteFont" aria-hidden="true">N+</span>
                    <RouterLink class="choice-btn note-btn" to="/notes">
                        <StickyNote :size="17" :stroke-width="2" class="icon" aria-hidden="true" />
                        <span>Go To Notes</span>
                        <ArrowRight :size="16" :stroke-width="2" class="icon" aria-hidden="true" />
                    </RouterLink>
                </div>

                <hr class="divider" aria-hidden="true" />

                <div class="side task-side">
                    <span class="badge-glyph taskFont" aria-hidden="true">T+</span>
                    <RouterLink class="choice-btn task-btn" to="/tasks">
                        <CheckSquare :size="17" :stroke-width="2" class="icon" aria-hidden="true" />
                        <span>Go To Tasks</span>
                        <ArrowRight :size="16" :stroke-width="2" class="icon" aria-hidden="true" />
                    </RouterLink>
                </div>
            </div>
        </main>
    </div>
</template>

<style scoped>
.forward-page {
    max-width: 80rem;
    margin-inline: auto;
    width: 100%;
    min-height: calc(100vh - 40px);
    display: flex;
    flex-direction: column;
    align-items: flex-start;
}

.forward-content {
    width: 100%;
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 32px 0;
}

h1 {
    text-align: center;
    color: var(--white-color);
    font-size: clamp(1.65rem, 4vw, 2.35rem);
    font-weight: 700;
    line-height: 1.2;
    text-shadow: 0 1px 2px rgba(26, 34, 51, 0.12);
}

.subtitle {
    margin-top: 8px;
    margin-bottom: 28px;
    color: rgba(255, 255, 255, 0.95);
    font-weight: 500;
    font-size: 1rem;
    text-align: center;
}

.mockup {
    width: 100%;
    max-width: 580px;
    min-height: 320px;
    background: var(--surface-color);
    padding: 32px 28px;
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-md);
    display: flex;
    justify-content: space-evenly;
    align-items: center;
    gap: 24px;
}

.side {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 24px;
    min-width: 0;
}

.badge-glyph {
    font-family: Georgia, "Times New Roman", serif;
    font-style: italic;
    font-weight: 800;
    font-size: clamp(3.5rem, 11vw, 5.75rem);
    line-height: 1;
    letter-spacing: -0.04em;
    user-select: none;
}

.noteFont {
    color: var(--note-primary-bg);
}

.taskFont {
    color: var(--secondary-color);
}

.divider {
    width: 2px;
    align-self: stretch;
    min-height: 180px;
    border: none;
    background-color: var(--border-subtle);
}

.choice-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    min-height: 44px;
    padding: 10px 18px;
    border-radius: 10px;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
    text-align: center;
    text-decoration: none;
    white-space: nowrap;
    transition: transform 0.15s ease, filter 0.15s ease;
}

.choice-btn:hover {
    filter: brightness(0.96);
    transform: translateY(-1px);
}

.note-btn {
    background-color: var(--note-switch-bg);
    color: var(--note-switch-text);
    border: 1.5px solid var(--note-switch-border);
}

.task-btn {
    background-color: var(--task-switch-bg);
    color: var(--task-switch-text);
    border: 1.5px solid var(--task-switch-border);
}

@media (max-width: 560px) {
    .mockup {
        flex-direction: column;
        padding: 28px 20px;
        gap: 20px;
        min-height: auto;
    }

    .divider {
        width: 100%;
        height: 2px;
        min-height: 0;
    }

    .choice-btn {
        width: 100%;
        max-width: 260px;
    }
}
</style>
