# Applying Methods
`toy=toy.price`
`toy=toy.tax`
`toy=toy.shipping`
`toy=toy.total`

![image](https://user-images.githubusercontent.com/75703354/193471148-ae04fa35-3d27-4408-8c72-2abf12e3b06d.png)

# Composing Methods
`toy=toy.price.tax.shipping.total`

![image](https://user-images.githubusercontent.com/75703354/193471218-d930d603-7051-4d17-9685-4004d1e67555.png)

# Defining Composed Methods  (not sure this is the best example - mep)
```js
define 
    model Toys
         color, size, shape, weight number,
         price number, tax number, shipping number, total number
    method : finalTotal
       return applyPricingRules.applyTaxRules.applyShippingRules.ApplyTotalRules
    DT : applyPricingRules
         if color='red' then price = 5
         if size='small' and shape='square' then price =10
         if shape ='round' then price =20
         return toy
    DT : applyTaxRules
         tax = price * 0.075
         return toy
    DT : applyShippingRules
         if weight > 100 then shipping = 8
         if weight <=100 then shipping = 5
         return toy
    DT : applyTotalRules
         total = price + tax + shipping
         return toy
```
.finalTotal may now be used in place of .price.tax.shipping.total

![image](https://user-images.githubusercontent.com/75703354/193471257-908e64b7-0650-4412-b490-5a620d4a8f2f.png)