### Hủy dịch vụ tư vấn đầu tư
```sql
PROCEDURE sptvdt_adviceinvest_cancel
   (
        p_atblid            in varchar2, -- ID
        p_acancelbyuser     in varchar2, -- Người hủy
        p_aclientcode       in varchar2, -- STK
        p_apackfeecode      in varchar2, -- Mã phí TVĐT
        p_abrokerid         in varchar2, -- BrokerCDE
        p_astatus           in varchar2, -- PHONE/FLOOR
        p_acomment          in varchar2 default null,

        p_returncode        out number,
        p_returnmess        out varchar2
    )
      /*
     - CreatBy: DucKT
     - Description: Hủy dịch vụ tư vấn đầu tư
     - Pages: Pages/Account/AdviceInvest_Cancel.aspx
   */
as
  v_check number(10);
  v_returncode  number(10);
  v_returnmess varchar2 (100);
  v_astatus number(10);
  v_atblid timestamp(9);

BEGIN
   v_atblid:=TO_TIMESTAMP(p_atblid,'DD-MON-YYYY HH24:MI:SS.FF9');
    begin
        select count(1) into v_check
        from ttvdt_dinvestinginfo a
        where a.aid = v_atblid;
    end;

    if(v_check =0 ) then
        p_returncode := -1;
        p_returnmess := 'Không có tài khoản nào đăng ký TVDT!';
        return;
    end if;
    begin
        select a.astatus into v_astatus
        from ttvdt_dinvestinginfo a
        where  a.aid = v_atblid;
    end;

    -- Hủy dịch vụ tại EzFee
    fee.spfee_feecomm_reject
    (
         p_aclientcode=> p_aclientcode,
         p_apackfeecode=> p_apackfeecode,
         p_brokerid=> p_abrokerid,
         p_cancelby=> p_acancelbyuser,
         p_phonefloor=> p_astatus, -- PHONE/FLOOR
         p_status => v_astatus,  -- 1 Hiệu lực, 2 hết hiệu lực, 3 chờ hiệu lực
         p_returncode=>v_returncode,
         p_returnmess=>v_returnmess
    );
    -- Update tình trạng tại EzTVDT
     if (v_returncode = 1) then -- Hủy fee thành công
       update tvdt.ttvdt_dinvestinginfo a
            set a.astatus = 2, --Tình trạng: -1 bị từ chối, 0 chờ phê  duyêt, 1 có hiệu lực, 2  Hết hiệu lực, 3 chờ hiệu lực
                a.atodate  = trunc(sysdate),
                a.acancelbyuser = p_acancelbyuser,
                a.acomment = p_acomment,
                a.acanceldate = SYSDATE
       where a.aid = v_atblid;

       v_returncode := 1;
       v_returnmess := 'Success !';

     end if;
    --------------------------------------
    p_returncode := v_returncode; -- 1 KH hủy thành công
    p_returnmess := v_returnmess;
    -----------------------------Ngoai le
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        p_returncode:=-1;
        p_returnmess:=sqlcode || ': ' || sqlerrm;
END;
```
### Cuối ngày 20h00, Hệ thống sẽ tự động cập các bản ghi FCS chưa phê duyệt thành từ chối
```sql
PROCEDURE sptvdt_adviceinvest_clear
(
  p_returncode out number,  --1: Thanh cong; -1: Loi
  p_returnMess out varchar2
)
/*
  Create by: DucKT
  Description:: Cuối ngày 20h00, Hệ thống sẽ tự động cập các bản ghi FCS chưa phê duyệt thành từ chối.
*/

is
v_tblid timestamp;
v_tblidFee varchar2(50);
v_method varchar2(20);
v_amount number(30);
v_acustaccount varchar2(10);

begin
   for cur in (
      select a.aid, a.amethod, a.amount, a.acustaccount
        from tvdt.ttvdt_dinvestinginfo a
        where trunc(a.acreatdate) = trunc(sysdate)
              and a.astatus = 0
              and a.aplace = 0
    )

  loop
        begin
            --v_tblid:= to_char(cur.aid,'DD-MON-YYYY HH24:MI:SS.FF9');
            v_tblid:=cur.aid;
            v_method:= cur.amethod;
            v_amount:= cur.amount;
            v_acustaccount:= cur.acustaccount;

                    if (v_method in ('DAILY','MONTH','WEEK')) then
                       -- Nhả treo: 1: treo,2: nha ,3:thu khi duoc phe duyet, 4:thu cho TH dang ki online
                        trd.sptrd_advisoryfee
                            (
                             pclientcode=> v_acustaccount,
                             ptvdtfeeID => '', -- nha tien truyen id null
                             pamount=> v_amount,
                             ptype=> 2,
                             perrcode=>p_returncode,
                             preturnmess=>p_returnMess
                             );
                        -- Nhả treo

                        if (p_returncode = 0) then
                           begin
                                -- Update tình trạng tại EzTVDT
                                update ttvdt_dinvestinginfo
                                    set astatus = -1, --Tình trạng: -1 bị từ chối, 0 chờ phê  duyệt, 1 có hiệu lực, 2  Hết hiệu lực, 3 chờ hiệu lực
                                    arejectbyuser = 'EOD',
                                    arejectdate = sysdate
                                --where to_char(aid,'DD-MON-YYYY HH24:MI:SS.FF9')  = v_tblid;
                                where aid  = v_tblid;
                                commit;
                                  --------------------------------------
                                p_returncode := 1;
                                p_returnMess := 'Success';

                                -- Log
                                insert into ttvdt_expirepacklog a (a.aid, a.atblid, a.amodule, a.astatus, a.anote, a.aupdtime)
                                values ( SYSTIMESTAMP ,TO_TIMESTAMP(v_tblid,'DD-MON-YYYY HH24:MI:SS.FF9'), 'tvdt_reject', p_returncode,p_returnMess, sysdate );

                                exception when others then

                                    p_returncode :=-2;
                                    p_returnMess :=sqlcode || ': ' || sqlerrm;
                                    ----log error
                                insert into ttvdt_expirepacklog a (a.aid, a.atblid, a.amodule, a.astatus, a.anote, a.aupdtime)
                                values ( SYSTIMESTAMP ,TO_TIMESTAMP(v_tblid,'DD-MON-YYYY HH24:MI:SS.FF9'), 'tvdt_reject', p_returncode,p_returnMess, sysdate );

                            end;
                        else

                               ----log error
                               insert into ttvdt_expirepacklog a (a.aid, a.atblid, a.amodule, a.astatus, a.anote, a.aupdtime)
                               values ( SYSTIMESTAMP ,TO_TIMESTAMP(v_tblid,'DD-MON-YYYY HH24:MI:SS.FF9'), 'tvdt_reject_unhold', p_returncode,p_returnMess, sysdate );

                        end if;

                    else
                       -- Update tình trạng tại EzTVDT
                       begin
                            update ttvdt_dinvestinginfo
                                set astatus = -1, --Tình trạng: -1 bị từ chối, 0 chờ phê  duyệt, 1 có hiệu lực, 2  Hết hiệu lực
                                arejectbyuser = 'EOD',
                                arejectdate = sysdate
                            --where to_char(aid,'DD-MON-YYYY HH24:MI:SS.FF9') = v_tblid;
                            where aid = v_tblid;
                            commit;
                              --------------------------------------
                            p_returncode := 1;
                            p_returnMess := 'Success';
                             -- Log
                            insert into ttvdt_expirepacklog a (a.aid, a.atblid, a.amodule, a.astatus, a.anote, a.aupdtime)
                            values ( SYSTIMESTAMP ,v_tblid, 'tvdt_reject', p_returncode,p_returnMess, sysdate );

                            exception when others then
                                p_returncode :=-2;
                                p_returnMess :=sqlcode || ': ' || sqlerrm;
                                ----log error
                            insert into ttvdt_expirepacklog a (a.aid, a.atblid, a.amodule, a.astatus, a.anote, a.aupdtime)
                            values ( SYSTIMESTAMP ,v_tblid, 'tvdt_reject', p_returncode,p_returnMess, sysdate );

                        end;
                    end if;

        end;


  end loop;
Exception
    when others then
        p_returncode:=-2;
        p_returnMess:=sqlcode || ': ' || sqlerrm;
        ----log error
        insert into ttvdt_expirepacklog a (a.aid, a.atblid, a.amodule, a.astatus, a.anote, a.aupdtime)
        values ( SYSTIMESTAMP ,SYSTIMESTAMP, 'tvdt_reject', p_returncode,p_returnMess, sysdate );
end;
```
### Đăng ký dịch vụ EzTVDT qua Internet
```sql
PROCEDURE sptvdt_adviceinvest_online
(
    p_aclientcode in varchar2, -- So TK: 058C123456
    p_returncode out number ,
    p_returnmess out varchar2
)
/*
    -- Creat by: DucKT
    -- Description: Đăng ký dịch vụ EzTVDT qua Internet
*/
IS
v_check number(10);
v_checreg number(10);
BEGIN
    begin
        select count(1) into v_check
        from ezopen.topen_dtradinginfo
        where  acustaccount = p_aclientcode
        ;
    end;
    begin
        select count(1) into v_checreg
        from ezopen.topen_dtradinginforeg
        where  acustaccount = p_aclientcode
        ;
    end;

    if (v_check = 0) then
        p_returncode := -1;
        p_returnmess := 'Tài khoản không tồn tại tại bảng topen_dtradinginfo ';
        return;
    end if;

    if (v_checreg = 0) then
        p_returncode := -1;
        p_returnmess := 'Tài khoản không tồn tại tại bảng topen_dtradinginforeg ';
        return;
    end if;

    update ezopen.topen_dtradinginfo d
        set d.atrade_eztvdt = 1
    where d.acustaccount = p_aclientcode;

    update ezopen.topen_dtradinginforeg b
        set b.atrade_eztvdtuser = p_aclientcode,
        b.atrade_eztvdtdate = sysdate
    where b.acustaccount = p_aclientcode;


    p_returncode:=sql%rowcount;
    p_returnmess:='SUCCESS';

    exception
    when others then
        rollback;
        p_returncode:=-1;
        p_returnmess:=sqlcode || ': ' || sqlerrm;
END;
```

