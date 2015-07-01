Using LiTe via the command line just involves:

````shell
java -jar LiTe.jar 
````
The options and help will be printed in the command line

The main options/arguments are: 
````shell
-a <arg>    the algorithms you want to process separated by commas:
             see the documentation for see the available algorithms for
             each language. Example: cvalue,tdidf
 -c <arg>    the location (directory) of the corpus to process
 -l <arg>    the language of the corpus (lowercase ISO format, for example: en 
 -o <arg>    The directory where the results will be stored, by default
             the one where the vm has been launched
 -r <arg>    the location of the lite resources folder

````

