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
### Báo cáo chi tiết đăng ký dịch vụ TVDT
```sql
PROCEDURE sptvdt_adviceinvest_search (
    p_CustAccount   in varchar2,
    p_Branch        in varchar2 default null, -- Chi nhánh:  1: Hà Nội, 2: Hồ Chí Minh, 3: Đà Nẵng
    p_Astatus       in varchar2 default null, -- Tình trạng:  1: Hiệu lực, 2: Hết hiệu lực, -2: Tất cả
    p_dFrom         in varchar2 default NULL, -- Từ ngày
    p_dTo           in varchar2 default NULL, -- Đến ngày
    p_aplace        in varchar2 default null, -- Nơi đăng ký:  0: FLOOR; 1: INTERNET; 2: Tất cả
    p_aBrokerID     in varchar2 default null, -- BrokerCDE
    rs out pkg_fpts_global.ref_cursor
)
    /*
     - CreatBy: HieuPT
     - Description: Báo cáo chi tiết đăng ký dịch vụ TVDT
     - Pages: Pages/Account/AdviceInvest_Search.aspx
    */
is
    v_dFrom date:= to_date(p_dFrom,'dd/MM/yyyy');
    v_dTo date:= to_date(p_dTo,'dd/MM/yyyy');
begin
    open rs for
    select
        to_char(d.aid,'DD-MON-YYYY HH24:MI:SS.FF9') as atblid,
        d.acustaccount ACUSTACCOUNT, --tk kh
        b.aname ANAME,              -- tên kh
        d.apackfeeid APACKFEEID,    -- mã gói phí
        d.amethod AMETHOD,          -- loại phí
        case
           when d.amethod = 'DAILY' then   to_char((f.afeerate),'999,999,999,999')  || ' đ/ngày'
           when d.amethod = 'MONTH' then   to_char((f.afeerate),'999,999,999,999')  || ' đ/tháng'
           when d.amethod = 'WEEK' then   to_char((f.afeerate),'999,999,999,999')  || ' đ/tuần'
           when d.amethod = 'NAV' then  '0' ||f.afeerate || '% GTTS ròng bình quân/tháng'
           when d.amethod = 'GTGD' then  '0' ||f.afeerate || '% GTGD'
        end as ADESC,  -- biểu phí
        --f.adesc ADESC,              -- biểu phí
        d.abrokercde ABROKERCDE,    -- mã broker
        c.abrokername ABROKERNAME,  -- Tên Broker
        to_char(d.acreatdate,'dd/mm/yyyy') ACREATEDATE,    -- ngày tạo
        d.acreatbyuser ACREATBYUSER, -- người tạo
        case d.aplace --Nơi đăng ký:  0 (Floor); 1 (Internet)
        when 0 then 'Floor'
        when 1 then 'Internet'
        end as APLACE,
        to_char(d.aaprovedate,'dd/mm/yyyy')   AAPROVEDATE,    --ngày phê duyệt
        d.acreatbyappr  ACREATEBYAPPR,   -- người phê duyệt
        case
           when d.amethod in( 'DAILY','NAV','GTGD') then  d.aquantity || ' Ngày'
           when d.amethod = 'WEEK' then  d.aquantity || ' Tuần'
           when d.amethod = 'MONTH' then  d.aquantity || ' Tháng'
        end as ADAYEFFECT,  -- Ngày hiệu lực
        to_char(d.acanceldate,'dd/MM/yyyy') ACANCELDATE,   -- ngày hủy
        d.acancelbyuser ACANCELBYUSER,   --người hủy
        case d.astatus
        when -1 then 'Bị từ chối'
        when 0 then 'Chờ phê duyệt'
        when 1 then 'Có hiệu lực'
        when 2 then 'Hết hiệu lực'
        when 3 then 'Chờ hiệu lực'
        end as ASTATUS,
        d.acomment ACOMMENTFULL, -- ý kiến kh
        case
            when length(d.acomment) > 50 then substr(d.acomment,0,40) || ' ...'
        else d.acomment
        end as ACOMMENT -- ý kiến kh ngắn
        ,to_char(d.afromdate,'dd/mm/yyyy')as afromdate
        ,to_char(d.atodate,'dd/mm/yyyy') as atodate
        ,to_char(d.aaprovedate,'dd/mm/yyyy') as aaprovedate
        ,to_char((d.arealtodate), 'dd/MM/yyyy HH24:MI:SS') as ADDATECANCELINTER -- ngày hủy
        ,to_char(d.arejectdate,'dd/MM/yyyy') AREJECTDATE,   -- ngày reject
        d.arejectbyuser AREJECTBYUSER   --người reject

    from TTVDT_DINVESTINGINFO d
        inner join ezopen.topen_dcustomerinfo b on d.acustaccount = b.acustaccount
        inner join FEE.vfee_packfee_tvdt f on d.apackfeeid = f.apackfeecde
        inner join tvdt.ttvdt_brokerprofile c on d.abrokercde = c.abrokercde
    where (d.acustaccount = p_CustAccount or p_CustAccount = '058C' or p_CustAccount is null )
        and (b.acostcenter = p_Branch OR p_Branch = 0)
        and (d.astatus = p_Astatus or p_Astatus = -2)
        and (trunc(d.acreatdate) >= v_dFrom or p_dFrom is null)
        and (trunc(d.acreatdate) <= v_dTo or p_dTo is null)
        and (d.aplace = p_aplace or p_aplace = 2 or p_aplace is null)
        and  (d.abrokercde = p_aBrokerID or p_aBrokerID is null)
    order by d.acreatdate desc;
end;
```
### Danh sách gói phí khách hàng đăng ký
```sql
PROCEDURE sptvdt_aviceinvesres_list
(
  p_custaccount in varchar2,
  rs out pkg_fpts_global.ref_cursor
)
/*
 - CreatBy: DucKT
 - Description: Danh sách gói phí khách hàng đăng ký
 - Pages: Pages/Account/AdviceInvest_Add.aspx
*/
as

BEGIN

    OPEN rs FOR
    select
            to_char(d.aid,'DD-MON-YYYY HH24:MI:SS.FF9') as atblid,
            d.acustaccount ACUSTACCOUNT, --tk kh
            b.aname ANAME,              -- tên kh
            d.abrokercde ABROKERCDE,    -- mã broker
           -- d.apackfeeid APACKFEEID,    -- mã gói phí
            (d.apackfeeid || ' - ' || c.ADESC ) APACKFEEID,
            to_char( d.afromdate,'dd/mm/yyyy') AFROMDATE,      --
            to_char(d.atodate,'dd/mm/yyyy' )  ATODATE,
            d.acreatbyuser ACREATBYUSER, -- người tạo
            d.amethod as AMETHOD ,  -- Loại Thu (GTGD,DAILY,WEEK,'MONTH',NAV)
            case
               when d.amethod in( 'DAILY') then  d.aquantity || ' Ngày'
               when d.amethod in( 'NAV','GTGD')  then ''
               when d.amethod = 'WEEK' then  d.aquantity || ' Tuần'
               when d.amethod = 'MONTH' then  d.aquantity || ' Tháng'
            end as ADAYEFFECT,  --Hiệu lực
            NVL(d.aquantity,0) as AQUANTITY ,  -- Số lượng
            NVL(d.amount,0) as AMOUNT ,  -- Số tiền
            case d.astatus
            when -1 then 'Bị từ chối'
            when 0 then 'Chờ phê duyệt'
            when 1 then 'Có hiệu lực'
            when 2 then 'hết hiệu lực'
            when 3 then 'Chờ hiệu lực'
            end as ASTATUS,
           (d.apackfeeid || ' - ' ||
            case
               when d.amethod = 'DAILY' then   to_char((c.afeerate),'999,999,999,999')  || ' đ/ngày'
               when d.amethod = 'MONTH' then   to_char((c.afeerate),'999,999,999,999')  || ' đ/tháng'
               when d.amethod = 'WEEK' then   to_char((c.afeerate),'999,999,999,999')  || ' đ/tuần'
               when d.amethod = 'NAV' then  '0' ||c.afeerate || '% GTTS ròng bình quân/tháng'
               when d.amethod = 'GTGD' then  '0' ||c.afeerate || '% GTGD'
            end ) as  APACKFEEIDFULL  -- mã gói phí

    from TVDT.TTVDT_DINVESTINGINFO d
        inner join ezopen.topen_dcustomerinfo b on d.acustaccount = b.acustaccount
        inner join fee.vfee_packfee_tvdt c on c.APACKFEECDE = d.apackfeeid
    where d.acustaccount = p_custaccount
    and d.astatus in( 0,3)
    and d.aplace = 0 -- Floor
    order by d.atodate desc
    ;

END;
```
### Danh sách KH đã ĐkTVDT
```sql
PROCEDURE SPTVDT_AVICEINVEST_ACTIVE(
     p_CustAccount in varchar2 default NULL,
     p_Branch in varchar2 default NULL,
     p_dFrom in  varchar2 default NULL,
     p_dTo in varchar2 default NULL,

     rs out pkg_fpts_global.ref_cursor
)
    /*
    -- Creator: HieuPT
    -- Description: Danh sách KH đã ĐkTVDT
    -- Page: eztvdt/Pages/Account/AdviceInvest_Cancel.aspx
    */
is
    v_dFrom date:= to_date(p_dFrom,'dd/MM/yyyy');
    v_dTo date:= to_date(p_dTo,'dd/MM/yyyy');
begin
    open rs for
    select
        to_char(d.aid,'DD-MON-YYYY HH24:MI:SS.FF9') as atblid,
        d.acustaccount ACUSTACCOUNT, --tk kh
        b.aname ANAME,              -- tên kh
        d.abrokercde ABROKERCDE,    -- mã broker
        d.apackfeeid APACKFEEID,    -- mã gói phí
        (d.apackfeeid || ' - ' ||
        case
           when d.amethod = 'DAILY' then   to_char((c.afeerate),'999,999,999,999')  || ' đ/ngày'
           when d.amethod = 'MONTH' then   to_char((c.afeerate),'999,999,999,999')  || ' đ/tháng'
           when d.amethod = 'WEEK' then   to_char((c.afeerate),'999,999,999,999')  || ' đ/tuần'
           when d.amethod = 'NAV' then  '0' ||c.afeerate || '% GTTS ròng bình quân/tháng'
           when d.amethod = 'GTGD' then  '0' ||c.afeerate || '% GTGD'
        end ) as  APACKFEEIDFULL,  -- mã gói phí
        case
           when d.amethod in( 'DAILY') then  d.aquantity || ' Ngày'
           when d.amethod in( 'NAV','GTGD')  then ''
           when d.amethod = 'WEEK' then  d.aquantity || ' Tuần'
           when d.amethod = 'MONTH' then  d.aquantity || ' Tháng'
        end as ADAYEFFECT,  --Hiệu lực
        --d.aquantity ADAYEFFECT, --Hiệu lực
        to_char( d.afromdate,'dd/mm/yyyy')AFROMDATE,
        to_char(d.atodate,'dd/mm/yyyy' )  ATODATE,
        d.acreatbyuser ACREATBYUSER, -- người tạo
        case d.astatus
        when -1 then 'Bị từ chối'
        when 0 then 'Chờ phê duyệt'
        when 1 then 'Có hiệu lực'
        when 2 then 'hết hiệu lực'
        end as ASTATUS,
        d.amethod as AMETHOD   -- Loại Thu (GTGD,DAILY,WEEK,'MONTH',NAV)
        ,b.aemail as AEMAIL -- Email của KH
        ,b.aname as ANAME -- Tên của KH
        ,e.aemail as AEMAILBROKER  -- Email chuyên viên
        ,p.abrokername as ABROKERNAME -- Full Tên Broker
        ,to_char((d.arealtodate), 'dd/MM/yyyy HH24:MI:SS') as ADDATECANCELINTER -- Ngày KH hủy online
        --,to_date(d.arealtodate, 'yyyy-mm-dd hh24:mi:ss') ADDATECANCELINTER -- Ngày KH hủy online
    from TTVDT_DINVESTINGINFO d
        inner join ezopen.topen_dcustomerinfo b on d.acustaccount = b.acustaccount
        inner join fee.vfee_packfee_tvdt c on c.APACKFEECDE = d.apackfeeid
        inner join fee.vfee_broker e on e.abrokercde = d.abrokercde
        inner join tvdt.ttvdt_brokerprofile p on p.abrokercde = d.abrokercde
    where (d.acustaccount = p_CustAccount or p_CustAccount = '058C' or p_CustAccount is null)
        and (b.acostcenter = p_Branch OR p_Branch = 0)
        and (d.astatus  in (1,3) )--Tình trạng: 0 chờ phê duyệt, -1 bị từ chối, 1 có hiệu lực, 2  Hết hiệu lực
        and (trunc(d.acreatdate) >= v_dFrom or p_dFrom IS NULL)
        and (trunc(d.acreatdate) <= v_dTo or p_dTo IS NULL)
        and p.astatus = 1 -- Broker: 1 Hieu luc, 2 het hieu luc
    order by d.atodate desc;
end;
```

