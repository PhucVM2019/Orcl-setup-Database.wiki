```sql
PROCEDURE sptvdt_accountinfo
   (
      pAccCust in varchar2 default null,
      rs out pkg_fpts_global.ref_cursor
   )
    /*
     - CreatBy: DucKT
     - Description: Lấy tên khách hàng
     - Pages: Pages/Account/AdviceInvest_Add.aspx
   */
   as

BEGIN

    OPEN rs FOR
    SELECT  aname
    from ezopen.topen_dcustomerinfo
    where aaccstate = 2
    and acustaccount = pAccCust;

END;
```
### lấy thông tin tài khoản KH
```sql
PROCEDURE sptvdt_accountlisti_get
    (
            p_Account in varchar2,
             rs out PKG_FPTS_GLOBAL.ref_cursor
     )
as
/*
  HieuPT: lấy thông tin tài khoản KH
*/
begin
  open rs for
    select a.acustaccount,
        a.aname,
        case a.acostcenter
        when 1 then 'Hà Nội'
        when 2 then 'Hồ Chí Minh'
        when 3 then 'Đà Nẵng'
        end as acostcenter,
        a.asubcstcen
    from ezopen.topen_dcustomerinfo a
    where a.achecked = 1
        and a.aaccstate = 2  -- tk active
        and (instr(a.acustaccount,p_Account) > 0 or p_Account is null)
        and Rownum <= 10
    order by acustaccount;
end;
```