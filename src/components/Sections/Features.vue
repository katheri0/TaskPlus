<script setup>
import featurecomponent from '../featureComponent.vue';
</script>

<template>
    <section id="features" class="warp">
        <div class="mockup">
            <featurecomponent />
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
    padding: clamp(20px, 4vw, 36px) clamp(16px, 3vw, 28px);
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-md);
}
</style>
