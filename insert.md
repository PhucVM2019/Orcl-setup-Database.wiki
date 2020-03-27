### gộp sp 👍 
```sql
PROCEDURE sptvdt_adviceinvest_appr
(
    p_atblid         in varchar2,  -- ID
    p_acreatbyappr   in varchar2,  -- người phê duyệt
    p_aclientcode    in varchar2,  -- STK
    p_amount         in number,    -- Số tiền
    p_amethod        in varchar2,  -- Loại Thu (GTGD,DAILY,WEEK,'MONTH',NAV)
    p_apackfeecode   in varchar2,  -- Mã phí TVĐT
    p_aquantity      in number,    -- Hệ số: Số ngày, tuần, tháng
    p_abrokerid      in varchar2,  -- BrokerCDE
    p_afromdate      in varchar2,  -- Từ ngày
    p_atodate        in varchar2,  -- Đến ngày
    p_aregby         in varchar2,  -- Người đăng ký
    p_aratio         in varchar2,  -- Tỉ lệ phí/mức phí

    p_returncode    out number,
    p_returnmess    out varchar2
)

    /*
    -- Creator: DucKT
    -- Description: Phê duyệt đăng ký TVDT
    -- Page: eztvdt/Pages/Account/AdviceInvest_Approve.aspx
    */
is
  v_check number(10);
  v_atblid timestamp(9);
  v_returnmess varchar2 (100);
  v_returncode  number(10);
  v_feestatus number(20);
  v_feestatusfor number(20);

begin
/*   if (to_number(to_char(sysdate,'hh24')) > 15) then
        p_returncode:=-1;
        p_returnmess:= 'Vui lòng phê duyệt trước 16h00 hàng ngày !';
        return;
    end if;*/

    v_atblid:=TO_TIMESTAMP(p_atblid,'DD-MON-YYYY HH24:MI:SS.FF9');
    begin
        select count(1) into v_check
        from TTVDT_DINVESTINGINFO d
        where  d.aid = v_atblid
        and d.astatus = 0;
    end;

    if (v_check = 0) then
        p_returncode := -1;
        p_returnmess := 'Không có tài khoản nào đăng ký TVDT !';
        return;

    end if;

    begin -- đăng ký 15h - 16h
        select count(1) into v_feestatus
        from TTVDT_DINVESTINGINFO d
        where  d.aid = v_atblid
        and d.astatus = 0 and d.afeestatus = 0 and d.aplace = 0;
    end;
    begin -- Mốc 16h
        select count(1) into v_feestatusfor
        from TTVDT_DINVESTINGINFO d
        where  d.aid = v_atblid
        and d.astatus = 0 and d.afeestatus = -1 and d.aplace = 0;
    end;

    if (v_feestatusfor = 0) then -- bản ghi đăng ký trước 16h
        if (p_amethod = 'DAILY' or p_amethod = 'MONTH' or p_amethod = 'WEEK') then
            begin
                if (to_char(sysdate,'hh24') > 15) then
                    p_returncode:=-1;
                    p_returnmess:= 'Vui lòng phê duyệt trước 16h00 hàng ngày !';
                    return;
                end if;
            end;
            trd.sptrd_advisoryfee
            (
                 pclientcode=> p_aclientcode,
                 ptvdtfeeID=>p_atblid,
                 pamount=> p_amount,
                 ptype=> 3,
                 perrcode=>v_returncode,
                 preturnmess=>v_returnmess
             );
            if (v_returncode = 0) then -- Thu thành công

                if (v_feestatus = 0) then -- đăng ký trước 15h

                      -- Cung cấp thông tin thu phí cho EzFee
                    fee.spfee_feecomm_reg_i
                    (
                         p_aid=>p_atblid,
                         p_aclientcode=>p_aclientcode,
                         p_packfeecode=>p_apackfeecode,
                         p_feerate =>  p_aratio,
                         p_feetype=>p_amethod,
                         p_quantity=>p_aquantity,
                         p_brokerid=>p_abrokerid,
                         p_fromdate=>p_afromdate,
                         p_todate=>p_atodate,
                         p_regby=>p_aregby,
                         p_status=>1,
                         preturncode=>v_returncode,
                         preturnmess=>v_returnmess
                    );

                    if (v_returncode = 1) then -- Insert fee thành công
                       update ttvdt_dinvestinginfo
                           set astatus = 1, --Tình trạng: -1 bị từ chối, 0 chờ phê  duyệti, 1 có hiệu lực, 2  Hết hiệu lực,
                            acreatbyappr = p_acreatbyappr,
                            aaprovedate = sysdate,
                            apayfixuser = p_acreatbyappr, -- người thu phí trả trước
                            apayfixdate = sysdate     -- ngày thu phí
                        where aid = v_atblid;

                        v_returncode := 1;
                        v_returnmess := 'Success !';

                    else
                        rollback;
                        p_returncode:=  v_returncode;
                        p_returnmess := v_returnmess; --'Có lỗi insert thông tin đăng ký xuống fee ' ||
                        return;
                    end if;

                else  -- đăng ký 15h - 16h
                     -- Cung cấp thông tin thu phí cho EzFee
                    fee.spfee_feecomm_reg_i
                    (
                         p_aid=>p_atblid,
                         p_aclientcode=>p_aclientcode,
                         p_packfeecode=>p_apackfeecode,
                         p_feerate =>  p_aratio,
                         p_feetype=>p_amethod,
                         p_quantity=>p_aquantity,
                         p_brokerid=>p_abrokerid,
                         p_fromdate=>p_afromdate,
                         p_todate=>p_atodate,
                         p_regby=>p_aregby,
                         p_status=>3,
                         preturncode=>v_returncode,
                         preturnmess=>v_returnmess
                    );
                    if (v_returncode = 1) then -- Insert fee thành công
                        -- Update tình trạng tại EzTVDT
                        update ttvdt_dinvestinginfo
                        set astatus = 3, --Tình trạng: -1 bị từ chối, 0 chờ phê  duyệti, 1 có hiệu lực, 2  Hết hiệu lực,
                            acreatbyappr = p_acreatbyappr,
                            aaprovedate = sysdate,
                            apayfixuser = p_acreatbyappr, -- người thu phí trả trước
                            apayfixdate = sysdate,     -- ngày thu phí
                            afeestatus = 1 -- đã thu front
                        where aid = v_atblid;

                        v_returncode := 1;
                        v_returnmess := 'Success !';

                    else
                        rollback;
                        p_returncode:=  v_returncode;
                        p_returnmess := v_returnmess; --'Có lỗi insert thông tin đăng ký xuống fee ' ||
                        return;
                    end if;
                end if;

            else -- Thu lỗi
                rollback;
                p_returncode:= v_returncode;
                p_returnmess := v_returnmess; --'Có lỗi khi thu phí ' ||
                return;
            end if;

        else -- NAV,GTGD

            -- Update tình trạng tại EzTVDT
            if (v_feestatus = 0) then -- đăng ký trước 15h
                  -- Cung cấp thông tin thu phí cho EzFee
                fee.spfee_feecomm_reg_i
                (
                     p_aid=>p_atblid,
                     p_aclientcode=>p_aclientcode,
                     p_packfeecode=>p_apackfeecode,
                     p_feerate =>  p_aratio,
                     p_feetype=>p_amethod,
                     p_quantity=>p_aquantity,
                     p_brokerid=>p_abrokerid,
                     p_fromdate=>p_afromdate,
                     p_todate=>p_atodate,
                     p_regby=>p_aregby,
                     p_status=> 1,
                     preturncode=>v_returncode,
                     preturnmess=>v_returnmess
                 );

               if (v_returncode = 1) then -- Insert fee thành công
                     update ttvdt_dinvestinginfo a
                    set a.astatus = 1, --Tình trạng: -1 bị từ chối, 0 chờ phê  duyệti, 1 có hiệu lực, 2  Hết hiệu lực,
                        a.acreatbyappr = p_acreatbyappr,
                        a.aaprovedate = sysdate
                    where a.aid = v_atblid;

                    v_returncode := 1;
                    v_returnmess := 'Success !';

                else
                    rollback;
                    p_returncode:=  v_returncode;
                    p_returnmess := v_returnmess; --'Có lỗi insert thông tin đăng ký xuống fee ' ||
                    return;
                end if;


            else -- đăng ký  15h - 16h


                  -- Cung cấp thông tin thu phí cho EzFee
                fee.spfee_feecomm_reg_i
                (
                     p_aid=>p_atblid,
                     p_aclientcode=>p_aclientcode,
                     p_packfeecode=>p_apackfeecode,
                     p_feerate =>  p_aratio,
                     p_feetype=>p_amethod,
                     p_quantity=>p_aquantity,
                     p_brokerid=>p_abrokerid,
                     p_fromdate=>p_afromdate,
                     p_todate=>p_atodate,
                     p_regby=>p_aregby,
                     p_status=> 3,
                     preturncode=>v_returncode,
                     preturnmess=>v_returnmess
                );
                if (v_returncode = 1) then -- Insert fee thành công
                    -- Update tình trạng tại EzTVDT
                    update ttvdt_dinvestinginfo
                    set astatus = 3, --Tình trạng: -1 bị từ chối, 0 chờ phê  duyệt, 1 có hiệu lực, 2  Hết hiệu lực,
                        acreatbyappr = p_acreatbyappr,
                        aaprovedate = sysdate,
                        afeestatus = 1 -- đã thu
                    where aid = v_atblid;

                    v_returncode := 1;
                    v_returnmess := 'Success !';

                else
                    rollback;
                    p_returncode:=  v_returncode;
                    p_returnmess := v_returnmess; --'Có lỗi insert thông tin đăng ký xuống fee ' ||
                    return;
                end if;

            end if;

        end if;
    else -- bản ghi đăng ký sau 16h
       if (v_feestatusfor = 1) then -- bản ghi đăng ký sau 16h
             if (p_amethod = 'NAV' or p_amethod = 'GTGD') then
                 -- Cung cấp thông tin thu phí cho EzFee
                fee.spfee_feecomm_reg_i
                (
                     p_aid=>p_atblid,
                     p_aclientcode=>p_aclientcode,
                     p_packfeecode=>p_apackfeecode,
                     p_feerate =>  p_aratio,
                     p_feetype=>p_amethod,
                     p_quantity=>p_aquantity,
                     p_brokerid=>p_abrokerid,
                     p_fromdate=>p_afromdate,
                     p_todate=>p_atodate,
                     p_regby=>p_aregby,
                     p_status=> 3,
                     preturncode=>v_returncode,
                     preturnmess=>v_returnmess
                );
                 IF v_returncode = 1 THEN
                    update ttvdt_dinvestinginfo
                    set astatus = 3, --Tình trạng: -1 bị từ chối, 0 chờ phê  duyệt, 1 có hiệu lực, 2  Hết hiệu lực, 3 chờ hiệu lực
                        acreatbyappr = p_acreatbyappr,
                        aaprovedate = sysdate,
                        afeestatus = 1 -- đã thu
                    where aid = v_atblid;
                    v_returncode := 1;
                    v_returnmess := 'Success !';

                 else --'Có lỗi insert thông tin đăng ký xuống fee ' ||

                    rollback;
                    p_returncode:=  v_returncode;
                    p_returnmess := v_returnmess; --'Có lỗi insert thông tin đăng ký xuống fee ' ||
                    return;

                 END IF;

             else -- Gói trả trước: đầu ngày hôm sau thu thành công mới cập nhật về Fee
                 begin
                    trd.sptrd_advisoryfee
                    (
                         pclientcode=> p_aclientcode,
                         ptvdtfeeID=>p_atblid,
                         pamount=> p_amount,
                         ptype=> 1, -- 1 Treo, 2 Nha, 3 Thu back, 4 thu front
                         perrcode=>v_returncode,
                         preturnmess=>v_returnmess
                     );
                    if (v_returncode = 0) then -- Treo thành công
                          update ttvdt_dinvestinginfo
                           set astatus = 3, --Tình trạng: -1 bị từ chối, 0 chờ phê  duyệt, 1 có hiệu lực, 2  Hết hiệu lực, 3 chờ hiệu lực
                            acreatbyappr = p_acreatbyappr,
                            aaprovedate = sysdate
                         where aid = v_atblid;

                         v_returncode := 1;
                         v_returnmess := 'Success !';

                    else -- Treo lỗi
                        p_returncode:= v_returncode;
                        p_returnmess := v_returnmess; --'Có lỗi khi treo phí ' ||
                        return;
                    end if;

                 end;
             end if;
       end if ;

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

end;
```
### Đăng ký tư vấn đâu tư
```sql
PROCEDURE sptvdt_adviceinvest_ins
   (
      p_acustAccount    in varchar2, -- Số TK : 058C123456
      p_afromDate       in varchar2, -- Ngày bắt đầu hiệu lực
      p_atoDate         in varchar2, -- Ngày kết thúc hiệu lực
      p_acreatbyUser    in varchar2, -- Ngày tạo
      p_abrokerCDE      in varchar2, -- BrokerCDE
      p_apackFeeid      in varchar2, -- Mã gói phí
      p_amethod         in varchar2, -- Phương thức: NAV, GTGD, MONTH, DAILY, WEEK
      p_aquantity       in number,   -- Hệ số: 1 ngày, 1 tuần, 1 tháng
      p_amount          in number,   -- Số tiền
      p_afeerate        in float default null,   -- Tỷ lệ phí

      preturncode       out number,
      preturnMess       out varchar2
    )
   /*
     - CreatBy: DucKT
     - Description: Đăng ký tư vấn đâu tư
     - Pages: Pages/Account/AdviceInvest_Add.aspx
   */
as
  v_check      number(20);
  v_checktvdt  number(20);
  v_checkBr    number(20);
  v_returnmess varchar2 (100);
  v_returncode number(10);
  --v_apprDate   date;
  v_afeesatuss number (10);
  v_fromdate date:=to_date(p_afromDate,'dd/mm/yyyy');
  v_todate date:=to_date(p_atoDate,'dd/mm/yyyy');
BEGIN
   begin
      select count(1) into v_checktvdt from ezopen.topen_dtradinginfo a where a.acustaccount = p_acustAccount and a.atrade_eztvdt = 1;
        if(v_checktvdt=0) then
            preturnMess:='Tài khoản chưa đăng ký dịch vụ EzTVDT !';
            preturncode:=-1;
        return;
        end if;
   end;
   begin
        select count(1) into v_check from TTVDT_BROKERKLISTINGFEE a where a.abrokercde = p_abrokerCDE;
        if(v_check=0) then
            preturnMess:='Không tồn tại Broker có ID: '||p_abrokerCDE;
            preturncode:=-1;
        return;
        end if;

        select count(1) into v_checkBr
        from TVDT.TTVDT_DINVESTINGINFO a
        where a.acustaccount = p_acustAccount
        and a.astatus in (0,1,3)
        and a.abrokercde = p_abrokerCDE
        and a.atodate >= v_fromdate
        ;
        if(v_checkBr > 0) then
            preturnmess:='Đã tồn tại gói đăng ký tương ứng với Broker ' || p_abrokerCDE ||' ';
            preturncode:= -1;
            return;
        end if;
    end;
    begin
         if ((to_char(sysdate,'hh24') >= 15) and v_fromdate = trunc(sysdate)) then
            preturnmess:='Ngày bắt đầu hiệu lực phải là ngày làm việc kế tiếp, vui lòng thực hiện đăng ký lại! ';
            preturncode:= -1;
            return;
         end if;
    end;

    begin
        if ((to_char(sysdate,'hh24') > 14)and (to_char(sysdate,'hh24') < 16)) then
           v_afeesatuss := 0;
        else
             if ((to_char(sysdate,'hh24') > 15)) then
             v_afeesatuss := -1;
             end if;
        end if;
    end;

    -- treo: 1: treo,2: nhả ,3:thu khi duoc phe duyet, 4:thu cho TH dang ki online
    if (p_amethod = 'DAILY' or p_amethod = 'MONTH' or p_amethod = 'WEEK') then
          -- Treo phí
          trd.sptrd_advisoryfee
            (
                 pclientcode=> p_acustAccount,
                 ptvdtfeeID => '', -- Treo tien truyen id null
                 pamount=> p_amount,
                 ptype=> 1, -- treo: 1: treo, 2: nhả ,3:thu khi duoc phe duyet, 4:thu cho TH dang ki online
                 perrcode=>v_returncode,
                 preturnmess=>v_returnmess
             );
             if (v_returncode = 0) then -- Treo phí thành công
                   insert into TVDT.TTVDT_DINVESTINGINFO
                   (
                        aid,
                        acustaccount,
                        acreatdate,
                        afromdate,
                        atodate,
                        aaprovedate,
                        acreatbyappr,
                        acreatbyuser,
                        acancelbyuser,
                        acanceldate,
                        abrokercde,
                        apackfeeid,
                        aplace,
                        astatus,
                        amethod,
                        aquantity,
                        amount,
                        afeestatus
                        , afeerate
                   )
                   values (
                        SYSTIMESTAMP,
                        p_acustAccount,
                        sysdate ,
                        v_fromdate,
                        v_todate,
                        null, -- v_apprDate, -- Time approve
                        null,
                        p_acreatbyUser,
                        null,
                        null,
                        p_abrokerCDE,
                        p_apackFeeid,
                        0, -- 0 floor, 1 internet
                        0, -- 0 Chờ duyệt
                        p_amethod,
                        p_aquantity,
                        p_amount,
                        v_afeesatuss
                        ,p_afeerate
                     );


                 v_returncode:=sql%rowcount;
                 v_returnmess:='Thông tin được cập nhật thành công, chờ phê duyệt!';
             end if;
    else
        -- Insert thông tin
        insert into TVDT.TTVDT_DINVESTINGINFO
        (
            aid,
            acustaccount,
            acreatdate,
            afromdate,
            atodate,
            aaprovedate,
            acreatbyappr,
            acreatbyuser,
            acancelbyuser,
            acanceldate,
            abrokercde,
            apackfeeid,
            aplace,
            astatus,
            amethod,
            aquantity,
            amount,
            afeestatus
            , afeerate
       )
       values (
            SYSTIMESTAMP,
            p_acustAccount,
            sysdate ,
            v_fromdate,
            v_todate,
            null,
            null,
            p_acreatbyUser,
            null,
            null,
            p_abrokerCDE,
            p_apackFeeid,
            0, -- 0 Floor, 1 Internet
            0, -- 0 chờ duyệt
            p_amethod,
            p_aquantity,
            p_amount,
            v_afeesatuss
            ,p_afeerate
         );

        v_returncode:=sql%rowcount;
        v_returnmess:='Thông tin được cập nhật thành công, chờ phê duyệt!';
    end if;

   preturncode:= v_returncode;
   preturnMess:= v_returnmess;
   commit;

EXCEPTION
    WHEN others THEN
       rollback ;
        preturncode:=-1;
        preturnMess:=sqlcode || ': ' || sqlerrm;
END;
```
### hủy dịch vụ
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