### Setup & Instalasi 1-Klik (Docker)

Pastikan **core microservice** (`../docker.sh`) sudah berjalan, dan `DATABASES.WHATSAPP` serta `whatsapp` pada `INSTALLED_MODULE` sudah terkonfigurasi di `../microservice.docker.yaml`.

```bash
cd whatsapp
chmod +x docker.sh
./docker.sh
```

Script `docker.sh` akan otomatis:
1. Memvalidasi network `microservice_net` dan image `microservice-core:latest`.
2. Membuat `whatsapp/.env`, memvalidasi `DATABASES.WHATSAPP`, menjalankan [schema.sql](schema.sql), dan menyinkronkan `WHATSAPP_PG_DSN`.
3. Build dan menjalankan **3 container**:
   - `whatsapp-whatsmeow` (Go engine, port `3002`, alias `whatsapp-engine`)
   - `whatsapp-baileys` (Node.js engine, port host `3004`, alias `whatsapp-baileys`)
   - `worker-whatsapp` (Huey `--queue whatsapp`)

### Perintah Pengelolaan
| Perintah | Fungsi |
| :--- | :--- |
| `./docker.sh` | Instalasi 1-klik (awal) atau start container (`up`) |
| `./docker.sh status` | Cek status container `whatsmeow`, `baileys`, & `worker-whatsapp` |
| `./docker.sh logs [service]` | Lihat log secara live |
| `./docker.sh init-db` | Jalankan ulang validasi `DATABASES.WHATSAPP` & `schema.sql` |
| `./docker.sh up` / `down` / `restart` | Start, stop, atau restart modul whatsapp |
| `./docker.sh update` | Rebuild engine images & restart service |

---

## Dokumentasi & Akses API

- **Django Base URL:** `http://localhost:8008`
- **WhatsApp Swagger UI:** `http://localhost:3002/docs`
- **Raw OpenAPI Spec:** `http://localhost:3002/openapi.json`
- **WhatsApp Management REST API:** `http://localhost:8008/whatsapp/api/`

---

## Database DDL (Schema WhatsApp)

Berikut adalah query DDL PostgreSQL lengkap untuk skema dan tabel-tabel modul WhatsApp:

