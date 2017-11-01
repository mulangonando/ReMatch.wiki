Welcome to the ReMatch wiki!

In this page, we describe how our tool works. This tool will be soon up as Webservice which can be accessed via CURL command. 

Let us take an input question "Who is the wife of Barack Obama". If this question is passed in ReMatch tool, it will generate a ranked list of possible DBpedia Relations as follows:

Used Curl Command: 
```
curl -d "Who is the wife of Barack Obama? " http://localhost:8080
```

The generated JSON output which can be parsed to fetch required ontology URL:
```
{"Relation 1": {"1": "http://dbpedia.org/ontology/partner",\
 "2": "http://dbpedia.org/ontology/spouse", \
"3": "http://dbpedia.org/ontology/relative",\
 "4": "http://dbpedia.org/ontology/rival",\
 "5": "http://dbpedia.org/ontology/parent", \
"6": "http://dbpedia.org/ontology/woRMS", \
"7": "http://dbpedia.org/ontology/associate",\
 "8": "http://dbpedia.org/ontology/bird",\
 "9": "http://dbpedia.org/ontology/judge", \
}}
```
Number 1,2,3,4 ... so on denotes the ranking of the retrieved URL where number 1 holds the highest rank. Our tool is completely independent and designed to help Question Answering system developers to reuse this tool for relation extraction and linking task. Any QA developer can access relation extraction and linking functionality of this tool using a simple CURL command. As present, this CURL command is accessed in localhost but will be up as Web Service. A component-oriented QA development Framework [Qanary](https://github.com/WDAqua/Qanary) is already using our tool.

NOTE:
Our tool can now be accessed with the following command: (For questions based on DBPedia Ontology)

curl -d "<< YOUR QUESTION HERE >>" http://94.130.104.232:8081

