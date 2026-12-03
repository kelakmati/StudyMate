# Laporan Praktikum Mobile Programming – Week 12 (Sprint 10)
## State Management, Persistence & App Lifecycle pada StudyMate

---

## 1. Identitas Praktikum

- **Mata Kuliah:** Mobile Programming (Semester 5)
- **Topik:** Week 12 – State Management & App Lifecycle (Sprint 10)
- **Aplikasi:** StudyMate – Personal Study Material Organizer
- **Teknologi:** React Native `0.88.1`, Expo SDK `58` (`~58.0.26`), React `19.3.0`, `@react-native-async-storage/async-storage` (`2.2.0`), `expo-secure-store` (`~58.0.3`), Backend PHP + MySQL
- **Arsitektur Frontend:** Single-file `App.js` (`10439` baris)
- **Pembagian Tugas Tim & Branch Git:**
  - **Anggota 1 (`feature/week12-global-state`):** Global State menggunakan Context API (`StudyMateContext`) dan sinkronisasi data pengguna antarhalaman (*Single Source of Truth*).
  - **Anggota 2 (`feature/week12-persistence`):** State Persistence dengan `AsyncStorage`, proses *hydration/rehydration* saat startup, dan fitur pergantian tema **Light Mode & Dark Mode**.
  - **Anggota 3 (`feature/week12-app-lifecycle`):** Penanganan App Lifecycle menggunakan `AppState` (`active`, `inactive`, `background`) beserta *cleanup listener* `subscription.remove()`.

---

## 2. Tujuan Praktikum

1. **Global State:** Menyediakan satu sumber kebenaran (*Single Source of Truth*) untuk data pengguna, status autentikasi, dan preferensi tema agar seluruh halaman (`Home`, `Jadwal & Profil`, `EditProfileModal`, dan halaman lainnya) selalu konsisten tanpa duplikasi state.
2. **State Persistence:** Mempertahankan preferensi dan data lokal non-sensitif (seperti pilihan tema Light/Dark Mode dan pengaturan pengguna) menggunakan `AsyncStorage` serta memulihkannya saat aplikasi dibuka kembali (*hydration*), sambil tetap menjaga JWT di `SecureStore`.
3. **App Lifecycle:** Mendeteksi dan merespons transisi kondisi aplikasi (`active`, `inactive`, `background`) menggunakan `AppState` secara aman tanpa *memory leak* atau *listener* ganda.

---

## 3. Landasan Teori

### 3.1 State Management (Local, Global, dan Server State)
- **State Management** adalah cara aplikasi mengelola, menyimpan, dan menyinkronkan data yang berubah seiring waktu agar UI selalu merefleksikan kondisi data terkini.
- **Local State (`useState`):** State yang hanya relevan bagi satu komponen atau layar tertentu, misalnya input form (`authEmail`, `materialSearchQuery`), visibilitas modal (`isEditProfileVisible`), dan filter tab.
- **Global State:** State yang dibutuhkan oleh banyak komponen/halaman secara bersamaan dan harus konsisten di seluruh aplikasi, misalnya profil pengguna (`user`), status login (`isAuthenticated`), tema (`themeMode`), dan status lifecycle (`appState`).
- **Server State:** Data yang sumber kebenarannya berada di backend/database (seperti daftar `courses`, `materials`, `tasks`, dan data user dari `/users/me.php`). Server state diambil secara asinkron melalui REST API, dapat memiliki kondisi *loading/error*, dan di-*cache* secara lokal untuk dukungan offline.

### 3.2 `useState` dan Context API vs Zustand
- `useState` adalah hook dasar React untuk menyimpan state lokal di dalam sebuah fungsi komponen.
- **Context API (`createContext`, `useContext`):** Fitur bawaan React untuk membagikan data secara global ke seluruh pohon komponen tanpa *prop drilling*. Untuk arsitektur *single-file* `App.js` pada StudyMate, Context API dipilih karena ringan, tidak memerlukan dependency eksternal baru, dan terintegrasi langsung dengan lifecycle React.
- **Zustand:** Library manajemen state eksternal berbasis *store* minimal tanpa Provider. Tidak dipilih pada StudyMate Week 12 karena Context API sudah mencukupi kebutuhan global state aplikasi tanpa menambah beban dependency.

