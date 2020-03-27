### tạo 1 sp insert "sptvdt_avice_cancel_insert"
```sql
PROCEDURE sptvdt_avice_cancel_insert
(
     p_acustaccount IN varchar2 DEFAULT NULL, --TK KH 058C456789
     p_opinion In   varchar2 DEFAULT NULL, ---Rate comment

     pErrCode out number,
     preturnMess out varchar2
)
  as
 /*
    -- Creator: 2019-09-12 15:34:25 PhucVM
    --insert đánh giá khi khách hủy dịch vụ
 */
BEGIN
 INSERT INTO TVDT.TTVDT_DREPORTRATE(
    AREPORTRATEID,
    ACUSTACCOUNT,
    ARATECMT,
    ACREATEDATE
 )values(
    SYSTIMESTAMP,
    p_acustaccount,
    p_opinion,
    sysdate
 );

   pErrCode:=1;
   preturnMess:='Quý khách đã hủy dịch vụ thành công';
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        pErrCode:=-1;
        preturnMess:=sqlcode || ': ' || sqlerrm;
commit;
END;
```

### Đăng ký tư brofile chuyên viên web( ezDisCus), phần đăng ký sử dụng dịch vụ
     
```sql
PROCEDURE sptvdt_aviceinves_web_insert
   (
         p_aid          IN timestamp,
         p_acustaccount IN varchar2  DEFAULT NULL,  --số tk khách
         p_afromdate    IN varchar2  DEFAULT NULL,  --ngày bắt đầu hiệu lực    // ngày lưu là ngày bắt đầy hiệu lực
         p_atodate      IN varchar2  DEFAULT NULL,  --ngay kết thúc hiệu lực
         p_abrokercde   IN varchar2  DEFAULT NULL,  --ID Broker
         p_apackfeeid   IN varchar2  DEFAULT NULL,  --mã gói phí
         p_amethod      IN varchar2  DEFAULT NULL,  --Loại Thu (GTGD,DAILY,WEEK,'MONTH',NAV)
         p_aquantity    IN varchar2  DEFAULT NULL,  --số lượng: Ngày, tuần, tháng
         p_amount       IN varchar2  DEFAULT NULL,  --tổng số tiền gói dịch vụ
         p_status       IN varchar2  DEFAULT NULL,  --trạng thái ( 0 chờ phê duyệt, -1 bị từ chối, 1 có hiệu lực, 2  Hết hiệu lực, 3 chờ xử lý)
         p_afeestatus   IN number,
         p_afeerate     IN number,
         p_type     in number,  --1: Cập nhật ngày thu là ngay hiện tại, -1: Không cập nhật

         preturncode OUT number,
         preturnMess OUT varchar2
   )
    /*
     - 2019-09-03 16:24:38 PhucVM
     - Description: Đăng ký tư brofile chuyên viên web( ezDisCus), phần đăng ký sử dụng dịch vụ
     - lưu vào trong TDVT
        ASTATUS --> Tình trạng: 0 chờ phê duyệt, -1 bị từ chối, 1 có hiệu lực, 2  Hết hiệu lực, 3 chờ xử lý
        AMETHOD  -> Loại Thu (GTGD,DAILY,WEEK,'MONTH',NAV)
   */
as
    v_check number(20);
    v_checkfee1 number(20);
    v_checkfee0 number(20);
    v_fromdate date:=to_date(p_afromdate,'dd/mm/yyyy');
    v_todate date:=to_date(p_atodate,'dd/mm/yyyy');
    v_apayfixdate date;
    v_apayfixuser varchar2(100);

BEGIN
     Begin
           select count(1) into v_check from FEE.VFEE_BROKER a where a.abrokercde = p_abrokercde;
            if(v_check=0) then
                preturnMess:='Không tồn tại Broker có ID: '||p_abrokercde;
                preturncode:=-1;
                return;
            end if;
     END;

      Begin
            select count(1) into v_checkfee0 from TVDT.TTVDT_DINVESTINGINFO a
            where a.acustaccount = p_acustAccount  and a.ABROKERCDE = p_abrokercde and a.astatus in (0,1,3) and a.ATODATE >= v_fromdate;
             if(v_checkfee0 > 0) then
                preturnmess:='Quý khách đã sử dụng 1 dịch vụ của TVDT của chuyên viên TVDT ' || p_abrokercde ||' nên không thể đăng ký thêm cho đến khi gói phí hết hiệu lực !';
                preturncode:= -1;
                return;
            end if;
      END;

      if (p_type =1 ) then
        v_apayfixdate:=sysdate;
        v_apayfixuser:=p_acustaccount;
      else
        v_apayfixdate:='';
        v_apayfixuser:='';
      end if;

     INSERT INTO TVDT.TTVDT_DINVESTINGINFO(
        AID,
        ACUSTACCOUNT,
        ACREATDATE,
        AFROMDATE,
        ATODATE,
        aaprovedate,
        acreatbyappr,
        acreatbyuser,
        ABROKERCDE,
        APACKFEEID,
        APLACE,
        ASTATUS,
        AMETHOD,
        AQUANTITY,
        AMOUNT,
        AFEESTATUS,
        AFEERATE,
        APAYFIXDATE,
        APAYFIXUSER


     )VALUES(
        p_aid,
        p_acustaccount,
        SYSDATE,
        v_fromdate,--TO_DATE(p_afromdate,'DD/MM/YYYY'),
        v_todate,--TO_DATE(p_atodate,'DD/MM/YYYY'),
        SYSDATE,
        p_acustaccount,
        p_acustaccount,
        p_abrokercde,
        p_apackfeeid,
        1,
        p_status,
        p_amethod,
        p_aquantity,
        p_amount,
        p_afeestatus,
        p_afeerate,
        v_apayfixdate,
        v_apayfixuser
     );
   preturncode:=1;
   preturnMess:='Quý khách đăng ký thành công';

   EXCEPTION
    WHEN others THEN
       rollback ;
        preturncode:=-1;
        preturnMess:=sqlcode || ': ' || sqlerrm;

END;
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

### Lấy thông tin khách hàng in biểu mẫu
```sql
PROCEDURE SPRPT_AVICEINVEST
   (
      p_atblid      in varchar2,
      p_acustaccount in varchar2,
      rs out pkg_fpts_global.ref_cursor
   )
    /*
     - CreatBy: HieuPT
     - Description: Lấy thông tin khách hàng in biểu mẫu
     - Pages: Pages/Account/AdviceInvest_Add.aspx
   */
   IS
   v_aname varchar2(50);
   v_aidentifynumber varchar2(50);
   v_adateteissue date;
   v_aplaceeissue varchar2(50);
   v_aempowerperson varchar2(50);
   v_atblid timestamp(9);

