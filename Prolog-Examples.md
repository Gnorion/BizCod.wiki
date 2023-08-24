* [OWL](https://github.com/Gnorion/BizOnt/wiki/OWL-Reasoner)
* [More on RDF Triples - an example](https://github.com/Gnorion/BizVR/wiki/Defining--RDF-Triple-Processing-Using-Decision-Tables)
# Prolog Examples (using Visual Prolog)
## Example 1
![image](https://user-images.githubusercontent.com/75703354/192683828-7aa27ea1-45d8-4823-8333-5be6d4833856.png)
## Example 2
![image](https://user-images.githubusercontent.com/75703354/192683927-0718b46c-6060-4993-85fd-5eb3c26597b6.png)

Expressed in Biz:
```
// SIBLING: IF x and y have the same parent then they are siblings
binding:	{p1, p2 in RDF where predicate='parent', p1.subject=p2.subject} 
action:		RDF.new(p1.object,'sibling',p2.object)

// FATHER: if p is the father of x then p is a parent of x
binding:	{p in RDF where predicate='father'}
action:		RDF.new(p.subject,'parent',p.object)

// PARENT: if p is the father of b then p is also the parent of any brother of b
binding:	{p, b in RDF where p.predicate='father', b.predicate='brother',p.object=b.subject}
action:		RDF.new(p.subject,'parent',b.object)
```