<script lang="ts">
  import type { Menu } from "#lib/api.ts";

  let { menu }: { menu: Menu } = $props();
  const tersedia = $derived(menu.stok > 0);
</script>

<article class="kartu-menu" class:tersedia class:habis={!tersedia}>
  <div class="atas">
    <span class="kategori">{menu.kategori}</span>
    <span class="badge">
      <span class="indikator"></span>
      {tersedia ? `Stok ${menu.stok}` : "Habis"}
    </span>
  </div>

  <h3>{menu.nama}</h3>

  <div class="bawah">
    <p class="harga">Rp {menu.harga.toLocaleString("id-ID")}</p>
    <span class="ket">{tersedia ? "Tersedia" : "Kosong"}</span>
  </div>
</article>

<style>
  .kartu-menu {
    position: relative;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 1rem;
    padding: 1.35rem 1.4rem;
    border-radius: 18px;
    background: #ffffff;
    border: 1.5px solid #d5e6d9;
    box-shadow: 0 6px 18px rgba(34, 78, 52, 0.05);
    transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    overflow: hidden;
  }

  .kartu-menu::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 5px;
  }

  .kartu-menu.tersedia::before {
    background: linear-gradient(90deg, #2d6a4f, #74c69d);
  }

  .kartu-menu.tersedia:hover {
    transform: translateY(-4px);
    border-color: #74c69d;
    box-shadow: 0 12px 26px rgba(45, 106, 79, 0.12);
  }

  .kartu-menu.habis {
    background: #faf6f6;
    border-color: #ead2d2;
    box-shadow: none;
  }

  .kartu-menu.habis::before {
    background: linear-gradient(90deg, #c95b5b, #e5989b);
  }

  .atas {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.5rem;
  }

  .kategori {
    font-size: 0.72rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: #407056;
    background: #eef6f0;
    padding: 0.28rem 0.65rem;
    border-radius: 999px;
  }

  .badge {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    font-size: 0.76rem;
    font-weight: 600;
    padding: 0.26rem 0.7rem;
    border-radius: 999px;
  }

  .kartu-menu.tersedia .badge {
    background: #e3f5ea;
    color: #1b5e3a;
  }

  .kartu-menu.habis .badge {
    background: #fde8e8;
    color: #b42318;
  }

  .indikator {
    width: 7px;
    height: 7px;
    border-radius: 50%;
  }

  .kartu-menu.tersedia .indikator {
    background: #2d6a4f;
    box-shadow: 0 0 0 3px rgba(45, 106, 79, 0.18);
  }

  .kartu-menu.habis .indikator {
    background: #d92d20;
  }

  h3 {
    margin: 0.2rem 0 0.35rem;
    font-size: 1.15rem;
    font-weight: 700;
    color: #163020;
    line-height: 1.35;
  }

  .kartu-menu.habis h3 {
    color: #7c6f6f;
    text-decoration: line-through;
    text-decoration-color: rgba(180, 35, 24, 0.35);
  }

  .bawah {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding-top: 0.85rem;
    border-top: 1px dashed #dceadf;
  }

  .harga {
    margin: 0;
    font-size: 1.05rem;
    font-weight: 800;
    color: #23533d;
  }

  .kartu-menu.habis .harga {
    color: #8c7e7e;
  }

  .ket {
    font-size: 0.78rem;
    font-weight: 600;
    padding: 0.2rem 0.55rem;
    border-radius: 6px;
  }

  .kartu-menu.tersedia .ket {
    color: #2d6a4f;
    background: #f0f9f3;
  }

  .kartu-menu.habis .ket {
    color: #b42318;
    background: #fef2f2;
  }
</style>