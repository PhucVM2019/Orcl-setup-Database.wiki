```sql
create table tbl_news(
    id raw(32) default SYS_GUID(), --id tu tang
    title NVARCHAR2(200),
    description NVARCHAR2(300),
    content NVARCHAR2(500),
    status number(1),
    creat_date date,
    creat_user NVARCHAR2(50)
)
```