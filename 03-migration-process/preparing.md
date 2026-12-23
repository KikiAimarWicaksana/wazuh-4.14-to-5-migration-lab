# *Preparing for Migration* (Wazuh 4.14 → 5.0)

Dokumen ini mencatat tahap persiapan *host* sebelum menjalankan proses ekspor dan migrasi menggunakan `wazuh-migrate.sh` pada skema *deployment* ***all-in-one* (*existing host*)**.

## 1. *Requirements Check*

- [x] ***Wazuh Version*:** `v4.14.12` (memenuhi syarat migrasi Wazuh 4.14 → 5.0).
- [x] ***Operating System*:** Ubuntu 26.04.1 LTS (didukung oleh Wazuh 5.0).
- [x] **Python:** `Python 3.14.4` (memenuhi syarat minimal 3.8).
- [x] **GnuPG:** `gpg (GnuPG) 2.4.8` (tersedia untuk enkripsi file *export*).
- [x] ***Disk Space*:** `18G` tersedia dari `48G` (`61%` terpakai).
- [x] ***Permissions*:** Akses `root` aktif.
- [x] ***Installation Files*:** `wazuh-install-files.tar` ditemukan di `/home/wazuh-server/` dan disalin ke `/root/`.

## 2. *Download* dan *Verify Migration Tool*

```bash
cd /root
curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-migrate-5.0.0.sh
curl -sO https://packages.wazuh.com/production/5.x/checksums/wazuh/5.0.0/wazuh-migrate-5.0.0.sh.sha512

echo "$(cut -d' ' -f1 wazuh-migrate-5.0.0.sh.sha512)  wazuh-migrate-5.0.0.sh" | sha512sum -c -
```

Hasil verifikasi *checksum*:

```text
wazuh-migrate-5.0.0.sh: OK
```

## 3. *Rename*, *Permissions*, dan *Self-Test*

```bash
mv wazuh-migrate-5.0.0.sh wazuh-migrate.sh
chmod 700 wazuh-migrate.sh
./wazuh-migrate.sh --self-test
```

Hasil *self-test*: `self-test passed`

- *Payload* SHA-256 cocok dan berhasil di-*unpack* dengan `tar`.
- *Ruleset tool* `rmig-v1.3.1` (`1.3.1`) cocok.
- *Identity tool* terverifikasi.
- Seluruh skrip Bash dan Python (33 file) berhasil di-*parse*.

## 4. *Network Ports* dan *Encryption*

*Port* yang perlu dipastikan terbuka setelah *import*:

| *Port* | Kegunaan |
|---|---|
| `1514/TCP` | *Agent* 4.14 |
| `1515/TCP` | *Enrollment* 4.14 |
| `1517/TCP` | *Agent* 5.0 |
