# Non-Veg Mart

**Django · SQLite · HTML and CSS**

A storefront for browsing products, managing a shopping cart and tracking orders. The project also includes administrative views for managing orders.

## Start with the main application

Use the [top-level application](ecom/) for local development. The repository also contains older nested copies. The entry point for this walkthrough is [ecom/manage.py](ecom/manage.py).

| Area | Source |
| --- | --- |
| Storefront and order routes | [URL configuration](ecom/ecommerce/urls.py) |
| Customer and product records | [Models](ecom/ecom/models.py) |
| Cart and order actions | [Views](ecom/ecom/views.py) |
| Page layouts | [Templates](ecom/templates/) |

## Local setup

Use an isolated Python environment compatible with the [original dependencies](ecom/requirements.txt). The project pins Django 3.0.5. Review dependencies and settings before any public deployment.

```sh
cd ecom
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open [the storefront](http://127.0.0.1:8000/). Create sample products before exploring the cart and order history. Keep customer and payment details fictional.

[Original license](ecom/LICENSE)
