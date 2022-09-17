# BizCod Knowledge 

BizCod programming language provides a powerful mechanism to capture and represent business knowledge. This representation comes in the form of Knowledge Base. Just like the data is captured in the data bases so is the knowledge captured in the knowledge base.



## Rules

The Rule is a fundamental element of a knowledge base. Rules process the input data and produce output data. 
Here is a formal definition of a rule

```js
  define 
    rule <rule-name(<args>) 
      condition
        <logical-condition>
      action
        <instructions-block>
      
```
Let's use this concept with an example of assigning a customer's status. Here we will capture the business knowledge about customers status using rules 

```js
  define
    rule customerStatus(customer) 
      condition
        customer.income > 200000
      action
        customer.status = 'EXCLUSIVE'  
```

This rules captures business knowledge about the customer's status. 

## Knowledge Base

```js
  define rule R1(color,size,price) 
      condition  color='red' and size = 'small'   
      action     price=5.00
  define rule R2(size,shape,price) 
      condition  size = 'small' and shape='square' 
      action     price=10.00
```

```js
  define 
    ruleset Determine Price of Toys(toy,price)
      facts 
        asdsad, asdsadsad, asdsad, asdasdsad
      rules 
        R1(toy.color,toy.size,toy.price)
        R2(toy.color,toy.size,toy.shape,toy.price)
      
```

```js

  define 
    knowledge-base FraudDetectionRules
      facts 
        asdasdsad Asadsad,  
        asdsadasda Hasdsadsad, 
        asdasdsad Adsafdsfdsfdsf
        
      rules 
      
        asdsadasdsad(asdasdsad, asdsadasda, asdasdsad
        
```

When knowedge bases are indedependent and they can be excuted at the same time because their excutions are not dependent on each other. BizCod privides means to execute them in parallel


```js

  define knowledge-base 
    ParallelKB (data1 Data1, data2 Data2, data3 Data3, data4 Data4) 
        kb1(data1, data2, data3) 
        kb2(data3, data4)
        kb4(data1, data2, data3, data4       
        
```