BEGIN
    v_atblid:=TO_TIMESTAMP(p_atblid,'DD-MON-YYYY HH24:MI:SS.FF9');
    begin
        select a.aname, a.aidentifynumber, a.adateissue, a.aplaceissue , a.aempowerperson
        into v_aname, v_aidentifynumber, v_adateteissue, v_aplaceeissue, v_aempowerperson
        from ezopen.topen_dcustomerinfo a
        where a.acustaccount =  p_acustaccount;
        EXCEPTION WHEN no_data_found THEN
        v_aname := '';
        v_adateteissue := '';
        v_aplaceeissue := '';
    end;

    OPEN rs FOR
    SELECT  a.acustaccount,
            v_aname as TenKH,          -- Tên KH
            v_aidentifynumber as CMT,  -- CMT KH
            to_char(v_adateteissue,'dd/mm/yyyy') as NgayCap ,     -- Ngày cấp
            v_aplaceeissue as NoiCap,     -- Nơi cấp
            v_aempowerperson as NguoiDaiDien,   -- Người đại diện
            SUBSTR(a.acustaccount,1,1) as acust1,
            SUBSTR(a.acustaccount,2,1) as acust2,
            SUBSTR(a.acustaccount,3,1) as acust3,
            SUBSTR(a.acustaccount,4,1) as acust4,
            SUBSTR(a.acustaccount,5,1) as acust5,
            SUBSTR(a.acustaccount,6,1) as acust6,
            SUBSTR(a.acustaccount,7,1) as acust7,
            SUBSTR(a.acustaccount,8,1) as acust8,
            SUBSTR(a.acustaccount,9,1) as acust9,
            SUBSTR(a.acustaccount,10,1) as acust10,
            b.abrokername ABROKERNAME, --Tên broker,
            f.aidentifyid AIDENTIFYID,  --CMT
            f.aiddate AIDDATE,  -- Ngày cấp
            f.aidaddr AIDADDR,  -- Nơi cấp
            --d.afeerate
            case
            when a.amethod = 'NAV' THEN d.afeerate
            end AFEERATENAV, --Phí nav
            case
            when a.amethod = 'GTGD' then d.afeerate
            end AFEERATEGTGD, -- phí GTGD
            case
            when a.amethod = 'DAILY' THEN d.afeerate
            end AFEERATEDAILY, -- phí theo ngày
            case
            when a.amethod = 'MONTH' then d.afeerate
            end AFEERATEMONTH, -- phí theo tháng
            case
            when a.amethod = 'WEEK' THEN d.afeerate
            end AFEERATEWEEK, -- phí theo tuần

            to_char(a.afromdate,'dd/MM/yyyy') AFROMDATE, -- Ngày đăng ký dịch vụ
            to_char(a.atodate,'dd/MM/yyyy') ATODATE, -- Ngày kết thúc dịch vụ
            to_char(sysdate,'dd') DSYSDATE, -- Ngày hiện tại
            to_char(sysdate,'MM') MSYSDATE, -- Tháng hiện tại
            to_char(sysdate,'yyyy') YSYSDATE -- Năm hiện tại
    from tvdt.ttvdt_dinvestinginfo a
        left join tvdt.ttvdt_brokerprofile b on a.abrokercde = b.abrokercde
        left join fee.tfee_broker f on a.abrokercde = f.abrokercde
        left join fee.tfee_dept c on f.adeptid = c.adeptid
        --left join FEE.VFEE_BROKER c on a.abrokercde = c.abrokercde
        left join FEE.vfee_packfee_tvdt d on a.apackfeeid = d.apackfeecde
    where a.acustaccount = p_acustaccount and a.aid = v_atblid;

END;
```

### Lịch sử thay đổi thông tin của chuyên viên
```sql
PROCEDURE spttvdt_brofile_his
(
      p_abrokercde in varchar2 default null, -- BrokerCDE : HIEPHN
      p_afromdate  in varchar2 default null, -- Từ ngày
      p_atodate    in varchar2 default null, -- Đến ngày
      p_auserlogin        in varchar2 default null, -- ANHNK
      p_ausercostcenter   in varchar2 default null, -- HN
      p_auserTypeReport   in varchar2 default null, -- 0,1
      rs out pkg_fpts_global.ref_cursor
)
    /*
     - CreatBy: DucKT
     - Description: Lịch sử thay đổi thông tin của chuyên viên
     - Pages: Pages/Broker/CheckHisBroker.aspx
    */
as
v_fromdate date:=to_date(p_afromdate,'dd/mm/yyyy');
v_todate date:=to_date(p_atodate,'dd/mm/yyyy');
v_check number:=0; --check truong phong
v_check1 number:=0; --check truong nhom
v_deptid timestamp;
BEGIN
    if(p_auserTypeReport in (4,6))  then
        begin
            select count(1),adeptid  into v_check, v_deptid from fee.tfee_dept where abrokerid=p_auserlogin group by adeptid;
        exception
        when no_data_found then v_check:=0;
        end;
        if v_check = 0 then
            select count(1) into v_check1 from fee.tfee_brokergroup where ALEADERCDE=p_auserlogin;
        end if;
    end if;
    OPEN rs FOR
    select
        to_char(a.ahistoryid,'DD-MON-YYYY HH24:MI:SS.FF9') as atblid,
        to_char(a.achangetime,'dd/mm/yyyy') as achangetime,
        a.abrokercde,
        b.abrokername,
        f.DESCR as afieldname,
        case
            when a.aoldvalue is null then  'None'
            when  DESCR = 'Trường phái đầu tư' then SUBSTR(a.aoldvalue,1,LENGTH(a.aoldvalue)-2)
            else  a.aoldvalue
        end as aoldvaluetxt ,
        case
            when  DESCR = 'Trường phái đầu tư' then SUBSTR(a.anewvalue,1,LENGTH(a.anewvalue)-2)
            when a.anewvalue is null then  'None'
            else a.anewvalue
        end as anewvaluetxt ,
        a.aupdateby,
        b.abrokername

    from TVDT.TTVDT_BROKERUPDATEHISTORY a
    left join FEE.VFEE_BROKER b on a.abrokercde = b.abrokercde
    left join tvdt.vtvdt_fieldmap f on f.FIELDNAME = a.afieldname
    left join fee.tfee_broker ff on a.abrokercde = ff.abrokercde
    left join fee.tfee_dept c on ff.adeptid = c.adeptid

    where (a.abrokercde =  p_abrokercde or p_abrokercde IS NULL or  p_abrokercde= '')
    and (trunc(a.ACHANGETIME) >= v_fromdate  or p_afromdate = '' or p_afromdate IS NULL)
    and (trunc(a.ACHANGETIME) <= v_todate or p_atodate = '' or p_atodate IS NULL)
    and ((p_auserTypeReport in (0,1,2,5))
        or (p_auserTypeReport = 3 and c.acostcenter=p_ausercostcenter)
        or (p_auserTypeReport in (4,6) and v_check > 0 and exists (select c.abrokercde from fee.tfee_broker c where c.adeptid=v_deptid and a.abrokercde=c.abrokercde))
        or (p_auserTypeReport in (4,6) and v_check1 > 0 and exists (select b.aemployeecde from fee.tfee_brokergroup b where b.ALEADERCDE=p_auserlogin and a.abrokercde=b.aemployeecde))
        or (p_auserTypeReport in (4,6) and v_check=0 --and v_check1=0
        and a.abrokercde=p_auserlogin )
        )
    order by a.ACHANGETIME desc
    ;

