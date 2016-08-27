# Overview
This document complements the [When Question Test Case Document](https://github.com/jeffrschneider/stanford-question/wiki/When-Question-Test-Cases) document. The logic/rules focuses on identifying which sentence, clause or phrase contains the date we're looking for. 

**Case 1: Matches on Subj and Dobj, lemma match on rVerb**  
Question Sentence: When did Bob eat pizza?  
Question Relations: Subj=Bob, rVerb eat, Dobj=pizza  
Answer Sentence: Bob ate pizza on January 3rd, 2012.   
Answer Relations: Subj=Bob, rVerb=ate, Dobj=pizza   
Temporal Modifier: Date points to rVerb: nmod:tmod ( ate-2 , 3rd-6 )  

**Case 2: Matches on Subj and Dobj, lemma+synonym match on rVerb **
Question Sentence: When did Bob eat pizza?  
Question Relations: Subj=Bob, rVerb eat, Dobj=pizza  
Answer Sentence: Bob devoured the pizza on January 3rd, 2012. 
Answer Relations: Subj=Bob, rVerb=devoured, Dobj=pizza 


