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


<p><i>( Voir fichier recherche_infos.py et annexe - Résultats )</i></p>

<p align="justify">Nous avons opté pour l’approche avec un corpus de texte, plus précisément le corpus de Wikipédia. Ce corpus est disponible gratuitement sur internet.</p>

<p align="justify">Ce corpus contient 70 000 articles de Wikipédia sous format texte. Nous utilisons la librairie Whoosh pour créer l’index inversé à partir de ce corpus.</p>

<code>Corpus:</code><br/>
<code> &nbsp; &nbsp; 0.txt</code><br/>
<code> &nbsp; &nbsp; 1.txt</code><br/>
<code> &nbsp; &nbsp; 2.txt</code><br/>
<code> &nbsp; &nbsp; 3.txt</code><br/>
<br/>

<p align="justify">Pour se faire, nous avons besoin d’organiser le corpus sous forme de liste de documents afin de faciliter l’indexation et de la stocker pour éviter de la reproduire à chaque exécution. Le fichier de cette liste se nomme list_docs.txt et se trouve dans le dossier principal. Chaque document est enregistré dans la forme:</p>
<code>{"title": … , "content": … , "path": … }</code><br/>
<br/>

<p align="justify">Ensuite, nous définissons un schéma pour ranger nos documents dans l’index inversé en passant le contenu des documents à l’analyseur de type stemming.</p>
<code>stem = StemmingAnalyzer()</code><br/>
<code>schema = Schema(</code><br/>
<code> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; title = TEXT(stored=True),</code><br/>
<code> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; content = TEXT(analyzer=stem, stored=True),</code><br/>
<code> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; path = ID(unique=True, stored=True)</code><br/>
<code> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; )</code><br/>
<br/>

<p align="justify">Puis une boucle nous permet d’indexer tous les documents du corpus selon le schéma définit plus tôt.</p>
<code>for doc in list_docs:</code><br/>
<code> &nbsp; &nbsp; writer.add_document( title = doc["title"],</code><br/>
<code> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; content = doc["content"],</code><br/>
<code> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; path = doc["path"]</code><br/>
<code> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; )</code><br/>
<br/>

<p align="justify">Et pour finir, en visualisant quelques lignes de l’index inversé, on a constaté que 2 documents, le <code>7678.txt</code> et le <code>29468.txt</code>, étaient soient l’alphabet en majuscule en 12 répétitions, soit des combinaisons de lettres alphabétiques d’au plus 3 lettres. On a pris la décision de les supprimer du corpus afin d’améliorer nos résultats lors des recherches.</p>
<ul>
    <li><code>7678.txt : a b c … aa ab ac … aaa aab aac … azx azy az</code></li>
    <li><code>29468.txt: N A A B C … X Y Z A B C ... noinclude</code></li>
</ul>
<br/>