```sql
-- =============================================================================
-- DDL SCHEMA WHATSAPP (PostgreSQL)
-- Database yang ditunjuk oleh konfigurasi DATABASES.WHATSAPP di microservice.yaml
-- =============================================================================

CREATE SCHEMA IF NOT EXISTS "whatsapp";

-- -----------------------------------------------------------------------------
-- 1. Table: session
-- -----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS "whatsapp"."session" (
    "created" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "modified" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "is_removed" BOOLEAN NOT NULL DEFAULT FALSE,
    "read_only" BOOLEAN NOT NULL DEFAULT FALSE,
    "enable" BOOLEAN NOT NULL DEFAULT TRUE,
    "properties" JSONB NOT NULL DEFAULT '{}'::jsonb,
    "description" TEXT NULL,
    "session_id" VARCHAR(25) NOT NULL,
    "session_name" VARCHAR(255) NOT NULL,
    "data" JSONB NOT NULL DEFAULT '{}'::jsonb,
    "status" VARCHAR(100) NOT NULL DEFAULT 'STOPPED',
    "premised" BOOLEAN NOT NULL DEFAULT FALSE,
    "server" VARCHAR(255) NULL,
    CONSTRAINT "session_pkey" PRIMARY KEY ("session_id")
);

-- -----------------------------------------------------------------------------
-- 2. Table: template
-- -----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS "whatsapp"."template" (
    "created" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "modified" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "is_removed" BOOLEAN NOT NULL DEFAULT FALSE,
    "read_only" BOOLEAN NOT NULL DEFAULT FALSE,
    "enable" BOOLEAN NOT NULL DEFAULT TRUE,
    "properties" JSONB NOT NULL DEFAULT '{}'::jsonb,
    "description" TEXT NULL,
    "template_id" VARCHAR(100) NOT NULL,
    "template_name" VARCHAR(255) NOT NULL,
    "template" TEXT NOT NULL,
    "status" VARCHAR(100) NOT NULL DEFAULT 'ACTIVE',
    "session_id" VARCHAR(25) NULL,
    CONSTRAINT "template_pkey" PRIMARY KEY ("template_id"),
    CONSTRAINT "template_template_session_id_c9403ca1_uniq" UNIQUE ("template", "session_id"),
    CONSTRAINT "template_session_id_f41b1804_fk_session_session_id" 
        FOREIGN KEY ("session_id") REFERENCES "whatsapp"."session"("session_id") DEFERRABLE INITIALLY DEFERRED
);

-- -----------------------------------------------------------------------------
-- 3. Table: command
-- -----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS "whatsapp"."command" (
    "created" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "modified" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "is_removed" BOOLEAN NOT NULL DEFAULT FALSE,
    "read_only" BOOLEAN NOT NULL DEFAULT FALSE,
    "enable" BOOLEAN NOT NULL DEFAULT TRUE,
    "properties" JSONB NOT NULL DEFAULT '{}'::jsonb,
    "description" TEXT NULL,
    "command_id" VARCHAR(255) NOT NULL,
    "command_name" VARCHAR(255) NOT NULL,
    "command" VARCHAR(255) NOT NULL,
    "command_type" VARCHAR(50) NOT NULL DEFAULT 'TEXT',
    "process" TEXT[] NOT NULL DEFAULT '{}'::TEXT[],
    "required_parameter" VARCHAR(255)[] NULL,
    "check_parameter" BOOLEAN NOT NULL DEFAULT FALSE,
    "required_permission" BIGINT[] NULL,
    "check_permission" BOOLEAN NOT NULL DEFAULT FALSE,
    "is_finish" BOOLEAN NOT NULL DEFAULT TRUE,
    "status" VARCHAR(100) NOT NULL DEFAULT 'ACTIVE',
    "mirror_id" VARCHAR(255) NULL,
    "session_id" VARCHAR(25) NULL,
    CONSTRAINT "command_pkey" PRIMARY KEY ("command_id"),
    CONSTRAINT "command_command_session_id_d74acc50_uniq" UNIQUE ("command", "session_id"),
    CONSTRAINT "command_mirror_id_91efbbe1_fk_command_command_id" 
        FOREIGN KEY ("mirror_id") REFERENCES "whatsapp"."command"("command_id") DEFERRABLE INITIALLY DEFERRED,
    CONSTRAINT "command_session_id_e2cdb3a8_fk_session_session_id" 
        FOREIGN KEY ("session_id") REFERENCES "whatsapp"."session"("session_id") DEFERRABLE INITIALLY DEFERRED
);

-- -----------------------------------------------------------------------------
-- 4. Table: command_active
-- -----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS "whatsapp"."command_active" (
    "created" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "modified" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "is_removed" BOOLEAN NOT NULL DEFAULT FALSE,
    "read_only" BOOLEAN NOT NULL DEFAULT FALSE,
    "enable" BOOLEAN NOT NULL DEFAULT TRUE,
    "properties" JSONB NOT NULL DEFAULT '{}'::jsonb,
    "description" TEXT NULL,
    "id" VARCHAR(25) NOT NULL,
    "parameter" JSONB NOT NULL DEFAULT '{}'::jsonb,
    "command_by" VARCHAR(50) NOT NULL,
    "command_date" TIMESTAMPTZ NULL DEFAULT NOW(),
    "command_id" VARCHAR(255) NOT NULL,
    "previous_command_id" VARCHAR(255) NULL,
    CONSTRAINT "command_active_pkey" PRIMARY KEY ("id"),
    CONSTRAINT "command_active_command_id_command_by_77c2a9f8_uniq" UNIQUE ("command_id", "command_by"),
    CONSTRAINT "command_active_command_id_0e498e55_fk_command_command_id" 
        FOREIGN KEY ("command_id") REFERENCES "whatsapp"."command"("command_id") DEFERRABLE INITIALLY DEFERRED,
    CONSTRAINT "command_active_previous_command_id_a76d6402_fk_command_c" 
        FOREIGN KEY ("previous_command_id") REFERENCES "whatsapp"."command"("command_id") DEFERRABLE INITIALLY DEFERRED
);

-- -----------------------------------------------------------------------------
-- 5. Table: inbox
-- -----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS "whatsapp"."inbox" (
    "created" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "modified" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "is_removed" BOOLEAN NOT NULL DEFAULT FALSE,
    "read_only" BOOLEAN NOT NULL DEFAULT FALSE,
    "enable" BOOLEAN NOT NULL DEFAULT TRUE,
    "properties" JSONB NOT NULL DEFAULT '{}'::jsonb,
    "description" TEXT NULL,
    "inbox_id" VARCHAR(100) NOT NULL,
    "message" TEXT NULL,
    "message_type" VARCHAR(50) NOT NULL DEFAULT 'text',
    "inbox_by" VARCHAR(100) NOT NULL,
    "inbox_date" TIMESTAMPTZ NULL DEFAULT NOW(),
    "is_processed" BOOLEAN NOT NULL DEFAULT FALSE,
    "data" JSONB NOT NULL DEFAULT '{}'::jsonb,
    "status" VARCHAR(100) NOT NULL DEFAULT 'RECEIVED',
    "session_id" VARCHAR(25) NULL,
    CONSTRAINT "inbox_pkey" PRIMARY KEY ("inbox_id"),
    CONSTRAINT "inbox_session_id_dac84edb_fk_session_session_id" 
        FOREIGN KEY ("session_id") REFERENCES "whatsapp"."session"("session_id") DEFERRABLE INITIALLY DEFERRED
);

-- -----------------------------------------------------------------------------
-- 6. Table: outbox
-- -----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS "whatsapp"."outbox" (
    "created" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "modified" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "is_removed" BOOLEAN NOT NULL DEFAULT FALSE,
    "read_only" BOOLEAN NOT NULL DEFAULT FALSE,
    "enable" BOOLEAN NOT NULL DEFAULT TRUE,
    "properties" JSONB NOT NULL DEFAULT '{}'::jsonb,
    "description" TEXT NULL,
    "outbox_id" VARCHAR(100) NOT NULL,
    "sent_id" VARCHAR(100) NOT NULL,
    "message" TEXT NULL,
    "message_type" VARCHAR(50) NOT NULL DEFAULT 'text',
    "outbox_for" VARCHAR(100) NOT NULL,
    "prepare_date" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "retry" INTEGER NOT NULL DEFAULT 0,
    "scheduled" BOOLEAN NOT NULL DEFAULT FALSE,
    "scheduled_date" TIMESTAMPTZ NULL,
    "is_interactive" BOOLEAN NOT NULL DEFAULT FALSE,
    "is_answered" BOOLEAN NOT NULL DEFAULT FALSE,
    "answered_date" TIMESTAMPTZ NULL,
    "data" JSONB NOT NULL DEFAULT '{}'::jsonb,
    "status" VARCHAR(100) NOT NULL DEFAULT 'QUEUED',
    "session_id" VARCHAR(25) NULL,
    "template_id" VARCHAR(100) NULL,
    CONSTRAINT "outbox_pkey" PRIMARY KEY ("outbox_id"),
    CONSTRAINT "outbox_session_id_57a00989_fk_session_session_id" 
        FOREIGN KEY ("session_id") REFERENCES "whatsapp"."session"("session_id") DEFERRABLE INITIALLY DEFERRED,
    CONSTRAINT "outbox_template_id_c5914d7e_fk_template_template_id" 
        FOREIGN KEY ("template_id") REFERENCES "whatsapp"."template"("template_id") DEFERRABLE INITIALLY DEFERRED
);

-- -----------------------------------------------------------------------------
-- 7. Table: sent
-- -----------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS "whatsapp"."sent" (
    "created" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "modified" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "is_removed" BOOLEAN NOT NULL DEFAULT FALSE,
    "read_only" BOOLEAN NOT NULL DEFAULT FALSE,
    "enable" BOOLEAN NOT NULL DEFAULT TRUE,
    "properties" JSONB NOT NULL DEFAULT '{}'::jsonb,
    "description" TEXT NULL,
    "sent_id" VARCHAR(100) NOT NULL,
    "message" TEXT NULL,
    "message_type" VARCHAR(50) NOT NULL DEFAULT 'text',
    "sent_for" VARCHAR(100) NOT NULL,
    "sent_date" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "prepare_date" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "retry" INTEGER NOT NULL DEFAULT 0,
    "scheduled" BOOLEAN NOT NULL DEFAULT FALSE,
    "scheduled_date" TIMESTAMPTZ NULL,
    "is_interactive" BOOLEAN NOT NULL DEFAULT FALSE,
    "is_answered" BOOLEAN NOT NULL DEFAULT FALSE,
    "answered_date" TIMESTAMPTZ NULL,
    "data" JSONB NOT NULL DEFAULT '{}'::jsonb,
    "status" VARCHAR(100) NOT NULL DEFAULT 'SENT',
    "session_id" VARCHAR(25) NULL,
    "template_id" VARCHAR(100) NULL,
    CONSTRAINT "sent_pkey" PRIMARY KEY ("sent_id"),
    CONSTRAINT "sent_session_id_7560a0b1_fk_session_session_id" 
        FOREIGN KEY ("session_id") REFERENCES "whatsapp"."session"("session_id") DEFERRABLE INITIALLY DEFERRED,
    CONSTRAINT "sent_template_id_0211a79e_fk_template_template_id" 
        FOREIGN KEY ("template_id") REFERENCES "whatsapp"."template"("template_id") DEFERRABLE INITIALLY DEFERRED
);

-- -----------------------------------------------------------------------------
-- 8. Table: datasource (Schema Core - Koneksi Database Dinamis)
-- -----------------------------------------------------------------------------
CREATE SCHEMA IF NOT EXISTS "core";
CREATE SCHEMA IF NOT EXISTS "history";

CREATE TABLE IF NOT EXISTS "core"."datasource" (
    "created" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "modified" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "is_removed" BOOLEAN NOT NULL DEFAULT FALSE,
    "read_only" BOOLEAN NOT NULL DEFAULT FALSE,
    "enable" BOOLEAN NOT NULL DEFAULT TRUE,
    "properties" JSONB NOT NULL DEFAULT '{}'::jsonb,
    "description" TEXT NULL,
    "datasource_id" VARCHAR(25) NOT NULL,
    "datasource_name" VARCHAR(255) NOT NULL,
    "engine" VARCHAR(255) NULL,
    "database" VARCHAR(255) NOT NULL,
    "user" VARCHAR(255) NULL,
    "password" BYTEA NULL,
    "host" VARCHAR(255) NULL,
    "port" INTEGER NULL,
    "url" TEXT NULL,
    "status" VARCHAR(100) NOT NULL DEFAULT 'draft',
    CONSTRAINT "datasource_pkey" PRIMARY KEY ("datasource_id"),
    CONSTRAINT "datasource_datasource_name_uniq" UNIQUE ("datasource_name")
);

-- -----------------------------------------------------------------------------
-- Indexes
-- -----------------------------------------------------------------------------
CREATE INDEX IF NOT EXISTS "inbox_session_id_dac84edb" ON "whatsapp"."inbox" ("session_id");
CREATE INDEX IF NOT EXISTS "outbox_session_id_57a00989" ON "whatsapp"."outbox" ("session_id");
CREATE INDEX IF NOT EXISTS "outbox_template_id_c5914d7e" ON "whatsapp"."outbox" ("template_id");
CREATE INDEX IF NOT EXISTS "sent_session_id_7560a0b1" ON "whatsapp"."sent" ("session_id");
CREATE INDEX IF NOT EXISTS "sent_template_id_0211a79e" ON "whatsapp"."sent" ("template_id");
CREATE INDEX IF NOT EXISTS "command_session_id_e2cdb3a8" ON "whatsapp"."command" ("session_id");
CREATE INDEX IF NOT EXISTS "command_mirror_id_91efbbe1" ON "whatsapp"."command" ("mirror_id");
CREATE INDEX IF NOT EXISTS "command_active_command_id_0e498e55" ON "whatsapp"."command_active" ("command_id");
CREATE INDEX IF NOT EXISTS "command_active_previous_command_id_a76d6402" ON "whatsapp"."command_active" ("previous_command_id");
CREATE INDEX IF NOT EXISTS "template_session_id_f41b1804" ON "whatsapp"."template" ("session_id");
```

