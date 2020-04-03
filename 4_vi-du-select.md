```sql
create procedure sptmarppackage_get( 
    papackcde   in  varchar2,
    rs          out pkg_fpts_global.ref_cursor
) as
begin     
    open rs for
        select apackid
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
            ,amodifieddte
        from tmarppackage G
        where apackcde=papackcde;
END;
```