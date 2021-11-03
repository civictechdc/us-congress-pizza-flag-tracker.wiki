## Blueprints

A big advantage of blueprint lets you treat the frontend and backend together as a unit.  
Looked more at Blueprints.  The example I read combined two things into a route: the UI and the route using the bp equivalent of app.route.  Since we are using React, I don’t think Blueprint would be useful to us.  Example of a blueprint:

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
Issue: I also started to code more security and found that the way the code is structured it makes it awkward - if I followed the pattern, I would query orders twice - in controller to check the security then in OrderActions.  Moving update code to the OrderModel would solve this.  I like having OrderModel be just the columns.
8:11
Propososed solution: create Order.py that extends OrderModel.  Move all the code from OrderActions into and create a regular method (not class method) for updating orders that updates the instance.  So, when updating you would not need to query.