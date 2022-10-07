<p align='center'>
  <a href="https://github.com/isabelleysseric/Question-Answering">Question-Answering</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://github.com/isabelleysseric/Question-Answering/wiki">Question-Answering</a> (Wiki)<br/>
  <a href="https://github.com/isabelleysseric">isabelleysseric</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://isabelleysseric.com/">isabelleysseric.com</a> (Portfolio)
  &nbsp; • &nbsp;<a href="https://www.linkedin.com/in/isabelle-eysseric/">isabelle-eysseric</a> (LinkedIn) <br/><br/><br/>
  <b>Co-équipiers</b>: Isabelle Eysseric, Nicolas Garde et David Poisson<br/>
</p>
<br/>
<br/>


<p><i>( Voir fichier recherche_infos.py ou annexe - Résultats )</i></p>

<code>Enter a question:</code> <code>who is the president of the united states ?</code><br/>

<p align="justify">Après la priorisation des passages, on traite ces résultats en fonction du type de la question. Pour ce faire, on utilise Spacy afin de détecter les entités nommées des extraits. </p><br/>

<p align="justify">Ici, nous avons la correspondance des entité-nommés de Spacy avec celle de notre classe QuestionType.</p>
<code>'PERSON' : QuestionType.H 'LAW' : QuestionType.D</code><br/>
<code>'NORP' : QuestionType.L 'LANGUAGE' QuestionType.D</code><br/>
<code>'FAC' : QuestionType.L 'DATE' : QuestionType.N</code><br/>
<code>'ORG' : QuestionType.H 'TIME' : QuestionType.N</code><br/>
<code>'GPE' : QuestionType.L 'PERCENT' : QuestionType.N</code><br/>
<code>'LOC' : QuestionType.L 'MONEY' : QuestionType.N</code><br/>
<code>'PRODUCT' : QuestionType.E 'QUANTITY' : QuestionType.N</code><br/>
<code>'EVENT' : QuestionType.E 'ORDINAL' : QuestionType.N</code><br/>
<code>'WORK_OF_ART' : QuestionType.H 'CARDINAL' : QuestionType.D</code><br/>
<br/>

<p align="justify">Pour chaque extrait obtenu avec la librairie Whoosh,on regarde si une des NER (Entités nommées) correspond à celle de la question donnée en entrée. Si oui, l’extrait est donné comme réponse, sinon il passe à un autre extrait. Si aucun des extraits ne correspond au NER de la question alors, le système renvoie aucune réponse.</p>
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-etape4-1.png" />
</p>
<br/>

<p align="justify">On permet au système de renvoyer une ou plusieurs réponses pour que l’utilisateur fasse son choix en cas de réponses non satisfaisantes. Ici, le résultat est fixé à 2:</p>
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-etape4-2.png" />
</p>
<br/>
