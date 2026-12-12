<script lang="ts">
  import MenuCard from "#lib/MenuCard.svelte";
  import type { Menu } from "#lib/api.ts";

  let { data }: { data: { menu: Menu[]; dariApi: boolean } } = $props();

  let kataKunci = $state("");
  let kategoriDipilih = $state("Semua");

  const menuTersaring = $derived(
    data.menu.filter((item) => {
      const cocokNama = item.nama
        .toLowerCase()
        .includes(kataKunci.trim().toLowerCase());
      const cocokKategori =
        kategoriDipilih === "Semua" || item.kategori === kategoriDipilih;
      return cocokNama && cocokKategori;
    })
  );
</script>

<div class="page-head">
  <div>
    <h1>Katalog Menu</h1>
    <p class="subtitle">Pilihan sajian kafe yang diperbarui langsung dari dapur Botanica.</p>
  </div>

  <span class="status-pill" class:online={data.dariApi} class:offline={!data.dariApi}>
    {data.dariApi ? "Terhubung ke API" : "Mode Offline (Data Cadangan)"}
  </span>
</div>

<div class="filter-bar">
  <input
    type="text"
    bind:value={kataKunci}
    placeholder="Cari nama menu..."
  />
  <select bind:value={kategoriDipilih}>
    <option value="Semua">Semua Kategori</option>
    <option value="Kopi">Kopi</option>
    <option value="Non-Kopi">Non-Kopi</option>
    <option value="Makanan">Makanan</option>
  </select>
</div>

<p class="meta">Menampilkan <strong>{menuTersaring.length}</strong> menu</p>

{#if menuTersaring.length === 0}
  <div class="empty-state">
    <p>Tidak ada menu yang cocok dengan pencarianmu.</p>
  </div>
{:else}
  <div class="grid-menu">
    {#each menuTersaring as menu (menu.id)}
      <MenuCard {menu} />
    {/each}
  </div>
{/if}

<style>
  .page-head {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 1rem;
    flex-wrap: wrap;
    margin-bottom: 1.5rem;
  }

  h1 {
    margin: 0 0 0.3rem;
    font-size: 1.85rem;
    color: #132a1c;
  }

  .subtitle {
    margin: 0;
    color: #4f715d;
    font-size: 0.95rem;
  }

  .status-pill {
    display: inline-flex;
    align-items: center;
    gap: 0.45rem;
    font-size: 0.8rem;
    font-weight: 700;
    padding: 0.42rem 0.95rem;
    border-radius: 999px;
    border: 1.5px solid transparent;
  }

  .status-pill.online {
    background: #e1f4e8;
    color: #1b5e3a;
    border-color: #a9dbc0;
  }

  .status-pill.offline {
    background: #fef3c7;
    color: #92400e;
    border-color: #f6d28b;
  }

  .filter-bar {
    display: grid;
    grid-template-columns: 1fr 220px;
    gap: 0.85rem;
    background: #ffffff;
    padding: 0.9rem;
    border-radius: 16px;
    border: 1.5px solid #d5e6d9;
    box-shadow: 0 4px 14px rgba(27, 67, 50, 0.04);
    margin-bottom: 1rem;
  }

  @media (max-width: 640px) {
    .filter-bar {
      grid-template-columns: 1fr;
    }
  }

  .filter-bar input,
  .filter-bar select {
    width: 100%;
    padding: 0.72rem 0.95rem;
    font-size: 0.94rem;
    font-family: inherit;
    color: #163020;
    background: #f6faf7;
    border: 1.5px solid #cde0d2;
    border-radius: 11px;
    outline: none;
    transition: border-color 0.16s ease, background 0.16s ease;
  }

  .filter-bar input:focus,
  .filter-bar select:focus {
    background: #ffffff;
    border-color: #40916c;
  }

  .meta {
    margin: 0.6rem 0 1.15rem;
    font-size: 0.9rem;
    color: #4f715d;
  }

  .empty-state {
    background: #ffffff;
    border: 1.5px dashed #c7ddcd;
    border-radius: 18px;
    padding: 2.8rem 1.5rem;
    text-align: center;
    color: #547561;
  }

  .grid-menu {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 1.15rem;
  }
</style>