## Dummy Data via Django REST Framework API

Semua data contoh (`Session`, `Template`, `Command`, `Outbox`, dan `Datasource`) dapat dibuat langsung melalui endpoint **Django REST Framework** (tanpa raw SQL query).

* **Base URL:** `http://localhost:8008`
* **Content-Type:** `application/json`

### 1. Dummy Session (`POST /whatsapp/api/session/`)
```json
{
  "session_id": "default",
  "session_name": "Bot Utama WhatsApp",
  "server": "whatsapp-engine",
  "enable": true,
  "properties": {},
  "data": {}
}
```

### 2. Dummy Template (`POST /whatsapp/api/template/`)
```json
{
  "template_id": "TPL_WELCOME",
  "template_name": "Template Sambutan",
  "template": "Halo {{nama}}, terima kasih telah menghubungi layanan kami. Ketik *menu* untuk melihat opsi.",
  "session_id": "default",
  "enable": true
}
```

```json
{
  "template_id": "TPL_NOTIFIKASI",
  "template_name": "Template Notifikasi Transaksi",
  "template": "Pemberitahuan: Transaksi dengan ID {{transaksi_id}} berhasil diproses.",
  "session_id": "default",
  "enable": true
}
```

### 3. Dummy Command: Single-Turn (`POST /whatsapp/api/command/`)

