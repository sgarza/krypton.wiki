Intro
-----

**Krypton** is a full featured Javascript ORM for SQL Databases

Problem/Background
------------------

With the current Argon implementation is too difficult and verbose to create custom queries, relationships or scopes and also it takes a lot of work to manage errors and rollback the data when multiple tables are affected. The code has to be coupled with a flow-control library like **async** to handle the callback hell that the model relations create.

Proposed Solution
-----------------

- Have a declarative way of defining models
- Have a mechanism to eager load relations
- Use the full feature-set of Knex.js
- Easy to use transactions
- Easy to declare validations
- Promise based

Constraints
-----------

- Build arround Neon
- Use Knex as the query builder
- Don't handle migrations
- Don't handle database schema creation

BlackBox
--------

![Krypton blackbox](https://dl.dropboxusercontent.com/u/1610502/Krypton.svg)
 
 

Theory of Operation
-------------------

Models will be a Neon class that inherits from Model Base

The Query Builder is a wrapper that provides an interfase to Knex, this will allow to construct complex queries and (pre)process the input and output data. The result data is not just a plain javascript object, it is a Model subclass instance.

The Query Builder parses the relations defined in the Model, creates an instance of a Relation, this gives the model an interfase to eagerly load the relation records if they are needed.

The ExpressionParser parses the string that is passed to it and it builds a tree structure that is then used to know which relations to eagerly load.

The transaction module is a wrapper of the Knex transactions methods that provides an easier way to handle transactions for Krypton models.

The Validator module uses CheckIt library to validate the Model properties.


Krypton Query Flow
------------------

![Krypton Query Flow](https://dl.dropboxusercontent.com/u/1610502/Krypton%20Query%20Flow.svg)


