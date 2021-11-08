
## Problem with Current Structure
### Issue
As Ethan started to code more security, if the pattern was followed, orders would be queried twice - in controller to check the security then in OrderActions to do the update.  Moving update code to the OrderModel would solve this.  

### Proposed solution: 
- modify OrderAction to extend OrderModel (could also put code into OrderModel, but nice having schema and methods separate)
- create an instance method update that updates the current instance 
- rename OrderAction to Order
- this will allow you to query an order and then update it.  Pseudo code:
```
order = Order.get(uuid)
if order.checkOkayToUpdateStatusBasedOnCurrentUserPrivilege()
  order.update()
```
### Potential Structure

```
routes.py
controllers/
  order_controller.py
  status_controller.py
models/
  orders/
    order.py
    order_model.py
  status/
    status.py
    status_model.py
...
```