#### 3.1. Single Command: Tipe `txt`
```json
{
  "command_id": "CMD_HALO",
  "command_name": "Command Halo",
  "command": "halo",
  "command_type": "txt",
  "process": [
    "Halo! Selamat datang di Layanan Pelanggan. Ada yang bisa kami bantu? Ketik *menu* untuk informasi lebih lanjut."
  ],
  "check_parameter": false,
  "check_permission": false,
  "is_finish": true,
  "session_id": "default"
}
```

```json
{
  "command_id": "CMD_BANTUAN",
  "command_name": "Command Bantuan",
  "command": "bantuan",
  "command_type": "txt",
  "process": [
    "Berikut adalah perintah yang dapat Anda gunakan:\n- *menu* : Melihat daftar layanan interaktif\n- *halo* : Sapaan bot\n- *info* : Memeriksa performa server bot\n- *ping* : Mengecek status bot\n- *rvo* / *buka* : Membuka media sekali lihat (reply pesan view-once)"
  ],
  "check_parameter": false,
  "check_permission": false,
  "is_finish": true,
  "session_id": "default"
}
```

#### 3.2. Single Command: Tipe `py` (Read View Once & Alias `mirror`)
```json
{
  "command_id": "CMD_RVO",
  "command_name": "Buka Pesan Sekali Lihat (View Once)",
  "command": "rvo",
  "command_type": "py",
  "process": [
    "from whatsapp.tasks.inbox import _handle_rvo_command\n_handle_rvo_command(inbox)"
  ],
  "check_parameter": false,
  "check_permission": false,
  "is_finish": true,
  "session_id": null
}
```