### Danh sách Broker của tôi
```sql
PROCEDURE sptvdt_aviceinvest_mylist
  (
   p_custaccount in varchar2,
   rs            out pkg_fpts_global.ref_cursor
  )
  as
   /*
    -- Creator:2019-09-11 14:12:46 PhucVM
    -- Description: Danh sách Broker của tôi
    --a.astatus co cac Tình trạng: 0 chờ phê duyệt, -1 bị từ chối, 1 có hiệu lực, 2  Hết hiệu lực ,3 : cho xu ly
    */
BEGIN
   OPEN rs FOR
   Select
        to_char(a.aid,'DD-MON-YYYY HH24:MI:SS.FF9') as atblid,
        c.abrokername,
        case
           when a.amethod = 'DAILY' then   to_char((d.afeerate),'999,999,999,999')  || ' đ/ngày'
           when a.amethod = 'MONTH' then   to_char((d.afeerate),'999,999,999,999')  || ' đ/tháng'
           when a.amethod = 'WEEK' then   to_char((d.afeerate),'999,999,999,999')  || ' đ/tuần'
           when a.amethod = 'NAV' then  '0' ||d.afeerate || '% GTTS ròng bình quân/tháng'
           when a.amethod = 'GTGD' then  '0' ||d.afeerate || '% GTGD'
        end as apackfeename,  -- biểu phí
        --d.adesc as apackfeename,
        to_char(a.atodate,'dd/mm/yyyy' )  ATODATE,
        a.amethod,
        a.acustaccount, --so tk khach, ng huy| p_cancelby
        a.apackfeeid,   --ma goi phi
        a.abrokercde,    --mã broker
        c.APROFILEIMAGE,
        d.amethod,
        a.astatus as statusFee,
        case when a.arealtodate is null then 0
		     when c.astatus = 2 then 1 -- Broker nghỉ việc
			 else 1  end
        as Dahuy -- 0 Đang hiệu lực, 1 : Chờ xác nhận hủy

   from TVDT.TTVDT_DINVESTINGINFO a
        inner join tvdt.TTVDT_BROKERPROFILE c on a.abrokercde = c.abrokercde
        inner join fee.vfee_packfee_tvdt d on a.apackfeeid = d.apackfeecde

   where
        a.acustaccount = p_custaccount
        and a.astatus in(1,3);
END;
```
### Danh sách mã phí + tên đang được Yết bởi broker
```sql
PROCEDURE sptvdt_brokerfeeprofile_list
  (
    p_abrokercde  in varchar2 default null,
    rs            out pkg_fpts_global.ref_cursor,
    rs2           out pkg_fpts_global.ref_cursor,
    rs3           out pkg_fpts_global.ref_cursor
)
  /*
    -- 2019-08-28 16:35:37 PhucVM
    -- Description: Danh sách mã phí + tên đang được Yết bởi broker
  */
as
v_isnonworkingday number;
begin
    begin
        select count(1) into v_isnonworkingday from marp.tmarp_nonbusday where anonbusdte=trunc(sysdate);
    exception
        when no_data_found then
        begin
            v_isnonworkingday := 0;
        end;
    end;

    open rs for
      SELECT
          to_char(a.abrkfeeid,'DD-MON-YYYY HH24:MI:SS.FF9') as ABRKFEEID,
          b.APACKFEECDE,
          case
              when b.amethod = 'DAILY' then   to_char((b.afeerate),'999,999,999,999') || ' đ/ngày'
              when b.amethod = 'MONTH' then   to_char((b.afeerate),'999,999,999,999') || ' đ/tháng'
              when b.amethod = 'WEEK' then   to_char((b.afeerate),'999,999,999,999')  || ' đ/tuần'
              when b.amethod = 'NAV' then  '0'  ||b.afeerate || '% GTTS ròng bình quân/tháng'
              when b.amethod = 'GTGD' then  '0' ||b.afeerate || '% GTGD'
          end as APACKFEENAME ,
         (b.APACKFEENAME || ' - ' ||
          case
              when b.amethod = 'DAILY' then   to_char((b.afeerate),'999,999,999,999') || ' đ/ngày'
              when b.amethod = 'MONTH' then   to_char((b.afeerate),'999,999,999,999') || ' đ/tháng'
              when b.amethod = 'WEEK' then   to_char((b.afeerate),'999,999,999,999')  || ' đ/tuần'
              when b.amethod = 'NAV' then  '0'  ||b.afeerate || '% GTTS ròng bình quân/tháng'
              when b.amethod = 'GTGD' then  '0' ||b.afeerate || '% GTGD'
          end
          ) as APACKFEENAMEDESC,
          b.AFEERATE,
          b.AMETHOD,
          case
              when b.amethod = 'DAILY' then   to_char((b.afeerate),'999,999,999,999') || ' đ/ngày'
              when b.amethod = 'MONTH' then   to_char((b.afeerate),'999,999,999,999') || ' đ/tháng'
              when b.amethod = 'WEEK' then   to_char((b.afeerate),'999,999,999,999')  || ' đ/tuần'
              when b.amethod = 'NAV' then  '0' ||b.afeerate || '% GTTS ròng bình quân/tháng'
              when b.amethod = 'GTGD' then  '0' ||b.afeerate || '% GTGD'
          end as ADESC,
          b.AMINVALUE,
          b.AMAXVALUE,
          a.aupdby as AUPDBY ,
          to_char(a.aupddte,'DD/MM/YYYY') as  AUPDDTE,
          c.astatus as statusFee,
          v_isnonworkingday as isnonworkingday,    -- check ngày hiện tại là ngày làm việc hay ngày nghỉ. 0: là ngày làm việc; 1: là ngày nghỉ lễ
          to_char(tvdt.fnctvdt_getbussdte(sysdate, 1),'dd/mm/yyyy') as nextworkingday --nextworkingday

      FROM TVDT.TTVDT_BROKERKLISTINGFEE  a
           inner join FEE.vfee_packfee_tvdt b on a.apackfeeid = b.apackfeecde
           left join TVDT.ttvdt_dinvestinginfo c on a.apackfeeid = c.apackfeeid
           inner join  TVDT.TTVDT_BROKERPROFILE d on a.abrokercde = d.abrokercde

      Where (a.ABROKERCDE=p_abrokercde) and d.astatus = '1';

     open rs2 for
         select (to_char(trunc(anonbusdte),'dd/mm/yyyy')) as anonbusdte
         from marp.tmarp_nonbusday
         where anonbusdte >= trunc(sysdate);

     open rs3 for
        select c.ABROKERCDE, c.ABROKERNAME,c.APROFILEIMAGE
        from  tvdt.ttvdt_brokerprofile c
        where (c.ABROKERCDE =  p_abrokercde) and c.astatus = 1;
END;
```
### kiểm tra đã sử dụng dịch vụ tư vấn đầu tư chưa.
```sql
PROCEDURE sptvdt_check_tvdt
   (
    p_aclientcode in varchar2, -- So TK: 058C123456

    p_returncode out number ,
    p_returnMess out varchar2
)
   IS
   v_checktvdt number(10);
/*
    -- Creat by: PHUCVM
    -- Description:kiểm tra đã sử dụng dịch vụ tư vấn đầu tư chưa.
*/
BEGIN
    select count(1) into v_checktvdt
    from ezopen.topen_dtradinginfo a
    where a.acustaccount = p_aclientcode and a.atrade_eztvdt = 1;

    if(v_checktvdt > 0) then
        p_returnMess:='Tài khoản đã đăng ký sử dụng dịch vụ tư vấn đầu tư';
        p_returncode:=1;
        return;
    else
        p_returnMess:='Tài khoản chưa ký đăng ký dịch vụ tư vấn đầu tư';
        p_returncode:=-1;
        return;
    end if;
END;
```
### lấy ra thông tin người dùng và broker để gửi mail cho khách hàng khi khách hủy dùng dịch vụ online
```sql
PROCEDURE sptvdt_delete_info_sent_mail
   (
      p_atblid        in varchar2,
      p_acancelbyuser in varchar2 default null,
      rs OUT pkg_fpts_global.ref_cursor
     )
   IS
   /*
     - 2019-08-16 18:21:28 PhucVM
     - lấy ra thông tin người dùng và broker để gửi mail cho khách hàng khi khách hủy dùng dịch vụ online
   */
    v_check  number(10);
    v_atblid timestamp(9);
    DSC      varchar (512);

BEGIN
      v_atblid:=TO_TIMESTAMP(p_atblid,'DD-MON-YYYY HH24:MI:SS.FF9');
      begin
        select count(1) into v_check
        from ttvdt_dinvestinginfo a
        where a.aid = v_atblid;
    end;
    --Không có tài khoản nào đăng ký TVDT thì return luôn
    if(v_check =0 ) then
        return;
    end if;

    begin
    OPEN rs FOR
        select b.aname,
               b.aemail      as EMAILCUSTOMER,
               e.aemail      as EMAILBROKER,
               e.abrokername as ABROKERNAME
        from  ttvdt_dinvestinginfo a
             inner join ezopen.topen_dcustomerinfo b on a.acustaccount = b.acustaccount
             --left join fee.vfee_broker e on e.abrokercde = a.abrokercde
             inner join fee.tfee_broker e on a.abrokercde = e.abrokercde
        where a.aid = v_atblid;
    end;

END;
```

