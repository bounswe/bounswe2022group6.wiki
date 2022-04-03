Annotating is the result of the act of creating associations between distinct pieces of information which can be encountered in almost every aspect in life in some way. Some examples from our daily life are adding notes to a text, underlining and/or highlighting some parts of textbooks.
Annotations in the online world are not so different from this examples. Comments about shared photos or videos in social media, reviews of products in online shopping apss, or even social network mentions of web resources could all be considered as annotations.

World Wide Web Consortium (W3C) recommended the [Web Annotation Data Model](https://www.w3.org/TR/annotation-model/) on 23/02/2027. The aim of the Web Annotation Data Model is to provide a standard description model and structure to enable annotations to be shared between systems. This sharing operation between systems may be either for sharing with others, or the migration of annotations between devices or platforms. This enhances the functionality and interoperability of the Web. The specification provides a specific JSON format for ease of creation and consumption of annotations.

**So what exactly is a web annotation?**

An annotation is considered to be a set of connected resources, generally including a body and target, and conveys that the body is related to the target. The nature of this relationship is in accordance with the intention of the annotation, but the body is mostly about the target in some way.  Below is a figure depicting the basic model.
![image](https://user-images.githubusercontent.com/74202057/161439017-7db1e9bb-99f4-41c4-8291-dab5407375c9.png)

Basic principles of the Web Annotation Data Model are the followings:

* An Annotation is a rooted, directed graph that represents a relationship between resources.
* There are two primary types of resource that participate in this relationship, Bodies and Targets.
* Annotations have 0 or more Bodies.
* Annotations have 1 or more Targets.
* The content of the Body resources is related to, and typically "about", the content of the Target resources.
* Annotations, Bodies and Targets may have their own properties and relationships, typically including creation and descriptive information.
* The intent behind the creation of an Annotation or the inclusion of a particular Body or Target is an important property and represented by a Motivation resource.

There are more principles that describe additional distinctions regarding the exact nature of Target and Body which can be found [here](https://www.w3.org/TR/annotation-model/).

Example of basic annotation model:
~~~
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno1",
  "type": "Annotation",
  "body": "http://example.org/post1",
  "target": "http://example.com/page1"
}
~~~

Example using external web resources:
~~~
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno2",
  "type": "Annotation",
  "body": {
    "id": "http://example.org/analysis1.mp3",
    "format": "audio/mpeg",
    "language": "fr"
  },
  "target": {
    "id": "http://example.gov/patent1.pdf",
    "format": "application/pdf",
    "language": ["en", "ar"],
    "textDirection": "ltr",
    "processingLanguage": "en"
  }
}
~~~

References:
* https://www.w3.org/TR/annotation-model/
* https://en.wikipedia.org/wiki/Annotation
* https://web.hypothes.is/blog/annotation-is-now-a-web-standard/
