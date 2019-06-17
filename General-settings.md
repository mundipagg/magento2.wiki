***
### Before module configuration
***

***
***To protect your store data, we recommend doing the procedures described here in a development environment.***  
***
#### Magento Address settings

Before proceeding to module configuration, make sure to set Customer Configuration on your Magento. Access this screen on **System > Configuration**, by clicking on **Customer Configuration** item on left menu. You must set the following configurations, on **Name And Address Options** section:

* _Number of Lines in a Street Address_: Must be **4**.
* _Show Tax/VAT Number_: Must be **Required**.

This fields are required by Mundipagg API for doing proper transactions. See the example image:

![Customer Configuration Field Number](https://i.imgur.com/T3w1FSm.png)
![Customer Configuration VatId](https://i.imgur.com/Br2sORb.png)






# General settings

### Global settings

**Sandbox Mode Active:** yes or no

**Secret Key (Test):** Fill with your secret key

**Public key (Test):** Fill with your public key


### Customer Config

Fill all following fields with your address field configuration

**Street Attibute:** for example: street_1

**Number Attribute:** for example: street_2

**Complement Attribute:** for example: street_3

**District Attribute:** for example: street_4

