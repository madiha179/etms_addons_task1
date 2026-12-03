# etms_addons_task

## ETMS Addons is a custom Frappe application that extends ERPNext with additional functionalities to support inventory management, stock operations, sales, purchasing, and pricing workflows.

# DocTypes 
![alt text](image.png)
## Custom Fields
# *custom_etdons_current_customer_balance* -> *Sales Invoice* 
-> *fieldtype*:*Currency* 
-> *label*:*Current Customer Balance*
---------------------------------------------------------------------------------------------------------------
# *custom_etdons_customer_balance_after_invoice* -> *Sales Invoice*  
-> *fieldtype*:*Currency*
-> *label*:*Customer Balance (After Invoice)*
---------------------------------------------------------------------------------------------------------------
# *etdons_qrcode_gate_check_date* -> *Sales Invoice* 
-> *fieldtype*:*Datetime*
-> *label*:*QRCode Gate Check Date*
---------------------------------------------------------------------------------------------------------------
# *etdons_is_qrcode_gate_checked* -> *Sales Invoice*
-> *fieldtype*:*Check*
-> *label*:*Is QRCode Gate Checked*
---------------------------------------------------------------------------------------------------------------
# *etdons_actual_qty_check_warehouse* -> *Purchase Receipt Item*
-> *fieldtype*:*Link*
-> *label*:*Actual Qty Check Warehouse* -> *options*-> *Warehouse*
---------------------------------------------------------------------------------------------------------------
# *etdons_actual_qty* -> *Purchase Receipt Item*
-> *fieldtype*:*Float*
-> *label*:*Actual Qty*
---------------------------------------------------------------------------------------------------------------
## events Folder

### payment_entry.py file

### *on_submit(doc,event)* :

#### Functionality -> use to check paymet type
- if payment_type is receive will calculate paid_from_account_balance
- paid_from_account_balance= doc.paid_from_account_balance - doc.paid_amount
---------------------------------------------------------------------------------------------------------------
### purchase_receipt.py file

### *validate(doc: Document, method: str)* :

#### Functionality -> It retrieves the actual available quantity of a specific item in a specific warehouse and places it into a field within each item entry in the document.
- loop through all items within the doc
- in each start of a loop will make etdons_actual_qty = 0 -> This ensures that if no warehouse is specified or  if there is no record for the item in the Bin table, the old value does not remain
- check if user choose warehouse in etdons_actual_qty_check_warehouse field -> if empty will not quaring DB and quantity still 0 
- quering all records within the item_code and warehouse in the Bin Doc and return all actual_qty
- check if query return at least 1 value of actual_qty and assigning the actual quantity
---------------------------------------------------------------------------------------------------------------
### sales_invoice.py file

### *validate(doc, event)* :
#### Functionality -> calculate customer balance
- calculate custom_etdons_current_customer_balance using get_customer_balance(customer,date,company)
- calculate custom_etdons_customer_balance_after_invoice using custom_etdons_current_customer_balance +      net_total

### *def on_submit(doc, _method=None)* :
#### Functionality -> validate price mismatch in sales invoice and sales order
- return stops all the code
---------------------------------------------------------------------------------------------------------------
### dn.py file

### *on_submit(doc: Document, method: str)* :
#### Functionality ->It is not permitted to approve a document containing an item that uses a unit of measurement not included among the units of measurement allowed for that item.
- get ETMS Adson settings
- if validate_dn_item_uom not empty
-  loop through all items within the doc.items
- get all item uoms from UOM Conversion Detail if "parent": item.item_code
and return all uom , conversion_factor of items
- ensure that the UOM being used exists.
- the document UOM is compared against the defined units.
- creating a link for the item using get_url_to_form from frappe.utils
- If it is not present: An error appears, containing a message with the item's link and the row number.
---------------------------------------------------------------------------------------------------------------
## api folder
### utils.py file
#### *get_customer_balance(customer, date, company)* :
#### Functionality -> return get_balance_on
- take params (customer,date,company)
- using get_balance_on from erpnext.accounts.utils
---------------------------------------------------------------------------------------------------------------
## api folder
### stock_entry.py
#### *create_se_entries(warehouse, item, ignore_empty_stock, name, posting_date, posting_time, company)* :
#### Fuctionality -> update an existing stock entry and add items and it is quantities based on stored current stock data
- get items -> from erpnext_get_items using parameters (warehouse, item, ignore_empty_stock, name, posting_date, posting_time, company)
- get stock entry 
- loop through all items and append items, add each item in stock entry within it is item_code and qty
- save stock entry and return true

#### *def get_items(warehouse, posting_date, posting_time, company, item_code=None, ignore_empty_stock=0, item_group=None)* using in stock_entry.js :
#### Fuctionality -> return all items based on it is group item
- get items -> from erpnext_get_items using parameters(warehouse,posting_date,posting_time,company,item_code,ignore_empty_stock)
- if user choose item_group 
- get all items of item group using get_descendants_of("Item Group",item_group)
- append item_group to groups
- get all items based on item_group
- return items list
---------------------------------------------------------------------------------------------------------------
 ## api folder
 ### bulk_update_prices.py 
 #### Fuctionality -> update item prices in existing price list or create new price list
 #### *update_prices(price_list,create_new_price_list,decrement_prices,apply_rounding,use_percentage,use_fixed_amount,percentage=0,amount=0,new_price_list_name=None,item_group=None,different_currency=None,currency=None,exchange_rate=None,)* using in price_list.js:
 - if price_list -> empty -> stop
 - if item_group -> not empty -> get item_code, item_name, price_list_rate from tabItem Price table 
 else -> get item_code, item_name, price_list_rate from tabItem Price table 
- get items based on sql query
- if not items send error message
- get price list 
- if create_new_price_list = 1
- create new price list and save it
-  loop through all items 
- update prices support ->
1. increase price by a percentage
2. increase price by a fixed amount
3. a price reduction by a percentage or fixed amount
4. convert the price to a different currency using exchange_rate
- if apply_rounding == "1" -> It rounds the price to the nearest whole number
- update price list rate and save item price
- return price list name