### Từ chối đăng ký TVDT
```sql
PROCEDURE sptvdt_adviceinvest_reject(

    p_atblid           in varchar2,     -- ID
    p_arejectbyuser    in varchar2,     -- Người reject
    p_amethod          in varchar2,     -- Phương thức
    p_aclientcode      in varchar2 ,    -- Số TK
    p_amount           in number ,      -- Số tiền

    p_returncode        out number,
    p_returnmess        out varchar2
)
    /*
    -- Creator: DucKT
    -- Description: Từ chối đăng ký TVDT
    -- Page: /Pages/Account/AdviceInvest_Approve.aspx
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
        p_returncode := -1;
        p_returnmess := 'Không có tài khoản nào đăng ký TVDT!';
        return;
    end if;


    if (p_amethod = 'DAILY' or p_amethod = 'MONTH' or p_amethod = 'WEEK') then
       -- treo: 1 , 2: nha ,3:thu khi duoc phe duyet, 4:thu cho TH dang ki online
        trd.sptrd_advisoryfee
            (
             pclientcode=> p_aclientcode,
             ptvdtfeeID => '', -- nha tien truyen id null
             pamount=> p_amount,
             ptype=> 2,
             perrcode=>v_returncode,
             preturnmess=>v_returnmess
             );
        -- Nhả treo

        if (v_returncode = 0) then
            -- Update tình trạng tại EzTVDT
            update ttvdt_dinvestinginfo
                set astatus = -1, --Tình trạng: -1 bị từ chối, 0 chờ phê  duyệt, 1 có hiệu lực, 2  Hết hiệu lực
                arejectbyuser = p_arejectbyuser,
                arejectdate = sysdate
            where aid = v_atblid;
              --------------------------------------
            v_returncode := 1;
            v_returnmess := 'Reject thành công ';
            commit;
        end if;

    else
       -- Update tình trạng tại EzTVDT
        update ttvdt_dinvestinginfo
            set astatus = -1, --Tình trạng: -1 bị từ chối, 0 chờ phê  duyệt, 1 có hiệu lực, 2  Hết hiệu lực
            arejectbyuser = p_arejectbyuser,
            arejectdate = sysdate
        where aid = v_atblid;
          --------------------------------------
        v_returncode := 1;
        v_returnmess := 'Reject thành công ';
    end if;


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
### Update trạng thái hiệu lực của Job thu đầu ngày 1h00 AM
```sql
PROCEDURE sptvdt_advicejob_up(
    p_aid        in varchar2,   --aid từ danh sách thông tin dịch vụ cung cấp trước đó bởi view TVDT.VTVDT_ADVICERES
    p_stt           in number,  --1: thu tren front thanh cong,  -1: thu tren front ko thanh cong
    p_returncode    out number,
    p_returnmess    out varchar2
)

  /*
    -- Creator: DucKT
    -- Description: Update trạng thái hiệu lực của Job thu đầu ngày 1h00 AM
    */
