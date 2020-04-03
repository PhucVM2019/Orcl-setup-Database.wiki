```sql
create procedure sptmarppackage_d(
    --Input
    papackid             in  number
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
        where   apackid = papackid;
    -----------------------------Khong ton tai ban ghi thi return
    if (vcheck=0) then
        preturncode:=-1;
        preturnMess:='NOT EXISTS';
        return;
    end if;
    -----------------------------Delete
    delete from tmarppackage
        where apackid=papackid;
    -----------------------------Delete thanh cong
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