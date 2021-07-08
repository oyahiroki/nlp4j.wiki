# NLP4J

NLP4J is a library for Natural Language Processing on Java.

# Maven pom.xml

```xml:pom.xml
<dependencies>
	<dependency>
		<groupId>org.nlp4j</groupId>
		<artifactId>nlp4j-core</artifactId>
		<version>[1.3.1.0,)</version>
	</dependency>
	<dependency>
		<groupId>org.nlp4j</groupId>
		<artifactId>nlp4j-stanford</artifactId>
		<version>[1.0.0.0,)</version>
	</dependency>
	<!-- https://mvnrepository.com/artifact/edu.stanford.nlp/stanford-corenlp -->
	<dependency>
		<groupId>edu.stanford.nlp</groupId>
		<artifactId>stanford-corenlp</artifactId>
		<version>4.0.0</version>
		<scope>provided</scope>
	</dependency>
	<!-- https://mvnrepository.com/artifact/edu.stanford.nlp/stanford-corenlp -->
	<dependency>
		<groupId>edu.stanford.nlp</groupId>
		<artifactId>stanford-corenlp</artifactId>
		<version>4.0.0</version>
		<classifier>models</classifier>
		<scope>provided</scope>
	</dependency>
</dependencies>
```

# Java Example

```java:Example.java
StanfordPosDependencyAnnotator ann = new StanfordPosDependencyAnnotator();
Document doc = new DefaultDocument();
doc.putAttribute("text", "I eat sushi with chopsticks.");
ann.setProperty("target", "text");
ann.annotate(doc);
for (Keyword kwd : doc.getKeywords()) {
	if (kwd instanceof KeywordWithDependency) {
		KeywordWithDependency kd = (KeywordWithDependency) kwd;
		System.err.println(kd.toStringAsXml()); // to XML
	}
}
```

# Output

```
<?xml version="1.0" encoding="UTF-8"?>
<w begin="2" depth="0" end="5" facet="VBP" id="0" lex="eat" relation="root" sequence="0" str="eat">
    <w begin="0" depth="1" end="1" facet="PRP" id="1" lex="I" relation="nsubj" sequence="1" str="I"/>
    <w begin="6" depth="1" end="11" facet="NN" id="2" lex="sushi" relation="obj" sequence="2" str="sushi"/>
    <w begin="17" depth="1" end="27" facet="NNS" id="3" lex="chopstick" relation="obl" sequence="3" str="chopsticks">
        <w begin="12" depth="2" end="16" facet="IN" id="4" lex="with" relation="case" sequence="4" str="with"/>
    </w>
    <w begin="27" depth="1" end="28" facet="." id="5" lex="." relation="punct" sequence="5" str="."/>
</w>
```

