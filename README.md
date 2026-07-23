# Matriks Keselarasan RPM 2026–2035 × Fungsi Sektor JPN & PPD

Ekosistem tiga bahagian yang menghubungkan **Sasaran Wajib Capai RPM 2026–2035**
dengan **fungsi spesifik sektor** di peringkat JPN dan PPD — lengkap dengan dua
pembaca PDF yang boleh dipautkan terus ke muka surat tepat.

Sebahagian daripada **TEKAD Interaktif**, JPN Kedah.

---

## 1. Fail dalam pakej

**Dijana (muat turun dari sini):**

| Fail | Peranan |
|------|---------|
| `matriks-rpm.html` | Explorer interaktif — pintu masuk utama |
| `rpm-reader.html` | Pembaca PDF untuk RPM 2026–2035 (375 m/s, ada carian) |
| `fungsi-reader.html` | Pembaca PDF untuk dokumen Fungsi Sektor |
| `Matriks_Keselarasan_RPM_Fungsi_Sektor.xlsx` | Data pemetaan — **sumber kebenaran tunggal** |
| `README.md` | Fail ini |

**Fail anda sendiri (sertakan dalam folder):**

| Fail | Digunakan oleh |
|------|----------------|
| `DOKUMEN_RPM_RESIZE.pdf` | `rpm-reader.html` |
| `FUNGSI_SEKTOR_JPN_DAN_PPD_2020__1_.pdf` | `fungsi-reader.html` |

> Fail `.xlsx` **tidak perlu** dimuat naik ke laman web — ia hanya rujukan/kerja
> anda. Data pemetaan sudah terbenam dalam `matriks-rpm.html`.

---

## 2. Susunan folder

```
projek-tekad/
├── matriks-rpm.html                        ← pintu masuk
├── rpm-reader.html
├── fungsi-reader.html
├── DOKUMEN_RPM_RESIZE.pdf
└── FUNGSI_SEKTOR_JPN_DAN_PPD_2020__1_.pdf
```

Nama fail PDF **mesti sama** seperti di atas. Jika berbeza, ubah nilai `pdfUrl`
di bahagian atas fail pembaca berkenaan.

---

## 3. Cara deploy (GitHub Pages)

1. Muat naik kesemua fail ke dalam repo (atau subfolder projek TEKAD sedia ada).
2. **Settings → Pages** → pilih branch `main` → **Save**.
3. Buka `https://<nama-anda>.github.io/<repo>/matriks-rpm.html`.

> **PENTING:** Fail ini mesti dibuka melalui pelayan web (GitHub Pages / Live
> Server), **bukan** dengan klik dua kali (`file://`). PDF.js tidak akan memuat
> PDF di bawah `file://`.

---

## 4. Cara ia berhubung

- **matriks-rpm.html** → mod *Ikut Sasaran* (SWC → sektor) & *Ikut Sektor* (sektor → SWC).
- Butang **"Buka dalam RPM"** → `rpm-reader.html?page=36` (Rajah 1.5).
- Butang **"Buka Fungsi Sektor (m/s X)"** → `fungsi-reader.html?page=N`.
- Kedua-dua pembaca menyokong `?page=N` (lompat ke m/s) dan `?q=kata` (carian).

---

## 5. Tetapan (CONFIG)

Di bahagian atas **matriks-rpm.html**:

```js
const CONFIG = {
  rpmReaderUrl:    'rpm-reader.html',
  fungsiReaderUrl: 'fungsi-reader.html',
  swcRpmPage:      36,          // m/s Rajah 1.5
  backLink:        '#',         // tukar ke laluan TEKAD; butang muncul automatik
  backLabel:       'TEKAD Interaktif'
};
```

Di bahagian atas setiap pembaca: `pdfUrl`, `title`, `subtitle`, `backLink`.

---

## 6. Mengemas kini pemetaan

Data pemetaan terbenam dalam `matriks-rpm.html` supaya laju & standalone.
Bila ada pindaan (betulkan Peneraju, isi jurang SWC #6, tambah sektor):

1. Kemas kini fail **`Matriks_Keselarasan_RPM_Fungsi_Sektor.xlsx`**.
2. Hantar semula fail Excel — explorer akan dijana semula daripada data terkini.

Excel kekal sebagai **sumber kebenaran tunggal**; explorer sentiasa mengikutnya.

---

## 7. Kandungan matriks (ringkas)

- **12 Sasaran Wajib Capai** (9 *Meningkatkan Mutu* + 3 *Merapatkan Jurang*).
- **67 pemetaan** ke fungsi spesifik JPN & PPD.
- Lajur **Peranan**: *Peneraju* (memikul) vs *Penyumbang* (menyokong).
- Baris **kuning** = cadangan / calon *jurang fungsi* (cth. SWC #6 Ikon Lestari)
  yang mungkin perlu diperjelas semula oleh JPN.

---

*Disediakan untuk Sektor Perancangan & Pengurusan PPD, JPN Kedah.*
