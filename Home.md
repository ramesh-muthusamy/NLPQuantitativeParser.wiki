
# NLP Quant Parser

## **Summary**

NLP based Quantitative language parser is a module build with the requirements as,

Solve simple mathematical word problem using natural language processing and text analytics.
Use PoS Tagging, Parsing and Typed Dependency to analyze the math query.
## **Example:**

Jack had 15 pencils. Jack found three pencils more. How many pencils do Jack have now?
Jill had 40 toys. Jill lost seventeen toys. How many toys are left with Jill?
John had 20 apples. John added 6 apples. How many apples are there with John?

## **Exception: **

John had 20 apples. John gave 26 apples to Jill. How many apples are there with John? - This will give 0 apples.

### Features handled

- Compound values.
       e.g) "John had twenty one apples. John decreased 10 apples. How many apples are there with John?"
- Text to numeric conversion.
       e.g) "Jill had 40 toys. Jill lost seventeen toys. How many toys are left with Jill?"
- Dependency Mapping.
       e.g) "John had twenty one apples. Jill added 6 apples. How many apples are there with John?"
- POS tagging based response.
- Handling Mathematically equivalent verbs
        positiveQuantList.add(HAD);
        positiveQuantList.add(FOUND);
        positiveQuantList.add(INCREASED);
        positiveQuantList.add(ADDED);
        negativeQuantList.add(GAVE);
        negativeQuantList.add(LOST);
        negativeQuantList.add(DECREASED);

### Limitations
Compounding words conversion more than 99 is not handled.
Multiple nouns in the same sentence is not handled.

### Usage

mvn package
java -cp /Users/ramesh/code/NLPQuant/target/NLPQuant-1.0-SNAPSHOT-jar-with-dependencies.jar com.isb.ta.core.NLPCore "John had twenty one apples. Jill added 6 apples. How many apples are there with John?"

#Demoe Usage
mvn package
java -cp /Users/ramesh/code/NLPQuant/target/NLPQuant-1.0-SNAPSHOT-jar-with-dependencies.jar com.isb.ta.core.NLPCoreEvaluator

### sample output

User input John had twenty one apples. John decreased 21 apples. How many apples are there with John?
***************** POST TAG START*********************
John/NNP
had/VBD
twenty/CD
one/CD
apples/NNS
./.
John/NNP
decreased/VBD
21/CD
apples/NNS
./.
How/WRB
many/JJ
apples/NNS
are/VBP
there/EX
with/IN
John/NNP
?/.
***************** POST TAG COMPLETE*********************
***************** DEPENDENCY MAPPING START*********************
ROOT-0{CharacterOffsetBeginAnnotation=-1, CharacterOffsetEndAnnotation=-1, PartOfSpeechAnnotation=null, TextAnnotation=ROOT}Typed Dependencies:
[nsubj(had-2, John-1), root(ROOT-0, had-2), compound(one-4, twenty-3), nummod(apples-5, one-4), dobj(had-2, apples-5), punct(had-2, .-6)]
***************** DEPENDENCY MAPPING COMPLETE*********************
***************** DEPENDENCY MAPPING START*********************
ROOT-0{CharacterOffsetBeginAnnotation=-1, CharacterOffsetEndAnnotation=-1, PartOfSpeechAnnotation=null, TextAnnotation=ROOT}Typed Dependencies:
[nsubj(decreased-2, John-1), root(ROOT-0, decreased-2), nummod(apples-4, 21-3), dobj(decreased-2, apples-4), punct(decreased-2, .-5)]
***************** DEPENDENCY MAPPING COMPLETE*********************
***************** DEPENDENCY MAPPING START*********************
ROOT-0{CharacterOffsetBeginAnnotation=-1, CharacterOffsetEndAnnotation=-1, PartOfSpeechAnnotation=null, TextAnnotation=ROOT}Typed Dependencies:
[advmod(many-2, How-1), amod(apples-3, many-2), nsubj(are-4, apples-3), root(ROOT-0, are-4), expl(are-4, there-5), case(John-7, with-6), nmod(are-4, John-7), punct(are-4, ?-8)]
Response:John has 47 apples
***************** DEPENDENCY MAPPING COMPLETE*********************

Process finished with exit code 0

 