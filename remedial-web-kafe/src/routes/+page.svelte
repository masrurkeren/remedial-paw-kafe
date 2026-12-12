<section class="hero">
  <span class="eyebrow">Matcha Bar & Botanical Roastery</span>
  <h1>Sajian Harian & Manajemen Stok Kafe</h1>
  <p class="lead">
    Jelajahi kurasi ceremonial matcha, kopi pilihan, dan pastry segar kami secara real-time,
    atau kelola ketersediaan stok dapur langsung melalui panel admin.
  </p>

  <div class="hero-actions">
    <a href="/menu" class="btn-primary">Lihat Katalog Menu</a>
    <a href="/admin/menu" class="btn-secondary">Panel Admin</a>
  </div>

  <div class="info-grid">
    <div class="info-card">
      <strong>Katalog Real-Time</strong>
      <span>Status stok langsung tersinkron dari database PostgreSQL.</span>
    </div>
    <div class="info-card">
      <strong>Filter Reaktif</strong>
      <span>Pencarian instan dengan Svelte 5 Runes tanpa muat ulang halaman.</span>
    </div>
    <div class="info-card">
      <strong>Proteksi JWT</strong>
      <span>Manajemen menu & stok aman dengan autentikasi token admin.</span>
    </div>
  </div>
</section>

<style>
  .hero {
    background: linear-gradient(145deg, #ffffff 0%, #ecf7ef 100%);
    border: 1.5px solid #cde3d3;
    border-radius: 24px;
    padding: 3.2rem 2.4rem;
    text-align: center;
    box-shadow: 0 16px 40px rgba(27, 67, 50, 0.07);
  }

  .eyebrow {
    display: inline-block;
    background: #dff2e5;
    color: #1b5e3a;
    font-weight: 700;
    font-size: 0.78rem;
    text-transform: uppercase;
    letter-spacing: 0.09em;
    padding: 0.38rem 0.95rem;
    border-radius: 999px;
    margin-bottom: 1.1rem;
  }

  h1 {
    margin: 0 auto 1rem;
    max-width: 680px;
    font-size: clamp(1.9rem, 4vw, 2.75rem);
    line-height: 1.18;
    color: #132a1c;
    letter-spacing: -0.02em;
  }

  .lead {
    margin: 0 auto 2rem;
    max-width: 600px;
    font-size: 1.04rem;
    color: #466954;
  }

  .hero-actions {
    display: flex;
    justify-content: center;
    gap: 0.9rem;
    flex-wrap: wrap;
    margin-bottom: 2.6rem;
  }

  .btn-primary,
  .btn-secondary {
    text-decoration: none;
    font-weight: 700;
    font-size: 0.96rem;
    padding: 0.8rem 1.55rem;
    border-radius: 12px;
    transition: transform 0.16s ease, box-shadow 0.16s ease, background 0.16s ease;
  }

  .btn-primary {
    background: #2d6a4f;
    color: #ffffff;
    box-shadow: 0 8px 20px rgba(45, 106, 79, 0.25);
  }

  .btn-primary:hover {
    background: #1b4332;
    transform: translateY(-2px);
  }

  .btn-secondary {
    background: #ffffff;
    color: #1b4332;
    border: 1.5px solid #b7d8c2;
  }

  .btn-secondary:hover {
    background: #e6f4ea;
    transform: translateY(-2px);
  }

  .info-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1rem;
    text-align: left;
    border-top: 1px dashed #cbe0d1;
    padding-top: 1.8rem;
  }

  .info-card {
    background: rgba(255, 255, 255, 0.85);
    border: 1px solid #d7e8dc;
    border-radius: 14px;
    padding: 1rem 1.15rem;
    display: flex;
    flex-direction: column;
    gap: 0.3rem;
  }

  .info-card strong {
    font-size: 0.93rem;
    color: #1b4332;
  }

  .info-card span {
    font-size: 0.84rem;
    color: #547561;
  }
</style>