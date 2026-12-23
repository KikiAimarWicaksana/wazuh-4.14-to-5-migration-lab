# Pre-Migration Backup Checklist (Wazuh 4.14)

Dokumen ini mencatat seluruh langkah pencadangan (*backup*) yang dilakukan sebelum migrasi dari **Wazuh 4.14** ke **Wazuh 5.0** pada skema deployment **all-in-one (existing host)**.

## Catatan Strategi Backup
- **VM Snapshot:** Dilewati (simulasi skenario server *bare-metal* / mengandalkan full backup file + Wazuh Indexer snapshot).
- **Backup Location:** `~/wazuh_files_backup/<YYYY-MM-DD_HH-MM-SS>/`
- **Snapshot Repository:** `/mnt/snapshots` (`wazuh-backup`)
- **Snapshot Name:** `<wazuh-YYYY.MM.DD-HH.MM>`

---

## 1. Preparing the Backup
- [x] Membuat direktori backup berbasis timestamp (`$bkp_folder`).
- [x] Menyimpan informasi OS, hostname, dan IP host ke `host-info.txt`.

## 2. Wazuh Server & Filebeat File Backup
- [x] Filebeat config & keystore (`/etc/filebeat/`, `/var/lib/filebeat/filebeat.keystore`).
- [x] Wazuh API configuration (`/var/ossec/api/configuration/`).
- [x] Client keys & SSL certificates (`/var/ossec/etc/client.keys`, `sslmanager*`).
- [x] Konfigurasi utama manager (`ossec.conf`, `internal_options.conf`, `local_internal_options.conf`).
- [x] Custom rules, decoders, CDB lists, dan shared agent groups (`rules/`, `decoders/`, `lists/`, `shared/`).
- [x] Queue, stats, dan multigroups (`agentless/`, `agents-timestamp`, `fts/`, `keystore/`, `rids/`, `stats/`, `var/multigroups/`).
- [ ] *Postfix (`/etc/postfix/`) — dilewati (tidak menggunakan email alert).*
- [ ] *Custom scripts (`active-response/bin/`, `integrations/`, `wodles/`) — dilewati (hanya menggunakan script bawaan `firewall-drop`).*

## 3. Wazuh Indexer & Dashboard Backup
- [x] Konfigurasi, sertifikat, dan keystore Wazuh Indexer (`/etc/wazuh-indexer/*`, `/usr/lib/sysctl.d/wazuh-indexer.conf`).
- [x] Export konfigurasi security aktif menggunakan `securityadmin.sh -backup` (`$bkp_folder/indexer-security`).
- [x] Konfigurasi, sertifikat, dan keystore Wazuh Dashboard (`/etc/wazuh-dashboard/*`, `wazuh.yml`).

## 4. Wazuh Indexer Data Snapshot & Manager DB/Logs
- [x] Membuat direktori `/mnt/snapshots` (`wazuh-indexer:wazuh-indexer`).
- [x] Menambahkan `path.repo: /mnt/snapshots` ke `/etc/wazuh-indexer/opensearch.yml` dan restart `wazuh-indexer`.
- [x] Mendaftarkan snapshot repository `wazuh-backup` (`{"acknowledged":true}`).
- [x] Menghentikan `wazuh-manager` dan menunggu 60 detik agar Filebeat selesai mengirim log terakhir.
- [x] Mengambil snapshot indeks (`*,-.opendistro_security`) dengan `include_global_state: true`.
- [x] Mem-backup database dan logs manager (`/var/ossec/queue/db/`, `/var/ossec/logs/`).
- [x] Menjalankan kembali `wazuh-manager`.
- [x] Menyalin isi `/mnt/snapshots/` ke `$bkp_folder`.

## 5. Verification
- [x] Status `wazuh-manager` kembali `active (running)`.
- [x] Status snapshot di API `_snapshot/wazuh-backup/<SNAPSHOT_NAME>` menunjukkan `"state": "SUCCESS"` dan `"failed": 0`.
- [x] Seluruh file backup terverifikasi di `$bkp_folder`.