Alias menggunakan field `mirror` yang merujuk ke `command_id` utama (`CMD_RVO`):
```json
{
  "command_id": "CMD_RVO_BUKA",
  "command_name": "Alias: Buka Pesan",
  "command": "buka",
  "command_type": "py",
  "mirror": "CMD_RVO",
  "check_parameter": false,
  "check_permission": false,
  "is_finish": true,
  "session_id": null
}
```

```json
{
  "command_id": "CMD_RVO_LIHAT",
  "command_name": "Alias: Lihat Pesan",
  "command": "lihat",
  "command_type": "py",
  "mirror": "CMD_RVO",
  "check_parameter": false,
  "check_permission": false,
  "is_finish": true,
  "session_id": null
}
```

### 4. Dummy Command: Multi-Turn (`POST /whatsapp/api/command/`)
User mengetik `menu` (`is_finish: false`) -> bot menyimpan `CommandActive` -> user membalas `1`, `2`, atau `3`:

```json
{
  "command_id": "CMD_MENU_UTAMA",
  "command_name": "Menu Utama Layanan",
  "command": "menu",
  "command_type": "txt",
  "process": [
    "Silakan pilih menu layanan kami:\n1. Layanan Informasi Akun\n2. Cek Status Pesanan\n3. Hubungi Customer Service\n\nKetik angka *1*, *2*, atau *3* untuk melanjutkan."
  ],
  "check_parameter": false,
  "check_permission": false,
  "is_finish": false,
  "session_id": "default"
}
```

