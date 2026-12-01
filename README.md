<div align="center">

# 🎨 Pakem Framework

### _Look like Laravel, Run at Rust Speed._

[![Rust](https://img.shields.io/badge/Rust-2024%20Edition-DEA584?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org)
[![Version](https://img.shields.io/badge/Release-v1.2.0-6366F1?style=for-the-badge)](https://github.com/pakem-rs/framework/releases)
[![Crates.io](https://img.shields.io/crates/v/pakem?style=for-the-badge&logo=rust&color=e05d44)](https://crates.io/crates/pakem)
[![Docs.rs](https://img.shields.io/docsrs/pakem?style=for-the-badge&logo=docs.rs&color=38bdf8)](https://docs.rs/pakem)
[![CLI](https://img.shields.io/badge/CLI-canting%20v1.1.1-ec4899?style=for-the-badge&logo=rust)](https://crates.io/crates/canting)
[![Axum](https://img.shields.io/badge/Engine-Axum%200.8-3B82F6?style=for-the-badge&logo=tokio&logoColor=white)](https://github.com/tokio-rs/axum)
[![Tokio](https://img.shields.io/badge/Runtime-Tokio%20Async-06B6D4?style=for-the-badge&logo=tokio&logoColor=white)](https://tokio.rs)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](LICENSE)

<br/>

**Pakem** adalah _batteries-included fullstack web framework_ modern untuk bahasa **Rust**, terinspirasi dari keanggunan filosofi _Convention over Configuration_ (**Pakem**) ala **Laravel**. Menenun mahakarya perangkat lunak dengan ketelitian **Canting** dan kecepatan komputasi ekstrem tanpa _Garbage Collector_.

[📖 Dokumentasi Resmi (pakem.my.id)](https://pakem.my.id) • [📚 Docs.rs API](https://docs.rs/pakem) • [Ekosistem](#-ekosistem-resmi-pakem-rs) • [Tolok Ukur](#-tolok-ukur-performa-jujur-reproducible) • [Quickstart](#-panduan-cepat-quickstart)

---

</div>

<br/>

## 🏛️ Filosofi Inti (The 3 Pillars)

<table>
  <tr>
    <td width="33%" align="center">
      <h3>⚡ 1. Fast (Rust Speed)</h3>
      <p>Dibangun di atas Tokio Async Runtime dan Axum 0.8. <i>Zero-cost abstractions</i>, tanpa Garbage Collector, hingga <b>107.000+ RPS</b> (mode minimal, 93–99% Axum polos) &amp; <b>10.3k–12.3k RPS</b> (full-stack security &amp; session).</p>
    </td>
    <td width="33%" align="center">
      <h3>🎨 2. Beauty (Laravel Elegance)</h3>
      <p>Sintaks deklaratif, ekspresif, dan manusiawi. Ucapkan selamat tinggal pada <i>boilerplate</i> Axum mentah. Unified <code>Request</code> bundle, Fluent ORM, dan Blade Template Native.</p>
    </td>
    <td width="33%" align="center">
      <h3>🛡️ 3. Safety (Enterprise Guard)</h3>
      <p>Zero-Panic Error Boundary (<code>catch_unwind</code>) yang menjamin server anti tumbang, Anti Brute-Force lockout cache, Granular RBAC (<code>@can</code>, <code>@role</code>), dan Audit Trail ISO 27001.</p>
    </td>
  </tr>
</table>

---

## 📦 Ekosistem Resmi pakem-rs

Organisasi **pakem-rs** mengelola suite pustaka modular independen yang saling melengkapi:

| Repositori / Crate                                                     |  Versi   |                          Dokumentasi                           | Deskripsi                                                                                                                                   |
| :--------------------------------------------------------------------- | :------: | :------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------ |
| [🚀 **pakem-rs/framework**](https://github.com/pakem-rs/framework)     | `v1.2.1` |             [docs.rs/pakem](https://docs.rs/pakem)             | **Core Framework**: Engine HTTP (Axum 0.8), Unified `Request`, Security, Session, Mail, Queue, dan Scheduler.                               |
| [🗄️ **pakem-rs/pakem-orm**](https://github.com/pakem-rs/pakem-orm)     | `v0.1.2` |         [docs.rs/pakem-orm](https://docs.rs/pakem-orm)         | **Standalone Async ORM**: Eloquent-style ORM dengan typed columns, native pool execution, dan multi-DB (PostgreSQL, MySQL, SQLite, MSSQL).  |
| [🔮 **pakem-derive**](https://crates.io/crates/pakem-derive)           | `v1.1.0` |      [docs.rs/pakem-derive](https://docs.rs/pakem-derive)      | **Procedural Macros Engine**: Macro `#[derive(PakemModel)]`, typed columns, dan validasi form deklaratif.                                   |
| [🎭 **pakem-blade**](https://crates.io/crates/pakem-blade)             | `v1.0.5` |       [docs.rs/pakem-blade](https://docs.rs/pakem-blade)       | **Pure Native Blade Engine**: Template engine Rust berkecepatan tinggi tanpa runtime eksternal.                                             |
| [🇮🇩 **indonesian-script**](https://crates.io/crates/indonesian-script) | `v0.1.2` | [docs.rs/indonesian-script](https://docs.rs/indonesian-script) | **Indonesian Script Runtime**: Compiler/interpreter bahasa skrip logika bisnis berbahasa Indonesia.                                         |
| [🛠️ **canting**](https://crates.io/crates/canting)                     | `v1.1.1` |  [crates.io/crates/canting](https://crates.io/crates/canting)  | **Artisan CLI Toolchain**: Perintah scaffolding, migrasi, cloner (`clone:*`), dan server runner (`canting serve`).                          |
| [📦 **pakem-rs/pakem**](https://github.com/pakem-rs/pakem)             |  `1.x`   |               [pakem.my.id](https://pakem.my.id)               | **Official Starter Skeleton**: Template boilerplate aplikasi untuk `canting new <nama_project>`.                                            |
| [⚡ **pakem-live**](https://github.com/pakem-rs/pakem-live)            | `v1.0.5` |                               —                                | **Server-Driven Reactive UI**: Interaktivitas realtime WebSocket streaming ala Livewire dengan Tri-Dialect (`kilat:*`, `live:*`, `wire:*`). |
| [🎨 **pakem-rs/docs**](https://github.com/pakem-rs/docs)               |  `1.x`   |               [pakem.my.id](https://pakem.my.id)               | **Portal Dokumentasi Resmi**: Dokumentasi interaktif VitePress di [pakem.my.id](https://pakem.my.id).                                       |

---

## 💻 Keindahan Sintaksis Controller

### Controller Halaman Web

```rust
use pakem::prelude::*;

pub async fn index(req: Request) -> impl IntoResponse {
    let users = User::query(req.db())
        .where_eq("is_active", true)
        .order_by("created_at", "DESC")
        .get()
        .await
        .unwrap_or_default();

    View::make("dashboard.index")
        .with("title", "Dashboard — Pakem Framework")
        .with("users", users)
        .render(req)
        .await
}
```

### Controller RESTful API

```rust
pub async fn api_users(req: Request) -> PakemResult {
    req.authorize("users.view")?; // Proteksi RBAC 1-baris otomatis HTTP 403 jika tidak berhak
    let (page, per_page) = req.pagination();
    let paginator = User::paginate(req.db(), page, per_page).await?;
    req.paginate(paginator)
}
```

---

## 🚀 Panduan Cepat (Quickstart)

Mulai aplikasi web pertama Anda dalam kurang dari 30 detik:

```bash
# 1. Pasang Canting CLI Toolchain dari Crates.io
cargo install canting

# 2. Bangkitkan aplikasi baru
canting new toko_online

# 3. Masuk ke direktori & jalankan server
cd toko_online
canting serve
```

Server lokal Anda langsung aktif dan siap dibuka di:  
👉 **`http://127.0.0.1:8000`**

---

## 📊 Tolok Ukur Performa Jujur (Reproducible)

Seluruh angka di bawah diukur langsung menggunakan kode terbuka di repositori masing-masing (tanpa angka sintetis/estimasi).

### 1. Web Framework (`the-benchmarker/web-frameworks` Spec)

Endpoint: `GET /`, `GET /user/{id}`, `POST /user` pada port `3000` (`--release`, `c=64`, `5s/endpoint`, `err=0`).

| Framework / Mode                                            | `GET /` (RPS) | `GET /user/42` (RPS) | `POST /user` (RPS) | p50 Latency  |  p99 Latency   |
| :---------------------------------------------------------- | ------------: | -------------------: | -----------------: | :----------: | :------------: |
| **Axum 0.8 (Raw)**                                          | **115,157.8** |        **105,237.2** |      **108,919.1** | 0.53–0.58 ms |  1.03–1.21 ms  |
| **Pakem 1.2.0 (Minimal / `.without_default_middleware()`)** | **107,015.4** |        **103,960.3** |      **104,663.0** | 0.57–0.59 ms |  1.11–1.14 ms  |
| **Pakem 1.2.0 (Full-Stack Default)**                        |      10,358.9 |             12,326.8 |           12,131.3 | 5.08–5.48 ms | 10.14–17.05 ms |

> Metodologi & cara reproduksi: [pakem-rs/framework/.github/BENCHMARKS.md](https://github.com/pakem-rs/framework/blob/1.x/.github/BENCHMARKS.md)

### 2. ORM (`pakem-orm` vs `sqlx` vs `sea-orm` vs `diesel-async`)

Benchmark Criterion (`0.5`) _apples-to-apples_ pada SQLite in-memory (`1.000` baris awal):

| Skenario                                 | `sqlx_raw` | `pakem_orm_native` | `sea_orm` | `diesel_async` |
| :--------------------------------------- | ---------: | -----------------: | --------: | -------------: |
| **`SELECT` filter + order + `LIMIT 50`** |  211.74 µs |      **154.71 µs** | 177.52 µs |  **132.24 µs** |
| **`SELECT` semua `1.000` baris**         |    2.37 ms |        **1.37 ms** |   1.49 ms |    **0.90 ms** |
| **`INSERT` 1 baris (`save` / `insert`)** |   41.31 µs |       **46.49 µs** |  85.49 µs |   **18.47 µs** |

> Metodologi lengkap & catatan produksi (PostgreSQL, MySQL, MSSQL): [pakem-rs/pakem-orm/.github/BENCHMARKS.md](https://github.com/pakem-rs/pakem-orm/blob/0.1.x/.github/BENCHMARKS.md)

---

## 🤝 Berkontribusi (Join the Revolution!)

Kami menyambut antusiasme pengembang di seluruh dunia untuk mewujudkan ekosistem web backend paling menyenangkan dan tercepat.

- 📖 **Baca Dokumentasi:** Pelajari seluruh modul di [Portal Dokumentasi Resmi (pakem.my.id)](https://pakem.my.id).
- 🐛 **Temukan bug atau punya ide fitur?** Buka [Issue](https://github.com/pakem-rs/framework/issues) di repositori terkait.
- 💡 **Ingin berkontribusi kode?** Buka **Pull Request** pada repositori [pakem-rs/framework](https://github.com/pakem-rs/framework) atau [pakem-rs/docs](https://github.com/pakem-rs/docs).
- ⭐ **Dukung kami:** Berikan bintang (_star_) pada repositori organisasi pakem-rs agar semakin banyak developer merasakan keindahan Pakem!

---

<div align="center">

Dibuat dengan dedikasi dan cinta ❤️ oleh seluruh **Pakem Framework Core Team & Contributors**.

<sub>Copyright &copy; 2026 Pakem Ecosystem. Dirilis di bawah lisensi terbuka [MIT](LICENSE).</sub>

</div>
