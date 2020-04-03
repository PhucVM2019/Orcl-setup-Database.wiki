```sql
PROCEDURE prc_get_search
(
   p_lastName in varchar2,
   p_rs out SYS_REFCURSOR
)
is
BEGIN
   OPEN p_rs FOR
   select * from table ;
END;
```