# 1. Tạo schema 
**_Lưu ý, các quyền này chỉ được viết trên user nào có quyền ví dụ user System...._**

-Làm theo các bước sau
- B1: tạo
```sql
create user schema_name identified by schema_password
```
- B2: Cấp quyền đăng nhập vào scheama vừa tạo 
```sql
 grant create session to schema_name; 
```
- B3:  Cấp vùng nhớ cho Schema(tùy theo mục đích mà có thể cấp từ 100 - 200M): 
```sql
ALTER USER PHUCVMTEST quota 100M on users
```
 - B4: Gán quyền cho user
```sql
grant create procedure to noti with admin option

grant create any procedure to noti with admin option

grant alter any procedure to noti with admin option

grant drop any procedure to noti with admin option

grant execute any procedure to noti with admin option 

grant grant any object privileges to noti
 
grant grant any privileges to noti

grant create any table to noti with admin option

grant alter any table to noti with admin option

grant drop any table to noti with admin option

grant select any table to noti with admin option

grant update any table to noti with admin option

grant insert any table to noti with admin option

grant delete any table to noti with admin option

grant grant any object privileges to noti with admin option

grant grant any object privileges to phucvmtest with admin option

grant create tablespace to phucvmtest with admin option

grant alter tablespace to phucvmtest with admin option

grant drop tablespace to phucvmtest with admin option

grant create tablespace to phucvmtest with admin option

```
- B5: kiểm tra schema có những quyền nào
```sql
 select * from session_privs
```
===> sau 5 bước là có thể tạo bảng, tạo sp, function, view trong Schema vừa tạo
---
select colum table
```.sql
SELECT table_name, column_name, data_type, data_length
FROM USER_TAB_COLUMNS
WHERE table_name = 'TEN_BANG_VIET_HOA'
```
