```sql
----------------------------
--1.	Ưu tiên update trước
----------------------------
begin
  update employees
  set .... 
  where employee_id = i_employee_id;

  if sql%rowcount = 0 then -- no rows were updated, so the record does not exist
    insert into employees (  ... )
    values ( .... );
  end if;
end;
----------------------------
--2.	Ưu tiên insert trước
----------------------------
begin
  begin
    insert into employees ( ... )
    values ( ... )
  exception
    when dup_val_on_index then
      update employees 
      set  ....
      where employee_id = i_employee_id
  end;
end;
```