is
  v_check number(10);
  v_atblid timestamp(9);

  v_aclientcode varchar2 (10);
  v_packfeecode varchar2 (100);
  v_feetype varchar2 (20);
  v_quantity number (38);
  v_brokerid varchar2 (30);
  v_fromdate varchar2 (30);
  v_todate varchar2 (30);
  v_regby varchar2 (50);
  v_amount number(30);
  v_aratio number(30);
  v_returnmess varchar2 (100);
  v_returncode  number(10);
  v_status number(10);

begin
   v_atblid:=TO_TIMESTAMP(p_aid,'DD-MON-YYYY HH24:MI:SS.FF9');
    begin
        select count(1) into v_check
        from TTVDT_DINVESTINGINFO d
        where  d.aid = v_atblid;
    end;
    if (v_check = 0) then
        p_returncode := -1;
        p_returnmess := 'Không có tài khoản nào đăng ký TVDT!';
        return;
    end if;

    BEGIN
        SELECT
            a.acustaccount,
            a.apackfeeid,
            a.amethod ,
            a.aquantity,
            a.abrokercde ,
            a.afromdate,
            a.atodate ,
            a.acreatbyuser,
            a.amount,
            a.afeerate,  -- Tỉ lệ phí
            a.astatus
         INTO
            v_aclientcode,
            v_packfeecode ,
            v_feetype ,
            v_quantity ,
            v_brokerid ,
            v_fromdate ,
            v_todate ,
            v_regby,
            v_amount,
            v_aratio,  -- Tỉ lệ phí
            v_status
         FROM   ttvdt_dinvestinginfo a
         WHERE   a.aid = v_atblid;
         --to_char(a.aid,'DD-MON-YYYY HH24:MI:SS.FF9') = p_aid;

     END;

    if (p_stt = 1) then -- Thu thành công
         if (v_status = 3) then
            v_status := 1;
         end if;

         -- Khi thu được: cập nhật sang Fee
         fee.spfee_feecomm_reg_i(
              p_aid=>p_aid,
              p_aclientcode=> v_aclientcode,
              p_packfeecode=> v_packfeecode,
              p_feerate =>  v_aratio, -- Tỉ lệ phí
              p_feetype=> v_feetype,
              p_quantity=> v_quantity,
              p_brokerid=> v_brokerid,
              p_fromdate=> v_fromdate,
              p_todate=> v_todate,
              p_regby=> v_regby,
              p_status=> v_status,
              preturncode=> v_returncode,
              preturnmess=> v_returnmess
            );
           if (v_returncode = 1) then -- Thành công
                 -- Log
                insert into ttvdt_expirepacklog a (a.aid, a.atblid, a.amodule, a.astatus, a.anote, a.aupdtime)
                    values ( SYSTIMESTAMP , v_atblid, 'thudaungay_fee', v_returncode, 'preturnmess: ' || v_returnmess ||
                     ': p_aid: ' || p_aid || '; p_aclientcode: ' || v_aclientcode ||'; p_packfeecode: ' || v_packfeecode ||'; p_feerate: ' || v_aratio
                     ||'; p_feetype: ' || v_feetype  ||'; p_quantity: ' || v_quantity ||'; p_brokerid: ' || v_brokerid
                      ||'; p_fromdate: ' || v_fromdate  ||'; p_todate: ' || v_todate  ||'; p_regby: ' || v_regby ||'; p_status: ' || v_status

                      ,sysdate );

                update ttvdt_dinvestinginfo
                set astatus = 1 --Tình trạng: -1 bị từ chối, 0 chờ phê  duyệt, 1 có hiệu lực, 2  Hết hiệu lực,
                   ,afeestatus = 1
                   ,apayfixuser = 'EzTVDT' -- người thu phí trả trước
                    ,apayfixdate = sysdate     -- ngày thu phí
                where to_char(aid,'DD-MON-YYYY HH24:MI:SS.FF9') = p_aid and astatus = 3;

                update ttvdt_dinvestinginfo
                set
                   afeestatus = 1
                   ,apayfixuser = 'EzTVDT' -- người thu phí trả trước
                   ,apayfixdate = sysdate     -- ngày thu phí
                where to_char(aid,'DD-MON-YYYY HH24:MI:SS.FF9') = p_aid and astatus = 2 and afeestatus = -1;

                p_returncode := 1;
                p_returnMess := 'Success'  ;
                -- Log
                insert into ttvdt_expirepacklog a (a.aid, a.atblid, a.amodule, a.astatus, a.anote, a.aupdtime)
                    values ( SYSTIMESTAMP , v_atblid, 'thudaungay_tvdt', p_returncode,p_returnMess, sysdate );
           else
                -- Cung cấp thông tin sang Fee ko thành công
                insert into ttvdt_expirepacklog a (a.aid, a.atblid, a.amodule, a.astatus, a.anote, a.aupdtime)
                values ( SYSTIMESTAMP , v_atblid , 'thudaungay_fee', v_returncode,'preturnmess: ' || v_returnmess ||
                 'p_aid: ' || p_aid || '; p_aclientcode: ' || v_aclientcode ||'; p_packfeecode: ' || v_packfeecode ||'; p_feerate: ' || v_aratio
                     ||'; p_feetype: ' || v_feetype  ||'; p_quantity: ' || v_quantity ||'; p_brokerid: ' || v_brokerid
                      ||'; p_fromdate: ' || v_fromdate  ||'; p_todate: ' || v_todate  ||'; p_regby: ' || v_regby ||'; p_status: ' || v_status

                      ,sysdate );
           end if;

    else -- Thu không thành công

          p_returncode := p_stt;
          p_returnmess := 'Fee thu phi false';

          insert into ttvdt_expirepacklog a (a.aid, a.atblid, a.amodule, a.astatus, a.anote, a.aupdtime)
          values ( SYSTIMESTAMP , v_atblid , 'thuphidaungay', p_returncode, p_returnmess, sysdate );

    end if;

    p_returncode := v_returncode;
    p_returnmess := v_returnmess;
    -----------------------------Ngoai le
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        p_returncode:=-1;
        p_returnmess:=sqlcode || ': ' || sqlerrm;
         insert into ttvdt_expirepacklog a (a.aid, a.atblid, a.amodule, a.astatus, a.anote, a.aupdtime)
                            values ( SYSTIMESTAMP ,SYSTIMESTAMP, 'thuphidaungay', p_returncode,p_returnMess, sysdate );