### lấy thông tin gửi mail cho khách hàng
```sql
PROCEDURE sptvdt_get_info_sent_mail
   (
        p_abrokercde   in varchar2 default NULL, --id broker
        p_acustaccount in varchar2 default NULL, --stk khách hàng
        p_apackfeeid   in varchar2 default NULL, --mã gói phí

        preturncode out number,
        rs          OUT pkg_fpts_global.ref_cursor
   )
   IS
    /*
    -- Creator: 2019-11-28 10:21:21 PhucVM
    -- Description: lấy thông tin để gửi mail cho khách hàng.
    */
BEGIN
    open rs for
       select  to_char(a.aid,'DD-MON-YYYY HH24:MI:SS.FF9') as atblid,
                a.acustaccount as ACUSTACCOUNT,
                b.aname        as ANAME,
                a.abrokercde   as ABROKERCDE,
                a.apackfeeid   as APACKFEEID ,
                c.apackfeename,
                to_char( a.afromdate,'dd/mm/yyyy')as AFROMDATE,
                to_char(a.atodate,'dd/mm/yyyy' )  as ATODATE,
                a.amethod          as AMETHOD ,
                NVL(a.aquantity,0) as AQUANTITY ,
                NVL(a.amount,0)    as AMOUNT ,
                a.astatus,
                e.abrokername as ABROKERNAME,
                e.aemail      as AEMAIL ,
                e.aphone      as APHONE ,
                f.askype      as ASKYPE,
                b.aemail      as AEMAILTO,
                c.adesc       as ADESC

      from TTVDT_DINVESTINGINFO a
            inner join ezopen.topen_dcustomerinfo b on a.acustaccount = b.acustaccount
            inner join fee.vfee_packfee_tvdt c on c.APACKFEECDE = a.apackfeeid
            --left join fee.vfee_broker e on e.abrokercde = a.abrokercde
            inner join fee.tfee_broker e on a.abrokercde = e.abrokercde
            inner join TTVDT_BROKERPROFILE f on f.abrokercde = a.abrokercde

      where a.abrokercde     = p_abrokercde
          and a.acustaccount = p_acustaccount
          and a.apackfeeid   = p_apackfeeid
          and ( a.astatus    = 1 OR a.astatus = 3);
        preturncode:=1;
END;
```

