# Development TODO's

* Refactor schema.ts, such that database vendor specific code is broken out into an interface/contract. Currently, we have a allot of cases where we check the dialect type, and based on that, create dialect specific queries.  

* Add Unit Tests

* Borrow more good ideas/code from sequelize-auto js

* test against more complex databases (Northwind has been a good start)

* Eventually, https://www.devart.com/entitydeveloper/product-tour.html, integration -- need to investigate this process a bit more, but the idea is cool. 

* refactor/update the templating language for codegen 

* make the tooling npm packageable

