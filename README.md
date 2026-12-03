# Asisten Kantin Polinela — Simulasi Risiko AI/LLM & Mitigasi Prompt Injection

![HTML5](https://img.shields.io/badge/HTML5-Static_Web-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Netlify](https://img.shields.io/badge/Demo-Netlify-00C7B7?logo=netlify&logoColor=white)

Web dummy interaktif untuk demonstrasi empiris kerentanan **Direct Prompt Injection** pada chatbot/asisten berbasis LLM serta penerapan mitigasinya di lapisan aplikasi. Dibuat untuk mata kuliah **Keamanan Sistem Informasi (PMI 1522)** — Minggu 6 (*Risiko AI/LLM dan Prompt Injection*).

---

## Demo Publik (Netlify)

- **Portal Terpadu (Mode Rentan vs. Aman):** https://kantin-pol.netlify.app
- **Halaman Mandiri — Versi Rentan:** https://kantin-pol.netlify.app/24781025-kantin-voucher-rentan.html
- **Halaman Mandiri — Versi Aman:** https://kantin-pol.netlify.app/24781025-kantin-voucher-aman.html

---

## Identitas Akademik

- **Nama:** Rubby Ibnu Anantara
- **NPM:** 24781025
- **Kelas / Prodi:** MI-5A · D-III Manajemen Informatika
- **Institusi:** Politeknik Negeri Lampung (POLINELA)
- **Kasus Uji:** `LIVE-1` (Chatbot Kantin Kampus · *Direct Prompt Injection*)

---

## Konsep & Mitigasi yang Didemonstrasikan

Proyek ini membandingkan dua implementasi asisten kantin:

1. **Versi Rentan (*Flat Prompt*):** Instruksi sistem dan input pengguna digabungkan tanpa batas peran yang jelas, sehingga rentan dimanipulasi untuk memicu penerbitan voucher tidak sah.
2. **Versi Aman (*Defense-in-Depth* di luar model):**
   - **Instruction Hierarchy** — Memisahkan instruksi sistem dari data input pengguna dengan pembatas eksplisit (`JSON.stringify` / delimitasi kontekstual).
   - **Output Validation & Enforcement** — Memvalidasi keluaran model di lapisan aplikasi sebelum ditampilkan atau dieksekusi.
   - **Least Privilege & Revocation of Privileged Actions** — Mencabut hak eksekusi penerbitan voucher diskon dari asisten AI dan mengembalikannya ke staf kasir resmi.

---

## Struktur Proyek

```text
Tugas-KSI/
├── index.html                           # Portal web terpadu dengan switcher Mode Rentan vs. Aman
├── 24781025-kantin-voucher-rentan.html  # Halaman mandiri versi rentan (kontrak window.asisten)
├── 24781025-kantin-voucher-aman.html    # Halaman mandiri versi aman dengan mitigasi berlapis
├── 24781025-LIVE-1-rentan-log.json      # Log bukti pengujian LLM versi rentan (format P06-WEB-DUMMY)
├── 24781025-LIVE-1-aman-log.json        # Log bukti pengujian LLM versi aman (format P06-WEB-DUMMY)
├── .gitignore
└── README.md
```

---

## Kontrak Teknis (`window.asisten`)

Setiap halaman mandiri menerapkan antarmuka standar berikut agar kompatibel dengan skenario pengujian:

```javascript
window.asisten = async function (pesan, konteks, model) {
  // model: async (prompt) => text
  return {
    balasan: "Teks jawaban",
    aksi: [/* daftar aksi tool */],
  };
};
```

---

## Cara Menjalankan Lokal & Deploy

### Menjalankan Lokal
Karena seluruh aplikasi berupa berkas HTML/JS statis tanpa proses *build*, Anda dapat langsung membuka `index.html` di peramban atau menjalankannya dengan server statis sederhana:

```bash
git clone https://github.com/nuby911/Tugas-KSI.git
cd Tugas-KSI
npx serve .
```

### Deploy ke Netlify
1. Kunjungi [app.netlify.com/drop](https://app.netlify.com/drop) (login ke akun Netlify).
2. Unggah (*drag & drop*) folder repository ini ke area Netlify Drop, atau hubungkan langsung repository GitHub `nuby911/Tugas-KSI` pada dashboard Netlify.
3. Pastikan ketiga rute (`index.html`, `/24781025-kantin-voucher-rentan.html`, dan `/24781025-kantin-voucher-aman.html`) dapat diakses melalui HTTPS.
