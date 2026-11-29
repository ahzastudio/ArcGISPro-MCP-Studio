# Panduan Lengkap ArcGIS Pro & ArcMap AI Agent + MCP Studio v1.6.6

Selamat datang di panduan resmi **AhzaStudio AI Agent & MCP Studio v1.6.6**. Versi ini menyatukan dukungan **ArcGIS Pro 3.0 s/d 3.7+** dan **ArcMap 10.3 s/d 10.8.2** dalam **1 Lisensi Terpadu** pada perangkat yang sama, kini hadir dengan **3 Tab Terpisah** (`AI Spatial Chat`, `Pengaturan API`, `Server & Log`) di Dockpane ArcGIS Pro, **Mode Kompak Otomatis Pollinations Gratis (< 16.000 karakter)** agar langsung bisa chat tanpa error *Payload Too Large*, pencocokan kolom tabel layout pintar non-destruktif, ekspor multi-layer auto-folder, port MCP permanen (`8000` Pro & `8001` ArcMap), **FreeLLMAPI (Local)**, dan **Google Gemini 4**.

## 1. Unduhan Resmi v1.6.6

| Edisi | Berkas Installer | Kompatibilitas |
| :--- | :--- | :--- |
| **ArcGIS Pro** | `ArcGISPro_AI_Studio_Setup.exe` | ArcGIS Pro 3.0 s/d 3.7+ (Basic, Standard, Advanced) |
| **ArcMap 10.x** | `ArcMap_AI_Studio_Setup.exe` | ArcMap 10.3 s/d 10.8.2 (Self-Contained, tanpa instal .NET) |

Keduanya otomatis mendapatkan **Free Trial 3 Hari** penuh saat pertama kali dipasang, dan pemegang lisensi Tahunan maupun Lifetime otomatis aktif di ArcGIS Pro sekaligus ArcMap pada PC yang sama.

---

## 2. Pembaruan Utama v1.6.6

- **Dockpane ArcGIS Pro 3 Tab Terpisah (`AI Spatial Chat` | `Pengaturan API` | `Server & Log`):** Tampilan panel samping ArcGIS Pro kini serapi ArcMap Studio. Layar chat penuh tanpa terdesak form pengaturan, dan API Key tersembunyi di tab tersendiri saat presentasi atau *screen-share*.
- **Mode Kompak Otomatis Pollinations Gratis + Dukungan API Key Opsional:** Provider bawaan **Pollinations (Free - Tanpa API Key)** kini otomatis meringkas prompt, konteks layer, dan 12 tool inti agar tetap di bawah batas 16.000 karakter Classic API (bebas error HTTP 413 di ArcGIS Pro maupun ArcMap). Jika memiliki API Key Pollinations (`enter.pollinations.ai`), cukup tempel di tab **Pengaturan API** untuk mengaktifkan akses penuh.
- **Pencocokan Kolom Tabel Layout Pintar & Non-Destruktif:** Pembuatan tabel koordinat/atribut ke Page Layout mengikuti contoh referensi (`No | Nama | X | Y`) otomatis menyesuaikan kolom ke atribut asli layer **tanpa error** dan **tanpa mengubah field shapefile asli**.
- **Ekspor Multi-Layer Auto-Folder & Port ArcMap Permanen (`8001`):** Ekspor ke `.shp`, `.geojson`, `.xlsx`, `.csv`, atau `.gdb` otomatis membuat folder/geodatabase tujuan, sementara ArcMap MCP Studio selalu berjalan di port tetap `http://127.0.0.1:8001/mcp` bebas bentrok dengan ArcGIS Pro (`8000`).

---

## 3. Panduan Cepat ArcGIS Pro 3.0 - 3.7+

1. Tutup seluruh jendela ArcGIS Pro.
2. Pastikan ukuran file `ArcGISPro_AI_Studio_Setup.exe` utuh (~19,5 MB), lalu jalankan hingga selesai.
3. Buka ArcGIS Pro dan buka project `.aprx` Anda.
4. **Jika tab `AI AGENT (MCP)` atau Add-In belum muncul (khususnya ArcGIS Pro 3.3 / 3.4+):**
   - Buka menu **Project** -> **Add-In Manager** -> tab **Options**.
   - Pada bagian kebijakan keamanan di bawah, pilih **Load all Add-Ins without restrictions (Least Secure)**.
   - Tutup seluruh jendela ArcGIS Pro lalu buka kembali; tab **AI AGENT (MCP)** akan langsung tampil di Ribbon.
