Development Road Map

* Refactor schema.ts, such that database vendor specific code is broken out into an interface/contract. Currently, we have a allot of cases where check the dialect type, and based on that, create dialect specific queries.  
