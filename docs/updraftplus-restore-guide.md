# UpdraftPlus Restore & Import Guide — G.K. Almirah

This guide explains how to restore the **G.K. Almirah** website from the password-protected [`UpdraftPlus Backup.zip`](../UpdraftPlus%20Backup.zip) archive using the **UpdraftPlus** WordPress plugin.

---

## 1. Prerequisites

Before starting the restore process, make sure you have:

1. **A fresh WordPress installation** (PHP 8.2+ and MySQL 8.0 / MariaDB recommended, with `gd` or `imagick` and `OPcache` enabled on the server).
2. **Git with Git LFS** installed (if cloning the repository to download the ~1.05 GB backup archive) or direct download access from GitHub.
3. **The archive password** for `UpdraftPlus Backup.zip` (restricted to authorized stakeholders/reviewers).
4. **WordPress Admin access** (and optionally FTP/cPanel/SSH file access to `wp-content/updraft/` for faster upload of large backup parts).

---

## 2. Download & Extract the Protected Archive

Because `UpdraftPlus Backup.zip` is stored via **Git LFS** and encrypted with a password:

### Option A: Clone via Git LFS
```bash
git lfs install
git clone https://github.com/lovnishverma/gkalmirah.git
cd gkalmirah
git lfs pull
```

### Option B: Direct Download from GitHub
Open [`UpdraftPlus Backup.zip`](../UpdraftPlus%20Backup.zip) on GitHub and click **Download** (raw LFS object).

### Extract the Outer Archive
1. Extract `UpdraftPlus Backup.zip` locally using 7-Zip, WinRAR, or an archive utility that supports encrypted ZIP files.
2. Enter the **archive password** when prompted.
3. Inside the extracted folder, you will find the UpdraftPlus backup component files (`-db.gz`, `-plugins*.zip`, `-themes*.zip`, `-uploads*.zip`, `-mu-plugins.zip`, `-others.zip`).

> **Important:** Do **not** upload the outer `UpdraftPlus Backup.zip` directly into UpdraftPlus. You must extract it first so UpdraftPlus receives the individual `-db.gz` and component `.zip` files.

---

## 3. Install UpdraftPlus on the Target WordPress Site

1. Log in to the target site's WordPress Admin dashboard (`/wp-admin/`).
2. Go to **Plugins → Add New**.
3. Search for **UpdraftPlus** (*UpdraftPlus: WP Backup & Migration Plugin*).
4. Click **Install Now**, then **Activate**.

---

## 4. Upload the Extracted Backup Files

Go to **Settings → UpdraftPlus Backups → Backup / Restore**, scroll to **Existing backups**, and choose one of the two upload methods:

### Method A: Upload via WordPress Admin UI
1. Click **Upload backup files**.
2. Drag and drop (or select) all extracted UpdraftPlus files (`-db.gz`, `-plugins*.zip`, `-themes*.zip`, `-uploads*.zip`, `-mu-plugins.zip`, `-others.zip`).
3. Wait until all parts finish uploading and appear as a single backup entry under **Existing backups**.

### Method B: Upload via File Manager / FTP (Recommended for ~1 GB Archives)
Because the combined backup is ~1.05 GB across multiple upload chunks, uploading via FTP, SFTP, or hosting File Manager avoids PHP `upload_max_filesize` / `max_execution_time` limits:
1. Upload all extracted UpdraftPlus files directly into:
   ```text
   wp-content/updraft/
   ```
2. In WordPress Admin, open **Settings → UpdraftPlus Backups → Backup / Restore**.
3. Click **Rescan local folder for new backup sets**.
4. Confirm that the backup set appears under **Existing backups**.

---

## 5. Restore the Backup

1. Next to the detected backup set under **Existing backups**, click **Restore**.
2. Select all components to restore:
   - **Plugins**
   - **Themes**
   - **Uploads**
   - **Others** (and **Must-Use Plugins** if listed)
   - **Database**
3. Click **Next**.
4. *(If restoring onto a different domain or local environment such as `http://localhost/gkalmirah` instead of `https://gkalmirah.com/`):*
   - Check the **Search and replace site location in the database** option if prompted (UpdraftPlus Migrator add-on), **or** after restore run a database search-and-replace tool (e.g., WP-CLI `wp search-replace` or *Better Search Replace*) to update serialized site URLs safely.
5. Click **Restore** to begin the restoration and wait for the **Restore successful** confirmation without closing the browser tab.
6. When finished, click **Return to UpdraftPlus configuration** (and delete old backup directories inside UpdraftPlus if prompted to free disk space).

---

## 6. Post-Restore Configuration & Verification Checklist

After the restore completes:

1. **Log Back In:** Your WordPress Admin credentials will now match the restored database.
2. **Flush Permalinks:** Go to **Settings → Permalinks** and click **Save Changes** twice to ensure `/shop/`, `/track-order/`, `/room-visualizer/`, and WooCommerce endpoints route cleanly.
3. **Configure SMTP Constants in `wp-config.php`:**
   Ensure `GK_SMTP_HOST`, `GK_SMTP_PORT`, `GK_SMTP_SECURE`, `GK_SMTP_USER`, `GK_SMTP_PASS`, `GK_SMTP_FROM`, and `GK_SMTP_FROM_NAME` are defined in `wp-config.php` so WooCommerce order confirmations and automated PDF invoice emails dispatch properly.
4. **Verify PDF Invoice Settings:** Go to **WooCommerce → PDF Invoices** and confirm paper size (`A4`), shop logo/address/GSTIN, and email attachment triggers (`New order`, `Processing order`, `Completed order`, `Customer invoice`).
5. **Verify Payment Gateways:** Check **WooCommerce → Settings → Payments** to confirm Razorpay API keys (Test vs. Live mode) and Cash on Delivery settings match your target environment.
6. **Purge Caches:** Clear any LiteSpeed / server / browser cache and verify key routes:
   - `/` (Homepage)
   - `/shop/` (Product Catalogue)
   - `/track-order/` (Order Tracking Portal)
   - `/room-visualizer/` (AR Room Visualizer)
   - `/my-account/` (Orders & PDF Invoice Downloads)
