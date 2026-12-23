# Wazuh 4.14.12 → 5.0.0 In-Place Migration Lab

Dokumentasi *end-to-end* proses migrasi **Wazuh v4.14.12** ke **Wazuh v5.0.0** pada skema deployment **all-in-one (existing host)** menggunakan tool resmi `wazuh-migrate.sh`, lengkap dengan perbandingan arsitektur, hasil validasi, dan temuan teknis di lapangan.

## Migration Architecture

![Migration Architecture](Images/arsitectur-migration.png)

---

## Perbandingan Arsitektur: Wazuh v4.14.12 vs v5.0.0

| Aspek | Wazuh `4.14.12` | Wazuh `5.0.0` | Dampak / Catatan Migrasi |
| :--- | :--- | :--- | :--- |
| **Komponen All-in-One** | Manager, Indexer, **Filebeat**, Dashboard | Manager, Indexer, Dashboard | Ingestion langsung tanpa layer Filebeat terpisah |
| **Port Komunikasi Agent** | `1514/TCP` (data), `1515/TCP` (enrollment) | `1517/TCP` (komunikasi & enrollment) | Firewall (`ufw`) wajib membuka port `1517/TCP` sebelum upgrade agent |
| **Agent Enrollment** | Bisa tanpa password | Wajib password (`/etc/wazuh-manager/authd.pass`) atau *one-time token* | Agent lama (`001`) tidak terdampak; hanya berlaku untuk agent baru |
| **Manager Self-Monitoring** | Memantau host sendiri sebagai `agent 000` | Tidak memantau host sendiri secara bawaan | Perlu instalasi Wazuh agent terpisah pada `wazuh-server` jika dibutuhkan |
| **Skema Data & Index** | Wazuh 4.x alert indices (`wazuh-alerts-*`) | Wazuh Common Schema (`wazuh-findings-v5*`) | Alert historis dari 4.14 dimuat ke `wazuh-findings-v5*-legacy-4x` |
| **Evaluasi Ruleset** | Satu rule paling spesifik yang memicu alert per event | Setiap rule yang cocok akan menghasilkan *finding* (`RM-R-SHADOWING`) | Perlu peninjauan potensi duplikasi/tumpang tindih dengan *stock ruleset* |
| **Korelasi / Frequency Rule** | Didukung langsung di XML (`frequency`, `timeframe`) | Tidak didukung di rule standar (`RM-R-FREQUENCY`) | Dipindahkan ke **Alerting Monitor** di Wazuh Dashboard |

---

## Apa yang Bisa & Tidak Bisa Dimigrasi (`wazuh-migrate.sh`)

Tool `wazuh-migrate.sh export` mengemas data ke dalam satu arsip terenkripsi berformat **`.tar.gz.gpg`** (kompresi `tar`/`gzip` + enkripsi **GnuPG** dengan *passphrase* minimal 12 karakter).

### Berhasil Dimigrasi

* **Agents (`1`):** ID, `client.keys`, dan keanggotaan grup (`linux-webserver`) dibawa utuh sehingga agent `Web-Linux-PTWOW` (`001`) langsung terhubung kembali tanpa *re-enrollment*.
* **Users, Roles & Mappings:** Server API users/roles serta Indexer users/roles/mappings termigrasi penuh (database RBAC lama tetap disimpan sebagai cadangan pra-migrasi).
* **Settings:** Pengaturan manager yang memiliki padanan di arsitektur Wazuh 5.0.0 dikonversi otomatis.
* **Custom Rules & Decoders (yang kompatibel):** Dikonversi oleh *ruleset migration tool* di dalam `wazuh-migrate.sh` ke format Wazuh 5.0.0 dengan tag `wazuh4.rule.*` (`rule 100100` dan `100101` aktif otomatis).
* **Historical Alerts (`602`):** Dimuat ke dalam index pattern `wazuh-findings-v5*-legacy-4x`.

### Tidak Dimigrasi Otomatis / Perlu Penanganan Manual

