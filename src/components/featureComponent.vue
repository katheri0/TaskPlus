<script setup>
import { ArrowDown } from 'lucide-vue-next';
</script>

<template>
    <div class="feature-overview">
        <h2 class="feature-title">Features</h2>
        <p class="feature-subtitle">Easy, Fast and Reactive Note/Task Manager</p>

        <div class="feature-grid">
            <!-- Task Status -->
            <article class="feature-card">
                <div class="status-group">
                    <span class="status-badge Active">Active</span>
                    <span class="status-badge Inactive">Inactive</span>
                </div>
                <div class="arrow-wrap" aria-hidden="true">
                    <ArrowDown :size="28" :stroke-width="2" class="icon arrow-icon" />
                </div>
                <p class="feature-description">
                    <strong>Task Status</strong><br />
                    Track task activation
                </p>
            </article>

            <!-- Priority Status -->
            <article class="feature-card">
                <div class="status-group">
                    <span class="status-badge High-priority">High priority</span>
                    <span class="status-badge Med-priority">Med priority</span>
                    <span class="status-badge Low-priority">Low priority</span>
                </div>
                <div class="arrow-wrap" aria-hidden="true">
                    <ArrowDown :size="28" :stroke-width="2" class="icon arrow-icon" />
                </div>
                <p class="feature-description">
                    <strong>Task/Note Priority Status</strong><br />
                    Track notes and tasks by priority
                </p>
            </article>

            <!-- Read Status -->
            <article class="feature-card">
                <div class="status-group">
                    <span class="status-badge Read">Read</span>
                    <span class="status-badge Reading">Reading</span>
                    <span class="status-badge Unread">Unread</span>
                </div>
                <div class="arrow-wrap" aria-hidden="true">
                    <ArrowDown :size="28" :stroke-width="2" class="icon arrow-icon" />
                </div>
                <p class="feature-description">
                    <strong>Note Read Status</strong><br />
                    Track notes by read state
                </p>
            </article>
        </div>

        <!-- Future Feature -->
        <div class="feat-cen">
            <section class="future-feature">
                <strong class="S-feature">Future Feature</strong>
                <span class="status-badge status-interconnected">Interconnected</span>
                <p class="future-description">
                    Notes interconnecting with tasks, knowing exactly which note connects to which task.
                </p>
            </section>
        </div>
    </div>
</template>

<style scoped>
.feature-overview {
    width: 100%;
    max-width: 1100px;
    margin: 0 auto;
}

.feature-title {
    text-align: center;
    font-size: clamp(1.75rem, 3.5vw, 2.2rem);
    font-weight: 700;
    color: var(--text-dark);
    margin-bottom: 8px;
}

.feature-subtitle {
    text-align: center;
    font-size: clamp(1rem, 2vw, 1.25rem);
    font-weight: 500;
    color: var(--text-secondary);
    margin-bottom: 28px;
}

.feature-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 220px), 1fr));
    gap: 20px;
}

.feature-card {
    background-color: var(--surface-color);
    border: 1px solid var(--border-subtle);
    border-radius: 14px;
    padding: 22px 18px;
    box-shadow: var(--shadow-sm);
    text-align: center;
    display: flex;
    flex-direction: column;
    align-items: center;
}

.status-group {
    display: flex;
    flex-direction: column;
    gap: 6px;
    width: 100%;
    max-width: 220px;
}

.status-badge {
    padding: 7px 14px;
    border-radius: 10px;
    font-weight: 700;
    font-size: 14px;
    border: 1px solid transparent;
    display: inline-block;
    text-align: center;
}

.arrow-wrap {
    margin: 14px 0;
    margin-top: auto;
    padding-top: 14px;
    display: flex;
    justify-content: center;
}

.arrow-icon {
    color: var(--text-muted);
}

.feature-description {
    font-size: 0.95rem;
    line-height: 1.45;
    color: var(--text-secondary);
}

.feature-description strong {
    color: var(--text-dark);
}

.feat-cen {
    display: flex;
    justify-content: center;
    margin-top: 24px;
}

.future-feature {
    background-color: var(--surface-color);
    border: 1px solid var(--border-subtle);
    border-radius: var(--radius-lg);
    padding: 24px 20px;
    text-align: center;
    box-shadow: var(--shadow-sm);
    width: 100%;
    max-width: 680px;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 10px;
}

.status-interconnected {
    background-color: var(--status-interconnected-bg);
    color: var(--status-interconnected-text);
    border-color: var(--status-interconnected-border);
}

.S-feature {
    font-size: 20px;
    color: var(--text-dark);
}

.future-description {
    font-size: 0.98rem;
    line-height: 1.5;
    color: var(--text-secondary);
    max-width: 520px;
}
</style>
