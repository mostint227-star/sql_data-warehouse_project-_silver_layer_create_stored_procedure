# sql_data-warehouse_project-_silver_layer_create_stored_procedure
Building a Modern data warehouse with SQL server,including ETL processes, Data Modeling,and analytics.
--------------------------------------------------------------------------
create or  alter procedure silver.load_silver
as begin
declare @start_time datetime, @end_time datetime, @batch_start_time datetime,
@batch_end_time datetime;
begin try
set @batch_start_time=getdate();
print'==================================================================';
print'loading silver layer'
print'==================================================================';
print'==================================================================';
print'loading crm tables'
print'==================================================================';
---loading silver.crm_cust_info
set @start_time=getdate();
print'>>truncating table: silver_crm_cust_info';
truncate table silver.crm_cust_info;
print'>>inserting data into:silver.crm_cust_info';
insert into silver.crm_cust_info(
cst_id,
cst_key,
cst_first_name,
cst_last_name,
cst_marital_status,
cst_gender,
cst_create_date)
select
cst_id,
cst_key,
trim(cst_firstname)as cst_firstname,
trim(cst_lastname)as cst_lastname,
case when upper(trim(cst_marital_status))='S'then 'single'
when upper(trim(cst_marital_status))='M'then 'Married'
else'n/a'
end as cst_marital_status,
case when upper(trim(cst_gndr))='F'then 'Female'
when upper(trim(cst_gndr))='M'then 'Male'
else 'n/a'
end as cst_gndr,
cst_create_date
from(
select*,
ROW_NUMBER()over(partition by cst_id order by cst_create_date desc)as flag_last
from BRONZE.crm_cust_info
where cst_id is not NULL
)t
END TRY

BEGIN CATCH
    print'================================================='
    PRINT 'Error Message: ' + ERROR_MESSAGE();
    print'Error Message: ' +cast(error_number()as nvarchar);
    PRINT 'Error Message: ' + CAST(error_state() AS nvarchar);
    print'================================================='
end catch
end
