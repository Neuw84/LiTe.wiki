The standard format used in LiTe is a JSON file, however using the LiTe API one could access to the Document class where all the information is stored. 

The Json output can be easily parsed using http://www.jsonschema2pojo.org/ 
An example output of LiTe in JSON format  is shown next:
```json
{"knowledgeSource": "wikipedia",
  "name": "documentName",    
  "domainTopics": [ { 
      "title": "Local variable",  
      "id": 1718152
    }],
  "topics": [ 
{ "labels": ["computer error"],
 "translations": [],
      "definition": "",
      "parentCategories": [
        {
          "id": 3466562,
          "sourceTitle": "Computer errors"
        },
      ],
      "topic": "error message",
      "sourceTitle": "Error message",
      "id": 3388502,
      "domainRelatedness": 0.6391197,
      "linksIn": [],
      "linksOut": []
    }]
}
```
The attributes of the JSON are: 

For each document: 
* knowledgeSource: The knowledge source that is used to map/disambigute the extracted terms
* name: the name of the processed document
* domainTopics: a list of important topics in the text's domain (see the reference paper)
 *  title: the title in the knowledge source of the important topic
 *  id: the identifier of the important topic in the knowledge source
* topics: the list of extracted topics
 *  labels: the different ways of referring to this topic (acronyms etc.)
 *  translations: the different translations to other languages of this topic
 *  definition: the definition of the topic extracted from the knowledge base 
 *  parentCategories: a list of categories that are mapped to this topic (in Wikipedia case)
..  * ..id: the unique identifier of the category in Wikipedia
..  * ..sourceTitle: the category title
 *  topic: the extracted topic:
 *  sourceTitle: the way to referring to this topic in the knowledge base 
 *  id: the unique identifier of the topic in the knowledge base
 *  domainRelatedness: the domain relatedness of this topic (float 0 > r > 1)
 *  linksIn: the articles in wikipedia that link to this topic
 *  linksOut: the articles in wikipedia that are linked out by this topic