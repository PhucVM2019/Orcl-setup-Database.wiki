```sql
create procedure sptmarppackage_u(
    --Input
    papackid            in  number
    ,papackcde          in  varchar2   --(20 CHAR),
    ,papackname         in  varchar2   --(50 CHAR),
    ,papacktype         in  number     --(1)
    ,padayswithoutint   in  number     --(2)
    ,painterestrate     in  number     --(3,5)
    ,pastandardrate     in  number     --(3,5)
    ,pawarnrate         in  number     --(3,5)
    ,padealrate         in  number     --(3,5)
    ,pafromdate         in  date       --(7)
    ,patodate           in  date       --(7)
    ,pastatus           in  number     --(1),
    ,pamodifiedby       in  varchar2   --(20 CHAR),
    ,pamodifieddte      in  date       --(7),
    --Return OUT
    ,preturncode        out number
    ,preturnMess        out varchar2
) as
    vcheck number(10);
begin
    -----------------------------Check ton tai
    select count(1)
        into    vcheck
        from    tmarppackage
        where   apackid=papackid;
    -----------------------------Khong ton tai ban ghi thi return
    if (vcheck=0) then
        preturncode:=-1;
        preturnMess:='NOT EXISTS';
        return;
    end if;
    -----------------------------Update    
    update tmarppackage
        set
            apackcde=papackcde
            ,apackname=papackname
            ,apacktype=papacktype
            ,adayswithoutint=padayswithoutint
            ,ainterestrate=painterestrate
            ,astandardrate=pastandardrate
            ,awarnrate=pawarnrate
            ,adealrate=padealrate
            ,afromdate=pafromdate
            ,atodate=patodate
            ,astatus=pastatus
            ,amodifiedby=pamodifiedby
            ,amodifieddte=pamodifieddte
        where apackid=papackid;
    -----------------------------Update thanh cong
    preturncode:=sql%rowcount; --sql%rowcount<>0
    preturnMess:='SUCCESS';
    -----------------------------Ngoai le
exception
    when others then
        rollback;
        preturncode:=-1;
        preturnMess:=sqlcode || ': ' || sqlerrm;
end;
```