<script lang="ts">
  import type { Snippet } from "svelte";
  import { goto } from "$app/navigation";
  import { sesi, logout } from "#lib/auth.svelte.ts";

  let { children }: { children: Snippet } = $props();

  $effect(() => {
    if (!sesi.token) {
      goto("/login");
    }
  });
</script>

{#if sesi.token}
  <div class="admin-bar">
    <div class="admin-info">
      <span class="admin-title">Dashboard Admin</span>
      <span class="user-pill">{sesi.user?.email ?? "Admin"}</span>
    </div>
    <button class="btn-logout" onclick={logout}>Keluar</button>
  </div>

  {@render children()}
{:else}
  <p class="redirect-msg">Mengalihkan ke halaman login...</p>
{/if}

<style>
  .admin-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    flex-wrap: wrap;
    background: linear-gradient(135deg, #1b4332, #2d6a4f);
    color: #ffffff;
    padding: 0.95rem 1.35rem;
    border-radius: 16px;
    margin-bottom: 1.5rem;
    box-shadow: 0 10px 24px rgba(27, 67, 50, 0.16);
  }

  .admin-info {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    flex-wrap: wrap;
  }

  .admin-title {
    font-weight: 800;
    font-size: 1rem;
    letter-spacing: -0.01em;
  }

  .user-pill {
    font-size: 0.8rem;
    font-weight: 600;
    background: rgba(255, 255, 255, 0.18);
    border: 1px solid rgba(255, 255, 255, 0.28);
    color: #ecfdf3;
    padding: 0.25rem 0.75rem;
    border-radius: 999px;
  }

  .btn-logout {
    background: #ffffff;
    color: #1b4332;
    border: none;
    border-radius: 10px;
    padding: 0.45rem 1rem;
    font-family: inherit;
    font-size: 0.85rem;
    font-weight: 700;
    cursor: pointer;
    transition: background 0.16s ease;
  }

  .btn-logout:hover {
    background: #dff2e5;
  }

  .redirect-msg {
    background: #ffffff;
    border: 1.5px solid #d5e6d9;
    border-radius: 14px;
    padding: 1.5rem;
    text-align: center;
    font-weight: 600;
    color: #2d6a4f;
  }
</style>