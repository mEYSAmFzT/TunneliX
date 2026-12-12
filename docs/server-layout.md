# Server layout (file locations)

Everything lives in a tidy, predictable layout. You can also see this any time
from **Manage → File Locations** in the CLI.

| Path | What |
|------|------|
| `/root/TunneliX` | The release bundle and downloaded archives. |
| `/root/TunneliX/backups` | [Backup](backup-restore.md) `.tar.gz` files. |
| `/etc/tunnelix` | Tunnel configs (one `.toml` per tunnel) and runtime state. |
| `/usr/local/bin/tunnelix` | The binary itself. |
| `tunnelix-<name>.service` | A systemd unit per tunnel. |
| `tunnelix-monitor.service` | The [monitor service](monitor-service.md). |

The install directory is recorded in `/etc/tunnelix/install_path`, which is what
the uninstaller reads to know what to remove.

---

<div dir="rtl">

## خلاصهٔ فارسی

همه‌چیز در یک ساختار مرتب و قابل‌پیش‌بینی است. همین را هر وقت خواستی از
`Manage → File Locations` در CLI هم می‌بینی.

`‎/root/TunneliX` بستهٔ ریلیز و آرشیوهای دانلودشده ·
`‎/root/TunneliX/backups` فایل‌های [پشتیبان](backup-restore.md) ·
`‎/etc/tunnelix` کانفیگ تونل‌ها (برای هر تونل یک فایل `.toml`) و وضعیت اجرا ·
`‎/usr/local/bin/tunnelix` خودِ باینری ·
`tunnelix-<name>.service` یک یونیت systemd به‌ازای هر تونل ·
`tunnelix-monitor.service` [سرویس مانیتور](monitor-service.md).

مسیر نصب در `/etc/tunnelix/install_path` ثبت می‌شود و حذف‌کنندهٔ داخلی از روی
همان می‌فهمد چه چیزی را پاک کند.

</div>

---
[← Back to the docs index](README.md)

---

*Last verified against TunneliX v2.0.0.*
