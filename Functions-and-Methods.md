# Morphisms
A morphism maps from a set of inputs to a set of outputs

![image](https://user-images.githubusercontent.com/75703354/193469570-a2f31ce3-7b24-426a-913b-507410ebdf63.png)

Functions and Methods are the tools you use to define the logic that process the data model
Methods are defined in a data model and are either class or instance methods
Functions are similar to class methods but are defined in libraries.
In general functions that can be used across many different data types will be defined in reusable libraries that have no data model associated with them.
Methods that are more related to the class will be defined as methods in that class. Instance methods of course are tightly bound to the class where they are defined

Examples
Expression|Description
-|-
` X=INST.instanceMethod(B)`|  INST is an instance of object/class 
` X=SET.instanceMethod(B)`|   SET could be an instance of a set or collection of objects
` X=function(A,B)`|           function of two arguments that returns some value
` X=classMethod(A,B)`|        class method with two arguments and one return value

* [[What are Functions]]
* [[String Functions]]
* [[Integer Functions]]
* [[Decimal Functions]]
* [[Date Functions]]
* [[Logical Functions]]
* [Collection or Set Functions](Collections)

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

