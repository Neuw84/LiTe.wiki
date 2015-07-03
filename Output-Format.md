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
* knowledgeSource
* name
* domainTopics
 *  title
 *  id
* topics
 *  labels
 *  translations
 *  definition
 *  parentCategories
   *    id
   *    sourceTitle
 *  topic
 *  sourceTitle
 *  id
 *  domainRelatedness
 *  linksIn
 *  linksOut