### 3.3 State Persistence, `AsyncStorage`, dan Hydration/Rehydration
- **State Persistence:** Teknik menyimpan state ke penyimpanan persisten perangkat sehingga data tidak hilang ketika aplikasi ditutup (*terminated*) dan dibuka kembali.
- **`AsyncStorage`:** Penyimpanan key-value asinkron yang tidak terenkripsi pada React Native. Cocok untuk preferensi UI (misalnya tema Light/Dark Mode), pengaturan aplikasi, dan *cache* data non-sensitif. **Tidak boleh** digunakan untuk menyimpan token JWT atau kredensial sensitif (tetap menggunakan `expo-secure-store`).
- **Hydration / Rehydration:** Proses membaca kembali data yang tersimpan di `AsyncStorage` saat aplikasi pertama kali dijalankan (*startup*) dan mengisikannya kembali ke dalam state memori (React state / Context).

### 3.4 App Lifecycle (`AppState`)
Pada perangkat mobile, aplikasi berpindah di antara beberapa kondisi siklus hidup (*App Lifecycle*):
- **`active`:** Aplikasi berjalan di latar depan (*foreground*) dan pengguna sedang berinteraksi langsung.
- **`inactive`:** Kondisi transisi (terutama di iOS atau saat overlay sistem seperti panel notifikasi/panggilan muncul sementara).
- **`background`:** Aplikasi berada di latar belakang karena pengguna menekan tombol Home atau beralih ke aplikasi lain.
- **`terminated`:** Proses aplikasi dihentikan sepenuhnya oleh pengguna atau sistem operasi; hanya data yang telah di-*persist* ke penyimpanan (`AsyncStorage` / `SecureStore`) yang bertahan saat aplikasi dibuka ulang.

---

## 4. Task 01 – Implementasi Global State (Anggota 1)

### Konsep & Pemisahan State
- **Global State (`StudyMateContext`):**
  - `user` (Single Source of Truth: `id`, `name`, `email`, `university`, `major`, `semester`, `avatar_path`, `avatarUri`, `studyStreakDays`)
  - `isAuthenticated`
  - `themeMode`, `isDarkMode`, `themeColors`, `styles`
  - `appState`, `lastBackgroundAt`, `lastActiveRefreshAt`
- **Local State (`useState`):**
  - Input login/register, filter pencarian materi, tab aktif (`currentTab`), status modal (`materialModalVisible`, `isEditProfileVisible`, dll.), dan draft input pada `EditProfileModal`.
- **Server State:**
  - `courses`, `materials`, `tasks` yang diambil dari backend PHP (`studymate-api`) dan di-*cache* ke `AsyncStorage` per `userId`.

### Sinkronisasi Antarhalaman
Sebelumnya, `StudyMateApp` memiliki dua state terpisah (`apiUser` dan `userProfile`). Pada Week 12, keduanya disatukan ke dalam satu objek `user` di `StudyMateProvider`:
- Ketika pengguna mengubah nama, universitas, jurusan, atau semester melalui `EditProfileModal` → `handleSaveProfile()` memanggil `PATCH /users/update-profile.php`, lalu memperbarui `user` melalui `updateUserProfile()`.
- Halaman **Home** (`Dashboard Belajar` – sapaan `Semangat, <Nama>!`), halaman **Jadwal & Profil** (`profileHeroCard`), dan komponen lainnya otomatis langsung menampilkan data terbaru tanpa perlu reload manual.
- Saat **Logout** (`handleApiLogout`), `clearUserSession()` mereset `user` ke `DEFAULT_GLOBAL_USER` dan `isAuthenticated` ke `false`, memastikan isolasi data antar akun tetap terjaga.

