**Direct Store Delivery**

**1. Load Order**

The salesman will initiate a request for products they need the next day. It will have the following fields:
* Reference
* Route Name
* Salesman

Lines:
* Product
* Default UoM
* Quantity

**2. Configuration**

I. Truck Master
* Name
* Vehicle No.

II. Routes

* Name
* Salesman
* Truck


**3. Register**

* Reference
* Opening Date
* Closing Date
* Responsible
* State (Opening Control, In Progress, Closed)
* Route
* Salesman
* Outgoing Transfer- For Sales (One2many to stock.picking)
* Incoming Transfer (One2many to stock.picking)
* Incoming Transfer- Return (One2many to stock.picking)
* End of Day Transfer (One2many to stock.picking)
* Sales Orders
* Customer Payments
* Van Inventory (One2many)
* Order Total
* Payment Total
* Stock Verified (To be computed when the register is closed)
* Payment Collection Verified (To be computed when the register is closed)

**4. Dashboard**

All open register should be visible
* Total Sales
* Cash Received
* Truck Inventory


**5. Master Data**
I. Product