```json
{
  "command_id": "CMD_MENU_1",
  "command_name": "Menu 1: Informasi Akun",
  "command": "menu/1",
  "command_type": "txt",
  "process": [
    "📌 *Layanan Informasi Akun*\nUntuk mengakses akun Anda, silakan kunjungi portal kami di https://example.com/akun"
  ],
  "check_parameter": false,
  "check_permission": false,
  "is_finish": true,
  "session_id": "default"
}
```

```json
{
  "command_id": "CMD_MENU_2",
  "command_name": "Menu 2: Status Pesanan",
  "command": "menu/2",
  "command_type": "txt",
  "process": [
    "📦 *Status Pesanan*\nPesanan Anda saat ini sedang dikemas oleh tim gudang. Terima kasih atas kesabaran Anda!"
  ],
  "check_parameter": false,
  "check_permission": false,
  "is_finish": true,
  "session_id": "default"
}
```

```json
{
  "command_id": "CMD_MENU_3",
  "command_name": "Menu 3: Customer Service",
  "command": "menu/3",
  "command_type": "txt",
  "process": [
    "👨‍💼 *Customer Service*\nMohon tunggu sejenak, petugas kami akan segera membalas pesan Anda."
  ],
  "check_parameter": false,
  "check_permission": false,
  "is_finish": true,
  "session_id": "default"
}
```

### 5. Dummy Outbox (`POST /whatsapp/api/outbox/`)
```json
{
  "outbox_id": "OUTBOX_DUMMY_001",
  "session_id": "default",
  "outbox_for": "6281234567890",
  "message": "Halo! Ini adalah contoh pesan outbox WhatsApp.",
  "message_type": "conversation"
}
```

### 6. Dummy Datasource (`POST /core/api/datasource/`)
Password teks biasa (`plain text`) otomatis dienkripsi dengan AES-GCM (`EncryptedCharField`) oleh server:
```json
{
  "datasource_id": "HRMS.TRIAL",
  "datasource_name": "HRMS.TRIAL",
  "engine": "django.db.backends.postgresql",
  "database": "HRMS.SNI.OKT",
  "user": "postgres",
  "password": "your_password",
  "host": "192.168.123.87",
  "port": 5432,
  "enable": true
}
```

### 7. Dummy Command: Tipe `py` dengan Datasource (`POST /whatsapp/api/command/`)
```json
{
  "command_id": "CMD_TEST_DS",
  "command_name": "Test Koneksi Datasource HRMS.TRIAL",
  "command": "testds",
  "command_type": "py",
  "process": [
    "import logging\nfrom core.models import Datasource\nfrom core.utils import database\nfrom whatsapp.models import Outbox\n\nlogger = logging.getLogger(__name__)\n\ntry:\n    ds = Datasource.objects.get(datasource_id='HRMS.TRIAL')\n    res = database.fetchone(ds.connection(), 'SELECT 1 as test, current_database() as db, now() as db_time')\n    reply = (\n        '✅ *Koneksi Datasource Berhasil!*\\n\\n'\n        f'• ID: *{ds.datasource_id}*\\n'\n        f'• Host: `{ds.host}:{ds.port}`\\n'\n        f'• Database: *{res.db}*\\n'\n        f'• Query Result (SELECT 1): `{res.test}`\\n'\n        f'• DB Timestamp: `{res.db_time}`'\n    )\nexcept Exception as e:\n    logger.error(f'Error datasource: {e}', exc_info=True)\n    reply = f'❌ *Koneksi Datasource Gagal:*\\n{e}'\n\nOutbox.objects.using('WHATSAPP').create(\n    message=reply,\n    message_type='conversation',\n    outbox_for=inbox.inbox_by,\n    session_id=inbox.session_id,\n    properties=dict(command=command_active.command.pk, inbox=inbox.inbox_id),\n    data=dict(reply_to=inbox.inbox_id, quoted=inbox.data),\n)"
  ],
  "check_parameter": false,
  "check_permission": false,
  "is_finish": true,
  "session_id": null
}
```
---