END;
```

### insert Lưu thông tin thay đổi của Broker
```sql
PROCEDURE SPTTVDT_BROFILEHIS_UPDATE
   (

        p_aupdatetype                    IN NUMBER DEFAULT NULL, -- 1: Yết phi / 0 Gõ phí
        p_abrokercde                     IN VARCHAR2 DEFAULT NULL, -- BrokerCDE broker (HIENNTT)
        p_achangetime                    IN DATE DEFAULT SYSDATE, -- Thời gian thay đổi
        p_afieldname                     IN VARCHAR2 DEFAULT NULL, -- Tên trường
        p_aoldvalue                      IN VARCHAR2 DEFAULT NULL, -- Giá trị cũ
        p_anewvalue                      IN VARCHAR2 DEFAULT NULL, -- Giá trị mới
        p_aupdateplace                   IN VARCHAR2 DEFAULT NULL, -- Thay đổi qua: 0 sàn, 1 Internet
        p_aupdateby                      IN VARCHAR2 DEFAULT NULL, -- Người thay đổi
        p_acreatedte                     IN DATE DEFAULT SYSDATE, -- Thời gian thay đổi

        preturncode             out         number,
        preturnMess             out         varchar2
   )
   /*
     - CreatBy: DucKT
     - Description: Lưu thông tin thay đổi của Broker
     - Pages: Pages/Broker/Advice_ProfileAdd.aspx
   */

   IS

BEGIN

        INSERT INTO TVDT.TTVDT_BROKERUPDATEHISTORY a(
            a.ahistoryid,
            a.aupdatetype,
            a.abrokercde,
            a.achangetime,
            a.afieldname,
            a.aoldvalue,
            a.anewvalue,
            a.aupdateplace,
            a.aupdateby,
            a.acreatedte
        )
        VALUES
        (
            SYSTIMESTAMP
            ,p_aupdatetype
            ,p_abrokercde
            ,sysdate    --p_achangetime
            ,p_afieldname
            ,p_aoldvalue
            ,p_anewvalue
            ,p_aupdateplace
            ,p_aupdateby
            ,sysdate    --p_acreatedte
        );

        commit;
        preturncode:=sql%rowcount; --sql%rowcount<>0
        preturnMess:='Cập nhật lịch sử thanh đổi thông tin chuyên viên thành công !';

EXCEPTION
    WHEN others THEN
        ROLLBACK;
        preturncode:=-1;
        preturnMess:=sqlcode || ': ' || sqlerrm;
END; -- Procedure
```

### Update thông tin chuyên viên
```sql
PROCEDURE spttvdt_brokerprofile_update
   (
        p_abrokercde          IN      VARCHAR2 DEFAULT NULL,-- BrokerCDE (VD:HIENTT)
        p_atitle              IN      VARCHAR2 DEFAULT NULL,-- Chức danh
        p_ayearofbirth        IN      NUMBER DEFAULT NULL,-- Năm sinh
        p_ayearofcert         IN      NUMBER DEFAULT NULL,-- Năm hành nghề chứng khoán
        p_askype              IN      VARCHAR2 DEFAULT NULL,-- Skype
        p_adesc               IN      VARCHAR2 DEFAULT NULL,-- Giới thiệu
        p_amodifiedby         IN      VARCHAR2 DEFAULT NULL,-- Người cập nhật
        p_adesc_en            IN      VARCHAR2 DEFAULT NULL,-- Giới thiệu EN
        p_atitle_en           IN      VARCHAR2 DEFAULT NULL,-- Chức danh EN
        preturncode           out         number,
        preturnMess           out         varchar2

   )
   IS

    /*
     - CreatBy: DucKT
     - Description: Update thông tin chuyên viên
     - Pages: Pages/Broker/Advice_ProfileAdd.aspx
   */

    v_count NUMBER(10);
   -- v_atblid timestamp(9);

BEGIN
    BEGIN
        SELECT COUNT(1)
        INTO v_count
        FROM TTVDT_BROKERPROFILE
        WHERE abrokercde = p_abrokercde;
        IF (v_count=0) THEN
            preturncode:=-1;
            preturnMess:='Không tồn tại thông tin của chuyên viên !';
            RETURN;
        end if;
    END;

    UPDATE TTVDT_BROKERPROFILE a
    SET
       a.atitle = p_atitle, -- Chức danh
       a.ayearofbirth = p_ayearofbirth, -- Năm sinh
       a.ayearofcert = p_ayearofcert, -- Năm bắt đầu hành nghề chứng khoán
       a.askype = p_askype, -- Skype
       a.adesc = p_adesc, -- Giới thiệu bản thân
       a.amodifiedby = p_amodifiedby, -- Người update
       a.amodifieddte = sysdate, -- time
       a.atitleen = p_atitle_en, -- Chức danh EN
       a.adescen = p_adesc_en -- Giới thiệu bản thân EN

    WHERE a.abrokercde = p_abrokercde;

    commit;
    -----------------------------Update thanh cong
    preturncode:=sql%rowcount; --sql%rowcount<>0
    preturnMess:='Succes !';
    -----------------------------Ngoai le
exception
    when others then
        rollback;
        preturncode:=-1;
        preturnMess:=sqlcode || ': ' || sqlerrm;
END; -- Procedure
```

### select lấy ra danh sách tên trường phái
```sql
PROCEDURE spttvdt_pinvestingtype_get
  (
    rs OUT pkg_fpts_global.ref_cursor
  )
   IS
  /*
      PhucVM
      2019-11-14 10:52:16 PhucVM : update mô tả
      lấy ra danh sách tên trường phái
  */
BEGIN
  open rs for
    select a.INVESTINGTYPECDE,
           a.INVESTINGTYPENAME,
           a.INVESTINGTYPENAMEEN
    from ttvdt_pinvestingtype a;
