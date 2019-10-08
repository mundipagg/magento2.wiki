***
***To protect your store data, we recommend doing the procedures described here in a development environment.***
***
You can access Mundipagg Magento Integration Module settings by clicking on Mundipagg, in left menu of the page Payment Methos. scroll down to Other Payment Methods > Mundipagg > MundiPagg Transaction(Configure) > Credit Card > Installments. This is the Installments screen:

![Installment Settings](https://imgur.com/09JmO1A.png)

#### _Default configuration - Applicable to all brands_ section

Here you can set general installments configuration. As described in the section name, all the configurations set on it will be applicable to all credit card brands.

* _Enabled_: Enable/disable Default configuration. If it is disable, the brand installment settings, with the same settings described here, will be showed on each brand section.
* _Max installments number_: Max number of installments.
* _Max installments without interest_: Max number of installments that the interest will not be applied.
* _Interest (%)_: Initial interest rate in percent. In this field, you must insert **only numbers**, **without the percent (%) symbol**, and it's decimal separator must be a **dot (.)**, not a comma (,). See the example image bellow:

![Interest example](https://imgur.com/8eSR72W.png)

* _Incremental interest (%)_: Iterest rate , in percent, that will be added to initial interest in each of installments after the first. This field should be filled as the Interest field, as described above.

Let's say you filled the settings like the following example image:

![Example settings](https://imgur.com/dsW3B1E.png)

So, you will have:

| Installments number | Interest rate
| --- | ---
| 1x | Without interest
| 2x | Without interest
| 3x | Without interest
| 4x | 1.5%
| 5x | 2.0%
| 6x | 2.5%

### _Credit card brand_ sections

If you disable **Default configuration - Applicable to all brands**, the **installment settings per brand** mode will be enabled, and you will see a screen like this:

![Installment settings per brand](https://imgur.com/Yy09tuF.png)

The configurations are similar to **Default configuration - Applicable to all brands** section, except for:

* _Enable_: Set if the credit card brand will be accepted in the credit card payment methods. If it is enabled with **Default configuration disabled**, the installment settings of the brand will be showed. On the other hand, if it is enabled with **Default configuration enabled**, the installment settings of the brand will be those set by default.

Following the settings defined on the last example image, the result will be:

* _Visa_ brand:

| Installments number | Interest rate
| --- | ---
| 1x | Without interest
| 2x | 1%
| 3x | 2%
| 4x | 3%

* _Mastercard_ brand:

| Installments number | Interest rate
| --- | ---
| 1x | Without interest
| 2x | Without interest
| 3x | Without interest
| 4x | 2%
| 5x | 4%
| 6x | 6%
| 7x | 8%
| 8x | 10%
| 9x | 12%
| 10x| 14%
| 11x| 16%
| 12x| 18%

* _Hipercard_ brand: will not be accepted.
* _Diners_ brand: will not be accepted.
* _Amex_ brand: will not be accepted.
* _Elo_ brand: will not be accepted.