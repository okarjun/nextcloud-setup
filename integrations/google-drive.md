# 🔗 Google Drive Integration (via rclone)

⚠️ Official Google Drive app is deprecated → use rclone.

## 1. Install rclone
```bash
curl -fsSL https://rclone.org/install.sh | sudo bash
```

## 2. Configure
```bash
rclone config
# Create remote: gdrive1
# Storage: Google Drive
```

Test:
```bash
rclone ls gdrive1:
```

## 3. Mount
```bash
sudo mkdir -p /data/gdrive1
rclone mount gdrive1: /data/gdrive1 --vfs-cache-mode full --allow-other
```

## 4. Bind in Docker
```yaml
volumes:
  - /data/gdrive1:/mnt/gdrive1:ro
```

## 5. Add in Nextcloud
Settings → Admin → External Storages → Local → `/mnt/gdrive1`