END;
```

### Update lĩnh vực ngành của chuyên viên
```sql
PROCEDURE spttvdt_profilesector_upd
   (
        p_abrokercde          IN      VARCHAR2 ,-- BrokerCDE (VD:HIENTT)
        p_asector             IN      VARCHAR2 DEFAULT NULL,-- Ngành: Đường, Than
        p_asectorEN           IN      VARCHAR2 DEFAULT NULL,-- Ngành: Suger, Gas

        preturncode           out         number,
        preturnMess           out         varchar2

   )
   IS

    /*
     - CreatBy: DucKT
     - Description: Update lĩnh vực ngành của chuyên viên
     - Pages: Pages/Broker/Advice_ProfileAdd.aspx
   */

    v_count NUMBER(10);
   -- v_atblid timestamp(9);

BEGIN
    preturncode:= 1;
    preturnMess:='Succes !';

    BEGIN
        SELECT COUNT(1)
        INTO v_count
        FROM TTVDT_BROKERPROFILE
        WHERE abrokercde = p_abrokercde;
        IF (v_count=0) THEN
            preturncode:=-1;
            preturnMess:='Không tồn tại thông tin của chuyên viên !';
            RETURN;
        end if;
    END;

    UPDATE TTVDT_BROKERPROFILE a
    SET
       a.asector = p_asector -- Ngành
       ,a.asectoren = p_asectorEN

    WHERE a.abrokercde = p_abrokercde;

    -----------------------------Ngoai le
exception
    when others then
        rollback;
        preturncode:=-1;
        preturnMess:=sqlcode || ': ' || sqlerrm;
 commit;
END; -- Procedure
```

### gộp 3 sp  trd.sptrd_advisoryfee -> sptvdt_aviceinves_web_insert ->  fee.spfee_feecomm_reg_i
```sql
PROCEDURE spttvdt_registration
(
         p_acustaccount IN varchar2  DEFAULT NULL,
         p_afromdate    IN varchar2  DEFAULT NULL,
         p_atodate      IN varchar2  DEFAULT NULL,
         p_abrokercde   IN varchar2  DEFAULT NULL,
         p_apackfeeid   IN varchar2  DEFAULT NULL,
         p_amethod      IN varchar2  DEFAULT NULL,
         p_aquantity    IN number,

         preturncode out number,
         preturnMess out nvarchar2
   )
    /*
     - 2019-09-03 16:24:38 PhucVM
     - 2019-10-30 17:34:13 K.Anh Update
     - Description: gộp 3 sp  trd.sptrd_advisoryfee -> sptvdt_aviceinves_web_insert ->  fee.spfee_feecomm_reg_i
         v_statusfee   number(20); --truyen vào afeestatus cua tvdt
         v_status_tvdt number(20); --truyen vào TDVT
         v_status_fee  number(20); --truyen vào FEE
         v_status_trd  number(20); --truyen vào TRD
         v_isnonworkingday number; --0: ngày làm việc; 1: ngày nghỉ
         v_checkpayfix :check thu front các món đăng ký loại cố định từ 15h -16h
   */
as
    v_check        number(20);
    v_checktvdt    number(20);
    v_checkfee1    number(20);
    v_checkfee0    number(20);
    v_returnmess   varchar2 (3200);
    v_returncode   number(10);
    v_atblid       timestamp;
    v_id           varchar2(100);
    v_atblidFee    varchar2(100);
    v_amount       number;
    v_checkfee2    number(20);
    vCashAvailable number:=0;
    v_afeerate     number;
    v_statusfee    number(20);
    v_status_tvdt  number(20);
    v_status_fee   number(20);
    v_status_trd   number(20);
    v_checkpayfix  number(20):=-1;
    v_isnonworkingday number;
    v_fromdate date:=to_date(p_afromdate,'dd/mm/yyyy');

