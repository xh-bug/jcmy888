<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()
const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="home">
    <header class="header">
      <button class="brand" type="button" aria-label="佳成贸易首页" @click="router.push('/')">
        <span class="brand-mark">JC</span>
        <span>佳成贸易</span>
      </button>
      <details class="tools-dropdown">
        <summary class="nav-link">工具中心 <span class="chevron" aria-hidden="true">⌄</span></summary>
        <div class="dropdown-menu">
          <!-- <button type="button" @click="router.push('/account')">账号解析（原版） <span aria-hidden="true">→</span></button> -->
          <button type="button" @click="router.push('/account2')">账号解析<span aria-hidden="true">→</span></button>
        </div>
      </details>
    </header>

    <main class="hero">
      <span class="eyebrow">跨境电商服务</span>
      <h1>让好产品<br>走向世界。</h1>
      <p>专注全球市场运营与本地增长。</p>
    </main>

    <footer class="footer">佳成贸易 © {{ currentYear }}</footer>
  </div>
</template>

<style scoped>
.home {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: #f8f9f6;
  color: #1d2b23;
}

.header {
  height: 72px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 clamp(20px, 6vw, 80px);
  border-bottom: 1px solid #e8ebe6;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 0;
  border: 0;
  background: transparent;
  color: inherit;
  font-size: 14px;
  font-weight: 650;
  text-decoration: none;
  cursor: pointer;
}

.brand-mark {
  width: 32px;
  height: 32px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: #254735;
  color: white;
  font-size: 10px;
  letter-spacing: -.04em;
}

.nav-link {
  display: flex;
  align-items: center;
  gap: 6px;
  border: 0;
  background: transparent;
  color: #52665a;
  font: inherit;
  font-size: 13px;
  cursor: pointer;
  list-style: none;
}

.nav-link::-webkit-details-marker { display: none; }

.tools-dropdown { position: relative; }

.chevron { transition: transform .15s ease; }
.tools-dropdown[open] .chevron { transform: rotate(180deg); }

.dropdown-menu {
  position: absolute;
  top: calc(100% + 10px);
  right: 0;
  z-index: 2;
  min-width: 160px;
  padding: 5px;
  border: 1px solid #e8ebe6;
  border-radius: 8px;
  background: #fff;
  box-shadow: 0 8px 24px rgb(29 43 35 / 10%);
}

.dropdown-menu button {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 12px;
  border: 0;
  border-radius: 5px;
  background: transparent;
  color: #354b3d;
  font: inherit;
  font-size: 13px;
  text-align: left;
  cursor: pointer;
}

.dropdown-menu button:hover { background: #f3f6f2; }

.hero {
  width: min(100% - 40px, 760px);
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  margin: 0 auto;
  padding: 80px 0;
}

.eyebrow {
  color: #718176;
  font-size: 12px;
  letter-spacing: .12em;
}

h1 {
  margin: 22px 0 16px;
  color: #20372a;
  font-family: Georgia, "Songti SC", serif;
  font-size: clamp(52px, 9vw, 88px);
  font-weight: 500;
  letter-spacing: -.06em;
  line-height: 1.12;
}

.hero p {
  margin: 0;
  color: #77847b;
  font-size: 15px;
  line-height: 1.8;
}

.footer {
  padding: 20px clamp(20px, 6vw, 80px);
  border-top: 1px solid #e8ebe6;
  color: #89948c;
  font-size: 11px;
}

@media (max-width: 520px) {
  .header { height: 64px; }
  .hero { width: calc(100% - 40px); }
}
</style>