### lấy thông tin ứng viên
```sql
PROCEDURE sptvdt_infoadvisory
    (
        pIDABROKERCDE   IN VARCHAR2,
        rs OUT PKG_FPTS_GLOBAL.ref_cursor
    )
   IS
   /*
     - 2019-08-16 18:21:28 PhucVM
     - Description: Lấy tên thông tin ứng viên
   */
BEGIN
 OPEN rs FOR
    select ABROKERNAME,
           ATITLE,
           (extract(year from sysdate)- AYEAROFBIRTH) as YearOld,
           (extract(year from sysdate) - AYEAROFCERT) as AyearOfcert,
           AYEAROFCERT,
           AINVESTINGTYPE,
           ASKYPE,
           APROFILEIMAGE,
           ADESC

        from TTVDT_BROKERPROFILE P
            where(p.ABROKERCDE = pIDABROKERCDE);

END;
```

### lấy thông tin ứng viên
```sql
PROCEDURE sptvdt_infoadvisory_get
    (
        pIDABROKERCDE   IN VARCHAR2,
        rs OUT PKG_FPTS_GLOBAL.ref_cursor
    )
   IS
   /*
     - 2019-08-16 18:21:28 PhucVM
     - Description: Lấy tên thông tin ứng viên
     --tên, chức danh, tuổi, số năm kinh nghiệm, skyper, mô tả, mail, sdt,khu vực, điểm, đánh giá, ngày
     -- đnáh giá, tên báo cáo tvdt, id báo cáo.
     --pIDABROKERCDE = HIENTTT
   */
BEGIN
 OPEN rs FOR

    select
            NVL(p.asector,'-1') as asector,
            NVL(p.asectoren,'-1') as asectoren,
            p.aprofileid,
            p.abrokercde,
            P.ABROKERNAME,
            NVL(P.ATITLE,'-1') as ATITLE,
            NVL((extract(year from sysdate) - P.AYEAROFBIRTH),'-1') as YearOld,
           (extract(year from sysdate) - P.AYEAROFCERT + 1) as AyearOfcert,
           NVL(C.investingtypename,'-1')   as investingtypename,
           NVL(C.investingtypenameen,'-1') as investingtypenameen,
           NVL(P.ASKYPE,'-1') as ASKYPE,
           NVL(P.ADESC,'-1') as ADESC,
           p.aprofileimage,
           NVL(B.aemail,'-1') as AEMAIL,
           NVL(B.aphone,'-1') as APHONE,
           B.ADEPTNAME as ADEPTNAME,
           B.ACOSTCENTER,
           ROUND(avg( NVL(a.ARATEPOINT,0)),1)  as MediumScore,
           count(a.ARATEPOINT) as RatingNumber

    from TTVDT_BROKERPROFILE P left join FEE.VFEE_BROKER B on P.abrokercde = B.abrokercde
        left join tvdt.TTVDT_PINVESTINGTYPELIST D on D.investingbrokercde = P.abrokercde
        left join tvdt.TTVDT_PINVESTINGTYPE c on c.INVESTINGTYPECDE = D.investingtypecde
        left join TVDT.TTVDT_DBROKERRATE a on  b.abrokercde=  a.abrokercde

where(p.ABROKERCDE = pIDABROKERCDE) and P.astatus = '1'
    group by p.asector,p.asectoren,p.aprofileid,  p.abrokercde, P.ATITLE, P.ABROKERNAME, P.AYEAROFBIRTH
             ,P.AYEAROFCERT, C.investingtypename, C.investingtypenameen,P.ASKYPE
             , P.ADESC, p.aprofileimage, B.aemail, B.aphone,B.ADEPTNAME, B.ACOSTCENTER;

END;
```