---

## 5. Task 02 – Implementasi State Persistence & Tema (Anggota 2)

### Persistence & Hydration
- Preferensi tema disimpan pada key `STORAGE_KEYS.THEME_MODE` (`'@studymate_theme_mode_v1'`) di `AsyncStorage`.
- Saat aplikasi dimulai, `StudyMateProvider` menjalankan efek *hydration* untuk membaca `@studymate_theme_mode_v1` dan langsung menerapkan `'light'` atau `'dark'` sebelum pengguna berinteraksi (`isHydrated`).
- **Keamanan & Sinkronisasi Backend:**
  - JWT (`studymate_access_token`) dan sesi terenkripsi tetap disimpan di `expo-secure-store`, bukan `AsyncStorage`.
  - Data server (`users/me.php`, `courses`, `materials`, `tasks`) tetap menjadi sumber kebenaran saat online; cache `AsyncStorage` per-user hanya digunakan sebagai fallback saat offline agar data terbaru dari server tidak tertimpa oleh cache lokal lama.

### Fitur Light Mode & Dark Mode
- Disediakan dua palet warna terstruktur: `LIGHT_COLORS` dan `DARK_COLORS`.
- `StyleSheet` diubah menjadi *factory function* `createStyles(COLORS)` yang di-memoize di `StudyMateProvider` (`useMemo(() => createStyles(themeColors), [themeColors])`).
- Seluruh komponen (`AppHeader`, `Badge`, `StatCard`, `MaterialCard`, `CourseCard`, `TaskItem`, `OfflineBanner`, `ApiErrorCard`, `InlineLoadingIndicator`, `EmptyState`, `LocationScreen`, `StudyMateApp`, dan seluruh Modal) membaca `themeColors` dan `styles` dari `useStudyMate()`, serta `StatusBar` menyesuaikan `barStyle` (`light-content` / `dark-content`).
- Pada tab **Jadwal & Profil**, tersedia kartu **Tema Tampilan 🎨** dengan `Switch` dan tombol pilihan **Light Mode** / **Dark Mode** yang langsung mengubah seluruh tampilan aplikasi secara *real-time* tanpa restart.

---

## 6. Task 03 – Handle App Lifecycle dengan `AppState` (Anggota 3)

- `StudyMateProvider` memasang tepat satu listener `AppState.addEventListener('change', ...)` di dalam `useEffect(..., [])` dan membersihkannya dengan `subscription.remove()` saat unmount untuk mencegah *listener* ganda dan *memory leak*.
- Setiap perubahan `active` / `inactive` / `background` dicatat ke global state `appState` dan `lastBackgroundAt`.
- Di dalam `StudyMateApp`, `useEffect` memantau transisi `prevAppStateRef`:
  - **Saat berpindah ke `background` atau `inactive`:** jika user terautentikasi, preferensi lokal (`settings`) disimpan ke `AsyncStorage` agar tidak hilang apabila sistem operasi menghentikan aplikasi.
  - **Saat kembali ke `active`:** memperbarui status izin notifikasi perangkat (`Notifications.getPermissionsAsync()`) jika pengguna baru saja mengubahnya di Pengaturan HP, serta menyegarkan profil dan data utama (`handleLoadProfile()`, `handleRefreshHome()`) apabila aplikasi berada di background minimal 5 detik.
- *Catatan:* Aplikasi tidak mengklaim *background processing* (seperti background fetch/headless task); `AppState` digunakan murni untuk mendeteksi transisi lifecycle, menjaga persistensi lokal saat background, dan menyegarkan state saat kembali ke foreground.

---

## 7. Arsitektur dan Alur Implementasi pada StudyMate

