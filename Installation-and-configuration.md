Installing LiTe involves some efforts. Before you go to all that effort, we strongly recommend you check out the services hosted by us [Link](http://galan.ehu.es/lidom/) to see if these give you what you need. If your needs are short-term and not too arduous, then you are welcome to just use these.

Otherwise, read on...

##Installation

For the **Term Extraction** part LiTe requires depending the algorithms used some tools to be installed in the system. A Tokenizer, POS Tagger and a Chunker will be needed for processing the text depending the chosen algorithms. LiTe provides tools to work with these analyzers: 

* [FreeLing](http://nlp.lsi.upc.edu/freeling/) brigde: tokenizer, pos tagger (english,spanish,...), FreeLing can be used via external call (it must be installed on the host system before use)
* [Illinois Tools](http://cogcomp.cs.illinois.edu/page/software/): tokenizer, pos tagger, chunker (english), integrated via maven repository (look to the illinois license before use)
* [IXA-Pipes](http://ixa2.si.ehu.es/ixa-pipes/): provides a Tokenizer(spanish, english), pos tagger (english, spanish), chunker (english), fully integrated with LiTe

Other tools may be needed depending the algorithm used, the complete algorithms requirements with their language support is detailed next :
* **TFIDF** - requires a corpus (we use Wikipedia for this using the [WikiExtractor](https://github.com/bwbaugh/wikipedia-extractor) script in order to extract the required data, and then a Lucene Index is built using this data), language agnostic
* **CValue** - requires a POS tagger, english, spanish
* **Rake** - language agnostic 
* **KPminer** - arabic and  english
* **Shallow Parsing Grammar** - requires a POS Tagger, a Chunker and the [VSIL Constraing Grammar Parser](http://beta.visl.sdu.dk/cg3.html) to be installed on the host system, (english)
* **ChiSquare** - requires [NLTK](http://www.nltk.org/) python toolkit to be installed in the host system, language agnostic
* **Point Mutual Information** - requires NLTK python toolkit to be installed in the host system, language agnostic
* **Likehood Ratio** - requires NLTK python toolkit to be installed in the host system, language agnostic
* **TStudent** - requires NLTK python toolkit to be installed in the host system, language agnostic
* **RawFrequency** - requires NLTK python toolkit to be installed in the host system, language agnostic
* **FreeLing NER** - requires [Freeling](http://nlp.lsi.upc.edu/freeling/) to be installed in the host system, spanish and english

For the **Linking/Disambiguation** to Wikipedia the [Wikiminer](https://github.com/Neuw84/wikipediaminer) is used (**use my fork!!** as it contain bugfixes). For documentation on how to install and work with Wikiminer see the [Wiki](https://github.com/dnmilne/wikipediaminer/wiki). As Wikiminer require a lot of memory resources depending the configuration, Wikiminer can be used in local mode using the API or via Wikiminer REST Services call. If you host by yourself a Wikipedia Miner web instance (for example in a Tomcat server), configure it to allow the use UTF8 encoding in the URLs, allows the compression via zip, and increase the URL max length size and increase the connection timeout in order to avoid problems. Example of Tomcat Server.xml connector:
```xml
   <Connector port="8080" protocol="HTTP/1.1" URIEncoding="UTF-8"  connectionTimeout="20000"                redirectPort="8443"
 	       compression="on" compressionMinSize="2048" maxHttpHeaderSize="1048576"		noCompressionUserAgents="gozilla, traviata"
               compressableMimeType="text/html,text/xml,text/json,text/javascript,text/css,text/plain,
application/javascript,application/xml,application/xml+xhtml,application/json"/>
```

A host containing the Wikipedia Miner with Spanish and English dumps can be accessed in [Link](http://galan.ehu.es/wikiminer/) however yo should use it only for small tasks. 

##Configuration

The configuration files can be accessed in /resources/lite/configs folder being the one to configure "general.conf":
* **tmpDir**: the directory where the temporally files will be stored
* **freeLingDir**: the path where the analyze script of FreeLing is stored (used to interact with FreeLing via external call)
* **serviceUrl**: the http adress where a Wikiminer web instance can be accessed
* **maxTopics**: number of topics sent in one Wikiminer service call to be processed at the same time (see your tomcat http url max size to avoid problems if you host your own Wikipedia miner instance)
* **localMode**: where the Wikiminer will be used using the Java API (Wikiminer is installed in your machine), or via the REST services (Wikiminer may be hosted in other machines, default 50)
* **luceneDir**+(Lang code in upperCase): the directories containing the corpus for the tfidf for each language
* **tfidfTester** : the directory of whose Lucene index (tfidf corpus will be created)



