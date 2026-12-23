# *Post-Migration Validation Report* (Wazuh 5.0.0)

Dokumen ini merangkum hasil verifikasi pasca-migrasi dari **Wazuh 4.14.12 → Wazuh 5.0.0** berdasarkan `/root/wazuh-migrate/import/report.md`, pemeriksaan *Dashboard* Wazuh 5.0.0, dan status *upgrade agent*.

## 1. Ringkasan Hasil Validasi

| Komponen | Status | Hasil / Keterangan |
|---|---|---|
| Wazuh Manager, Indexer, dan Dashboard | Berhasil | Seluruh *service* `5.0.0` aktif dan dapat diakses melalui `https://10.20.56.47:443` |
| *Agent* `001` (`Web-Linux-PTWOW`) | Berhasil | Terdaftar kembali dengan ID dan *key* lama, di-*upgrade* ke **`v5.0.0`**, status **active** |
| *Users* dan *Roles* | Berhasil | *Users/roles* Server API serta *users/roles/mappings* Indexer termigrasi |
| *Historical Alerts* | Berhasil | **`602` *alert* lama** tersedia dan dapat dicari melalui *index pattern* `wazuh-findings-v5*-legacy-4x` |
| *Custom Rules* (`100100`, `100101`) | Berhasil | Dikonversi otomatis ke format Wazuh 5.0.0, divalidasi terhadap *alert* lama, dan aktif |
| *Custom Rule* (`100102`) | Manual | Tidak dapat dikonversi otomatis (langkah *setup* manual didokumentasikan) |
| *Active Response* | Tidak termigrasi | Perlu dikonfigurasi ulang secara manual jika masih diperlukan |

---

## 2. Verifikasi Transisi *Agent* (Sebelum dan Sesudah *Upgrade*)

### Sebelum *Upgrade Agent*

Setelah *import* selesai, *agent* `Web-Linux-PTWOW` (`10.20.56.30`, grup `linux-webserver`) terhubung ke Wazuh 5.0.0 dengan status **active**, tetapi masih menjalankan versi **`4.14.12`**.

![Agent sebelum upgrade](./images/agent-before-upgrade.png)

### Sesudah *Upgrade Agent* ke `v5.0.0`

Setelah `sudo ./wazuh-migrate.sh import --upgrade-agents` selesai (`1 of 1 agent(s) upgraded`), versi *agent* menjadi **`v5.0.0`** dengan status **active** dan *keep alive* tercatat pada 23 Desember 2026 pukul 11:13:21.

![Agent sesudah upgrade ke v5.0.0](./images/agent-after-upgrade-v5.png)

---

## 3. Verifikasi Data Historis (*Legacy Alerts*)

*Alert* lama dari Wazuh 4.14.12 dimuat ke Wazuh 5.0.0 dan diverifikasi melalui menu **Discover** menggunakan *index pattern* `wazuh-findings-v5*-legacy-4x`.

* **Total *alert* historis:** `602` (Discover menampilkan `500/602` hasil)
* **Contoh *field* terverifikasi:** `wazuh.agent.id`, `wazuh.agent.name`, `wazuh.rule.id`, `wazuh.rule.title`, `wazuh.rule.description`, `wazuh.rule.tags`, `wazuh.rule.level`, dan *compliance tags*

![Legacy alerts di Discover](./images/legacy-alerts-discover.png)

---

## 4. Perbedaan dan Tindak Lanjut

Berdasarkan `/root/wazuh-migrate/import/report.md` dan `/root/wazuh-migrate/import/reports/ruleset-report.md`:

1. ***Custom Rule* `100102` (*setup* manual):** *Rule* ini tidak dapat dikonversi otomatis menjadi *rule* standar Wazuh 5.0.0. Panduannya tersimpan di `/root/wazuh-migrate/import/reports/recipes/rule-100102.md`, beserta konfigurasi pendukung pada folder `monitors/`.
2. ***Active Response*:** Konfigurasi dari Wazuh 4.14.12 tidak ikut termigrasi dan perlu diatur ulang jika masih dibutuhkan.
3. ***Enrollment Password*:** Wazuh 5.0.0 mewajibkan *enrollment password* (`/etc/wazuh-manager/authd.pass`) atau *one-time token* untuk pendaftaran *agent* baru. *Agent* `001` yang sudah terdaftar tidak terdampak.
4. **Pemantauan *Host* Manager (*Agent* `000`):** Manager Wazuh 5.0.0 tidak lagi memantau *host*-nya sendiri secara bawaan. Untuk memantau `wazuh-server`, pasang Wazuh *agent* terpisah pada *host* tersebut.
5. **Temuan *Rule* Termigrasi:** Temuan dari *rule* `100100` dan `100101` dapat difilter melalui **Threat Hunting > Findings** dengan *query* `wazuh.rule.tags: wazuh4.rule.*` (atau `wazuh4.rule.<ID>`).
