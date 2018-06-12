The application is primarily build around a parser and a filewriter.
The parsing application is defined by a grammar in the file
  org.xtext.ifcbrickconvert-mydsel → src → org.xtext.ifcbrickconvert → IfcBrick.xtext

The parser is complete and parses IFC files completely, writing all the data from an IFC into an object model, which is also defined by the grammar.

The file writer creates Brick data in the file 
  org.xtext.ifcbrickconvert-mydsel → src → org.xtext.ifcbrickconvert.generator → IfcBrickGenerator.xtend
This code only writes data from the object model to the Brick (.ttl) file. At the moment, there are only two methods, one for sorting the relevant data, and one for printing the data once it is sorted. This should be extended på further methods and/or classes if the application should be expanded.