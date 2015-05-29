This side-project gives you an alternative when creating entities for JHipster: the choice to use a UML editor instead of answering the usual questions.

_Note: this project may not ready for production yet, and the information in this page may change during development._

# Introduction

JHipster-UML is an alternative to the usual Q&A as it offers you the possibility to use a UML editor to create a diagram that will be parsed by JHipster-UML.

Here is a list of the currently supported editors:
  - [Modelio](https://www.modeliosoft.com/) (we recommend it, _except for Mac OS because it behaves pretty unusually_);
  - [UMLDesigner](http://www.umldesigner.org/) and [Papyrus](http://www.eclipse.org/papyrus/) (for Eclipse);
  - [GenMyModel](https://www.genmymodel.com/) (not free);
  - [Visual Paradigm](http://www.visual-paradigm.com/) (not _(really)_ free);
  - and [StarUML](http://staruml.io/) (not free).

# Install
To install JHipster-uml simply use the command

 `npm install -g jhipster-uml`

# How to use it
JHipster-UML is quite easy to use, you need a class diagram exported in XMI and JHipster-UML will parse it to create your entities. 

## The UML file

The class diagram should modelize the entities of your JHipster application domain, thus you have restrictions, you have to follow the methodology.

### Entity
Each entity is represented by a class, its fields are the class' attributes. An attribute must have a JHipster supported type, otherwise it wont work. To have JHipster supported types like “BigDecimal”, “LocalDate”..., you can create a _DateType_ for it.
You can look at the tables with all the types supported by JHipster and the validations you can use for each [here](#annex).

![Book Entity](https://raw.githubusercontent.com/jhipster/jhipster-uml/master/_wiki_images_/Book_DataType.jpeg)

Here is an example of a properly created class for JHipster. We have the attributes _publicationDate_ and price set with the types _BigDecimal_ and _LocalDate_ we created as _DataType._ 

### Relationship
The relationship between two entities is represented in the class diagram by an aggregation between two classes.

#### One-to-One
![One-to-One](https://raw.githubusercontent.com/jhipster/jhipster-uml/master/_wiki_images_/oneToOne.jpeg)

Here, we have a one-to-one relationship between Customer and Address, with Customer as the owner of the relationship.

#### One-to-Many
![One-to-Many](https://raw.githubusercontent.com/jhipster/jhipster-uml/master/_wiki_images_/oneToMany.jpeg)

Here, Author has a one-to-many relationship with Book, and Book has a many-to-one relationship with Author.

#### Many-to-Many
![Many-to-Many](https://raw.githubusercontent.com/jhipster/jhipster-uml/master/_wiki_images_/manyToMany.jpeg)

Here, we have a one-to-one relationship between Order and Product, with Order as the owner of the relationship.

### A complete example
We use a diagram from the Oracle HR example available [here](http://docs.oracle.com/cd/B28359_01/server.111/b28328/diagrams.htm#G5482).

Here's a screenshot of such a diagram (from Modelio):
![HR UML diagram](https://raw.githubusercontent.com/jhipster/jhipster-uml/master/_wiki_images_/overview%20diagram.png)

As you can see, we changed it as to make it a bit more interesting.
JHipster can generate entities and associations between them (one-to-one, one-to-many, etc.), and in this example we added every type of association (even the reflexive and the inheritance). JHipster doesn't support inheritance yet (but reflexivity is supported by JHipster, with a warning), but we decided to include it in the example so as to have a solid base to work with.


## Use JHipster-uml
Once you have your JHipster application setup and your class diagram in a UML editor, follow those steps:
* step 1 - extract your class diagram to a XMI file format
* step 2 - in your JHipster application root folder, execute the command

 `jhipster-uml <your_file.xmi> (sql | mongodb | cassandra)`

Note that you don't need to supply the database type (sql, mongodb, or cassandra), as JHipster-UML detects the type for you.
* step 3 - that's it!


## The result

After executing JHipster-UML, the _.jhipster_ folder will be created (if it didn't exist before) and filled with the entities present in the XMI file in the JSON format.

Please note that one entity may, at least, not be generated: the User entity. It is actually scaffolded by JHipster when creating a new app (and a warning message is displayed by JHipster-UML).

Next, it's pretty straightforward: just run your app!


# Testing JHipster-UML

The tests are available in the test folder and can be run via `npm test`.
We use Mocha for testing (along with should, chai, and other niceties).


# Issues and enhancements

Because our tool isn't perfect (_yet_), you may notice some irregularities. Github provides an issue tracker so that everyone can post about an issue.
We follow the same guidelines as JHipster, with a few additions:
- Bugs found internally (by the JHipster-UML team) will not be posted in the issue tracker, except for bugs regarding the supported UML editors.
- The same goes for enhancements.


# <a name="annex"></a>Annex

Here are the type tables from _types.js_):

| SQL | MongoDB | Cassandra | Validations
|:-----------|:------------|:------------|:------------|
| String | String | String | _required, minlength, maxlength, pattern_
| Integer | Integer | Integer | _required, minlength, maxlength_ |
| Long | Long | Long | _required, minlength, maxlength_ |
| BigDecimal | BigDecimal | BigDecimal | _required, minlength, maxlength_ |
| Boolean | Boolean | Boolean |  |
| LocalDate | LocalDate |  | _required_ |
|  |  | Date |  |
| DateTime | DateTime |  | _required_ |
|  |  | UUID | _required_ |
|  |  | TimeUUID | _required_ |