## Panduan Pengujian API WhatsApp (Outbox & Fitur Lengkap)

Semua pengujian pengiriman pesan keluar dapat dilakukan melalui endpoint Django REST API (diproses secara aman melalui antrean Worker Huey):
* **Endpoint:** `POST http://localhost:8008/whatsapp/api/outbox/`
* **Content-Type:** `application/json`

> [!NOTE]
> * Ganti `session_id`: `"6285XXXXXXXXX"` dengan ID sesi bot pengirim Anda.
> * Ganti `outbox_for`: `"6281XXXXXXXXX@s.whatsapp.net"` dengan nomor WhatsApp penerima (mendukung format `6281XXXXXXXXX@s.whatsapp.net`, nomor biasa `6281XXXXXXXXX`, maupun ID grup `...@g.us`).

---

### 1. Kirim Pesan Teks Biasa (`conversation`)
```json
{
  "message": "Halo, ini adalah contoh pesan teks biasa dari bot WhatsApp.",
  "message_type": "conversation",
  "outbox_for": "6281XXXXXXXXX@s.whatsapp.net",
  "session_id": "6285XXXXXXXXX",
  "data": {},
  "properties": {}
}
```

---

### 2. Kirim Gambar (`image`)
Mendukung URL gambar publik (HTTP/HTTPS) atau Base64 Data URI secara langsung:

**A. Menggunakan URL Gambar Publik:**
```json
{
  "message": "Berikut adalah contoh foto pemandangan.",
  "message_type": "image",
  "outbox_for": "6281XXXXXXXXX@s.whatsapp.net",
  "session_id": "6285XXXXXXXXX",
  "data": {
    "url": "https://picsum.photos/500/300.jpg"
  },
  "properties": {}
}
```

**B. Menggunakan Base64 Data URI (Tanpa Perlu Hosting Luar):**
```json
{
  "message": "Foto dikirim langsung dari string Base64.",
  "message_type": "image",
  "outbox_for": "6281XXXXXXXXX@s.whatsapp.net",
  "session_id": "6285XXXXXXXXX",
  "data": {
    "url": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAUAAAAFCAYAAACNbyblAAAAHElEQVQI12P4//8/w38GIAXDIBKE0DHxgljNBAAO9TXL0Y4OHwAAAABJRU5ErkJggg=="
  },
  "properties": {}
}
```

---

### 3. Kirim File / Dokumen (`file` atau `document`)
Mendukung pengiriman file PDF, Excel (`.xlsx`), Word (`.docx`), ZIP, dll:
```json
{
  "message": "Berikut terlampir dokumen laporan bulanan.",
  "message_type": "file",
  "outbox_for": "6281XXXXXXXXX@s.whatsapp.net",
  "session_id": "6285XXXXXXXXX",
  "data": {
    "url": "https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf",
    "filename": "Laporan_Bulanan.pdf"
  },
  "properties": {}
}
```
* **`data.filename`**: Nama file yang akan tampil di aplikasi WhatsApp penerima.
* **`data.url`**: Tautan langsung dokumen yang dapat diunduh.

---

### 4. Kirim Balasan / Quote Pesan Tertentu (`reply_to`)
Mengutip pesan WhatsApp sebelumnya (berfungsi untuk pesan teks, gambar, maupun dokumen):
```json
{
  "message": "Ini adalah jawaban balasan untuk pesan Anda sebelumnya.",
  "message_type": "conversation",
  "outbox_for": "6281XXXXXXXXX@s.whatsapp.net",
  "session_id": "6285XXXXXXXXX",
  "data": {},
  "properties": {
    "reply_to": "3EB0B1E9D3241E949EE339"
  }
}
```
* **`reply_to`**: ID pesan WhatsApp yang ingin dibalas/dikutip.

---

