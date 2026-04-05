# Mono-Docker :

Repositori ini memuat arsitektur *monorepo* yang dikonfigurasi untuk menjalankan layanan *Frontend* dan *Backend* secara terisolasi menggunakan Docker. Proyek ini menggunakan Bun sebagai manajer dependensi utama dan Prisma sebagai ORM untuk skema basis data.

Dokumen ini adalah *single source of truth* untuk mereproduksi lingkungan pengembangan dan melakukan sinkronisasi kode.

---

## Teknologi Yang Digunakan
* **Environment:** Linux / WSL (Ubuntu)
* **Runtime & Package Manager:** [Bun](https://bun.sh/)
* **Database ORM:** Prisma
* **Containerization:** Docker & Docker Compose
