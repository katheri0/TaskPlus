<script setup>
import { MessageCircle, Github } from 'lucide-vue-next';
</script>

<template>
    <section id="developer" class="developer-section">
        <div class="profileCard">
            <h2 class="title">Developer</h2>

            <div class="contentGrid">
                <!-- LEFT SIDE -->
                <div class="skillsColumn">
                    <h3 class="sectionTitle">UX/UI Designer</h3>

                    <div class="toolsLayout">
                        <div class="uxBox">
                            <img src="/src/assets/images/ux.png" class="uxIcon" alt="UX" />
                        </div>

                        <div class="smallIconsColumn">
                            <div class="smallItem">
                                <img src="/src/assets/images/Figma.png" class="smallIcon" alt="Figma" />
                                <span>Figma</span>
                            </div>

                            <div class="smallItem">
                                <img src="/src/assets/images/XD.png" class="smallIcon" alt="XD" />
                                <span>XD</span>
                            </div>
                        </div>
                    </div>

                    <h3 class="sectionTitle">Front-end Developer</h3>

                    <div class="skillsIcons">
                        <img src="/src/assets/images/Vue.js.png" class="skillIcon" alt="Vue.js" />
                        <img src="/src/assets/images/html.png" class="skillIcon" alt="HTML" />
                        <img src="/src/assets/images/css.png" class="skillIcon" alt="CSS" />
                        <img src="/src/assets/images/js.png" class="skillIcon" alt="JavaScript" />
                    </div>
                </div>

                <!-- RIGHT SIDE -->
                <div class="previewColumn">
                    <div class="imageFrame">
                        <img src="/src/assets/images/profileHole.png" class="profileImage" alt="Katheri Saleh profile" />
                    </div>

                    <p class="profileName">Katheri Saleh</p>

                    <div class="contactRow">
                        <span class="contactItem">
                            <MessageCircle :size="18" :stroke-width="2" class="icon contactIcon" aria-hidden="true" />
                            <span>778484033</span>
                        </span>

                        <a
                            class="contactItem contactLink"
                            href="https://github.com/katheri0"
                            target="_blank"
                            rel="noopener noreferrer"
                        >
                            <Github :size="18" :stroke-width="2" class="icon contactIcon" aria-hidden="true" />
                            <span>@Katheri0</span>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>

<style scoped>
.developer-section {
    display: flex;
    justify-content: center;
    width: 100%;
}

.profileCard {
    width: 100%;
    max-width: 950px;
    background: var(--surface-color);
    padding: clamp(24px, 4vw, 36px) clamp(18px, 4vw, 32px);
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-md);
}

.title {
    text-align: center;
    margin-bottom: clamp(20px, 3vw, 32px);
    font-size: clamp(1.75rem, 3.5vw, 2.2rem);
    font-weight: 700;
    color: var(--text-dark);
}

.contentGrid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: clamp(24px, 4vw, 36px);
    align-items: center;
}

.skillsColumn {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 16px;
    min-width: 0;
}

.sectionTitle {
    color: var(--text-dark);
    font-size: clamp(1.2rem, 2.5vw, 1.5rem);
    font-weight: 700;
    text-align: center;
    margin-top: 8px;
}

.toolsLayout {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 24px;
    flex-wrap: wrap;
}

.uxBox {
    width: 104px;
    height: 104px;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-shrink: 0;
}

.uxIcon {
    width: 100%;
    height: 100%;
    object-fit: contain;
}

.smallIconsColumn {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.smallItem {
    display: flex;
    align-items: center;
    gap: 10px;
    color: var(--text-dark);
    font-size: 16px;
    font-weight: 600;
}

.smallIcon {
    width: 36px;
    height: 36px;
    object-fit: contain;
    flex-shrink: 0;
}

.skillsIcons {
    display: flex;
    flex-wrap: wrap;
    gap: 16px;
    justify-content: center;
    align-items: center;
}

.skillIcon {
    width: 52px;
    height: 52px;
    object-fit: contain;
}

.previewColumn {
    display: flex;
    flex-direction: column;
    align-items: center;
    min-width: 0;
}

.imageFrame {
    width: min(100%, 280px);
    aspect-ratio: 1;
    display: flex;
    justify-content: center;
    align-items: center;
}

.profileImage {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 50%;
}

.profileName {
    color: var(--text-dark);
    font-size: 22px;
    margin-top: 16px;
    font-weight: 700;
    text-align: center;
}

.contactRow {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    align-items: center;
    gap: 12px 20px;
    margin-top: 12px;
    font-size: 15.5px;
}

.contactItem {
    display: inline-flex;
    align-items: center;
    gap: 7px;
    color: var(--text-secondary);
    font-weight: 600;
    min-height: 36px;
    padding: 4px 8px;
    border-radius: var(--radius-sm);
}

.contactLink {
    text-decoration: none;
    color: var(--text-dark);
    transition: background-color 0.15s ease;
}

.contactLink:hover {
    background-color: var(--surface-muted);
    color: var(--secondary-color);
}

.contactIcon {
    color: var(--secondary-color);
}

@media (max-width: 768px) {
    .contentGrid {
        grid-template-columns: 1fr;
    }

    .previewColumn {
        order: -1;
    }

    .imageFrame {
        width: min(100%, 220px);
    }
}
</style>