```mermaid
flowchart TD
    A["App Startup (SafeAreaProvider -> StudyMateProvider)"] --> B["Hydrate themeMode dari AsyncStorage"]
    A --> C["Pasang AppState.addEventListener('change')"]
    B --> D["StudyMateApp Mount -> initializeApp()"]
    D --> E{"Cek JWT di SecureStore"}
    E -- "Token Valid / Offline Cache" --> F["Set Global user & isAuthenticated = true"]
    E -- "Tidak Ada Token / 401" --> G["Tampilkan AuthScreen (Mengikuti Tema Global)"]
    F --> H["Home / Courses / Materials / Tasks / Schedule / Location"]
    H --> I["Ubah Profil di EditProfileModal -> updateUserProfile()"]
    I --> J["Home & Profile Langsung Sinkron"]
    H --> K["Ubah Tema di Jadwal & Profil -> setThemeMode()"]
    K --> L["Simpan ke AsyncStorage + Update Global themeColors & styles"]
    C --> M{"Transisi AppState"}
    M -- "-> background / inactive" --> N["Simpan settings ke AsyncStorage & catat lastBackgroundAt"]
    M -- "-> active (>= 5 dtk)" --> O["Cek ulang izin notifikasi & refresh data backend"]
```

---

## 8. Dokumentasi Kode Penting

### 8.1 Global Context, Hydration Tema, dan AppState Listener (`App.js`)
```javascript
function StudyMateProvider({ children }) {
  const [user, setUser] = useState(DEFAULT_GLOBAL_USER);
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  const [themeMode, setThemeModeState] = useState('light');
  const [isHydrated, setIsHydrated] = useState(false);
  const [appState, setAppState] = useState(AppState.currentState || 'active');
  const [lastBackgroundAt, setLastBackgroundAt] = useState(null);
  const [lastActiveRefreshAt, setLastActiveRefreshAt] = useState(null);

  useEffect(() => {
    let isMounted = true;
    const hydrateTheme = async () => {
      try {
        const savedTheme = await AsyncStorage.getItem(STORAGE_KEYS.THEME_MODE);
        if (isMounted && (savedTheme === 'light' || savedTheme === 'dark')) {
          setThemeModeState(savedTheme);
        }
      } catch (e) {
        console.warn('[Week12 Persistence] Gagal memuat preferensi tema:', e?.message);
      } finally {
        if (isMounted) setIsHydrated(true);
      }
    };
    hydrateTheme();
    return () => { isMounted = false; };
  }, []);

  useEffect(() => {
    const subscription = AppState.addEventListener('change', (nextAppState) => {
      setAppState(nextAppState);
      if (nextAppState === 'background' || nextAppState === 'inactive') {
        setLastBackgroundAt(Date.now());
      }
    });
    return () => {
      subscription.remove();
    };
  }, []);
  // ...
}
```

### 8.2 Reaksi App Lifecycle pada `StudyMateApp` (`App.js`)
```javascript
  const prevAppStateRef = useRef(appState);
  useEffect(() => {
    const prevState = prevAppStateRef.current;
    prevAppStateRef.current = appState;
    if (prevState === appState) return;

    if (appState === 'background' || appState === 'inactive') {
      if (isAuthenticated && user?.id) {
        persistData(STORAGE_KEYS.SETTINGS, settings);
      }
      return;
    }

    if ((prevState === 'background' || prevState === 'inactive') && appState === 'active') {
      if (isAuthenticated && user?.id) {
        Notifications.getPermissionsAsync()
          .then(({ status }) => setPushNotifPermStatus(status))
          .catch(() => {});

        const awayMs = lastBackgroundAt ? Date.now() - lastBackgroundAt : 0;
        if (prevState === 'background' && awayMs >= 5000) {
          handleLoadProfile();
          handleRefreshHome();
          setLastActiveRefreshAt(new Date().toLocaleTimeString('id-ID'));
        }
      }
    }
  }, [appState, isAuthenticated, user?.id, lastBackgroundAt]);
```

---

## 9. Tabel Pengujian dan Hasil Aktual