BEGIN
       begin
          select count(1) into v_checktvdt from ezopen.topen_dtradinginfo a where a.acustaccount = p_acustAccount and a.atrade_eztvdt = 1;
            if(v_checktvdt=0) then
                preturnMess:='Tài khoản chưa ký hợp đồng với FPTS';
                preturncode:=-1;
                return;
            end if;
       end;
     Begin
           select count(1) into v_check from FEE.VFEE_BROKER a where a.abrokercde = p_abrokercde;
            if(v_check=0) then
                preturnMess:='Không tồn tại Broker có ID: '||p_abrokercde;
                preturncode:=-1;
                return;
            end if;

            select count(1) into v_checkfee0 from TVDT.TTVDT_DINVESTINGINFO a
            where a.acustaccount = p_acustAccount  and a.ABROKERCDE = p_abrokercde and a.astatus in (0,1,3) and trunc(a.ATODATE) >= trunc(to_date(p_afromdate,'dd/mm/yyyy'));
             if(v_checkfee0 > 0) then
                preturnmess:='Quý khách đã sử dụng 1 dịch vụ của TVDT của chuyên viên TVDT ' || p_abrokercde ||' nên không thể đăng ký thêm cho đến khi gói phí hết hiệu lực !';
                preturncode:= -1;
                return;
            end if;

            select count(1) into v_checkfee2 from  TVDT.TTVDT_BROKERKLISTINGFEE  m ,fee.vfee_packfee_tvdt p
            where m.apackfeeid = p.apackfeecde
                and m.abrokercde = p_abrokercde and p.astatus = 1 and m.apackfeeid = p_apackfeeid;
            if(v_checkfee2 = 0)then
                 preturnmess:='Gói phí quý khách vừa đăng ký không tồn tại, vui lòng cập nhật lại trang để tiếp tục sử dụng dịch vụ';
                 preturncode:= -1;
                 return;
            end if;

            if (to_char(sysdate,'hh24') >= 15 and v_fromdate=trunc(sysdate)) then
                preturncode:=-1;
                preturnmess:= 'Bản ghi đã quá hạn và không đăng ký thành công. Vui lòng thực hiện đăng ký lại!';
                return;
            end if;
        END;
     /*Lấy ra tỉ lệ phí/ mức phí*/
     begin
        select b.afeerate into v_afeerate from  tvdt.ttvdt_brokerklistingfee a,fee.vfee_packfee_tvdt b
        Where a.apackfeeid = b.apackfeecde
        and a.abrokercde=p_abrokercde
        and b.apackfeecde=p_apackfeeid;

        exception
            when no_data_found then
                preturnmess:='Không lấy được thông tin tỉ lệ phí!';
                preturncode:= -1;
                return;
     end;
     /*Tính phí TVDT*/
     if (p_amethod in ('DAILY','WEEK','MONTH')) then
        v_amount:=round(v_afeerate * p_aquantity);
     else
        v_amount:=0;
     end if;
     /*cac trang status insert vao cac sp TRD, TVDT, FEE*/
     --check ngay lam viec (0) hay ngay nghi(1)
    begin
        select count(1) into v_isnonworkingday from marp.tmarp_nonbusday where anonbusdte=trunc(sysdate);
    exception
        when no_data_found then
        begin
            v_isnonworkingday := 0;
        end;
    end;
    --
    /*
        -trạng thái truyền về TRD, TVDT, Fee
        - nếu vào các gói ngày tuần tháng
        --vào ngày làm việc và trước 15h thì truyền về TRD = 4, TVDT = 1, Fee = 1
    */
     if (p_amethod in ('DAILY','WEEK','MONTH'))  then
     --vào ngày làm việc
        if( v_isnonworkingday = 0) then
            -- < 15h thu phí luôn
            if(to_char(sysdate,'hh24') < 15) then
                v_status_trd  :=4;
                v_status_tvdt :=1;
                v_statusfee   :=null;
                v_status_fee  :=1;
                v_checkpayfix:= 1;
            --trong khoảng 15h đến 16h có thu phí
            elsif(to_char(sysdate,'hh24') >= 15 and to_char(sysdate,'hh24') < 16 ) then
                 v_status_trd  :=4;
                 v_status_tvdt :=3;
                 v_statusfee   := 1;
                 v_status_fee  := 3;
                 v_checkpayfix:= 1;
            --sau 16h không thu
            elsif(to_char(sysdate,'hh24') >= 16 ) then
                  v_status_trd  :=1;
                  v_status_tvdt :=3;
                  v_statusfee   := -1;
                  v_status_fee  := 3;

            end if;
        else  --ngay nghi không thu phí
              v_status_trd  :=1;
              v_status_tvdt :=3;
              v_statusfee   := -1;
              v_status_fee  := 3;
        end if;
     else --goi NAV va GTGD ngày làm việc
         if( v_isnonworkingday  = 0 and to_char(sysdate,'hh24') < 15 ) then
                 v_status_trd  :=null;
                 v_status_tvdt :=1;
                 v_statusfee   :=null;
                 v_status_fee  := 1;
         --ngày nghỉ
         else
             v_status_trd  :=to_number('');
             v_status_tvdt :=3;
             v_statusfee   := 1;
             v_status_fee  := 3;
         end if;
     end if;

     v_atblid:=SYSTIMESTAMP;
     v_id:= to_char(v_atblid,'DD-MON-YYYY HH24:MI:SS.FF9');

      --Nhả, treo,  thu tiền front : Với NAV, GTGD không cần nhả treo tiền trd
     if(p_amethod in ('DAILY','WEEK','MONTH')) then

            trd.sptrd_advisoryfee
            (
                 pclientcode => p_acustaccount,
                 ptvdtfeeID  => v_id,
                 pamount     => v_amount,
                 ptype       => v_status_trd,
                 perrcode    =>v_returncode,
                 preturnmess =>v_returnmess
             );

     end if;

       IF v_returncode < 0 THEN
            preturncode :=v_returncode;
            preturnMess := v_returnmess;
            return;
       END IF;

     ---Insert tvdt
       sptvdt_aviceinves_web_insert(
             p_aid         => v_atblid,
             p_acustaccount=> p_acustaccount,
             p_afromdate   => p_afromdate,
             p_atodate     => p_atodate,
             p_abrokercde  => p_abrokercde,
             p_apackfeeid  => p_apackfeeid,
             p_amethod     => p_amethod,
             p_aquantity   => p_aquantity,
             p_amount      => v_amount,
             p_status      => v_status_tvdt,
             p_afeestatus  => v_statusfee,
             p_afeerate    => v_afeerate,
             p_type        => v_checkpayfix,
             preturncode   => v_returncode,
             preturnMess   =>v_returnmess
        );
        IF  v_returncode = -1 THEN
            rollback;
            preturncode:=v_returncode;
            preturnMess := v_returnmess;
            return;
        END IF;

      -- Insert ve Fee
if((v_isnonworkingday = 0 and to_char(sysdate,'hh24') >= 16 ) or (v_isnonworkingday = 1 )) then
  begin
         if(p_amethod not in ('DAILY','WEEK','MONTH')) then

            v_atblidFee :=  to_char(v_atblid,'DD-MON-YYYY HH24:MI:SS.FF9');

           fee.spfee_feecomm_reg_i(
                p_aid         => v_atblidFee,
                p_aclientcode => p_acustaccount,
                p_packfeecode => p_apackfeeid,
                p_feerate     => v_afeerate,
                p_feetype     => p_amethod,
                p_quantity    => p_aquantity,
                p_brokerid    => p_abrokercde,
                p_fromdate    => p_afromdate,
                p_todate      => p_atodate,
                p_regby       => p_acustaccount,
                p_status      => v_status_fee,
                preturncode   => v_returncode,
                preturnmess   => v_returnmess
            );

            IF v_returncode = -1 THEN
                rollback;
                preturncode:=v_returncode;
                preturnMess := v_returnmess;
                return;
             END IF;


   end if;
   end;

          elsif ((v_isnonworkingday = 0 and to_char(sysdate,'hh24') < 16)) then
                ---Insert fee
           v_atblidFee :=  to_char(v_atblid,'DD-MON-YYYY HH24:MI:SS.FF9');

           fee.spfee_feecomm_reg_i(
                p_aid         =>  v_atblidFee,
                p_aclientcode => p_acustaccount,
                p_packfeecode => p_apackfeeid,
                p_feerate     => v_afeerate,
                p_feetype     => p_amethod,
                p_quantity    => p_aquantity,
                p_brokerid    => p_abrokercde,
                p_fromdate    => p_afromdate,
                p_todate      => p_atodate,
                p_regby       => p_acustaccount,
                p_status      => v_status_fee,
                preturncode   =>v_returncode,
                preturnmess   =>v_returnmess
            );

            IF v_returncode = -1 THEN
                rollback;
                preturncode:=v_returncode;
                preturnMess := v_returnmess;
                return;
             END IF;

end if;
 commit;
   preturncode:=1;
   preturnMess:='Cảm ơn Quý khách đã đăng ký dịch vụ, thông tin đăng ký thành công!';

 EXCEPTION
    WHEN others THEN
       rollback ;
        preturncode:=-1;
        --preturnMess:='Lỗi xử lý, quý khách vui lòng thực hiện lại';
        preturnMess:=sqlcode || ': ' || sqlerrm;
