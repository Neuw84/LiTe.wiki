You can interact wit LiTe using the API or via the command Line, next both methods are explained. 

### Using LiTe through the API: 

Next an example of usage via the API is described (see **Example.java** int test package)

First a initialization of the EhCache library is made (EhCache library is used to improve performance).

```java
 //initizalize ehcache system
        System.setProperty("net.sf.ehcache.enableShutdownHook", "true");
        if (CacheManager.getCacheManager("ehcacheLitet.xml") == null) {
            CacheManager.create("ehcacheLitet.xml");
        }
        cache = CacheManager.getInstance().getCache("LiteCache");
```
Next a corpus that will hold all the documents to process is created, then a parser will be used in order to read the plain text, tokenize it and adds POS and Chunking information. For this use the provided parsers (PlainText.....) of provide your own. 

```java 
        //load the corpus to process
        Corpus corpus = new Corpus("en");
        //we spedify the directory and the database mapping (wikipedia in this case)
        corpus.loadCorpus("testCorpus", Document.SourceType.wikipedia);
        //will read the document using Illinois NLP utilities
        PlainTextDocumentReaderLBJEn parser = new PlainTextDocumentReaderLBJEn();
```
We initialize the AlgorithnRunner class that will execute in parallel the submitted algorithms, also we specify the directory of the resources dir.
```java
        AlgorithmRunner runner = new AlgorithmRunner();
        String resources = System.getProperty("user.dir") + "/resources/";
```
We initialize and submit to the runner all the algorithms that we want to process.
```java
        //algorithms initializacion
        CValueAlgortithm cvalue = new CValueAlgortithm();
        cvalue.addNewProcessingFilter(new AdjPrepNounFilter());
        TFIDFAlgorithm tf = new TFIDFAlgorithm(new CaseStemmer(CaseStemmer.CaseType.lowercase), "en");
        ShallowParsingGrammarAlgortithm sha = new ShallowParsingGrammarAlgortithm(System.getProperty("user.dir") + "/resources/lite/" + "grammars/Cg2EnGrammar.grammar", "cg3/");
        KPMinerAlgorithm kp = new KPMinerAlgorithm();
        RakeAlgorithm ex = new RakeAlgorithm();
        ex.loadStopWordsList("resources/lite/stopWordLists/RakeStopLists/SmartStopListEn");
        ex.loadPunctStopWord("resources/lite/stopWordLists/RakeStopLists/RakePunctDefaultStopList");
        //algorithm submitting to execute them in parallel
        runner.submitAlgorithm(kp);
        runner.submitAlgorithm(cvalue);
        runner.submitAlgorithm(tf);
        runner.submitAlgorithm(ex);
        runner.submitAlgorithm(sha);
```
We can also load a stop list in order to filter unwanted terms.
```java
  //load stop list
        List<String> standardStop = null;
        try {
            standardStop = Files.readAllLines(Paths.get(resources + "lite/stopWordLists/standardStopList"), StandardCharsets.UTF_8);
        } catch (IOException e1x) {
            Logger.getLogger(WikiTerm.class.getName()).log(Level.SEVERE, null, e1x);
        }
```
Next we initialize the Wikiminer related classes, that will map, disambiguate and relate with the text's domain all the extracted terms to Wikipedia. 
```java
        //initialize Wikiminer helper (class that interacts with Wikiminer services)
        WikiminnerHelper helper = WikiminnerHelper.getInstance(resources);
        helper.setLanguage("en");
        //we may operate in local mode (using Wikiminer as API instead of interacting via REST api
        // helper.setLocalMode(false,"/home/angel/nfs/wikiminer/configs/wikipedia");
        WikiMinerMap wikimapping = new WikiMinerMap(resources, helper);
        CValueWikiDisambiguator disambiguator = new CValueWikiDisambiguator(resources, helper);
        CValueWikiRelationship relate = new CValueWikiRelationship(resources, helper);
        WikipediaData data = new WikipediaData(resources, helper);
        helper.openConnection();
```

Next the Main loop where all the documents stored in a corpus will be processed and its results saved in JSON format
```java
  //process all the documents in the corpus
        while (!corpus.getDocQueue().isEmpty()) {
            Document doc = corpus.getDocQueue().poll();
            doc.setSource(Document.SourceType.wikipedia);
            parser.readSource(doc.getPath());
            doc.setSentenceList(parser.getSentenceList());
            doc.setTokenList(parser.getTokenizedSentenceList());
            System.out.println(doc.getName());
            runner.runAlgorihms(doc, resources);
            doc.applyGlobalStopWordList(standardStop);
            doc.mapThreshold(1.9f, new String[]{"CValue"});
            doc.mapThreshold(0.00034554f, new String[]{"TFIDF"});
            doc.removeAndMixTerms();
            //map document
            wikimapping.mapCorpus(doc);
            disambiguator.disambiguateTopics(doc);
            //we may disambiguate topics that do not disambiguated correctly
            DuplicateRemoval.disambiguationRemoval(doc);
            DuplicateRemoval.topicDuplicateRemoval(doc);
            //obtain the wiki links,labels, etc
            data.processDocument(doc);
            //measure domain relatedness
            relate.relate(doc);
            //save the results
            String toJson = Document.getDocumentJson(doc);
            try {
                FileUtils.writeStringToFile(new File(doc.getName()), toJson);
            } catch (IOException ex1) {
                Logger.getLogger(WikiTerm.class.getName()).log(Level.SEVERE, null, ex1);
            }
        }
```
When all the work is finished we close the Wikiminer connection and close the EhCache.
```java
        //close wikiminer connection and caches
        helper.closeConnection();
        cache.dispose();
        CacheManager.getInstance().shutdown();
```
* **TFIDF**: 