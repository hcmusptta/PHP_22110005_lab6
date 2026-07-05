# Secure Clinic Appointment CRM - PHP Lab06 Final

Mini project PHP MVC cuối kỳ dựa trên Lab06 Final: secure form, authentication/session, PDO, Repository, Service layer, CRUD, search, pagination, safe sort, duplicate handling, 404/405/500, health JSON, logging và báo cáo minh chứng.

## Demo account

- Email: `admin@example.com`
- Password: `123456`

## Cách tạo database

Import lần lượt:

```bash
mysql -u root -p < database/schema.sql
mysql -u root -p < database/seed.sql
```

Nếu MySQL không có password thì bấm Enter khi được hỏi mật khẩu.

## Cấu hình database

Sửa file `config/database.php` nếu username/password khác mặc định.

## Chạy project

```bash
php -S localhost:8000 -t public
```

Mở trình duyệt Brave/Chrome:

- http://localhost:8000/
- http://localhost:8000/login
- http://localhost:8000/public-patients/create
- http://localhost:8000/health

## Route chính

| Method | URL | Ý nghĩa |
|---|---|---|
| GET | / | Trang giới thiệu hoặc dashboard |
| GET | /login | Form login |
| POST | /login | Xử lý login |
| POST | /logout | Logout sạch |
| GET | /dashboard | Dashboard yêu cầu đăng nhập |
| GET | /public-patients/create | Public form có honeypot/rate limit |
| POST | /public-patients | Submit public form theo PRG |
| GET | /patients | List/search/pagination/sort patients |
| GET | /patients/create | Form tạo patient |
| POST | /patients/store | Create patient |
| GET | /patients/edit?id=1 | Edit patient |
| POST | /patients/update | Update patient |
| POST | /patients/delete | Delete patient bằng POST |
| GET | /appointments | List/search/pagination/sort appointments |
| GET | /appointments/create | Form tạo appointment |
| POST | /appointments/store | Create appointment |
| GET | /appointments/edit?id=1 | Edit appointment |
| POST | /appointments/update | Update appointment |
| POST | /appointments/delete | Delete appointment bằng POST |
| GET | /health | JSON app/database status |

## Debug/Production

- `config/app.php` có `debug => false` để production không lộ SQLSTATE/path/stack trace.
- Lỗi kỹ thuật được ghi vào `storage/logs/app.log`.

## Git gợi ý

```bash
git init
git add .
git commit -m "setup secure clinic crm"
git commit -m "add database schema and seed"
git commit -m "add auth session flow"
git commit -m "add patient and appointment CRUD"
git commit -m "add tests screenshots and report"
```
