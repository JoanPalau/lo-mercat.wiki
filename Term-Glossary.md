# Application
* **Landing page**: first page where the user navigates to the webpage or opens the app.
* **Home page**: page where the user lands after loging into the page
* **Purchase**: Information about a Purchase flow. A Purchase is composed of multiple orders to farmers.
* **Order**: Information about an individual order to a farmer. An order is part of a single purchase and is composed of multiple OrderLines to the same farmer.
* **OrderLines**: An order line defines the purchase of a single type of product, its product and the price at which the transaction took place.
* **Stock**: A stock is defined as the availability of a product by a farmer. Any farmer may have any product and the stock defines the availability and price.

# Places
* **Farmer's market** or **market**: open air market where fruits and vegetables are sold.
* **Stand**: location assigned for a farmer in a market. A farmer can have at most one stand in a market.

# User types
* **Superadmin**: special type of user provided to a restricted part of the team that allows to do CRUD operations to all the entities of the database.
* **Administrator**:  user type that allows to do the "Administrator's flow" defined task
* **Farmer**: user type that allows to do the "Farmer's flow" defined tasks
* **Customer**: user type that allows to do the "Customer's flow" defined task

# UML and Object structure