| No | Skenario Pengujian | Langkah Pengujian | Hasil yang Diharapkan | Hasil Aktual | Status |
|---|---|---|---|---|---|
| 1 | Validasi Sintaks `App.js` | Menjalankan parser Babel (`@babel/parser`) pada `App.js` | Sintaks JSX/ES6 valid tanpa error | `VALID: 10563 lines` | LULUS |
| 2 | Sinkronisasi Global State Profil | Ubah nama pengguna di tab Jadwal & Profil (`EditProfileModal`), lalu buka tab Home | Nama di sapaan Home langsung berubah sesuai nama baru | Memerlukan pengujian langsung di perangkat/emulator | BELUM DIUJI |
| 3 | Persistence Tema & Pengaturan | Ubah tema ke Dark Mode, tutup aplikasi sepenuhnya (*force close*), lalu buka kembali | Tema Dark Mode langsung dipulihkan saat aplikasi dibuka | Memerlukan pengujian langsung di perangkat/emulator | BELUM DIUJI |
| 4 | App Lifecycle (Background -> Active) | Pindahkan aplikasi ke background (> 5 detik), lalu buka kembali | State UI tetap terjaga dan data/izin disinkronkan saat kembali aktif | Memerlukan pengujian langsung di perangkat/emulator | BELUM DIUJI |
| 5 | Cleanup Listener `AppState` | Cek implementasi `useEffect` dan transisi lifecycle berulang | Hanya ada 1 listener aktif dan dibersihkan via `subscription.remove()` | Secara kode sudah menggunakan `subscription.remove()`, verifikasi runtime diperlukan | BELUM DIUJI |
| 6 | Isolasi Data Antar Akun | Login Akun A → ubah profil/data → Logout → Login Akun B | `clearUserSession()` membersihkan memori sehingga data Akun A tidak muncul di Akun B | Memerlukan pengujian dengan XAMPP aktif | BELUM DIUJI |
| 7 | Regresi Fitur Week 1–11 | Uji login, courses, materials, tasks, scanner, GPS, dan notifikasi | Seluruh fitur lama tetap berjalan normal | Memerlukan pengujian langsung di perangkat/emulator | BELUM DIUJI |

---

## 10. Kendala dan Solusi

1. **Duplikasi State Profil (`apiUser` vs `userProfile`) di `App.js`:**
   - *Kendala:* Sebelumnya `StudyMateApp` menyimpan dua state terpisah untuk profil pengguna, yang berisiko menyebabkan perbedaan tampilan antarhalaman jika salah satunya lupa diperbarui.
   - *Solusi:* Menyatukan state pengguna ke dalam satu objek `user` di `StudyMateProvider` dan menjadikan `apiUser`/`userProfile` di `StudyMateApp` sebagai alias pembacaan dari sumber global yang sama.
2. **`StyleSheet.create` Statis Tidak Mendukung Pergantian Tema Dinamis:**
   - *Kendala:* Seluruh style di `App.js` awalnya dibuat sekali di tingkat modul menggunakan objek `COLORS` statis.
   - *Solusi:* Mengubah `styles` menjadi *factory function* `createStyles(COLORS)` yang di-memoize di dalam `StudyMateProvider` berdasarkan `themeColors` (`LIGHT_COLORS` / `DARK_COLORS`), sehingga seluruh komponen otomatis beradaptasi saat tema diubah tanpa perlu restart.
3. **Gambar Hasil Scan/Foto Materi Hilang Saat Refresh / Setelah Ganti Tema:**
   - *Kendala:* Backend PHP (`GET /materials/index.php`) mengembalikan kolom snake_case (`photo_uri`, `file_type`, `is_scanned`), sedangkan UI `MaterialCard` dan `PhotoViewerModal` membaca `material.imageUri`. Ketika data materi dimuat ulang atau disinkronkan (termasuk saat `AppState` resume atau startup), array `materials` ditimpa oleh respons mentah backend sehingga `imageUri` menjadi `undefined`.
   - *Solusi:* Menambahkan helper `normalizeMaterialItem()` dan `mergeServerAndLocalMaterials()` di `App.js` untuk memetakan `photo_uri <-> imageUri` serta menggabungkan materi dari server dengan cache lokal (`AsyncStorage`) agar URI foto scan/offline tidak pernah terhapus.