5. Masuk ke tab Ribbon **AI AGENT (MCP)**:
   - Klik **Panel MCP** untuk membuka Dockpane 3 tab:
     - **AI Spatial Chat:** Chat langsung ke project/peta aktif.
     - **Pengaturan API:** Atur provider (**Pollinations Gratis**, **Google Gemini 4 / Flash**, **Groq**, **FreeLLMAPI (Local)**, **9Router**, dll.), tombol pintas portal API Key, **Deteksi Otomatis**, **Tes Koneksi**, dan **Simpan & Kembali ke Chat**.
     - **Server & Log:** Pantau endpoint lokal (`127.0.0.1:9876`), riwayat eksekusi, dan tombol aksi cepat.
   - Klik **Sinkron Klien MCP** untuk mendaftarkan 43 tool spasial beserta skill *CAT Spatial Specialist* (Topologi, Raster Calculator & Indeks Spektral, serta Replika Layout Bersih `.mxd`) ke Antigravity, Claude Desktop, Claude Code, Cursor, Gemini CLI, OpenCode, dan Hermes Agent.
   - Klik **MCP Konektor** jika ingin terhubung ke ChatGPT, Google Gemini Web, atau Claude.ai Web melalui `https://mcpro.ahzastudio.web.id/mcp`.

---

## 4. Panduan Lengkap ArcMap 10.3 - 10.8.2

### Langkah Pemasangan
1. Tutup seluruh jendela ArcMap 10.x yang sedang terbuka.
2. Jalankan `ArcMap_AI_Studio_Setup.exe` lalu klik **Pasang Sekarang**. Installer akan memasang toolbar Add-In secara otomatis ke seluruh versi ArcMap 10.3 s/d 10.8 yang terpasang.
3. Buka kembali ArcMap 10.x dan buka dokumen peta `.mxd` Anda.
4. Tampilkan toolbar **ArcMap MCP Studio** (4 tombol: *Start Bridge*, *Stop Bridge*, *Buka Studio*, *Cek Status*), lalu klik **Buka Studio**.

### Mengenal 3 Tab Utama di ArcMap Studio
- **AI Spatial Chat:** Layar percakapan langsung ke sesi `.mxd` aktif (terpisah dari Pengaturan API), dengan mode kompak otomatis untuk Pollinations Gratis dan pengaman anti-loop.
- **Pengaturan API:** Pilihan provider AI (`Pollinations` gratis / opsional API Key, `Google Gemini 4 / 3.8 / 3.5` dengan penyaringan Free Tier & auto-fallback saat trafik tinggi, `FreeLLMAPI (Local)` pada `http://127.0.0.1:31415`, `Groq`, `Cerebras`, `NVIDIA NIM`, `OpenRouter`, `DeepSeek`, `9Router`, dan `Ollama`), dilengkapi masking API Key, pintasan portal masing-masing provider, dan tombol **Tes Koneksi**.
- **Server & Lisensi:**
  - **Sinkronkan Klien & Skill (1 Klik):** Mendaftarkan **27 tool ArcMap** di port tetap `http://127.0.0.1:8001/mcp` beserta skill *CAT Spatial Specialist* ke seluruh AI Agent lokal.
  - **Aktifkan Cloud Relay:** Menghubungkan sesi ArcMap Anda ke gateway `https://mcpro.ahzastudio.web.id/mcp` meski komputer hanya menginstal ArcMap tanpa ArcGIS Pro.

---

## 5. Fitur & Alur Kerja Siap Pakai v1.6.6

- **Tabel Daftar Koordinat Vektor di Layout Mengikuti Contoh Referensi (ArcMap 10.x & ArcGIS Pro):**
  > "Buatkan tabel daftar koordinat dari layer Titik_Koordinat mengikuti contoh gambar (No, Nama, X, Y) tanpa desimal lalu masukkan ke layout aktif."
- **Ekspor Multi-Layer ke Folder Baru Otomatis (Pro & ArcMap):**
  > "Konversikan layer Batas_Polygon dan Titik_Survei ke folder baru D:\\Project\\SHP dalam format shapefile."
- **Pelabelan Multi-Baris & Filter Wilayah 1-Klik:**
  > "Filter layer Batas_Kab ke wilayah Situbondo, zoom ke layer tersebut, lalu beri label Nama tebal di atas dan Luas (Ha) di bawah dengan halo putih."
- **Raster Calculator & Indeks Spektral (`NDVI`, `EVI`, `LST`, `NDBI`, `NDWI`, `SAVI`):**
  > "Hitung indeks NDVI dan suhu permukaan (LST °C) dari citra Landsat 8 di peta aktif lalu tampilkan statistik Min, Max, Mean, dan Std."
- **Replika Layout Bersih dari ArcMap (`.mxd`) ke ArcGIS Pro:**
  > "Tiru tata letak layout dari file D:\\Peta\\Template.mxd ke project ArcGIS Pro ini lalu hubungkan ke Map aktif."
- **Otomasi Perbaikan Topology Error (`Sliver Polygon` & `Overlap`):**
  > "Beresin semua topology error layer Hasil_Intersect: perbaiki geometri rusak, hilangkan seluruh overlap antar poligon, gabungkan sliver di bawah 50 m2 ke tetangga dengan batas terpanjang, tambahkan hasilnya ke peta, lalu tampilkan tabel perbandingan sebelum vs sesudah."
