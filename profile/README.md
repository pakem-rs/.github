<div align="center">

# 🎨 Pakem Framework

### _Konvensi Sederhana, Kecepatan Native Rust, Aman untuk Era AI._

[![Rust](https://img.shields.io/badge/Rust-1.85%2B%20(2024%20Edition)-DEA584?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org)
[![Version](https://img.shields.io/badge/Release-v1.17.0-6366F1?style=for-the-badge)](https://github.com/pakem-rs/framework/releases)
[![Crates.io](https://img.shields.io/crates/v/pakem?style=for-the-badge&logo=rust&color=e05d44)](https://crates.io/crates/pakem)
[![Docs.rs](https://img.shields.io/docsrs/pakem?style=for-the-badge&logo=docs.rs&color=38bdf8)](https://docs.rs/pakem)
[![CLI](https://img.shields.io/badge/CLI-canting%20v1.11.1-ec4899?style=for-the-badge&logo=rust)](https://crates.io/crates/canting)
[![Axum](https://img.shields.io/badge/Engine-Axum%200.8-3B82F6?style=for-the-badge&logo=tokio&logoColor=white)](https://github.com/tokio-rs/axum)
[![Tokio](https://img.shields.io/badge/Runtime-Tokio%20Async-06B6D4?style=for-the-badge&logo=tokio&logoColor=white)](https://tokio.rs)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](LICENSE)

<br/>

**Pakem** adalah _native Rust full-stack web framework_ yang dibangun di atas **Tokio** dan **Axum 0.8** untuk operasional on-premise maupun cloud di Indonesia dan Asia Tenggara. Berpegang pada konvensi yang konsisten (**Pakem**), keamanan memori Rust, dukungan langsung SQL Server/SQLite/PostgreSQL/MySQL, serta perangkat **Canting** yang ramah pemula dan era AI.

[📖 Dokumentasi ID (pakem.my.id)](https://pakem.my.id) • [🌐 English Docs](https://pakem.my.id/en/) • [🛡️ Stabilitas & Keamanan](https://pakem.my.id/stabilitas_dan_keamanan) • [🏥 Showcase Nyata](https://pakem.my.id/showcase_dan_kontribusi) • [📚 Docs.rs API](https://docs.rs/pakem)

---

</div>

<br/>

## 🏛️ Filosofi Inti PAKEM (4 Pillars)

<table>
  <tr>
    <td width="25%" align="center">
      <h3>🚀 1. Productivity</h3>
      <p>Membangun aplikasi lebih cepat tanpa <i>boilerplate</i> berlebihan melalui arsitektur MVC, Unified <code>Request</code>, ORM native, dan CLI <b>Canting</b>.</p>
    </td>
    <td width="25%" align="center">
      <h3>⚡ 2. Performance</h3>
      <p>Optimasi berbasis benchmark: <i>compile-time SQL</i>, cache cerdas, AST template rendering efisien, <b>95–101% performa Axum raw</b> (<code>serve_minimal</code>) &amp; <b>36.000+ RPS</b> Full-Stack Default.</p>
    </td>
    <td width="25%" align="center">
      <h3>🛡️ 3. Safety</h3>
      <p>Keamanan memori Rust dipadukan dengan proteksi framework, database (parameterized &amp; whitelist), template engine aman UTF-8, RBAC router, dan runtime sandbox.</p>
    </td>
    <td width="25%" align="center">
      <h3>✨ 4. Simplicity</h3>
      <p>API yang mudah dipahami, konvensi yang konsisten (<b>Pakem</b>), serta tooling <b>Canting</b> sebagai alat ekspresi karya yang ringkas dan elegan.</p>
    </td>
  </tr>
</table>

---

## 📦 Ekosistem Resmi pakem-rs

Organisasi **pakem-rs** mengelola suite pustaka modular independen yang saling melengkapi:

| Repositori / Crate                                                     |  Versi   |                          Dokumentasi                           | Deskripsi                                                                                                                                   |
| :--------------------------------------------------------------------- | :------: | :------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------ |
| [🚀 **pakem-rs/framework**](https://github.com/pakem-rs/framework)     | `v1.17.0` |             [docs.rs/pakem](https://docs.rs/pakem)             | **Core Framework**: Engine HTTP (Axum 0.8), `Ctx`/`Reply`, `#[controller]`, `UserId` ketat, Error Boundary + `X-Request-Id`, Streaming `Upload` (`pakem::storage` magic-bytes & limit 413), `#[view_composer]`, `PaginationView`, SSR partial (`is_partial()`/`fragment()`), dev disk hot-reload, `pakem::manifest`, opt-in `pakem::flow`, `pakem::testing`, & [STABILITY.md](https://github.com/pakem-rs/framework/blob/1.x/STABILITY.md). |
| [🗄️ **pakem-rs/pakem-orm**](https://github.com/pakem-rs/pakem-orm)     | `v0.9.0` |         [docs.rs/pakem-orm](https://docs.rs/pakem-orm)         | **Standalone Async ORM**: Full Native Pool (`Sqlite`, `Postgres`, `pg-fast`, `MySQL`, pure-Rust `tiberius` MSSQL), half-open date-range (`where_date_gte`/`lte`/`between`), `where_any_like`, `TxScope` savepoint hooks, `PivotSync` lintas-DB, `agg_counts`, `AutoSlug` UTF-8 safe, `Search`, & `pakem_sequences`. |
| [🔮 **pakem-derive**](https://crates.io/crates/pakem-derive)           | `v1.7.0` |      [docs.rs/pakem-derive](https://docs.rs/pakem-derive)      | **Procedural Macros Engine**: `#[derive(PakemModel)]`, `#[controller]`, `strict-auth` + `#[public]`, `#[request]` (`Upload` & `model`), `#[filter]`, `#[derive(Resource)]`, `#[service]`, `#[transactional]`, `#[audit]`, `#[view_composer]`, & feature `manifest`. |
| [🎭 **pakem-blade**](https://crates.io/crates/pakem-blade)             | `v1.6.0` |       [docs.rs/pakem-blade](https://docs.rs/pakem-blade)       | **Pure Native Blade Engine**: Template engine AST Rust (`.blade.rs` / `.blade` / `.html`), invalidasi cache dependensi transitif, filter `\| default(...)` quote-aware, zero-copy Arena AST Component Slots (`<x-...>`, `<x-slot:...>`, `@props`), 3-color DFS Analyzer (`SafeIncludeRoot`), `Diagnostic`/`SourceSpan`, `meta`/`register_component_slot!` (`manifest`), `SafeHtml` anti-XSS (`sanitize`). |
| [🇮🇩 **indonesian-script**](https://crates.io/crates/indonesian-script) | `v0.1.2` | [docs.rs/indonesian-script](https://docs.rs/indonesian-script) | **Indonesian Script Runtime**: Compiler/interpreter bahasa skrip logika bisnis berbahasa Indonesia.                                         |
| [🛠️ **canting**](https://crates.io/crates/canting)                     | `v1.11.1` |  [crates.io/crates/canting](https://crates.io/crates/canting)  | **Canting CLI Toolchain**: `canting new`, `canting doctor --strict`, `canting manifest --context --with-stability --with-doctor`, `canting mcp`, `canting lint` (`L001`–`L017`), `canting check`, `env:sync`, cloner (`clone:db`, `clone:api`), & `canting serve`. |
| [📦 **pakem-rs/pakem**](https://github.com/pakem-rs/pakem)             |  `1.x`   |               [pakem.my.id](https://pakem.my.id)               | **Official Starter Skeleton**: Template boilerplate aplikasi untuk `canting new <nama_project>`.                                            |
| [⚡ **pakem-live**](https://github.com/pakem-rs/pakem-live)            | `v1.0.5` |                               —                                | **Server-Driven Reactive UI**: Interaktivitas realtime WebSocket streaming native Rust dengan Tri-Dialect (`kilat:*`, `live:*`, `wire:*`).  |
| [🎨 **pakem-rs/docs**](https://github.com/pakem-rs/docs)               |  `1.x`   |               [pakem.my.id](https://pakem.my.id)               | **Portal Dokumentasi Bilingual**: Dokumentasi interaktif VitePress (`/id/` utama + `/en/` paralel) di [pakem.my.id](https://pakem.my.id).   |

---

## 💻 Keindahan Sintaksis Controller

### Controller Halaman Web

```rust
use pakem::prelude::*;

pub async fn index(req: Request) -> PakemResult {
    let user = req.user_or_fail()?;
    let users = User::query(req.db())
        .where_eq("is_active", true)
        .order_by("created_at", "DESC")
        .get()
        .await?;

    req.view("dashboard.index")
        .with("title", "Dashboard — Pakem Framework")
        .with("user", user)
        .with("users", users)
        .render()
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

| Framework / Mode                                            | `GET /` (RPS) | `GET /user/42` (RPS) | `POST /user` (RPS) | p50 Latency  |  p99 Latency  |
| :---------------------------------------------------------- | ------------: | -------------------: | -----------------: | :----------: | :-----------: |
| **Axum 0.8 (Raw)**                                          |  **72,127.6** |         **67,413.8** |       **70,955.3** | 0.85–0.91 ms | 1.67–1.82 ms  |
| **Pakem 1.3.1 (`Router::serve_minimal()`)**                 |  **68,445.8** |         **64,799.8** |       **72,061.6** | 0.86–0.93 ms | 1.59–2.13 ms  |
| **Pakem 1.3.1 (Full-Stack Default)**                        |  **36,394.5** |         **35,600.3** |       **36,419.6** | 1.71–1.75 ms | 3.37–3.54 ms  |

> Metodologi & cara reproduksi: [pakem-rs/framework/.github/BENCHMARKS.md](https://github.com/pakem-rs/framework/blob/1.x/.github/BENCHMARKS.md)

### 2. ORM (`pakem-orm` vs `sqlx` vs `sea-orm` vs `diesel-async`)

Benchmark Criterion (`0.5`) _apples-to-apples_ pada SQLite in-memory (`1.000` baris awal, `pakem-orm` Full Native Pool):

| Skenario                                 | `sqlx_raw` | `pakem_orm_native` | `sea_orm` | `diesel_async` |
| :--------------------------------------- | ---------: | -----------------: | --------: | -------------: |
| **`SELECT` 1 baris by PK (`id = 42`)**   |   70.81 µs | **64.43 µs** (`46.43 µs` QB) | 72.43 µs | **26.32 µs** |
| **`SELECT` filter + order + `LIMIT 50`** |  266.87 µs |      **227.59 µs** | 233.29 µs |  **167.05 µs** |
| **`SELECT` semua `1.000` baris**         |   2.614 ms |        **1.869 ms** |  1.890 ms |    **1.301 ms** |
| **`INSERT` 1 baris (`save` / `insert`)** |   66.13 µs |       **78.07 µs** | 148.96 µs |   **25.46 µs** |

> Metodologi lengkap & catatan produksi (PostgreSQL, MySQL, MSSQL): [pakem-rs/pakem-orm/.github/BENCHMARKS.md](https://github.com/pakem-rs/pakem-orm/blob/0.x/.github/BENCHMARKS.md)

---

## 🤝 Berkontribusi (Join the Revolution!)

Kami menyambut antusiasme pengembang di seluruh dunia untuk mewujudkan ekosistem web backend paling menyenangkan dan tercepat.

- 📖 **Baca Dokumentasi:** Pelajari seluruh modul (ID & EN) di [Portal Dokumentasi Resmi (pakem.my.id)](https://pakem.my.id).
- 🛡️ **Kebijakan Stabilitas, Keamanan & Kontribusi:** Baca [STABILITY.md](https://github.com/pakem-rs/framework/blob/1.x/STABILITY.md), [SECURITY.md](https://github.com/pakem-rs/framework/blob/1.x/SECURITY.md), dan [CONTRIBUTING.md](https://github.com/pakem-rs/framework/blob/1.x/CONTRIBUTING.md) *(dilarang commit `.env`, dump DB, atau data sensitif RS/koperasi)*.
- 🐛 **Temukan bug atau punya ide fitur?** Buka [Issue](https://github.com/pakem-rs/framework/issues) di repositori terkait.
- 💡 **Ingin berkontribusi kode?** Buka **Pull Request** pada repositori [pakem-rs/framework](https://github.com/pakem-rs/framework) atau [pakem-rs/docs](https://github.com/pakem-rs/docs).
- ⭐ **Dukung kami:** Berikan bintang (_star_) pada repositori organisasi pakem-rs agar semakin banyak developer merasakan keindahan Pakem!

---

<div align="center">

Dibuat dengan dedikasi dan cinta ❤️ oleh seluruh **Pakem Framework Core Team & Contributors**.

<sub>Copyright &copy; 2026 Pakem Ecosystem. Dirilis di bawah lisensi terbuka [MIT](LICENSE).</sub>

</div>
