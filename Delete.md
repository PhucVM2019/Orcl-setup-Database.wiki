### Xoá bản ghi đăng ký TVDT đang chờ phê duyệt
```sql
PROCEDURE sptvdt_adviceinvest_del
(
    p_atblid            in varchar2,  -- ID
    p_clientcode        in varchar2 , -- Số TK: 058C123456
    p_amethod           in varchar2,  -- Phương thức: NAV, GTGD, DAILY, WEEK, MONTH
    p_amount            in number ,   -- Số tiền
    p_returncode        out number,
    p_returnmess        out varchar2
)
    /*
    -- Creator: DucKT
    -- Description: Xoá bản ghi đăng ký TVDT đang chờ phê duyệt
    -- Page: eztvdt/Pages/Account/AdviceInvest_Add.aspx
    */
is
  v_check number(10);
  v_atblid timestamp(9);
  v_returnmess varchar2 (100);
  v_returncode  number(10);
begin

    v_atblid:=TO_TIMESTAMP(p_atblid,'DD-MON-YYYY HH24:MI:SS.FF9');
    begin
        select count(1) into v_check
        from ttvdt_dinvestinginfo a
        where a.aid = v_atblid;
    end;

    if(v_check =0 ) then
        v_returncode := -1;
        v_returnmess := 'Không có tài khoản nào đăng ký TVDT!';
        return;
    end if;

    -- treo: 1: treo, 2: nha ,3: thu khi duoc phe duyet, 4: thu cho TH dang ki online
    if (p_amethod = 'DAILY' or p_amethod = 'MONTH' or p_amethod = 'WEEK') then
        trd.sptrd_advisoryfee
            (
                 pclientcode=> p_clientcode,
                 ptvdtfeeID=> p_atblid,
                 pamount=> p_amount,
                 ptype=> 2,  -- 2: nha
                 perrcode=>v_returncode,
                 preturnmess=>v_returnmess
             );
          if (v_returncode = 0) then -- Nhả treo thành công
             -- Xóa bản ghi tại EzTVDT
             delete from TVDT.TTVDT_DINVESTINGINFO where aid = v_atblid ; --and astatus = 0;
             v_returncode := 1;
             v_returnmess := 'Xóa bản ghi thành công !';
          end if;
    else
        -- Xóa bản ghi tại EzTVDT
        delete from TVDT.TTVDT_DINVESTINGINFO where aid = v_atblid ;--and astatus = 0;
        v_returncode := 1;
        v_returnmess := 'Xóa bản ghi thành công !';

    end if;
    --------------------------------------

    p_returncode := v_returncode;
    p_returnmess := v_returnmess;

    -----------------------------Ngoai le

EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        p_returncode:=-1;
        p_returnmess:=sqlcode || ': ' || sqlerrm;


end ;
```