# Application
* **Landing page**: first page where the user navigates to the webpage or opens the app.
* **Home page**: page where the user lands after loging into the page

# Places
* **Farmer's market** or **market**: open air market where fruits and vegetables are sold.
* **Stand**: region of the farmer's market where a farmer is selling his products.

# User types
* **Superadmin**
* **Administrator**
* **Farmer**
* **Customer**

# UML and Object structure
* **Purchase**: Information about a Purchase flow. A Purchase is composed of multiple orders to farmers.
* **Order**: Information about an individual order to a farmer. An order is part of a single purchase and is composed of multiple OrderLines to the same farmer.
* **OrderLines**: An order line defines the purchase of a single type of product, its product and the price at which the transaction took place.
* **Stand**: A stand is defined as the location assigned for a farmer in a market. A farmer can have at most one stand in a market.
* **Stock**: A stock is defined as the availability of a product by a farmer. Any farmer may have any product and the stock defines the availability and price.