END;
```
### sptrd_advisoryfee
```sql
PROCEDURE sptrd_advisoryfee
   ( pclientcode in varchar2, -- so tai khoan 058C123456
    ptvdtfeeID in varchar2, --ID cua phi TVDT
    pamount in number,       -- so tien
    ptype in number ,            -- 1: treo,2: nha ,3:thu khi duoc phe duyet, 4:thu cho TH dang ki online
    pErrCode  out number,
    preturnMess out varchar2
    )
   IS

/*Created date: 20/08/2019
created by: TraPTH
desc:cung cap cho doi ezopen treo/nha/thu phi TVDT*/

vCount number :=0;
vCountMarpro number := 0;
vCashAvailable number :=0;
vCashholding number := 0;
BEGIN
    pErrCode :=0;
    preturnMess := 'Thành công!!!';
    sptrd_updateactivitylogs(pclientcode, 0,'ptype : '||ptype||'pamount : '||pamount||'ptvdtfeeID : '||ptvdtfeeID,'sptrd_advisoryfee');


    begin
        select count(1) into vCount from ttrd_clientcashholding where aclientcode= pclientcode;
        exception when others then
                  pErrCode := -1;
                  preturnMess:= 'Có lỗi khi lấy thông tin số treo';
                  return;
    end;

    begin
         select count(1) into vCountMarpro from ezopen.topen_dtradinginfo where acustaccount = pclientcode and atrade_ezmarginpro = 2;
         exception when others then
               vCount:=0;
    end;

    /*begin
        select aCashDeposited - (aCashTrading+ aCashFee + aCashTransfer) into vCashAvailable
                from ttrd_clientcashmaster A,  ttrd_clientcashholding B
                where A.aClientCode = B.aClientCode and a.aclientcode= pclientcode;
        exception when others then
                  pErrCode := -2;
                  preturnMess:= 'Có lỗi khi lấy thông tin số dư';
                  return;
    end;*/

    if vCountMarpro = 0 then
        begin
            select
               a.aledgerbalance + a.acashadvance + (case when a.aadhoccash < 0 then a.aadhoccash else 0 end) - b.acashtrading-b.acashfee-b.acashtransfer-b.adebt  into vCashAvailable
            from ttrd_clientcashmaster a
               inner join ttrd_clientcashholding b on a.aclientcode = b.aclientcode
               left join ttrd_marpro_cash c on a.aclientcode=c.aclientcode
            where a.aclientcode = pclientcode;
        exception when others then
                  pErrCode := -20;
                  preturnMess:= 'Có lỗi khi lấy thông tin số dư';
                  return;
        end;
    else
        begin
            select case when
                        (case when a.amarginpro+nvl(c.AMARPRODEBT,0)+nvl(c.auncollectedint,0) > nvl(c.amarmax,0) then nvl(c.amarmax,0) --+nvl(c.AMARPRODEBT,0)+nvl(c.auncollectedint,0)
                        else a.amarginpro+nvl(c.AMARPRODEBT,0)+nvl(c.auncollectedint,0) end
                        + a.aledgerbalance + a.acashadvance + (case when a.aadhoccash < 0 then a.aadhoccash else 0 end) - b.acashtrading-b.acashfee-b.acashtransfer-b.adebt - nvl(c.AMARPRODEBT,0) - nvl(c.auncollectedint,0)) > trd.fnctrd_get_marproquota(pclientcode) then trd.fnctrd_get_marproquota(pclientcode)
                    else
                        case when a.amarginpro+nvl(c.AMARPRODEBT,0)+nvl(c.auncollectedint,0) > nvl(c.amarmax,0) then nvl(c.amarmax,0) --+nvl(c.AMARPRODEBT,0)+nvl(c.auncollectedint,0)
                        else a.amarginpro+nvl(c.AMARPRODEBT,0)+nvl(c.auncollectedint,0) end
                        + a.aledgerbalance + a.acashadvance + (case when a.aadhoccash < 0 then a.aadhoccash else 0 end) - b.acashtrading-b.acashfee-b.acashtransfer-b.adebt - nvl(c.AMARPRODEBT,0) - nvl(c.auncollectedint,0)
                    end into vCashAvailable
          from ttrd_clientcashmaster a
               inner join ttrd_clientcashholding b on a.aclientcode = b.aclientcode
               left join ttrd_marpro_cash c on a.aclientcode=c.aclientcode
         where a.aclientcode = pclientcode;
        exception when others then
                  pErrCode := -21;
                  preturnMess:= 'Có lỗi khi lấy thông tin số dư';
                  return;
        end;
    end if;

   if ptype =1 then
        if vCount =1   then
            --xử lí treo tiền khi đki TVDT tại sàn chờ phê duyệt or đki onl sau 16h
            if  vCashAvailable >= pamount then
                   begin
                    --update ttrd_clientcashholding set acashfee = acashfee + pamount where aclientcode= pclientcode;
                        update ttrd_clientcashholding set aCashTransfer = aCashTransfer + pamount where aclientcode= pclientcode;
                   exception when others then
                             pErrCode := -3;
                             preturnMess:= 'Có lỗi khi cập nhật số tiền treo';
                             return;
                   end;
                   begin
                        insert into ttrd_clientcash_log (aheader,aclientcode,adeposite,  acashmarpro, asource, atransid ,aupdatetime,aledgerbalance,acashadvance, aadhoccash,astatus, ADESCRIPTION )
                        values ('INTRADAY',pclientcode,pamount,0,'TVĐT',0,sysdate,0,0,pamount,0,'treo phí TVĐT');
                    exception when others then
                             pErrCode := -4;
                             preturnMess:= 'Lỗi khi ghi log treo phí';
                             return;
                   end;
            else
                pErrCode := -5;-- không đủ sô dư tiền để treo phí
                preturnMess:= 'không đủ số dư tiền để treo phí';
                return;
            end if;
        else
            pErrCode := -6;-- không đủ sô dư tiền để treo phí
            preturnMess:= 'không tồn tại bản ghi của tài khoản trong holding';
            return;
        end if;
   elsif ptype = 2 then
        --nhả treo khi đki k được duyệt, hoac k du tien thu
        if vCount =1   then
            begin
                select aCashTransfer into vCashholding from ttrd_clientcashholding where aclientcode= pclientcode;
                exception when others then
                          pErrCode := -1;
                          preturnMess:= 'Có lỗi khi lấy thông tin số treo';
                          return;
            end;
            if vCashholding >= pamount then
                begin
                    update ttrd_clientcashholding set aCashTransfer = aCashTransfer - pamount where aclientcode= pclientcode;
                 exception when others then
                           pErrCode := -7;
                           preturnMess:= 'Có lỗi khi cập nhật số tiền treo';
                           return;
                end;

                begin
                    insert into ttrd_clientcash_log (aheader,aclientcode,adeposite,  acashmarpro, asource, atransid ,aupdatetime,aledgerbalance,acashadvance, aadhoccash,astatus, ADESCRIPTION )
                    values ('INTRADAY',pclientcode,pamount,0,'TVĐT',0,sysdate,0,0,-pamount,0,'nhả phí TVĐT');
                exception when others then
                    pErrCode := -8;
                    preturnMess:= 'loi khi ghi log nha phi';
                    return;
                end;
            else
                pErrCode := -19;
                preturnMess:= 'không đủ số tiền holding để thực hiện nhả phí';
                return;
            end if;
        else
            pErrCode := -9;
            preturnMess:= 'không tồn tại bản ghi của tài khoản trong holding';
            return;
        end if;
   elsif ptype = 3 then
        --xử lí thu tiền vao 8h : khi đki TVDT tại sàn được phê duyệt or đki onl sau 16h
        if vCount > 0 then
            if  vCashAvailable >= 0 then
                --nhả tiền phí TVDT đã treo trước đó
                begin
                    update ttrd_clientcashholding set aCashTransfer = aCashTransfer - pamount where aclientcode= pclientcode;
                 exception when others then
                          pErrCode := -10;
                          preturnMess:= 'Có lỗi khi cập nhật số tiền treo';
                           return;
                end;
                --thu tiền phí TVDT
                begin
                    update ttrd_clientcashmaster set aledgerbalance = aledgerbalance - pamount, acashdeposited = acashdeposited - pamount where aclientcode= pclientcode;
                exception when others then
                          pErrCode := -11;
                          preturnMess:= 'Có lỗi khi cập nhật số dư';
                           return;
                end;
                begin
                    insert into ttrd_clientcash_log (aheader,aclientcode,adeposite,  acashmarpro, asource, atransid ,aupdatetime,aledgerbalance,acashadvance, aadhoccash,astatus, ADESCRIPTION )
                    values ('INTRADAY',pclientcode,pamount,0,'TVĐT',ptvdtfeeID,sysdate,-pamount,0,0,0,'thu phí TVĐT');
                exception when others then
                    pErrCode := -12;
                    preturnMess:= 'loi khi ghi log thu phi';
                    return;
                end;
            else
                pErrCode := -13;-- không đủ sô dư tiền để thu phí
                preturnMess:= 'không đủ sô dư tiền để thu phí';
                    return;
            end if;
        else
            pErrCode := -14;-- không đủ sô dư tiền để treo phí
            preturnMess:= 'không tồn tại bản ghi của tài khoản trong holding';
            return;
        end if;
   elsif ptype = 4 then
        --xử lí thu tiền ngay cho đki onl, k đủ tiền -> đăng kí k thành công
        if vCashAvailable >= pamount then
            begin
                update ttrd_clientcashmaster set acashdeposited = acashdeposited - pamount, aledgerbalance = aledgerbalance - pamount where aclientcode= pclientcode;
            exception when others then
                      pErrCode := -15;
                      preturnMess:= 'Có lỗi khi cập nhật số dư';
                       return;
            end;
            begin
                insert into ttrd_clientcash_log (aheader,aclientcode,adeposite,  acashmarpro, asource, atransid ,aupdatetime,aledgerbalance,acashadvance, aadhoccash,astatus, ADESCRIPTION )
                values ('INTRADAY',pclientcode,pamount,0,'TVĐT',ptvdtfeeID,sysdate,-pamount,0,0,0,'thu phí TVĐT');
            exception when others then
                pErrCode := -16;
                preturnMess:= 'loi khi ghi log thu phi';
                return;
            end;
        else
            pErrCode := -17;
            preturnMess:= 'Không đủ số dư tiền để thực hiện giao dịch!';
            return;
        end if;
   end if;