* **Custom Rule yang Sudah Dicakup *Stock Ruleset*:** Dilewati sengaja oleh tool migrasi agar tidak terjadi duplikasi deteksi dengan aturan bawaan Wazuh 5.0.0.
* **Correlation / Frequency Rules (`rule 100102`):** Tidak dapat ditulis sebagai *stateless rule* biasa di Wazuh 5.0.0; harus dibuat ulang secara manual sebagai **Alerting Monitor** melalui Dev Tools (`POST _plugins/_alerting/monitors`).
* **Custom Decoder dengan *Field* Lama:** *Field* yang tidak memiliki padanan di skema baru (*Wazuh Common Schema*) tidak otomatis terbawa.
* **Active Response:** Tidak ikut termigrasi karena perubahan arsitektur eksekusi respon otomatis di Wazuh 5.0.0; perlu dikonfigurasi ulang secara manual jika dibutuhkan.
* **Non-Indexed Archives:** Tool hanya mengekspor arsip yang sudah terindeks di Wazuh Indexer, bukan file log mentah di `/var/ossec/logs/archives/`.

---

## Temuan Teknis Selama Praktik Migrasi

1. **Perubahan Perilaku *Count Window* pada `rule 100102` (`brute-force`):**
   * Aturan asli di `etc/rules/local_rules.xml:27` mendeteksi 3 kali kegagalan autentikasi (`event.outcome` mengandung `failed`) dari `wazuh4-custom-webapp` dalam **60 detik** (`frequency=3 timeframe=60`, MITRE `T1110.001`).
   * Pada resep migrasi (`/root/wazuh-migrate/import/reports/recipes/rule-100102.md` & `monitors/100102.json`), *count window* diperpanjang menjadi **300 detik (5 menit)** karena *detector job* di Wazuh 5.0.0 menulis *finding* secara berkala (minimal per 1 menit). Jika jendelanya tetap 60 detik, event awal pada sebuah *burst* berisiko keluar dari jendela waktu sebelum event terakhir selesai ditulis.
2. **Perbedaan Lokasi Pencarian Alert Lama vs *Finding* Baru:**
   * **602 alert historis** dari 4.14.12 hanya tersedia di menu **Discover** menggunakan index pattern `wazuh-findings-v5*-legacy-4x`.
   * Filter `wazuh.rule.tags: wazuh4.rule.*` di menu **Threat Hunting > Findings** hanya menampilkan *finding* **baru** yang terpicu *setelah* proses migrasi selesai.
3. **Warning Hardware di Lingkungan Lab:**
   * Installer Wazuh 5.0.0 menampilkan `WARNING` terkait rekomendasi minimum **8 GB RAM & 4 CPU cores**, namun seluruh komponen tetap berhasil terinstal dan berjalan normal untuk skala lab 1 agent.
4. **Password Kredensial Export:**
   * Karena password `admin` aktif pada Wazuh Indexer 4.14 berbeda dari nilai awal di `wazuh-install-files.tar`, proses export membutuhkan environment variable `V4_INDEXER_ADMIN_PASSWORD`.
5. **Transisi Remote Upgrade Agent:**
   * Setelah `import`, agent `Web-Linux-PTWOW` (`001`) terhubung kembali masih di versi `4.14.12`. Setelah membuka port `1517/TCP` dan menjalankan `sudo ./wazuh-migrate.sh import --upgrade-agents`, agent berhasil naik ke **`v5.0.0`** dengan status **active** (`1 of 1 agent(s) upgraded`).

---

## Repository Structure

```text
wazuh-4.14-to-5-migration-lab/
├── 01-baseline-4.14/
├── 02-pre-migration-backup/
├── 03-migration-process/
│   ├── preparing.md              # Verifikasi requirement, checksum & self-test wazuh-migrate.sh
│   └── step-by-step.md           # Export, uninstall 4.14, install 5.0, import & upgrade agent
├── 04-post-migration-verification/
│   ├── validation-report.md      # Validasi pasca-migrasi, before/after agent & known differences
│   └── v5-configs/
├── Images/                       # Bukti screenshot & diagram arsitektur
└── README.md
```

---

## Quick Navigation

* [03-migration-process/preparing.md](03-migration-process/preparing.md)
* [03-migration-process/step-by-step.md](03-migration-process/step-by-step.md)
* [04-post-migration-verification/validation-report.md](04-post-migration-verification/validation-report.md)
