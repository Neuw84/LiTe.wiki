The standard format used in LiTe is a JSON file, however using the LiTe API one could access to the Document class where all the information is stored. 

The Json file can be easily parsed using http://www.jsonschema2pojo.org/ 
The format of the file is described next:
```json
{"knowledgeSource": "wikipedia", --> the knowledge source used for mapping / disambiguation
  "name": "documentName",    --> the document name in the corpus
  "domainTopics": [ { --> the important topics in the document domain
      "title": "Local variable",  --> the unique title (in Wikipedia) of the topic
      "id": 1718152  --> the unique identifier of the topic in Wikipedia
    },...]
  "topics": [  --> the extracted topics
{ "labels": ["computer error",//]
 "translations": [],
      "definition": "An \u003cb\u003eerror message\u003c/b\u003e is information displayed when an unexpected condition occurs, usually on a \u003ca href\u003d\"http://www.en.wikipedia.org/wiki/Computer\"\u003ecomputer\u003c/a\u003e or other device.",
      "parentCategories": [
        {
          "id": 3466562,
          "sourceTitle": "Computer errors"
        },
        {
          "id": 30319607,
          "sourceTitle": "Human–computer interaction"
        }
      ],
      "topic": "error message",
      "sourceTitle": "Error message",
      "id": 3388502,
      "domainRelatedness": 0.6391197,
      "linksIn": [],
      "linksOut": []
    },...]


```
