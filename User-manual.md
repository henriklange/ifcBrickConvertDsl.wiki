Brick DSL is a GUI application that is built on top of Eclipse, using Xtend.
To launch it, open the project in Eclipse - it is built in the following version:

Eclipse DSL Tools
Version: Oxygen.3 Release (4.7.3)
Build id: 20180308-1800

When the project is open, the application can be launched by right-clicking on the package called "org.xtext.ifcbrickconvert.mydsl" and selecting "Run As" → "Eclipse Application".
If launch fails, you can build the launcher from scratch by going to
"org.xtext.ifcbrickconvert.mydsl" → "src" → "org.xtext.ifcbrickconvert" → "IfcBrick.xtext"
right-click on this files and select "Run As" → "Generate Xtext Artifacts"

When this finishes, try to launch it with the above steps.

When the application opens, you can create a new project (Java project for instance). In the "src" folder of this project, you can place IFC files in a number of ways.

- You can create a new text file with the IFC extension and paste your data or write new data

- You can import a file using the menu or dragging it in from a system folder

- You can put it in the folder using the system explorer
  - in some cases, you must right-click the folder and select "refresh" before the file shows up

Once a file is loaded into the "src" folder, the application will generate a .ttl translation with the same filename, except for the file extension (which will be .ttl) and place it in the "src-gen" folder. The src-gen folder is automatically created once translation begins.