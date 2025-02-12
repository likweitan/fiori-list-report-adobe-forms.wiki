In this exercise, you will create an ABAP package and database table. In your database table you will define all important fields. To fill all your database table fields, you will create an ABAP class and run it. With the transactional UI services you will be able to define all your UI services in one step. This includes the data model, projection view, service definition and service binding. Afterwards you will check your Travel application with the SAP Fiori elements preview.

## Step 1: Create Database Table
Create a database tabletable to store the Travel data.A Travel entity defines general travel data, such as the agency ID or customer ID, overall status of the travel booking, and the price of travel.

1. Right-click on your ABAP package `ZRAP100_###` and select New > Other ABAP Repository Object from the context menu.
2. Search for database table, select it, and click Next >.
3. Maintain the required information (`###` is your group ID) and click Next >.

- Name: `ZRAP100_ATRAV###`
- Description: Travel data

![image](https://github.com/user-attachments/assets/7e30b087-b1a6-4392-8154-9f868ccf2e90)

4. Select a transport request, and click Finish to create the database table.
5. Replace the default code with the code snippet provided below and replace all occurrences of the placeholder ### with your group ID using the Replace All function (CTRL+F).

```abap
@EndUserText.label : 'Travel data'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zrap100_atrav### {
  key client            : abap.clnt not null;
  key travel_id         : /dmo/travel_id not null;
  agency_id             : /dmo/agency_id;
  customer_id           : /dmo/customer_id;
  begin_date            : /dmo/begin_date;
  end_date              : /dmo/end_date;
  @Semantics.amount.currencyCode : 'zrap100_atrav###.currency_code'
  booking_fee           : /dmo/booking_fee;
  @Semantics.amount.currencyCode : 'zrap100_atrav###.currency_code'
  total_price           : /dmo/total_price;
  currency_code         : /dmo/currency_code;
  description           : /dmo/description;
  overall_status        : /dmo/overall_status;
  attachment            : /dmo/attachment;
  mime_type             : /dmo/mime_type;
  file_name             : /dmo/filename;
  created_by            : abp_creation_user;
  created_at            : abp_creation_tstmpl;
  local_last_changed_by : abp_locinst_lastchange_user;
  local_last_changed_at : abp_locinst_lastchange_tstmpl;
  last_changed_at       : abp_lastchange_tstmpl; 
}    
```
6. Save ![image](https://github.com/user-attachments/assets/6c931856-9f64-4766-b6f0-8a466d700938) and activate ![image](https://github.com/user-attachments/assets/d41b8e90-afeb-43a6-a190-1f3418305e81) the changes.

## Step 2: Create Interface View

## Step 3: Create Interface View

## Step 4: Create Interface View

## Step 5: Create Class

## Step 6: Create Service Definition

## Step 7: Create Service Definition

## Step 8: Create Service Definition