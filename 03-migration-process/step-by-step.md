# Proses Migrasi: Wazuh 4.14.12 → Wazuh 5.0.0

Dokumen ini mencatat seluruh langkah eksekusi migrasi ***all-in-one*** **pada *host* yang sama** (`wazuh-server`) menggunakan `wazuh-migrate.sh`.

## Ringkasan Lingkungan

* **_Hostname_:** `wazuh-server`
* **OS:** Ubuntu 26.04.1 LTS
* **Python / GPG:** Python `3.14.4`, GnuPG `2.4.8`
* **Versi Awal → Target:** Wazuh `4.14.12` → Wazuh `5.0.0`
* **Skema Migrasi:** *Export* → *Uninstall* 4.14 → *Install* 5.0 → *Import* → *Upgrade Agent*

---

## 1. *Export* Data Wazuh 4.14.12

Proses *export* dilakukan menggunakan *environment variable* `V4_INDEXER_ADMIN_PASSWORD` karena *password* `admin` yang aktif pada Wazuh Indexer berbeda dari nilai awal di `wazuh-install-files.tar`.

```bash
cd /root
sudo V4_INDEXER_ADMIN_PASSWORD='<CURRENT_ADMIN_PASSWORD>' ./wazuh-migrate.sh export
```

* ***Output file*:** `/root/wazuh-export-wazuh-server-20261223-032903.tar.gz.gpg` (`3.9M`)
* **Enkripsi:** *Passphrase* minimal 12 karakter (disimpan aman di luar server)
* **Data yang diekspor:**
  * *Agents*: `1`
  * *Users* dan *Settings*: `done`
  * *Your rules*: `2 files of rules, decoders and lists`
  * *Dashboards*: `0`
  * *Old alerts*: `602`
  * *Archives*: `none on Wazuh 4.x`
* Wazuh 4.x dihentikan oleh *script* sebelum proses penyalinan data, termasuk *service* `wazuh-manager` dan `filebeat`. *Event* yang dihasilkan *agent* sejak saat itu sampai *import* tidak tersimpan.

**Bukti:**

![Hasil export data Wazuh 4.14.12](../Images/export-4.14.png)

---

## 2. *Uninstall* Wazuh 4.14.12

Seluruh komponen Wazuh 4.14 dihapus menggunakan *installation assistant* resmi.

```bash
cd /root
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
bash wazuh-install.sh -u
```

* **Komponen yang dihapus:** Wazuh manager, Wazuh indexer, Filebeat, dan Wazuh dashboard.

**Bukti:**

![Proses uninstall Wazuh 4.14.12](../Images/uninstall-4.14.png)

---

## 3. *Install* Wazuh 5.0.0

Instalasi Wazuh 5.0.0 *all-in-one* dilakukan pada direktori baru `/opt/wazuh-5`.

```bash
mkdir -p /opt/wazuh-5 && cd /opt/wazuh-5
curl -fsSO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh && bash ./wazuh-install-5.0.0.sh -a
```

* **Catatan *hardware*:** Muncul `WARNING` karena spesifikasi *host* berada di bawah rekomendasi minimum (8 GB RAM dan 4 CPU *cores*), tetapi instalasi tetap selesai normal untuk kebutuhan *lab*.
* ***Dashboard* URL:** `https://10.20.56.47:443`
* **Status *service*:** `wazuh-indexer`, `wazuh-manager`, dan `wazuh-dashboard` seluruhnya aktif.

---

## 4. *Import* Data ke Wazuh 5.0.0

Data hasil *export* diimpor ke instalasi Wazuh 5.0.0.

```bash
cd /root
./wazuh-migrate.sh import wazuh-export-wazuh-server-20261223-032903.tar.gz.gpg
```

* **Hasil *import*:**
  * *Users*: `done`
  * *Settings*: `done`
  * *Your rules*: `done (2, switched on; 1 of your 3 not migrated, see To do later)`
  * *Agents*: `done (1)`
  * *Dashboards*: `done (0)`
  * *Old alerts*: `done (602)`, dimuat ke *index pattern* `wazuh-findings-v5*-legacy-4x`
  * *Archives*: `not in the file`
* **Laporan detail:** `/root/wazuh-migrate/import/report.md`

**Bukti:**

![Hasil import data ke Wazuh 5.0.0](../Images/import-5.0.png)

---

## 5. *Upgrade Agent* ke Wazuh 5.0.0

*Port* komunikasi *agent* Wazuh 5.0 (`1517/TCP`) dibuka, lalu *upgrade agent* dijalankan dari jarak jauh.

```bash
sudo ufw allow 1517/tcp
sudo ./wazuh-migrate.sh import --upgrade-agents
```

* **Hasil:** `Agent upgrade finished: 1 of 1 agent(s) upgraded.` (*Agent* `001`, `Web-Linux-PTWOW`, berhasil naik ke `v5.0.0`).

**Bukti:**

![Hasil upgrade agent](../Images/upgrade-agent-cli.png)

---

## 6. Tindak Lanjut

Keluaran *import* mencantumkan pekerjaan berikut, selain *upgrade agent* pada bagian 5.

* Meninjau pendaftaran (*enrollment*) *agent* baru, karena Wazuh 4.14 mengizinkannya tanpa *password* (`report.md`, *item* 2).
* Menyiapkan 1 *rule* secara manual (`report.md`, *item* 3).
* Mengatur ulang 1 *setting* yang tidak ikut dimigrasikan, jika diperlukan (`report.md`, *item* 1).
* Memasang Wazuh *agent* pada *host* ini untuk memantaunya (panduan *"Monitoring the Wazuh manager host"*).
