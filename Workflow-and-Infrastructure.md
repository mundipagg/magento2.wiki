## Workflow

**Description**
There are two main workflows on market place integration

* Recipient creation

Our module is triggered every time a customer is authorized as a vendor on [Webkul market place plugin](https://store.webkul.com/magento2-multi-vendor-marketplace.html) and sends a request to our module's api that is responsible for create a recipient on Mundipagg's api.


* Splitting payments

On order creation our module check if there is a vendor's product in user's cart then get split data from stored data.


**Workflow charts**

![Magento 2 Market Place](https://imgur.com/pA6GFXc.png)

![Workflow](https://imgur.com/oyMKrez.png)

![Vendor registration](https://imgur.com/OmAti0A.png)

![Order creation](https://imgur.com/RQLwu3Z.png)

## Infrastructure

**Module's api endpoints**

- Create recipient
- Get recipient
- Get split data

