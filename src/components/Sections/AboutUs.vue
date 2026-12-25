<script setup>
</script>

<template>
    <section id="about-Us" class="warp">
        <div class="mockup">
            <h2>About</h2>

            <div class="about-layout">
                <img alt="TaskPlus logo illustration" src="/src/assets/images/about-logo.svg" class="mockup__image" />
                <div class="about-text">
                    <p>
                        TaskPlus is a lightweight web app to manage your Notes &amp; Tasks and organize them based on statuses (priority, read state, and activeness).
                    </p>
                    <p>
                        Created by Katheri Saleh, a front-end developer, using HTML, CSS, JavaScript, and Vue.js — with localStorage persistence for your Notes and Tasks.
                    </p>
                </div>
            </div>
        </div>
    </section>
</template>

<style scoped>
.warp {
    display: flex;
    justify-content: center;
    width: 100%;
}

.mockup {
    width: 100%;
    max-width: 950px;
    background: var(--surface-color);
    padding: clamp(24px, 4vw, 40px) clamp(18px, 4vw, 36px);
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-md);
}

h2 {
    text-align: center;
    color: var(--text-dark);
    font-size: clamp(1.75rem, 3.5vw, 2.2rem);
    font-weight: 700;
    margin-bottom: clamp(20px, 3vw, 32px);
}

.about-layout {
    display: flex;
    align-items: center;
    gap: clamp(20px, 4vw, 40px);
}

.mockup__image {
    width: clamp(180px, 36%, 320px);
    height: auto;
    display: block;
    border-radius: var(--radius-sm);
    flex-shrink: 0;
}

.about-text {
    display: flex;
    flex-direction: column;
    gap: 18px;
    color: var(--text-dark);
    font-size: clamp(1rem, 2vw, 1.25rem);
    font-weight: 600;
    line-height: 1.55;
    min-width: 0;
}

@media (max-width: 768px) {
    .about-layout {
        flex-direction: column;
        text-align: center;
    }

    .mockup__image {
        width: min(100%, 240px);
    }
}
</style>