END; -- Procedure
```
### ptvdt_aviceinves_web_insert
```sql
PROCEDURE sptvdt_aviceinves_web_insert
   (
         p_aid          IN timestamp,
         p_acustaccount IN varchar2  DEFAULT NULL,  --số tk khách
         p_afromdate    IN varchar2  DEFAULT NULL,  --ngày bắt đầu hiệu lực    // ngày lưu là ngày bắt đầy hiệu lực
         p_atodate      IN varchar2  DEFAULT NULL,  --ngay kết thúc hiệu lực
         p_abrokercde   IN varchar2  DEFAULT NULL,  --ID Broker
         p_apackfeeid   IN varchar2  DEFAULT NULL,  --mã gói phí
         p_amethod      IN varchar2  DEFAULT NULL,  --Loại Thu (GTGD,DAILY,WEEK,'MONTH',NAV)
         p_aquantity    IN varchar2  DEFAULT NULL,  --số lượng: Ngày, tuần, tháng
         p_amount       IN varchar2  DEFAULT NULL,  --tổng số tiền gói dịch vụ
         p_status       IN varchar2  DEFAULT NULL,  --trạng thái ( 0 chờ phê duyệt, -1 bị từ chối, 1 có hiệu lực, 2  Hết hiệu lực, 3 chờ xử lý)
         p_afeestatus   IN number,
         p_afeerate     IN number,
         p_type     in number,  --1: Cập nhật ngày thu là ngay hiện tại, -1: Không cập nhật

         preturncode OUT number,
         preturnMess OUT varchar2
   )
    /*
     - 2019-09-03 16:24:38 PhucVM
     - Description: Đăng ký tư brofile chuyên viên web( ezDisCus), phần đăng ký sử dụng dịch vụ
     - lưu vào trong TDVT
        ASTATUS --> Tình trạng: 0 chờ phê duyệt, -1 bị từ chối, 1 có hiệu lực, 2  Hết hiệu lực, 3 chờ xử lý
        AMETHOD  -> Loại Thu (GTGD,DAILY,WEEK,'MONTH',NAV)
   */
as
    v_check number(20);
    v_checkfee1 number(20);
    v_checkfee0 number(20);
    v_fromdate date:=to_date(p_afromdate,'dd/mm/yyyy');
    v_todate date:=to_date(p_atodate,'dd/mm/yyyy');
    v_apayfixdate date;
    v_apayfixuser varchar2(100);

