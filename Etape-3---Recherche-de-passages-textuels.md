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


<code>Enter a question:</code> <code>Who is the president of the united states ?</code><br/>
<code>Requête:</code> <code>(content:presid AND content:unit AND content:state)</code><br/>
<code>Nombre de documents retourné:</code> <code>936</code><br/>
<br/>

### Segmentation
<p><i>( Voir fichier recherche_infos.py ou annexe - Résultats )</i></p>
<p align="justify">On utilise la fenêtre de mot (highlighting) de la librairie Whoosh. Elle nous sort les passages contenant les mots clé.</p>
<p align="justify">
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-etape3-segmentation.png" />
</p>  
<br/>

### Priorisation des passages
<p><i>( Voir fichier recherche_infos.py ou annexe - Résultats )</i></p>
<p align="justify">À l’aide de l’algorithme inclue dans la librairie Whoosh, on attribue des scores à chaque passage et on récupère celui qui a le plus haut score. Elle nous trie les passages les plus probables de la requête en fonction du nombre de mots clé dans celui-ci.</p>
<p align="center">
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-etape3-priorisation1.png" />
</p> 
<p align="center">
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-etape3-priorisation2.png" />
</p>


