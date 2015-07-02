The CValue is an algorithm for keyphrase extraction that has good results without any trainning combining statistical measures with POS information. As it uses POS information a POS Tagger for the processed language is a must. 

The provided filters (the part that uses the POS infomration) are for English using Penn Treebank POS Tags for english and for Spanish using EAGLES tag set. Whether do you use the CValue in another language you must provide your own filters. 

For example for English we could use the Regular Expresion:
```shell
Noun|Noun+ 
```
It is denoted that we will generate candidates formed of nouns, such as "Solar System".


