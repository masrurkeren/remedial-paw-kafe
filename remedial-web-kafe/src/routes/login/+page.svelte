<script lang="ts">
  import { goto } from "$app/navigation";
  import { simpanSesi } from "#lib/auth.svelte.ts";

  const API_URL = import.meta.env.VITE_API_URL || "http://localhost:4000/api";

  let email = $state("");
  let password = $state("");
  let pesan = $state("");
  let mengirim = $state(false);

  async function kirim(event: SubmitEvent) {
    event.preventDefault();
    pesan = "";
    mengirim = true;

    try {
      const respons = await fetch(`${API_URL}/auth/login`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ email, password }),
      });

      const isi = await respons.json();
      if (!respons.ok || !isi.success) {
        pesan = isi.message ?? "Login gagal.";
        return;
      }

      simpanSesi(isi.data.token, { email });
      goto("/admin/menu");
    } catch {
      pesan = "Tidak dapat terhubung ke server API.";
    } finally {
      mengirim = false;
    }
  }
</script>

<div class="auth-wrap">
  <div class="auth-card">
    <div class="auth-head">
      <span class="auth-badge">Portal Pengelola</span>
      <h1>Masuk Admin</h1>
      <p>Gunakan akun kasir atau pengelola untuk mengatur menu & stok Botanica.</p>
    </div>

    <form onsubmit={kirim} class="form-login">
      <label>
        Email
        <input type="email" bind:value={email} placeholder="admin@kafe.com" required />
      </label>

      <label>
        Password
        <input type="password" bind:value={password} placeholder="••••••••" required />
      </label>

      <button type="submit" class="btn-submit" disabled={mengirim}>
        {mengirim ? "Memproses..." : "Masuk ke Dashboard"}
      </button>
    </form>

    {#if pesan}
      <p class="galat">{pesan}</p>
    {/if}
  </div>
</div>

<style>
  .auth-wrap {
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 2.5rem 0;
  }

  .auth-card {
    width: 100%;
    max-width: 430px;
    background: #ffffff;
    border: 1.5px solid #cfe3d5;
    border-radius: 22px;
    padding: 2.2rem 2rem;
    box-shadow: 0 18px 40px rgba(27, 67, 50, 0.08);
  }

  .auth-head {
    margin-bottom: 1.6rem;
  }

  .auth-badge {
    display: inline-block;
    font-size: 0.72rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    background: #e3f4e9;
    color: #1b5e3a;
    padding: 0.28rem 0.75rem;
    border-radius: 999px;
    margin-bottom: 0.65rem;
  }

  h1 {
    margin: 0 0 0.35rem;
    font-size: 1.65rem;
    color: #132a1c;
  }

  .auth-head p {
    margin: 0;
    font-size: 0.9rem;
    color: #52735f;
  }

  .form-login {
    display: flex;
    flex-direction: column;
    gap: 1.05rem;
  }

  label {
    display: flex;
    flex-direction: column;
    gap: 0.38rem;
    font-size: 0.86rem;
    font-weight: 700;
    color: #234733;
  }

  input {
    padding: 0.74rem 0.95rem;
    border-radius: 11px;
    border: 1.5px solid #cde0d2;
    background: #f6faf7;
    font-family: inherit;
    font-size: 0.94rem;
    color: #163020;
    outline: none;
    transition: border-color 0.16s ease, background 0.16s ease;
  }

  input:focus {
    background: #ffffff;
    border-color: #2d6a4f;
  }

  .btn-submit {
    margin-top: 0.35rem;
    padding: 0.82rem 1.2rem;
    border: none;
    border-radius: 12px;
    background: #2d6a4f;
    color: #ffffff;
    font-family: inherit;
    font-size: 0.95rem;
    font-weight: 700;
    cursor: pointer;
    box-shadow: 0 6px 16px rgba(45, 106, 79, 0.25);
    transition: background 0.16s ease, opacity 0.16s ease;
  }

  .btn-submit:hover:not(:disabled) {
    background: #1b4332;
  }

  .btn-submit:disabled {
    opacity: 0.65;
    cursor: not-allowed;
  }

  .galat {
    margin: 1.1rem 0 0;
    padding: 0.75rem 0.95rem;
    border-radius: 10px;
    background: #fef2f2;
    border: 1px solid #fecaca;
    color: #b42318;
    font-size: 0.86rem;
    font-weight: 600;
  }
</style>