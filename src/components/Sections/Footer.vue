<script>
</script>

<template>
  <footer class="footer">
    <div class="footer__container">
      <p class="footer__brand">© 2026 — <span class="footer__highlight">katheri / TaskPlus</span></p>
      <nav class="footer__nav" aria-label="Footer links">
        <a class="footer__link" href="https://github.com/katheri0" target="_blank" rel="noopener noreferrer">GitHub</a>
        <a class="footer__link" href="#">LinkedIn</a>
        <a class="footer__link" href="#">Portfolio</a>
      </nav>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  color: var(--text-dark);
  border-top: 1px solid rgba(26, 34, 51, 0.14);
  padding: 20px 8px;
  margin-top: auto;
}

.footer__container {
  max-width: var(--container-max);
  margin: 0 auto;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.footer__brand {
  margin: 0;
  font-style: italic;
  font-weight: 600;
  font-size: 15px;
  line-height: 1.3;
  letter-spacing: 0.2px;
}

.footer__highlight {
  font-style: italic;
}

.footer__nav {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 16px;
  align-items: center;
  justify-content: center;
}

.footer__link {
  color: var(--text-dark);
  text-decoration: none;
  font-weight: 600;
  font-style: italic;
  font-size: 15px;
  padding: 8px 10px;
  border-radius: 6px;
  min-height: 40px;
  display: inline-flex;
  align-items: center;
  transition: background-color 0.15s ease;
}

.footer__link:hover {
  text-decoration: underline;
  background-color: rgba(255, 255, 255, 0.35);
}

@media (max-width: 640px) {
  .footer__container {
    flex-direction: column;
    align-items: center;
    text-align: center;
  }
}
</style>
