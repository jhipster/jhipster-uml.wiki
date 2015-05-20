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

# How to use it

JHipster-UML is quite easy to use: you just need two things:
  - The diagram file;
  - The kind of database your application uses.

## The UML file

Each supported editor supports a common standard: XMI (XML Metadata Interchange). JHipster-UML can read this file and extract the relevant data from it.

Depending on your editor, the XMI can slightly change but remain the same at its core.

Throughout this page, we will use a modified example (from the Oracle HR example available [here](http://docs.oracle.com/cd/B28359_01/server.111/b28328/diagrams.htm#G5482)).

Here's a screenshot of such a diagram (from Modelio):
![HR UML diagram](https://raw.githubusercontent.com/jhipster/jhipster-uml/master/_wiki_images_/overview%20diagram.png)

As you can see, we changed it as to make it a bit more interesting.
JHipster can generate entities and associations between them (one-to-one, one-to-many, etc.), and in this example we added every type of associations (even the reflexive and the inheritance). JHipster doesn't support inheritance yet (and reflexivity doesn't quite work yet), but we decided to include it in the example so as to have a solid base to work with.

Once the diagram is exported as a XMI, the database type remains.

## The database type

When scaffolding your application, a few questions are asked: the name of your app, whether it supports Java 8, etc. The database type is asked in order to determine the types the application will use, and the database where your objects will be stored.
Right now, three types are proposed:
  - SQL (MySQL, PostgreSQL, H2);
  - MongoDB;
  - Cassandra.
There are two ways of determining the database type. You can pass it as an argument, or just launch JHipster-UML in you JHipster app and it will figure out the type for you (from the _.yo-rc.json_ file).

JHipster-UML needs this information in order to check that the types and constraints you're using are correct.

It's important to correctly type your attributes during the diagram creation (you'll be notified of your error will be fired otherwise).

A way to use JHipster-UML would be:
`jhipster-uml <your_file.xmi> {sql | mongodb | cassandra}`.

Or simply: 
`jhipster-uml <your_file.xmi>`.

## The result

After executing JHipster-UML, the _.jhipster_ folder will be created (if it didn't exist before) and filled with the entities present in the XMI file in the JSON format.

Next, it's pretty straightforward: just run your app!

## Testing JHipster-UML

The tests are available in the test folder and can be run via `npm test`.
