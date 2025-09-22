To run this application, the executable .jar file shall be generated first. 
The following steps describe how to generate the executable .jar file from the console / terminal: 
1. 	Open the console or terminal and change directory to where you’d like to build the app
2.	**Clone the project:** 
```
git clone https://github.com/dadda27/JavaFX-CampusMap.git
```
All the repository files and directories shall be now cloned into your current directory

3.	**Compile the source files:** 
Use the _javac_ (java compiler) command. 
Example: 
```
javac -d <path_to_target_directory> .\src\campusmap\*.java .\src\map\*.java .\src\residence\*.java
```
Where:\
_-d <path_to_target_directory>_ #Specify where to place generated class files\
In some cases (i.e. using Powershell 5.0) the _-d_ option doesn’t generate automatically the new directory. Make sure that the target folder is created first. 
The command in the example should work with no errors.

Alternatively, to avoid listing all the javac options (eg. -d for target directory and more) and all the source files to be compiled, can be convenient to create a new argument file which will be passed to the javac command.\
Eg. of a file argument (with no extension such as .txt) for this project:

> -d <absolute_path_to_target_directory>\
> -sourcepath <absolute_path_to_project_directory>\src\
> -verbose\
> <absolute_path_to_project_directory>\src\campusmap\CampusMap.java
> <absolute_path_to_project_directory>\src\campusmap\CenterPoint.java
> <absolute_path_to_project_directory>\src\campusmap\GeometryFormulas.java
> <absolute_path_to_project_directory>\src\campusmap\MassSystem.java
> <absolute_path_to_project_directory>\src\campusmap\WeightedPoint.java
> <absolute_path_to_project_directory>\src\map\AbstractMapLabelledShape.java
> <absolute_path_to_project_directory>\src\map\Map.java
> <absolute_path_to_project_directory>\src\map\MapBuilding.java
> <absolute_path_to_project_directory>\src\map\MapStreet.java
> <absolute_path_to_project_directory>\src\map\PathGeometryUtils.java
> <absolute_path_to_project_directory>\src\map\PathLineSegment.java
> <absolute_path_to_project_directory>\src\residence\Residence.java
> <absolute_path_to_project_directory>\src\residence\ResidenceHall.java

Where:\
_-d <path_to_target_directory>_ #Specify where to place generated class files\
Javac should create it automatically. If not, create the directory first.\
_-sourcepath <absolute_path_to_project_directory>\src_ is the directory containing the source input files\
_-verbose_ outputs the details of the operation\
_<absolute_path_to_project_directory>\src\...*.java_ are the source files to be compiled. 

To compile, run the command: 
```
javac @filename #eg. javac @arguments (on Linux) OR  javac “@arguments” (on Windows)
```
If you don't get any error, you shall now see the directories structure containing the compiled _.class_ files.\
 
4. **Generate the executable .jar file:**
> 4. 1. Optional: create a new directory where to place the new .jar file. 
> 4. 2. create the manifest.txt file mentioning the Main-Class: 
> Main-Class: campusmap.CampusMap
>
Leave a new blank line so the Manifest file can be read correctly.\
> 4. 3. Create the jar file using the jar command
> IMPORTANT: In order to avoid errors and time-consuming troubleshoots. 
> Move to the root directory which contains the packages. 
> Eg. If you compiled the files in a new “.\classes\” directory, this one now contains the directories (packages): 
> -	campusmap
> -	map
> -	residence
Move to this folder and not in others.\
4. 4. Run the jar command: 
```
jar cfmv campusmap.jar <path_to_manifest>\manifest.txt campusmap map residence
```
The new campusmap.jar file shall be now created 

5. **Run the jar file**
```
java -jar campusmap.jar
```
