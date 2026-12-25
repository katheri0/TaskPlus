<script setup>
import { RouterLink } from 'vue-router';
import { AlertTriangle, Home } from 'lucide-vue-next';
</script>

<template>
    <div class="not-found">
        <div class="container not-found__content">
            <AlertTriangle :size="56" :stroke-width="1.8" class="icon not-found__icon" aria-hidden="true" />

            <h1 class="not-found__code">404</h1>

            <p class="not-found__title">
                عفواً! لم يتم العثور على الصفحة
            </p>

            <p class="not-found__description">
                الصفحة التي تبحث عنها غير موجودة أو تم نقلها.
            </p>

            <RouterLink to="/" class="btn primary not-found__action">
                <Home :size="18" :stroke-width="2" class="icon" aria-hidden="true" />
                <span>العودة الى الصفحة الرئيسية</span>
            </RouterLink>
        </div>
    </div>
</template>

<style scoped>
.not-found {
    min-height: calc(100vh - 40px);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 32px 16px;
    background-color: #799eda;
    color: var(--white-color);
    border-radius: 24px;
}

.not-found__content {
    text-align: center;
    display: flex;
    flex-direction: column;
    align-items: center;
}

.not-found__icon {
    margin-bottom: 1.25rem;
}

.not-found__code {
    font-size: clamp(4rem, 15vw, 6rem);
    font-weight: 700;
    line-height: 1;
}

.not-found__title {
    font-size: clamp(1.2rem, 3.5vw, 1.5rem);
    font-weight: 600;
    margin-top: 1rem;
}

.not-found__description {
    margin-top: 0.75rem;
    margin-bottom: 2rem;
    max-width: 420px;
}

.not-found__action {
    padding-inline: 1.25rem;
    min-height: 44px;
}
</style>
