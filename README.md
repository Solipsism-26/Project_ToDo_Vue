# My Vue ToDo Akbar Muhammad Fadhila


## link persentasi video:
https://www.loom.com/share/2141a40dc19e4473801d0400d77e452b

## 🎨 Fitur Utama

- **Dashboard Statistik**: Menampilkan jumlah total tugas, tugas yang menunggu, dan tugas yang sudah diselesaikan
- **Manajemen Tugas**: Tambah, tandai selesai, dan hapus tugas dengan mudah
- **Tracking Progress**: Lihat tingkat keberhasilan penyelesaian tugas Anda dalam persentase
- **UI Modern**: Desain dashboard yang elegan dengan gradient warna ungu dan animasi halus
- **Responsif**: Desain yang sempurna di semua ukuran perangkat (mobile, tablet, desktop)
- **State Management**: Menggunakan Pinia untuk manajemen state yang efisien
- **Routing**: Navigasi antara halaman Tasks dan Completed menggunakan Vue Router

## 🛠️ Tech Stack

- **Vue 3**: Framework JavaScript progressive
- **Vite**: Build tool yang cepat dan modern
- **Pinia**: State management library untuk Vue 3
- **Vue Router**: Official router untuk Vue.js
- **CSS3**: Styling dengan gradient, animasi, dan layout fleksibel

## 📁 Struktur Proyek

```
src/
├── components/
│   ├── Header.vue        # Komponen header dengan navigasi
│   └── Footer.vue        # Komponen footer
├── views/
│   ├── Todo.vue          # Halaman daftar tugas yang menunggu
│   └── Completed.vue     # Halaman tugas yang sudah selesai
├── stores/
│   └── todos.js          # Pinia store untuk manajemen data tugas
├── router/
│   └── index.js          # Konfigurasi Vue Router
├── App.vue               # Root component
├── main.js               # Entry point aplikasi
└── style.css             # Stylesheet global
```

## 🚀 Instalasi & Setup

### Prerequisites
- Node.js (v20.19.0 atau lebih tinggi)
- npm atau yarn

### Installation

```sh
npm install
```

### Jalankan Development Server

```sh
npm run dev
```

Aplikasi akan terbuka di `http://localhost:5173/` atau port yang tersedia berikutnya.

### Build untuk Production

```sh
npm run build
```

### Preview Production Build

```sh
npm run preview
```

### Lint dan Format Code

```sh
npm run lint
npm run format
```

## 💡 Cara Menggunakan

1. **Tambah Tugas Baru**: 
   - Ketik deskripsi tugas di input field
   - Klik tombol "➕ Add Task" atau tekan Enter

2. **Tandai Tugas Selesai**:
   - Klik tombol ✅ di sebelah tugas yang ingin Anda tandai selesai
   - Tugas akan pindah ke halaman "Completed"

3. **Lihat Tugas Selesai**:
   - Navigasi ke halaman "✅ Completed" untuk melihat semua tugas yang sudah diselesaikan
   - Di sini Anda bisa membatalkan penyelesaian tugas atau menghapusnya

4. **Hapus Tugas**:
   - Klik tombol 🗑️ untuk menghapus tugas secara permanen

## 🎯 Fitur Dashboard

### Statistik
- **Total Tasks**: Menampilkan jumlah semua tugas (menunggu + selesai)
- **Pending**: Jumlah tugas yang masih harus dikerjakan
- **Completed**: Jumlah tugas yang sudah selesai
- **Success Rate**: Persentase tugas yang telah diselesaikan (ditampilkan di halaman Completed)

### State Management (Pinia Store)

Store `useTodos` mengelola:
- `todos`: Array semua tugas
- `nextId`: Counter untuk ID unik
- `pendingTodos`: Getter untuk tugas yang belum diselesaikan
- `completedTodos`: Getter untuk tugas yang sudah diselesaikan

## 🎨 Design Details

- **Color Scheme**: Gradient ungu (#667eea ke #764ba2)
- **Typography**: Menggunakan font Segoe UI untuk tampilan modern
- **Spacing**: Padding dan margin konsisten untuk layout yang rapi
- **Animations**: Smooth transitions dan fade-in effects
- **Shadows**: Subtle box-shadows untuk kedalaman visual

## 📱 Responsivitas

Desain ini fully responsive dengan breakpoints:
- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

## 🔗 Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (dan nonaktifkan Vetur)

## 🌐 Recommended Browser Extensions

- Chromium-based browsers:
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)

- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)

## 📝 Lisensi

© 2025 Task Dashboard. Made with ❤️ using Vue 3

---

Untuk informasi lebih lanjut tentang Vite, Vue 3, dan Pinia, kunjungi dokumentasi resmi mereka:
- [Vite Documentation](https://vite.dev/)
- [Vue 3 Documentation](https://vuejs.org/)
- [Pinia Documentation](https://pinia.vuejs.org/)
