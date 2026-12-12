<script lang="ts">
  import { onMount } from "svelte";
  import {
    listMenu,
    createMenu,
    updateMenu,
    deleteMenu,
    ApiError,
    type Menu,
    type KategoriMenu,
  } from "#lib/api.ts";

  let daftarMenu = $state<Menu[]>([]);
  let memuat = $state(true);
  let mengirim = $state(false);
  let pesan = $state("");
  let galatField = $state<{ field: string; message: string }[]>([]);

  let editId = $state<number | null>(null);
  let nama = $state("");
  let kategori = $state<KategoriMenu>("Kopi");
  let harga = $state(15000);
  let stok = $state(10);

  async function muat() {
    memuat = true;
    try {
      daftarMenu = await listMenu();
    } catch (e) {
      pesan = e instanceof ApiError ? e.message : "Gagal memuat daftar menu.";
    } finally {
      memuat = false;
    }
  }

  onMount(muat);

  function resetForm() {
    editId = null;
    nama = "";
    kategori = "Kopi";
    harga = 15000;
    stok = 10;
    galatField = [];
  }

  function mulaiEdit(item: Menu) {
    editId = item.id;
    nama = item.nama;
    kategori = item.kategori;
    harga = item.harga;
    stok = item.stok;
    pesan = "";
    galatField = [];
  }

  async function simpan(event: SubmitEvent) {
    event.preventDefault();
    mengirim = true;
    pesan = "";
    galatField = [];

    const payload = {
      nama,
      kategori,
      harga: Number(harga),
      stok: Number(stok),
    };

    try {
      if (editId !== null) {
        await updateMenu(editId, payload);
        pesan = "Menu berhasil diperbarui.";
      } else {
        await createMenu(payload);
        pesan = "Menu baru berhasil ditambahkan.";
      }
      resetForm();
      await muat();
    } catch (e) {
      if (e instanceof ApiError) {
        pesan = e.message;
        galatField = e.errors;
      } else {
        pesan = "Terjadi kesalahan tak terduga.";
      }
    } finally {
      mengirim = false;
    }
  }

  async function hapus(id: number) {
    if (!confirm("Yakin ingin menghapus menu ini?")) return;
    pesan = "";
    try {
      await deleteMenu(id);
      if (editId === id) resetForm();
      pesan = "Menu berhasil dihapus.";
      await muat();
    } catch (e) {
      pesan = e instanceof ApiError ? e.message : "Gagal menghapus menu.";
    }
  }
</script>

