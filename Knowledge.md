# BizCod Knowledge 

BizCod programming language provides a powerful mechanism to capture and represent business knowledge. This representation comes in the form of Knowledge Base. Just like the data is captured in the data bases so is the knowledge captured in the knowledge base.



## Rules

The Rule is a fundamental element of a knowledge base. Rules process the input data and produce output data. 
Here is a formal definition of a rule

```js
  define 
    rule <rule-name(<args>) 
      condition  <logical-condition>
      action     <instructions-block>     
```
Let's use this concept with an example of assigning a customer's status. Here we will capture the business knowledge about customers status using rules 

```js
  define
    rule customerStatus(customer) 
      condition   customer.income > 200000
      action      customer.status = 'EXCLUSIVE'  
```

This rule captures business knowledge about the customer's status. 

Its equivalent to writing:
`if customer.income>200000 then customer.status='EXCLUSIVE'` in procedural code

## Knowledge Base

```js
  define rule R1_small_red_toys(color,size,price) 
      condition  color='red' and size = 'small'   
      action     price=5.00
  define rule R2_small_square_toys(size,shape,price) 
      condition  size = 'small' and shape='square' 
      action     price=10.00
  define  ruleset RS1_Determine_Toy_Price(toy,price)
      rules 
        R1(toy.color,toy.size,toy.price)
        R2(toy.color,toy.size,toy.shape,toy.price)     
  define  knowledge-base KB1(toy,price)   // knowledge base is equivalent to a BizVR decision
      rulesets  RS1,RS2 // there is one ruleset(decision table) in this knowledgebase/decision     
```
Knowledge bases, rulesets and rules are similar to functions (or methods) but they can be executed automatically under the control of an inference engine. This allows new rules to be added to a ruleset and they will automatically be used when appropriate. Normal procedural functions and methods require the programmer to specify the execution sequence

When knowledge bases are independent and they can be executed at the same time because their executions are not dependent on each other. BizCod provides means to execute them in parallel

```js
  define knowledge-base 
    ParallelKB (data1 Data1, data2 Data2, data3 Data3, data4 Data4) 
        kb1(data1, data2, data3) 
        kb2(data3, data4)
        kb4(data1, data2, data3, data4       
        
```

