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