4. **Kontras Warna Label/Badge dan Form Kurang Terbaca pada Dark Mode:**
   - *Kendala:* Beberapa style masih memakai warna hex terang statis (`#FFFFFF`, `#F8FAFC`, `#F1F5F9`, `#EDE9FE`, `#FFFBEB`, `#FFF1F2`, `#065F46`) sehingga saat Dark Mode aktif muncul teks terang di atas background terang atau teks gelap di atas background gelap.
   - *Solusi:* Menambahkan token semantik kontras tinggi pada `LIGHT_COLORS` dan `DARK_COLORS` (`emeraldText`, `emeraldSubtext`, `amberText`, `amberSubtext`, `amberBorder`, `roseText`, `roseBorder`, `violet`, `violetLight`, `primaryBorder`) dan mengganti seluruh hex statis pada badge, banner, form `EditProfileModal`, dan `LocationScreen` agar mengikuti tema aktif.

---

## 11. Cara Menjalankan Aplikasi

1. Pastikan layanan **Apache** dan **MySQL** di **XAMPP Control Panel** berjalan, dan `API_URL` di `App.js` sesuai dengan IP lokal komputer.
2. Masuk ke direktori proyek dan jalankan Metro bundler:
   ```powershell
   cd "d:\SEMESTER 5\MOBILE\studymate-mobile"
   npx expo start --dev-client
   ```
   *(Atau `npx expo run:android` jika menjalankan Development Build Android secara langsung.)*

---

## 12. Panduan Demonstrasi / Live Coding

1. **Demo Global State (Task 01):**
   - Buka tab **Home** dan perhatikan nama sapaan mahasiswa.
   - Pindah ke tab **Jadwal & Profil**, tekan **Edit** pada kartu profil, ubah nama lengkap/jurusan/semester, lalu tekan **Simpan**.
   - Kembali ke tab **Home** — tunjukkan bahwa nama langsung ikut berubah tanpa refresh manual.
2. **Demo Persistence & Dark Mode (Task 02):**
   - Pada tab **Jadwal & Profil**, aktifkan **Mode Gelap (Dark Mode)** pada kartu **Tema Tampilan 🎨**.
   - Tunjukkan seluruh halaman (Home, Courses, Materials, Tasks, Location, Modals) langsung berubah ke Dark Mode.
   - Tutup aplikasi sepenuhnya (*swipe/force close* dari Recent Apps), lalu buka kembali — tunjukkan Dark Mode tetap aktif (hasil *hydration* `AsyncStorage`).
3. **Demo App Lifecycle (Task 03):**
   - Pindahkan aplikasi ke background (tekan tombol Home HP selama > 5 detik), lalu buka kembali StudyMate.
   - Tunjukkan log console `[Week12 AppState] Transisi: active -> background` dan `background -> active` serta data tetap terjaga.

---

## 13. Kesimpulan

Implementasi Week 12 pada **StudyMate** berhasil mengintegrasikan:
1. **Global State** berbasis **Context API** (`StudyMateProvider`) sebagai satu sumber kebenaran untuk profil pengguna, status autentikasi, tema, dan status lifecycle di dalam satu file `App.js`.
2. **State Persistence** menggunakan `AsyncStorage` untuk preferensi tema **Light Mode & Dark Mode** beserta proses *hydration* saat startup, sambil tetap menjaga keamanan JWT di `SecureStore`.
3. **App Lifecycle** menggunakan `AppState.addEventListener('change', ...)` dengan *cleanup* `subscription.remove()` untuk menjaga persistensi lokal saat masuk ke background dan menyegarkan data saat kembali ke foreground.
