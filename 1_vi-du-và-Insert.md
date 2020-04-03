```sql
procedure sptmarppackage_i(
    --Input
    papackcde	        in  varchar2   --(20 CHAR),
    ,papackname	        in  varchar2   --(50 CHAR),
    ,papacktype         in  number     --(1)
    ,padayswithoutint   in  number     --(2)
    ,painterestrate     in  number     --(3,5)
    ,pastandardrate	    in  number     --(3,5)
    ,pawarnrate	        in  number     --(3,5)
    ,padealrate	        in  number     --(3,5)
    ,pafromdate	        in  date       --(7)
    ,patodate	        in  date       --(7)
    ,pastatus	        in  number     --(1),
    ,pacreateby	        in  varchar2   --(20 CHAR),
    ,pacreatedte	    in  date       --(7),
    --Return OUT
    ,preturncode        out number
    ,preturnMess        out varchar2
) as
begin
    -----------------------------Insert
    insert into tmarppackage(
            apackid
            ,apackcde
            ,apackname
            ,apacktype
            ,adayswithoutint
            ,ainterestrate
            ,astandardrate
            ,awarnrate
            ,adealrate
            ,afromdate
            ,atodate
            ,astatus
            ,acreateby
            ,acreatedte
            ,amodifiedby
            ,amodifieddte)
        values(
            sq_tmarppackage.nextval
            ,papackcde
            ,papackname
            ,papacktype
            ,padayswithoutint
            ,painterestrate
            ,pastandardrate
            ,pawarnrate
            ,padealrate
            ,pafromdate
            ,patodate
            ,pastatus
            ,pacreateby
            ,pacreatedte
            ,null
            ,null);
    -----------------------------Insert thanh cong
    preturncode:=sql%rowcount; --sql%rowcount<>0
    preturnMess:='SUCCESS';
    -----------------------------Ngoại lệ
exception
    when others then
        rollback;
        preturncode:=-1;
        preturnMess:=sqlcode || ': ' || sqlerrm;
end;
```