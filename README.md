# Wazuh 4.14.12 → 5.0.0 *In-Place Migration Lab*

Dokumentasi *end-to-end* proses migrasi **Wazuh v4.14.12** ke **Wazuh v5.0.0** pada skema *deployment* ***all-in-one*** **(*existing host*)** menggunakan *tool* resmi `wazuh-migrate.sh`.

## *Migration Architecture*

![Migration Architecture](Images/arsitectur-migration.png)

## *Environment Summary*

| Komponen | Sebelum (`4.14.12`) | Sesudah (`5.0.0`) |
| :--- | :--- | :--- |
| ***Host* dan OS** | `wazuh-server` (Ubuntu 26.04.1 LTS) | `wazuh-server` (`10.20.56.47`, Ubuntu 26.04.1 LTS) |
| ***Deployment*** | *All-in-one* (Manager, Indexer, Filebeat, Dashboard) | *All-in-one* (Manager, Indexer, Dashboard) |
| ***Port Agent*** | `1514/TCP` (komunikasi), `1515/TCP` (*enrollment*) | `1517/TCP` (komunikasi dan *enrollment*) |
| ***Agent* `001` (`Web-Linux-PTWOW`)** | `10.20.56.30`, *agent* `v4.14.12` | `10.20.56.30`, *agent* `v5.0.0` (`active`) |
| ***Historical Alerts*** | *Alert indices* Wazuh 4.x | `wazuh-findings-v5*-legacy-4x` (`602` *alert*) |
| ***Custom Rules*** | `100100`, `100101`, `100102` | `100100` dan `100101` aktif, `100102` *setup* manual |

## *Repository Structure*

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

## *Migration Highlights*

* **Status:** Berhasil (*export*, *uninstall*, *reinstall*, *import*, dan *remote agent upgrade*).
* ***Users, Roles,* dan *Settings*:** Berhasil dimigrasikan ke Wazuh 5.0.0.
* ***Agents*:** `1 of 1 agent(s) upgraded`. `Web-Linux-PTWOW` (`001`) terhubung kembali dengan ID dan *key* lama, lalu naik ke `v5.0.0`.
* ***Historical Data*:** `602` *alert* lama dimuat ke *index pattern* `wazuh-findings-v5*-legacy-4x`.
* ***Custom Rules*:** `100100` dan `100101` dikonversi otomatis dan aktif. `100102` didokumentasikan untuk *setup* manual (`/root/wazuh-migrate/import/reports/recipes/rule-100102.md`).

## *Known Differences* dan *Follow-Up*

* ***Active Response*:** Tidak ikut termigrasi dari 4.14 dan perlu diatur ulang secara manual jika masih diperlukan.
* ***Enrollment Password*:** Wazuh 5.0.0 mewajibkan *enrollment password* (`/etc/wazuh-manager/authd.pass`) atau *one-time token* untuk *agent* baru.
* ***Manager Host Monitoring*:** Manager Wazuh 5.0.0 tidak lagi memantau *host*-nya sendiri (*agent* `000`) secara bawaan. Pasang *agent* terpisah jika pemantauan *host* manager dibutuhkan.

## *Quick Navigation*

* [Persiapan migrasi](03-migration-process/preparing.md)
* [Langkah migrasi](03-migration-process/step-by-step.md)
* [Laporan validasi](04-post-migration-verification/validation-report.md)
