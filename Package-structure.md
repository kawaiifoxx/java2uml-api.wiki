Java2uml-api contains 11 top level pacakages and many sub-packages inside them.

## Package Structure.
![package structure](https://github.com/kawaiifoxx/java2uml-api/blob/fec52b8ab15f8ad5655e691b15c201d3e1367d93/docs/assets/png/packageStructure-Java2UML_Package_Structure.png)

## Core Packages
Among these packages, org.java2uml.java2umlapi.parsedComponent and org.java2uml.java2umlapi.parser contains core functionality of the project.

### org.java2uml.java2umlapi.parser
org.java2uml.java2umlapi.parser package only contains one abstract class called Parse which provides essential methods for parsing java projects.
This class is actually a facade for [Javaparser library](https://github.com/javaparser/javaparser), javaparser is really nice library for parsing java projects.

### org.java2uml.java2umlapi.parsedComponent
The Parser in org.java2uml.java2umlapi.parser provides a static method called `org.java2uml.java2umlapi.parser.Parser#parse` this method returns an instance of `SourceComponent`, `SourceComponent` class acts as root of a composite tree. This tree contains several classes starting with prefix Parsed, and ending with suffix Component. All of these classes implements `ParsedComponent` class one way or another, some of the classes in this hierarchy are composite classes and some of the classes are leaf classes.

#### Composite classes
Instance of a composite class can contain other instances of either composite classes or leaf classes. An Instance of composite classes form intermediatary node in our tree.
#### Leaf Classes
Classes which does not contain any other `ParsedComponent` are called leaf classes. These classes form the bottom of the hierarchy.