end;
```
### Hủy dịch vụ tư vấn đầu tư web
```sql
PROCEDURE sptvdt_aviceinvest_cancel_web
   (
        p_atblid            in varchar2,        --id của bản ghi.
        p_acancelbyuser     in varchar2 default null,
        p_comment           in varchar2 default null,

        p_returncode        out number,
        p_returnmess        out varchar2
    )
      /*
     - CreatBy:phucvm
     - Description: Hủy dịch vụ tư vấn đầu tư web
   */
   as
    v_check number(10);
    v_atblid timestamp(9);
    v_astatus number(10);
    v_amethod varchar2(30);



BEGIN
    v_atblid:=TO_TIMESTAMP(p_atblid,'DD-MON-YYYY HH24:MI:SS.FF9');

    begin
        select count(1) into v_check
        from ttvdt_dinvestinginfo a
        where a.aid = v_atblid;
    end;

    if(v_check =0 ) then
        p_returncode := -1;
        p_returnmess := 'Không có tài khoản nào đăng ký TVDT!';
        return;
    end if;

    begin
        select a.astatus into v_astatus
        from ttvdt_dinvestinginfo a
        where  a.aid= v_atblid;
    end;

    begin
        select a.amethod into v_amethod
        from ttvdt_dinvestinginfo a
        where  a.aid = v_atblid;
    end;


    --Begin Hủy bản ghi hiệu lực
    if (v_astatus = 1) then
        update ttvdt_dinvestinginfo a
            set
                a.arealtodate   =  sysdate,
                a.acancelbyuser = p_acancelbyuser,
                a.atodate       = trunc(sysdate),
                a.ACOMMENT      = trim(p_comment)

        where a.aid = v_atblid;
        --commit;
    end if;

    -- hủy bản ghi chờ hiệu lực
    if (v_astatus = 3) then
          update ttvdt_dinvestinginfo a
             set
                a.arealtodate   =  sysdate,
                a.acancelbyuser = p_acancelbyuser,
                a.ACOMMENT      = trim(p_comment),
                a.atodate       = trunc(sysdate),
                a.astatus       = 2
          where a.aid = v_atblid;
          --commit;

    end if;
    --------------------------------------
    p_returncode := 1;
    p_returnmess := 'SUCCESS';
    -----------------------------Ngoai le
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        p_returncode:=-1;
        p_returnmess:='Có lỗi xảy ra trong quá trình xử lý, quý khách vui lòng thực hiện lại';
commit;
END;
```
