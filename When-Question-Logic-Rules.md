# Overview
This document complements the [When Question Test Case Document](https://github.com/jeffrschneider/stanford-question/wiki/When-Question-Test-Cases) document. The logic/rules focuses on identifying which sentence, clause or phrase contains the date we're looking for. 

**Case 1: Matches on Subj and Dobj, lemma match on rVerb**  
_Question Sentence_: When did Bob eat pizza?  
_Question Relations_: Subj=Bob, rVerb eat, Dobj=pizza  
_Answer Sentence_: Bob ate pizza on January 3rd, 2012.   
_Answer Relations_: Subj=Bob, rVerb=ate, Dobj=pizza   
_Temporal Modifier_: Date points to rVerb: nmod:tmod ( ate-2 , 3rd-6 )  

**Case 2: Matches on Subj and Dobj, lemma+synonym match on rVerb **  
_Question Sentence_: When did Bob eat pizza?  
_Question Relations_: Subj=Bob, rVerb eat, Dobj=pizza  
_Answer Sentence_: Bob devoured the pizza on January 3rd, 2012. 
_Answer Relations_: Subj=Bob, rVerb=devoured, Dobj=pizza 