BEGIN
     Begin
           select count(1) into v_check from FEE.VFEE_BROKER a where a.abrokercde = p_abrokercde;
            if(v_check=0) then
                preturnMess:='Không tồn tại Broker có ID: '||p_abrokercde;
                preturncode:=-1;
                return;
            end if;
     END;

      Begin
            select count(1) into v_checkfee0 from TVDT.TTVDT_DINVESTINGINFO a
            where a.acustaccount = p_acustAccount  and a.ABROKERCDE = p_abrokercde and a.astatus in (0,1,3) and a.ATODATE >= v_fromdate;
             if(v_checkfee0 > 0) then
                preturnmess:='Quý khách đã sử dụng 1 dịch vụ của TVDT của chuyên viên TVDT ' || p_abrokercde ||' nên không thể đăng ký thêm cho đến khi gói phí hết hiệu lực !';
                preturncode:= -1;
                return;
            end if;
      END;

      if (p_type =1 ) then
        v_apayfixdate:=sysdate;
        v_apayfixuser:=p_acustaccount;
      else
        v_apayfixdate:='';
        v_apayfixuser:='';
      end if;

     INSERT INTO TVDT.TTVDT_DINVESTINGINFO(
        AID,
        ACUSTACCOUNT,
        ACREATDATE,
        AFROMDATE,
        ATODATE,
        aaprovedate,
        acreatbyappr,
        acreatbyuser,
        ABROKERCDE,
        APACKFEEID,
        APLACE,
        ASTATUS,
        AMETHOD,
        AQUANTITY,
        AMOUNT,
        AFEESTATUS,
        AFEERATE,
        APAYFIXDATE,
        APAYFIXUSER


     )VALUES(
        p_aid,
        p_acustaccount,
        SYSDATE,
        v_fromdate,--TO_DATE(p_afromdate,'DD/MM/YYYY'),
        v_todate,--TO_DATE(p_atodate,'DD/MM/YYYY'),
        SYSDATE,
        p_acustaccount,
        p_acustaccount,
        p_abrokercde,
        p_apackfeeid,
        1,
        p_status,
        p_amethod,
        p_aquantity,
        p_amount,
        p_afeestatus,
        p_afeerate,
        v_apayfixdate,
        v_apayfixuser
     );
   preturncode:=1;
   preturnMess:='Quý khách đăng ký thành công';

   EXCEPTION
    WHEN others THEN
       rollback ;
        preturncode:=-1;
        preturnMess:=sqlcode || ': ' || sqlerrm;

END;
```
### spfee_feecomm_reg_i
```sql
PROCEDURE spfee_feecomm_reg_i(
p_aid varchar2,
p_aclientcode varchar2, --STK
p_packfeecode varchar2,--Mã phí TVĐT
p_feerate number, --Tỉ lệ phí/mức phí
p_feetype varchar2, --Loại Thu (GTGD,DAILY,WEEK,'MONTH',NAV)
p_quantity number, --Hệ số: Số ngày, tuần, tháng
p_brokerid varchar2, --Broker
p_fromdate varchar2,--Từ ngày
p_todate varchar2,--Đến ngày
p_regby varchar2,--Người đăng ký
p_status number,--trạng thái thu phí trên front: Trước 16h thì là 1(đã thu trên front), cuối ngày chỉ việc thu dưới nova.
                --Sau 15h>16h: thì là 3(đã treo phí trên front, chưa thu),16h thu
                --sau 16h:sáng ngày hôm sau sẽ thu trên front lúc 8h, thu nova 16h chiều ngày hôm sau
preturncode out number,
preturnmess out varchar2)
as
v_aid timestamp(9):=TO_TIMESTAMP(p_aid,'DD-MON-YYYY HH24:MI:SS.FF9');
v_quantity number;
v_fromdate date;
v_todate date;
v_check number;
--v_feerate number;
v_unit varchar2(200);
v_returncode number;
v_returnmess varchar2(200);
v_date date;
begin
v_fromdate:=to_date(p_fromdate,'DD/MM/YYYY');
v_todate:=to_date(p_todate,'DD/MM/YYYY');
v_date:=sysdate;
    if(p_aid is null) then
        preturnmess:='ID không được phép NULL!';
        preturncode:=-1;
        return;
    end if;
    if(v_fromdate is null) then
        preturnmess:='Bạn chưa nhập Từ ngày!';
        preturncode:=-1;
        return;
    end if;

    if(v_todate is null) then
        preturnmess:='Bạn chưa nhập Đến ngày!';
        preturncode:=-1;
        return;
    end if;
    if(p_aclientcode is null) then
            preturnmess:='Bạn chưa nhập Số tài khoản!';
            preturncode:=-1;
            return;
    end if;
    if(p_feetype is null) then
            preturnmess:='Bạn chưa chọn loại thu!';
            preturncode:=-1;
            return;
    end if;
    if(p_packfeecode is null) then
            preturnmess:='Bạn chưa chọn gói dịch vụ!';
            preturncode:=-1;
            return;
    end if;
/*        --nếu ngày đăng lý là sau 16h thì ngày hiệu lực sẽ là ngày hôm sau
    if (to_number(to_char(sysdate,'hh24')) >=16) then
        v_fromdate:= trunc(sysdate);
    else
        v_fromdate:= trunc(sysdate) + numtodsinterval(1, 'day');
    end if;*/
select count(1) into v_check from tfee_feebasic b where b.afeecde=p_packfeecode and b.astatus=1 and SUBSTR(b.afeetype,6)=p_feetype;
    if(v_check=0) then

            preturnmess:='Mã phí '||p_packfeecode||' chưa được thiết lập biểu phí';
            preturncode:=-1;
            return;
    end if;
select count(1) into v_check from tfee_broker a where a.abrokercde=p_brokerid and a.astatus=1;
    if(v_check=0) then
    preturnmess:='Không tồn tại Broker có ID: '||p_brokerid;
    preturncode:=-1;
    return;
    end if;
select a.aunit into v_unit
from tfee_feebasic a
        where a.afeecde=p_packfeecode
        and a.astatus=1
        and SUBSTR(a.afeetype,6)=p_feetype;
insert into tfee_feecomm_reg values(p_aclientcode,p_packfeecode,p_feetype,nvl(p_feerate,0),v_unit,v_fromdate,v_todate,p_quantity,p_brokerid,p_status,v_date,p_regby,'','','',v_aid);
if(p_feetype in('DAILY','WEEK','MONTH')) then
insert into tfee_feecomm values(trunc(sysdate),'',p_aclientcode,p_packfeecode,'','',nvl(p_feerate,0),nvl(p_feerate,0)*p_quantity,p_feetype,v_fromdate,v_todate,0,'VND',p_brokerid,1,v_aid,SYSTIMESTAMP);
end if;
preturnmess:='KH đã đăng ký dịch vụ TVĐT thành công';
preturncode:=1;
exception when others then
preturnmess:=sqlcode||':'||sqlerrm;
preturncode:=-1;
end;
```

### 
``sql

```