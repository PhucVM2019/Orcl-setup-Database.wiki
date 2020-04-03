sử dụng **rownum** và select lồng 
- trong đó **p_pageSize** = 10;  _//gán cứng là bằng 10 (mỗi lần lấy ra 10 bản ghi)_
- **p_pageNumber** được truyền lên bằng (1,2,3,4,5,...) sau mỗi lần user click
```sql
select areportid,title,datepub,rateavg,rateamount, r
         from
           (
            select areportid,title, datepub,rateavg,rateamount,rownum as r
            from
                (select
                    to_char(b.areportid,'DD-MON-YYYY HH24:MI:SS.FF9') areportid,
                    b.atitle title,
                    to_char(b.adatepub,'dd/mm/yyyy') datepub,
                    b.adatepub datepuborg,
                    NVL(b.arateavg,0) rateavg,
                    NVL(b.aratecnt,0) rateamount
                from  tvdt.ttvdt_dreportbrk d,tvdt.ttvdt_dreport b
                    where  b.areportid=d.areportid
                    and b.astatus=4
                )kk
            ) aa
        where aa.r < ((p_pageNumber * p_pageSize) + 1 )and aa.r >= (((p_pageNumber-1) * p_pageSize) + 1);
```