<div class="admin-grid">
  <section class="panel form-panel">
    <h2>{editId !== null ? `Edit Menu #${editId}` : "Tambah Menu"}</h2>

    <form onsubmit={simpan} novalidate class="form-menu">
      <label>
        Nama Menu
        <input type="text" bind:value={nama} placeholder="Contoh: Ceremonial Matcha Latte" />
      </label>

      <label>
        Kategori
        <select bind:value={kategori}>
          <option value="Kopi">Kopi</option>
          <option value="Non-Kopi">Non-Kopi</option>
          <option value="Makanan">Makanan</option>
        </select>
      </label>

      <div class="row-2">
        <label>
          Harga (Rp)
          <input type="number" bind:value={harga} />
        </label>

        <label>
          Stok
          <input type="number" bind:value={stok} />
        </label>
      </div>

      <div class="aksi-form">
        <button type="submit" class="btn-primary" disabled={mengirim}>
          {#if mengirim}
            Menyimpan...
          {:else if editId !== null}
            Simpan Perubahan
          {:else}
            Tambah Menu
          {/if}
        </button>

        {#if editId !== null}
          <button type="button" class="btn-ghost" onclick={resetForm}>Batal</button>
        {/if}
      </div>
    </form>

    {#if pesan}
      <p class="pesan" class:is-error={galatField.length > 0}>{pesan}</p>
    {/if}

    {#if galatField.length > 0}
      <ul class="galat">
        {#each galatField as g (g.field + g.message)}
          <li><strong>{g.field}</strong>: {g.message}</li>
        {/each}
      </ul>
    {/if}
  </section>

  <section class="panel table-panel">
    <div class="panel-head">
      <h2>Daftar Menu</h2>
      <span class="count">{daftarMenu.length} item</span>
    </div>

    {#if memuat}
      <p class="muted">Memuat data menu...</p>
    {:else if daftarMenu.length === 0}
      <p class="muted">Belum ada menu di database.</p>
    {:else}
      <div class="table-wrap">
        <table class="tabel-menu">
          <thead>
            <tr>
              <th>Menu</th>
              <th>Harga</th>
              <th>Stok</th>
              <th class="right">Aksi</th>
            </tr>
          </thead>
          <tbody>
            {#each daftarMenu as item (item.id)}
              <tr class:editing={editId === item.id}>
                <td>
                  <div class="item-name">{item.nama}</div>
                  <div class="item-cat">{item.kategori}</div>
                </td>
                <td class="nowrap">Rp {item.harga.toLocaleString("id-ID")}</td>
                <td>
                  <span class="stok-tag" class:habis={item.stok === 0}>
                    {item.stok}
                  </span>
                </td>
                <td class="aksi-kolom">
                  <button class="btn-sm" onclick={() => mulaiEdit(item)}>Edit</button>
                  <button class="btn-sm danger" onclick={() => hapus(item.id)}>Hapus</button>
                </td>
              </tr>
            {/each}
          </tbody>
        </table>
      </div>
    {/if}
  </section>
</div>

<style>
  .admin-grid {
    display: grid;
    grid-template-columns: 350px 1fr;
    gap: 1.35rem;
    align-items: start;
  }

  @media (max-width: 860px) {
    .admin-grid {
      grid-template-columns: 1fr;
    }
  }

  .panel {
    background: #ffffff;
    border: 1.5px solid #d4e5d8;
    border-radius: 20px;
    padding: 1.5rem;
    box-shadow: 0 8px 24px rgba(27, 67, 50, 0.05);
  }

  h2 {
    margin: 0 0 1.15rem;
    font-size: 1.18rem;
    color: #132a1c;
  }

  .form-menu {
    display: flex;
    flex-direction: column;
    gap: 0.95rem;
  }

  label {
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
    font-size: 0.84rem;
    font-weight: 700;
    color: #244935;
  }

  input,
  select {
    width: 100%;
    padding: 0.68rem 0.88rem;
    border-radius: 10px;
    border: 1.5px solid #cde0d2;
    background: #f6faf7;
    font-family: inherit;
    font-size: 0.92rem;
    color: #163020;
    outline: none;
  }

  input:focus,
  select:focus {
    background: #ffffff;
    border-color: #2d6a4f;
  }

  .row-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.75rem;
  }

  .aksi-form {
    display: flex;
    gap: 0.6rem;
    margin-top: 0.3rem;
  }

  .btn-primary {
    flex: 1;
    padding: 0.75rem 1rem;
    border: none;
    border-radius: 11px;
    background: #2d6a4f;
    color: #ffffff;
    font-family: inherit;
    font-size: 0.9rem;
    font-weight: 700;
    cursor: pointer;
    transition: background 0.16s ease;
  }

  .btn-primary:hover:not(:disabled) {
    background: #1b4332;
  }

  .btn-primary:disabled {
    opacity: 0.65;
    cursor: not-allowed;
  }

  .btn-ghost {
    padding: 0.75rem 1rem;
    border: 1.5px solid #c6dcd0;
    border-radius: 11px;
    background: #f3f9f5;
    color: #234733;
    font-family: inherit;
    font-size: 0.88rem;
    font-weight: 700;
    cursor: pointer;
  }

  .btn-ghost:hover {
    background: #e3f2e7;
  }

  .pesan {
    margin: 1rem 0 0;
    padding: 0.72rem 0.9rem;
    border-radius: 10px;
    background: #e3f5ea;
    border: 1px solid #b3dfc4;
    color: #1b5e3a;
    font-size: 0.85rem;
    font-weight: 600;
  }

  .pesan.is-error {
    background: #fef2f2;
    border-color: #fecaca;
    color: #b42318;
  }

  .galat {
    margin: 0.6rem 0 0;
    padding: 0.75rem 1rem 0.75rem 2rem;
    border-radius: 10px;
    background: #fff5f5;
    border: 1px solid #fed7d7;
    color: #b42318;
    font-size: 0.83rem;
  }

  .galat li + li {
    margin-top: 0.25rem;
  }

  .panel-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 1rem;
  }

  .panel-head h2 {
    margin: 0;
  }

  .count {
    font-size: 0.78rem;
    font-weight: 700;
    background: #e5f4ea;
    color: #1b5e3a;
    padding: 0.25rem 0.7rem;
    border-radius: 999px;
  }

  .muted {
    color: #5b7c68;
    font-size: 0.92rem;
    padding: 1.5rem 0;
    text-align: center;
  }

  .table-wrap {
    overflow-x: auto;
  }

  .tabel-menu {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.9rem;
  }

  .tabel-menu th {
    text-align: left;
    font-size: 0.75rem;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: #547561;
    padding: 0.65rem 0.75rem;
    border-bottom: 1.5px solid #dcebe0;
  }

  .tabel-menu th.right {
    text-align: right;
  }

  .tabel-menu td {
    padding: 0.85rem 0.75rem;
    border-bottom: 1px solid #ebf4ed;
    vertical-align: middle;
  }

  tr.editing {
    background: #edf8f0;
  }

  .item-name {
    font-weight: 700;
    color: #163020;
  }

  .item-cat {
    font-size: 0.76rem;
    color: #5b7c68;
  }

  .nowrap {
    white-space: nowrap;
    font-weight: 700;
    color: #23533d;
  }

  .stok-tag {
    display: inline-block;
    min-width: 34px;
    text-align: center;
    padding: 0.2rem 0.55rem;
    border-radius: 8px;
    font-size: 0.8rem;
    font-weight: 700;
    background: #e3f5ea;
    color: #1b5e3a;
  }

  .stok-tag.habis {
    background: #fde8e8;
    color: #b42318;
  }

  .aksi-kolom {
    text-align: right;
    white-space: nowrap;
  }

  .btn-sm {
    padding: 0.36rem 0.72rem;
    border-radius: 8px;
    border: 1px solid #c6dcd0;
    background: #f5faf6;
    color: #1b4332;
    font-family: inherit;
    font-size: 0.8rem;
    font-weight: 700;
    cursor: pointer;
    margin-left: 0.3rem;
  }

  .btn-sm:hover {
    background: #e1f2e6;
  }

  .btn-sm.danger {
    border-color: #f8c9c9;
    background: #fff5f5;
    color: #b42318;
  }

  .btn-sm.danger:hover {
    background: #fee2e2;
  }
</style>