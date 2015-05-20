This side-project gives you an alternative when creating entities for JHipster: the choice to use a UML editor instead of answering the usual questions.

_Note: this project may not ready for production yet, and the information in this page may change during development._

# Introduction

JHipster-UML is an alternative to the usual Q&A as it offers you the possibility to use a UML editor to create a diagram that will be parsed by JHipster-UML.

Here is a list of the currently supported editors:
  - [Modelio](https://www.modeliosoft.com/) (we recommend it);
  - [UMLDesigner](http://www.umldesigner.org/) and [Papyrus](http://www.eclipse.org/papyrus/) (for Eclipse);
  - [GenMyModel](https://www.genmymodel.com/);
  - [Visual Paradigm](http://www.visual-paradigm.com/);
  - and [StarUML](http://staruml.io/).

# Install
To install JHipster-uml simply use the command

 `npm install -g jhipster-uml`

# How to use it
JHipster-UML is quite easy to use, you need class diagram exported in XMI and JHipster-UML will interpreted it to create your entities. 

## The UML file

The class diagram should modelize the entities of your JHipster application domain, thus you have restrictions, you have to follow the methodology.

### Entity
Each entity is represented by a class, its fields are the class attributs. A attribut must have a JHipster supported type overwise it wont work ! To have JHipster supported types like “BigDecimal”, “LocalDate”..., you can create a DateType for it.
 You can look at the table with all the types supported by JHipster and the validation you can use for each [Here](#Annexe).

![Book Entity](https://raw.githubusercontent.com/jhipster/jhipster-uml/master/_wiki_images_/Book_DataType.jpeg)

Here is an example of a properly created class for JHipster. We have the attributs publicationDate and price set with the types BigDecimal and LocalDate we created as DataType. 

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

### A complete exemple
We use a diagram from the Oracle HR example available [here](http://docs.oracle.com/cd/B28359_01/server.111/b28328/diagrams.htm#G5482).

Here's a screenshot of such a diagram (from Modelio):
![HR UML diagram](https://raw.githubusercontent.com/jhipster/jhipster-uml/master/_wiki_images_/overview%20diagram.png)

As you can see, we changed it as to make it a bit more interesting.
JHipster can generate entities and associations between them (one-to-one, one-to-many, etc.), and in this example we added every type of associations (even the reflexive and the inheritance). JHipster doesn't support inheritance yet (and reflexivity doesn't quite work yet), but we decided to include it in the example so as to have a solid base to work with.


## Use JHipster-uml
Once you have your JHipster application  setup and your class diagram in an UML editor, follow those steps:
* step 1 - extract your class diagram to a XMI file format (version )
* step 2 - in your JHipster application root folder, execute the command

 `jhipster-uml <your_file.xmi> (sql | mongodb | cassandra)`
* step 3 - that's it!
## The result

After executing JHipster-UML, the _.jhipster_ folder will be created (if it didn't exist before) and filled with the entities present in the XMI file in the JSON format.

Next, it's pretty straightforward: just run your app!

## Testing JHipster-UML

The tests are available in the test folder and can be run via `npm test`.

# Annexe 
Here is a table