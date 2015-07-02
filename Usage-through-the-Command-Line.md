Using LiTe via the command line just involves:

````shell
java -jar LiTe.jar 
````
The options and help will be printed in the command line

The main options/arguments are: 
````shell
 -a <arg>    the algorithms you want to process separated by commas, example: cvalue,tdidf
 -c <arg>    the location (directory) of the corpus to process
 -l <arg>    the language of the corpus (lowercase ISO format, example: en 
 -o <arg>    The directory where the results will be stored, by default
             the one where the vm has been launched
 -r <arg>    the location of the lite resources folder
````

The usage of LiTe via the command Line implies the use of the Mapping/Disambiguation process using the Wikiminer, then a valid instance of the Wikiminer must be available with the corresponding processed Wikipedia in the corpus language.

An example of the command line launcher is described next:

````shell
java -jar LiTe.jar -c testCorpus -l es -r resources -a tfidf,cvalue
````
This will execute LiTe using as corpus the files in a directory called ./testCorpus/, the language of the corpus will be set es (Spanish), the resources folder is in ./resources/ and the algorithms used will be the TFIDF and the Cvalue. 



