# WordPress local voi Docker Compose

Bo nay dung 3 thanh phan:

- `db`: MariaDB luu du lieu WordPress
- `wordpress`: web WordPress chay o cong `8080`
- `phpmyadmin`: cong cu quan tri database, chi bat khi can

## 1. Dieu kien can

- Da cai Docker Desktop
- Docker Desktop dang chay
- Dang dung thu muc `F:\DoAn_WordPress`

## 2. File quan trong

- `docker-compose.yml`: dinh nghia cac container
- `.env`: bien moi truong cho cong, user, password
- `wp-content/`: theme, plugin, uploads, languages cua ban

Neu muon doi cong hoac mat khau, sua file `.env`.

Luu y: neu database da duoc tao truoc do, doi mat khau trong `.env` khong lam mat khau trong database thay doi theo. Muon ap dung mat khau moi, ban can reset volume bang `docker compose down -v` hoac doi password ben trong MariaDB.

## 3. Chay du an

Chay WordPress:

```powershell
docker compose up -d
```

Mo trinh duyet:

- WordPress: `http://localhost:8080`

Lan dau tien, WordPress se hien man hinh cai dat:

1. Chon ngon ngu
2. Dat ten website
3. Tao tai khoan admin
4. Dang nhap va bat dau dung

## 4. Mo phpMyAdmin khi can

```powershell
docker compose --profile tools up -d
```

Mo:

- phpMyAdmin: `http://localhost:8081`

Dang nhap bang:

- Server: `db`
- Username: `root`
- Password: gia tri `DB_ROOT_PASSWORD` trong `.env`

## 5. Lenh hay dung

Dung container:

```powershell
docker compose down
```

Xem log:

```powershell
docker compose logs -f
```

Khoi dong lai:

```powershell
docker compose restart
```

## 6. Reset lai database tu dau

Lenh nay se xoa toan bo du lieu database local:

```powershell
docker compose down -v
```

Sau do chay lai:

```powershell
docker compose up -d
```

## 7. Cach sua theme/plugin

Vi `wp-content` dang duoc mount tu may Windows vao container, ban co the:

- Sua theme trong `wp-content/themes`
- Them plugin vao `wp-content/plugins`
- Upload media va luu trong `wp-content/uploads`

Moi thay doi file se duoc container dung ngay.

## 8. Luong lam viec de hoc

Neu ban muon hieu cach lam, hay nho theo thu tu nay:

1. Tao database container
2. Tao WordPress container noi vao database
3. Map cong `8080:80` de mo web tren may
4. Mount `./wp-content` de code theme/plugin nam trong workspace
5. Chay `docker compose up -d`
6. Mo `http://localhost:8080` va cai dat WordPress

## 9. Neu bi loi

- `port is already allocated`: doi `WORDPRESS_PORT` hoac `PHPMYADMIN_PORT` trong `.env`
- WordPress khong noi duoc DB: kiem tra `DB_NAME`, `DB_USER`, `DB_PASSWORD`
- Docker khong chay: mo Docker Desktop truoc roi chay lai lenh
