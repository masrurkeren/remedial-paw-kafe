<script lang="ts">
  import type { Snippet } from "svelte";
  import { sesi } from "#lib/auth.svelte.ts";

  let { children }: { children: Snippet } = $props();
</script>

<header class="navbar">
  <div class="nav-inner">
    <a href="/" class="brand">
      <span class="dot"></span>
      <span>Botanica Kafe</span>
    </a>

    <nav class="nav-links">
      <a href="/">Beranda</a>
      <a href="/menu">Katalog Menu</a>
      <a href="/admin/menu">Admin</a>
      {#if !sesi.token}
        <a href="/login" class="nav-cta">Masuk</a>
      {/if}
    </nav>
  </div>
</header>

<main class="container">
  {@render children()}
</main>

<footer class="footer">
  <p>Botanica Matcha & Roastery &bull; Sistem Katalog & Manajemen Stok Real-Time</p>
</footer>

<style>
  :global(*) {
    box-sizing: border-box;
  }

  :global(body) {
    margin: 0;
    font-family: "Plus Jakarta Sans", "Segoe UI", system-ui, -apple-system, sans-serif;
    background: linear-gradient(180deg, #eff7f1 0%, #f7faf8 45%, #eef5f0 100%);
    color: #163020;
    min-height: 100vh;
    line-height: 1.5;
  }

  .navbar {
    position: sticky;
    top: 0;
    z-index: 30;
    background: rgba(255, 255, 255, 0.88);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid #d4e6d9;
  }

  .nav-inner {
    max-width: 1080px;
    margin: 0 auto;
    padding: 0.9rem 1.5rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    flex-wrap: wrap;
  }

  .brand {
    display: inline-flex;
    align-items: center;
    gap: 0.6rem;
    text-decoration: none;
    font-weight: 800;
    font-size: 1.15rem;
    color: #1b4332;
    letter-spacing: -0.02em;
  }

  .dot {
    width: 12px;
    height: 12px;
    border-radius: 50% 0 50% 50%;
    transform: rotate(-15deg);
    background: linear-gradient(135deg, #2d6a4f, #74c69d);
    box-shadow: 0 0 0 4px rgba(82, 183, 136, 0.2);
  }

  .nav-links {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    flex-wrap: wrap;
  }

  .nav-links a {
    text-decoration: none;
    color: #2f523f;
    font-weight: 600;
    font-size: 0.92rem;
    padding: 0.45rem 0.85rem;
    border-radius: 999px;
    transition: background 0.18s ease, color 0.18s ease;
  }

  .nav-links a:hover {
    background: #e5f3ea;
    color: #1b4332;
  }

  .nav-links a.nav-cta {
    background: #2d6a4f;
    color: #ffffff;
    padding: 0.48rem 1.1rem;
    box-shadow: 0 4px 12px rgba(45, 106, 79, 0.25);
  }

  .nav-links a.nav-cta:hover {
    background: #1b4332;
    color: #ffffff;
  }

  .container {
    max-width: 1080px;
    margin: 0 auto;
    padding: 2.2rem 1.5rem 3.5rem;
    min-height: calc(100vh - 140px);
  }

  .footer {
    text-align: center;
    padding: 1.25rem;
    font-size: 0.82rem;
    color: #5b7c68;
    border-top: 1px solid #dcebe0;
    background: rgba(255, 255, 255, 0.6);
  }

  .footer p {
    margin: 0;
  }
</style>