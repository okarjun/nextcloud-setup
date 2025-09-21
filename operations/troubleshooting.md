# 🛠️ Troubleshooting

## occ Commands
- List apps:
```bash
php occ app:list
```
- Enable app:
```bash
php occ app:enable <appname>
```

## Common Issues
- Nextcloud not loading → check logs:
```bash
docker logs nextcloud_app -f
```
- Database issues → ensure MYSQL_* env vars match in docker-compose.yml
- External storage missing → enable with:
```bash
php occ app:enable files_external
```
