## Blueprints

A big advantage of blueprint lets you treat the frontend and backend together as a unit.  
Since we are using React, Blueprint may not be useful.  Example of a blueprint taken from a [Real Python tutorial](https://realpython.com/flask-blueprint/):

```
from flask import Blueprint, render_template
from ecommerce.models import Product

products_bp = Blueprint('products_bp', __name__,
    template_folder='templates',
    static_folder='static', static_url_path='assets')

@products_bp.route('/')
def list():
    products = Product.query.all()
    return render_template('products/list.html', products=products)

@products_bp.route('/view/<int:product_id>')
def view(product_id):
    product = Product.query.get(product_id)
    return render_template('products/view.html', product=product)
```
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