## search
```sql
PROCEDURE sptvdt_list_advisorylist2
     (
            --search
            p_abrokername      in nvarchar2,    -- tên chuyên viên
            p_investingtypecde in varchar2,     -- trường phái đầu tư
            p_acost            in varchar2,     -- khu vực
            p_AYEAROFCERT_min  in number,       /* -1: ALL , 1/3/6/10 năm  */
            p_AYEAROFCERT_max  in number,       /* -1: ALL , 2/5/10/100 năm*/
            /*p_pageIndex        in number,        --cái truyền lên sau mỗi lần click
            p_pageSize         in number , */     --hiển thị 10 bản ghi 1 lần ex p_pageSize := 10
            p_listbrk_rand     in varchar2,  --HUNGNQ,TUCTT,THAODTP,NGANNK,ANHPD

            p_count out number,
            rs      OUT pkg_fpts_global.ref_cursor
      )
       IS
        /*
         2019-08-20 14:51:32 AnhNK,
         2019-09-20 17:22:19 PhucVM update
         Description: Lấy danh sách ứng viên
                     : Tìm kiếm danh sách ứng viên theo dk
                     : lấy ra số bản ghi brolek theo đk truyền vào
                     : sử dụng cả cho lúc load trang lấy danh sách broker
         biến khu vực truyền vào 'all - ALL' & 'HN - 1' or 'DN - 3' or 'HCM - 2'
         --*Chỉ lấy ra danh sách broker đã được niêm yết phí*--
       */
       v_count number; --đếm
BEGIN

    begin
        select count(1) into v_count
    from (
        select  a.APROFILEID,
              a.abrokercde,
              a.ABROKERNAME, --tên
              NVL(a.atitle,-1) as atitle, --chuc danh
              b.acostcenter as ADEPTNAME,   -- khu vuc
              TO_CHAR(extract(year from sysdate) - to_number(a.AYEAROFCERT) + 1) as AYEAROFCERT,
              ROUND(avg( NVL(d.ARATEPOINT,-1)),1) as ARATEPOINT --diem trung binh

      from TVDT.TTVDT_BROKERPROFILE a
           inner join FEE.VFEE_BROKER b on a.abrokercde = b.abrokercde
           left join TVDT.TTVDT_DBROKERRATE d on d.abrokercde = a.abrokercde
           left join TVDT.TTVDT_PINVESTINGTYPELIST f on f.investingbrokercde = a.abrokercde
           left join tvdt.TTVDT_PINVESTINGTYPE e on e.INVESTINGTYPECDE = f.investingtypecde
           inner join tvdt.TTVDT_BROKERKLISTINGFEE p on a.abrokercde = p.abrokercde
      where
        (INSTR(a.abrokername,p_abrokername)> 0 or p_abrokername is null)  --ten
         and (INSTR(e.INVESTINGTYPECDE,p_investingtypecde) > 0 or p_investingtypecde is null) --truong phai
         and (b.acostcenter=p_acost or p_acost ='all') --Khu vực
         and ((p_AYEAROFCERT_min = -1) or (extract(year from sysdate) - a.AYEAROFCERT +1)>=p_AYEAROFCERT_min)
         and ((p_AYEAROFCERT_max = -1) or (extract(year from sysdate) - a.AYEAROFCERT +1)<=p_AYEAROFCERT_max)
         and  a.astatus = '1'

      group by a.APROFILEID,
                 a.abrokercde,
                 a.ABROKERNAME, --tên
                 a.atitle, --chuc danh
                 b.acostcenter,   -- khu vuc
                 a.AYEAROFCERT
    );
    exception
        when no_data_found then
        begin
           p_count := 0;
        end;

    end;
   p_count := v_count;
open rs for
 select    g.APROFILEID,
                  g.abrokercde,
                  g.ABROKERNAME,--tên
                  g.ADEPTNAME,   -- khu vuc
                  g.atitle,
                  g.AYEAROFCERT, --nam kinh nghiem
                  g.ARATEPOINT as ARATEPOINT, --diem trung binh
                  rownum as stt
        from(
             select  a.APROFILEID,
                      a.abrokercde,
                      a.ABROKERNAME, --tên
                      NVL(a.atitle,-1) as atitle, --chuc danh
                      b.acostcenter as ADEPTNAME,   -- khu vuc
                      TO_CHAR(extract(year from sysdate) - to_number(a.AYEAROFCERT) + 1) as AYEAROFCERT,
                      ROUND(avg( NVL(d.ARATEPOINT,-1)),1) as ARATEPOINT --diem trung binh

             from TVDT.TTVDT_BROKERPROFILE a
                   inner join FEE.VFEE_BROKER b on a.abrokercde = b.abrokercde
                   left join TVDT.TTVDT_DBROKERRATE d on d.abrokercde = a.abrokercde
                   left join TVDT.TTVDT_PINVESTINGTYPELIST f on f.investingbrokercde = a.abrokercde
                   left join tvdt.TTVDT_PINVESTINGTYPE e on e.INVESTINGTYPECDE = f.investingtypecde
                   inner join tvdt.TTVDT_BROKERKLISTINGFEE p on a.abrokercde = p.abrokercde
             where
                  (INSTR(a.abrokername,p_abrokername)> 0 or p_abrokername is null)  --ten
                 and (INSTR(e.INVESTINGTYPECDE,p_investingtypecde) > 0 or p_investingtypecde is null) --truong phai
                 and (b.acostcenter=p_acost or p_acost ='all') --Khu vực
                 and ((p_AYEAROFCERT_min = -1) or (extract(year from sysdate) - a.AYEAROFCERT +1)>=p_AYEAROFCERT_min)
                 and ((p_AYEAROFCERT_max = -1) or (extract(year from sysdate) - a.AYEAROFCERT +1)<=p_AYEAROFCERT_max)
                 and  a.astatus = '1'
                 and (instr(p_listbrk_rand,a.abrokercde||',')=0 or p_listbrk_rand is null)
             group by a.APROFILEID,
                         a.abrokercde,
                         a.ABROKERNAME, --tên
                         a.atitle, --chuc danh
                         b.acostcenter,   -- khu vuc
                         a.AYEAROFCERT
             order by dbms_random.value ) g
             where rownum <=10



      --order by dbms_random.value
      ;
END;
```

### lấy ra top 3 đánh giá
```sql
PROCEDURE sptvdt_rate_broker_list
   (
        p_abrokercde in varchar2,
        rs OUT pkg_fpts_global.ref_cursor
    )
   IS

    --lấy ra top 3 đánh giá của broker
    --2019-10-01 12:17:55 PhucVM

BEGIN
    OPEN rs FOR
    select
        p.acustaccount as acustaccount,
        p.aratepoint   as aratepoint,
        p.aratecmt     as aratecmt,
        p.acreatedate  as acreatedate
    from(
            select a.acustaccount,
                   a.aratepoint,
                   a.aratecmt,
                   to_char(a.acreatedate,'DD/MM/YYYY HH24:MI') as acreatedate
            from ttvdt_dbrokerrate a
            where (a.abrokercde = p_abrokercde)and (a.aratecmt is not null)
            order by a.abrokerrateid desc
            --order by a.acreatedate desc
        )p
    where rownum <=3;
END;
```