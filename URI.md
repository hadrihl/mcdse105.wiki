# Get All Products

| METHOD | Endpoint | Request Body | Response |
| --- | --- | --- | --- |
| GET | /products | NIL | List of all products with details | 

# Create Product

| METHOD | Endpoint | Request Body | Response |
| --- | --- | --- | --- |
| POST |/products/new | Products details (Product name, description, category, price per unit, and quantity) | Create product details | 

# Get Product by ID

| METHOD | Endpoint | Request Body | Response |
| --- | --- | --- | --- |
| GET | /products/{id} | NIL | Product details based on ID

# Update Product 

| METHOD | Endpoint | Request Body | Response |
| --- | --- | --- | --- |
| POST | /products/{id}/update | Product details (Product name, description, category, price per unit, and quantity) | Updated product details |

# Delete Product

| METHOD | Endpoint | Request Body | Response |
| --- | --- | --- | --- |
| POST | /products/{id}/delete | NIL |  No content (successful deletion) |