### 5. Simulasi Mengetik Human-Like (`simulateTyping` & `typingDelay`)
Menampilkan status **"sedang mengetik..." (composing)** di WhatsApp penerima selama durasi tertentu sebelum pesan dikirim agar bot terlihat alami:
```json
{
  "message": "Pesan ini dikirim setelah status mengetik selama 2 detik.",
  "message_type": "conversation",
  "outbox_for": "6281XXXXXXXXX@s.whatsapp.net",
  "session_id": "6285XXXXXXXXX",
  "data": {},
  "properties": {
    "simulateTyping": true,
    "typingDelay": 2000
  }
}
```
* **`simulateTyping`**: Set `true` untuk mengaktifkan status typing.
* **`typingDelay`**: Durasi simulasi mengetik dalam milidetik (misal `2000` = 2 detik).

---

### 6. Pesan Terjadwal (`scheduled` & `scheduled_date`)
Pesan akan disimpan di antrean dan dikirim secara otomatis oleh worker Huey saat waktu jadwal tiba:
```json
{
  "message": "Pengingat jadwal pertemuan jam 15.00 WIB.",
  "message_type": "conversation",
  "outbox_for": "6281XXXXXXXXX@s.whatsapp.net",
  "session_id": "6285XXXXXXXXX",
  "scheduled": true,
  "scheduled_date": "2026-11-26T15:00:00+07:00",
  "data": {},
  "properties": {}
}
```
* **`scheduled`**: Set `true`.
* **`scheduled_date`**: Waktu pengiriman dalam format ISO 8601 (`YYYY-MM-DDTHH:MM:SSZ` atau dengan timezone `+07:00`).

---

### 7. Kirim Menggunakan Template Dinamis (`template_id` + `data`)
Menggunakan template Django yang telah didaftarkan di tabel `whatsapp.template`. Teks pesan akan di-render secara otomatis dari parameter objek `data` tanpa perlu menulis teks manual di kolom `message`:
```json
{
  "template_id": "TPL_SLIP_GAJI",
  "message_type": "conversation",
  "outbox_for": "6281XXXXXXXXX@s.whatsapp.net",
  "session_id": "6285XXXXXXXXX",
  "data": {
    "nama": "Budi Santoso",
    "periode": "November 2026",
    "gaji_pokok": "5.000.000",
    "tunjangan": "1.500.000",
    "total": "6.500.000"
  },
  "properties": {}
}
```

---

### 8. Perintah Interaktif Masuk (Incoming Commands via Chat WA)
Selain mengirim pesan keluar (Outbox), bot juga dapat merespon perintah interaktif saat dikirim langsung ke nomor bot atau ke dalam grup:
1. **`ping`**: Menguji apakah bot aktif dan merespon dengan cepat.


---

## Troubleshooting WhatsApp Module

1. **Error `pq: password authentication failed for user "postgres" (28P01)`**
   - Pastikan password pada `WHATSAPP_PG_DSN` di `whatsapp/.env` sama dengan `POSTGRES_PASSWORD` yang aktif di volume `postgres_data`.

2. **Error `KeyError: 'whatsapp'` di `microservice-worker-whatsapp`**
   - Image `microservice-core:latest` ter-build sebelum folder `whatsapp/` ada/diperbarui.
   - Rebuild dari folder **root**: `./docker.sh update`, lalu di folder `whatsapp/` jalankan `./docker.sh down && ./docker.sh up`.

3. **Pesan `ping` masuk tapi bot tidak membalas**
   - **Tes dari nomor sendiri (`IsFromMe`)**: `whatsmeow` mengabaikan pesan dari akun sendiri; lakukan tes dari nomor WhatsApp lain.
   - **Sesi belum terdaftar di `whatsapp.session`**: Jika pairing dilakukan langsung di `whatsmeow`, daftarkan `session_id` tersebut ke `whatsapp.session` (via `POST /whatsapp/api/session/` atau SQL) agar insert ke `whatsapp.inbox` / `whatsapp.outbox` tidak gagal Foreign Key.
   - **Outbox error `127.0.0.1:3002 Connection refused`**: Pastikan `whatsapp/models/outbox.py` membaca `settings.HOST` (`whatsapp-engine`), lalu rebuild `microservice-core:latest` dari root (`./docker.sh update`) dan recreate `worker-whatsapp`.
