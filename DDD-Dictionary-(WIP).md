# Entities
* Customer
  * Person that can place an order on the system, they can self Identity or not, registration is also optional
  * A customer can have CPF (required), Name and E-mail, the last ones are optional
* Order `Aggregate`
  * Has an unique identifier
  * Has an property to inform creation date
  * List of items (Products) selected by customer
  * An order must have at least one item
  * The order status will change as it moves through the kitchen until it gets delivered to the customer

* Payment
  * Transaction that can confirm or not that an order can be sent to prepare.
  * Has an unique identifier
  * Link for QR Code used on payment

# Value Objects
* Product
  * Menu items available for selling.
  * Must have a Name, Description, Price and Category (Meal, Fries & Sides, Beverage or Sweats & Treats)
  * Two Products cannot have the same Name, Description and Category

# Actors
* Customer
  * Restaurant customer
* Customer Care Assistant
  * Employee responsible for delivering the Order and Managing Products list
* Cooker
  * Employee responsible for preparing the Order and update its status accordingly

# Commands
* Confirm Order
* Cancel Order
* Change Order status
* Send Notification
* Approve Payment
* Reject Payment
* Select Product
* Register User
* Find User
* Register Product
* Delete Product
* Update Product
* List Products
* List orders
