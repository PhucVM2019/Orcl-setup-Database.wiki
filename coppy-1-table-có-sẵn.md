```sql 
create table user-bk as select * from user;
 ```

Trong đó bảng user là bảng đã có, bảng user-Bk là bảng backup từ bảng user.
sau khi tạo như thế này thì vào đánh index cho bảng vì khi tạo bảng coppy thì ko có index hay khóa chính.
