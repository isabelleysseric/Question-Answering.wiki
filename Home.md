# Système de Question / Réponse
## Automne 2020
### Équipe: Isabelle Eysseric, Nicolas Garde, David Poisson
<br/>


[Question-Answering](https://github.com/isabelleysseric/Question-Answering) (GitHub)&nbsp; • &nbsp;[Wiki Question-Answering](https://github.com/isabelleysseric/Question-Answering/wiki) (Wiki) 


## Introduction
<br/>

### Mise en situation
<p>Nous avons choisi de faire la question #3 de l’énoncé du travail pratique #3. Celle-ci demandait de reproduire le système de questions/réponses dans le langage Java du livre Taming Text [01] et de le reproduire en Python.</p>
<p>Comme données, nous avons utilisé un sous-ensemble des données de Wikipédia [02] afin d’avoir un corpus gratuit et non un moteur de recherche qui utilise l’API de Google qui est payante.</p>
<p>Nous avons utilisé l'environnement de développement PyCharm [03] avec la version 3.7 de Python, la librairie Whoosh [04] comme moteur de recherche dans notre corpus et Spacy [05] pour les entités nommées.</p>
<p>Pour le développement du système, nous avons utilisé la méthode du livre Taming Text pour le construire</p>
<p align="center">
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-intro.png" />
</p>  

<p>L’application compte deux phases distinctes, soit celle de l’indexation des documents du corpus ainsi que la phase de recherche dans les documents à l’aide de l’index inversé (voir Figure 1).</p>  
<p>Dans le livre Taming Text, leur implémentation de la phase d’indexation consiste à effectuer de la détection de phrases et d’entités nommées, pour ensuite inscrire l’information dans l’index inversé.</p>  
<p>Lors des recherches, la question est décortiquée et le type de question est déduite. Une requête est générée et exécuté et une fois les résultats obtenus, ceux-ci sont classés par ordre de pertinence.</p>  
<br/>

## Etape 1 - Indexation
<p><i>( Voir fichier recherche_infos.py et annexe - Résultats )</i></p>
<p>Nous avons opté pour l’approche avec un corpus de texte, plus précisément le corpus de Wikipédia. Ce corpus est disponible gratuitement sur internet.</p>
<p>Ce corpus contient 70 000 articles de Wikipédia sous format texte. Nous utilisons la librairie Whoosh pour créer l’index inversé à partir de ce corpus.</p>
<code>Corpus:</code><br/>
<code> &nbsp; &nbsp; 0.txt</code><br/>
<code> &nbsp; &nbsp; 1.txt</code><br/>
<code> &nbsp; &nbsp; 2.txt</code><br/>
<code> &nbsp; &nbsp; 3.txt</code><br/>

<p>Pour se faire, nous avons besoin d’organiser le corpus sous forme de liste de documents afin de faciliter l’indexation et de la stocker pour éviter de la reproduire à chaque exécution. Le fichier de cette liste se nomme list_docs.txt et se trouve dans le dossier principal. Chaque document est enregistré dans la forme:</p>
<code>{"title": … , "content": … , "path": … }</code>

<p>Ensuite, nous définissons un schéma pour ranger nos documents dans l’index inversé en passant le contenu des documents à l’analyseur de type stemming.</p>
<code>stem = StemmingAnalyzer()</code><br/>
<code>schema = Schema(</code><br/>
<code> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; title = TEXT(stored=True),</code><br/>
<code> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; content = TEXT(analyzer=stem, stored=True),</code><br/>
<code> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; path = ID(unique=True, stored=True)</code><br/>
<code> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; )</code><br/>

<p>Puis une boucle nous permet d’indexer tous les documents du corpus selon le schéma définit plus tôt.</p>
<code>for doc in list_docs:</code><br/>
<code> &nbsp; &nbsp; writer.add_document( title = doc["title"],</code><br/>
<code> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; content = doc["content"],</code><br/>
<code> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; path = doc["path"]</code><br/>
<code> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; )</code><br/>

<p>Et pour finir, en visualisant quelques lignes de l’index inversé, on a constaté que 2 documents, le <code>7678.txt</code> et le <code>29468.txt</code>, étaient soient l’alphabet en majuscule en 12 répétitions, soit des combinaisons de lettres alphabétiques d’au plus 3 lettres. On a pris la décision de les supprimer du corpus afin d’améliorer nos résultats lors des recherches.</p>
<ul>
    <li><code>7678.txt : a b c … aa ab ac … aaa aab aac … azx azy az</code></li>
    <li><code>29468.txt: N A A B C … X Y Z A B C ... noinclude</code></li>
</ul>
<br/>

## Etape 2 - Traitement des questions
<code>Enter a question:</code> <code>Who is the president of the united states ?</code><br/>
<br/>

### Détection du type de réponse
<p><i>( Voir fichier question_analizer.py et annexe - Résultats )</i></p>
<p>On essaie de déterminer si la question est de type LOCATION, HUMAN, NUMERIC, ENTITY en utilisant un enum permettant de remplacer les catégories par des nombres. Nous avons réduit le nombre de catégorie pour améliorer le score de la classification de nos questions. Nous sommes passés de 14 à seulement 4 labels.</p>
<p align="center">
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-etape2.png" />
</p>
<p align="center"><i>Figure 2: Taxonomie des types de questions [06]</i>i></p>

<p>Tout d’abord la question est traitée avec des RegExpr qui vont détecter la présence de trois mots clefs - “Who”, “When” et "Where”, qui, s’ils sont présents, vont renvoyer respectivement le type de question HUMAN, NUMERIC ou LOCATION. Si les mots clefs ne sont pas présent un classifieur prend le relai pour détecter le type de question.</p>
<p>Nous avons utilisé un dataset (Data/question-train.txt) avec des questions annotées afin d’entrainer notre classifieur à reconnaitre le type de la question données en entrée. Il y a 1888 questions labelisées. Quelques extraits ici:</p>
<code>M How much would a week at Arrowhead Lodge on Table Rock Lake cost?</code><br/>
<code>X What is the name of the society for astronomers?</code><br/>
<code>A What is the frequency response of Bose 301 loudspeakers?</code><br/>
<code>F What is dry ice?</code><br/>
<code>T The city of Los Angeles was founded in what year?</code><br/>
<code>P Who built the airplane called "Albatross"?</code><br/>
<code>L Where is the best place to ski in Colorado?</code><br/>
<code>C What percentage of homeless people are also mentally ill?</code><br/>
<code>D How high is Mount Shasta?</code><br/>
<code>R How long does it take to get a copyright in Canada?</code><br/>
<code>W What is the title of Stephen King's latest book?</code><br/>
<code>B What does OECD stand for?</code><br/>
<code>O Who makes Netscape Communicator?</code><br/>

<p>Nous avons simplifié les labels pour en garder les plus génériques en regroupant certaines catégories similaires comme dans le tableau suivant. Ici, le nom de nos catégories et leur correspondance en chiffres. Nous nous sommes basés sur les catégories des acétates du cours de Jurafsky [06]</p>
<code>'P' : 1 # Human 'A' : 2 # Numeric</code><br/>
<code>'L' : 0 # Location 'D' : 2 # Numeric</code><br/>
<code>'O' : 1 # Human 'F' : 4 # Description</code><br/>
<code>'T' : 2 # Numeric 'W' : 1 # Human</code><br/>
<code>'R' : 2 # Numeric 'B' : 4 # Description</code><br/>
<code>'M' : 2 # Numeric 'Y' : 2 # Description</code><br/>
<code>'C' : 2 # Numeric 'X' : 3 # Entity</code><br/>

<p>On accomplit cette tâche en utilisant un classificateur RNN avec une couche d’embedding, une couche de LSTM bidirectionnel et une couche Dense pour déterminer le type de question.</p>
<code>L = 0 # Location H = 1 # Human N = 2 # Numeric E = 3 # Entity</code><br/>
<code>Score:[[8.3583714e-03 9.8471791e-01 1.9226498e-04 5.6428262e-03 1.0886363e-03]]</code><br/>
<code>Question Type: QuestionType.H</code><br/>
<br/>

### Extraction des termes de requête
<p><i>( Voir fichier question_analizer.py et annexe - Résultats )</i></p>
<p>Pour extraire l’information, nous produisons deux listes</p>
<ul>
    <li><b>words_question</b>: Une liste de mots clés pour les questions types.</li>
    <code>Question words: ['how','what','when','where','which','who','whom','whose','why']</code>
    <li><b>word_list</b>: Une liste des mots principaux de la question reçu en la segmentant.</li>
    <code>Question words: ['president', 'united', 'states]</code>
</ul>

<p>Pour la liste des mots principaux de la question, on a supprimé les mots inutiles comme les mots outils (stopwords), les symboles de ponctuation, les déterminants et les verbes auxiliaires comme “être” et “avoir” et on s’est assuré de renvoyer une liste de mots en minuscules.</p>
<code> &nbsp;  &nbsp; [ 'who', 'is', 'the', 'president', 'of', 'the', 'united', 'states', '?' ]</code><br/>
<code> &nbsp;-> [ 'president', 'united', 'states' ]</code><br/>

## Etape 3 -  Recherche de passages textuels
<code>Enter a question:</code> <code>Who is the president of the united states ?</code><br/>
<code>Requête:</code> <code>(content:presid AND content:unit AND content:state)</code><br/>
<code>Nombre de documents retourné:</code> <code>936</code><br/>
<br/>

### Segmentation
<p><i>( Voir fichier recherche_infos.py ou annexe - Résultats )</i></p>
<p>On utilise la fenêtre de mot (highlighting) de la librairie Whoosh. Elle nous sort les passages contenant les mots clé.</p>
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-etape3-segmentation.png" />
</p>  
<br/>

### Priorisation des passages
<p><i>( Voir fichier recherche_infos.py ou annexe - Résultats )</i></p>
<p>À l’aide de l’algorithme inclue dans la librairie Whoosh, on attribue des scores à chaque passage et on récupère celui qui a le plus haut score. Elle nous trie les passages les plus probables de la requête en fonction du nombre de mots clé dans celui-ci.</p>
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-etape3-segmentation.png" />
</p> 
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-etape3-segmentation.png" />
</p>


## Etape 4 -  Extraction de réponses
<p><i>( Voir fichier recherche_infos.py ou annexe - Résultats )</i></p>
<code>Enter a question:</code> <code>who is the president of the united states ? </code>
<p>Après la priorisation des passages, on traite ces résultats en fonction du type de la question. Pour ce faire, on utilise Spacy afin de détecter les entités nommées des extraits. </p>
<p>Ici, nous avons la correspondance des entité-nommés de Spacy avec celle de notre classe QuestionType.</p>
<code>'PERSON' : QuestionType.H 'LAW' : QuestionType.D</code></br>
<code>'NORP' : QuestionType.L 'LANGUAGE' QuestionType.D</code></br>
<code>'FAC' : QuestionType.L 'DATE' : QuestionType.N</code></br>
<code>'ORG' : QuestionType.H 'TIME' : QuestionType.N</code></br>
<code>'GPE' : QuestionType.L 'PERCENT' : QuestionType.N</code></br>
<code>'LOC' : QuestionType.L 'MONEY' : QuestionType.N</code></br>
<code>'PRODUCT' : QuestionType.E 'QUANTITY' : QuestionType.N</code></br>
<code>'EVENT' : QuestionType.E 'ORDINAL' : QuestionType.N</code></br>
<code>'WORK_OF_ART' : QuestionType.H 'CARDINAL' : QuestionType.D</code></br>

<p>Pour chaque extrait obtenu avec la librairie Whoosh,on regarde si une des NER (Entités nommées) correspond à celle de la question donnée en entrée. Si oui, l’extrait est donné comme réponse, sinon il passe à un autre extrait. Si aucun des extraits ne correspond au NER de la question alors, le système renvoie aucune réponse.</p>
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-etape4-1.png" />
</p>
<br/>

<p>On permet au système de renvoyer une ou plusieurs réponses pour que l’utilisateur fasse son choix en cas de réponses non satisfaisantes. Ici, le résultat est fixé à 2:</p>
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-etape4-2.png" />
</p>
<br/>

## Etape 5 -  Évaluation des réponses
<p><i>( Voir fichier rnn_classifier.py ou annexe - Résultats )</i></p>
<p>Pour évaluer les réponses, nous avons privilégié l’humain afin de s’assurer que les réponses étaient formulées correctement et qu’elles correspondaient bien à nos attentes. Et en effet, la bonne réponse se trouve bien dans l’extrait donné.</p>
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-etape5.png" />
</p>
<br/>

## Conclusion
<p>Le temps nous manque pour ce projet, mais il serait intéressant d’améliorer quelques détails</p>
<br/>

### Étape 1 – Indexation
<p><b>Corpus</b>: Prendre le temps d’examiner plus de textes du corpus pour se faire une meilleure idée du type de documents que l’on a pour cibler le genre de questions et déterminer celles qui ne peuvent pas être posé. Le corpus actuel a quelques lacunes sur différents sujets. Il répond bien aux questions sur des films mais moins bien sur celles de sciences par exemple. Essayer différents corpus, sur divers sujets afin d’éviter d’avoir des résultats nuls. Aussi avec un volume d’articles beaucoup plus important, nous aurions plus de chance d’obtenir un résultat positif.</p>
<p><b>Document</b>: Il faut écrire la liste de documents dans un fichier texte de façon à l‘appeler et non la créer à chaque exécution.</p>
<p><b>Indexe</b>: Il faudrait également stocker l’index inversé et non le créer à chaque fois, ce qui permettrait de gagner beaucoup de temps car on le perd principalement dans la création de l’index.</p>
<br/>

### Étape 2 – Traitement des questions
<p><b>Type</b>: La prédiction du type de questions est bonne, je ne ferai pas de changements dessus.</p>
<p><b>Extraction</b>: Par contre, pour l’extraction, il serait intéressant d’utiliser le pos tagging sur les mots extraits de la requête afin d’affiner les passages et détecter la bonne phrase parmi le passage extrait.</p>
<br/>

### Étape 3 – Recherche de passages textuels
<p><b>Segmentation</b>: Prendre le temps de jouer avec la taille de la fenêtre pour voir si la réponse finale est plus raffinée.</p>
<p><b>Priorisation</b>: Je ne changerai pas cette partie car elle est bien automatisée.</p>
<br/>

### Étape 4 – Extraction de réponses
<p>Le système affiche bien la bonne réponse dans le passage par contre, il serait intéressant de raffiner le résultat en éliminant les parties qui ne font pas partie de la réponse. La réponse idéale serait seulement: The current President is Barack Obama.</p>
<p>La boucle doit être améliorée afin de prendre en compte tous les NER des mots clés et non seulement le 1er qui renvoie True.</p>
<p>Il faudrait également mettre un poids sur les mots clés en fonction de leur importance dans la séquence afin d’améliorer la pertinence des résultats.</p>
<br/>

### Étape 5 – Évaluation des réponses
<p>Prendre le temps d’essayer beaucoup de questions diverses et d’examiner les réponses pour s’assurer d’avoir un système beaucoup plus robuste et éviter d’avoir trop de réponses inattendues.</p>

## Annexes - Résultats
<p>Exemple d’un document du corpus :</p>
<p><b>0.txt</b></p>
<p><code>Image CRPD members svg thumb right px Signatories to the Convention on the Rights of Persons with Disabilities The Convention on the Rights of Persons with Disabilities is an international agreement to protect the rights and Liberty freedom of people with Disability disabilities The Convention was based on international human rights law international human rights laws that were created after the Universal Declaration of Human Rights was Ratification ratified The Convention was adopted by the United Nations General Assembly on December and has been in effect since May Up to December countries have ratified the Convention As of December the European Union has collectively ratified the Convention Part of the Convention includes meetings to make sure the Convention is being followed People with disabilities can also take part in these meetings</code></p><br/>
<br/>
<p><b>Création de la liste de documents...</b></p>
<p><code>list_docs[1]:</code> <code>{'title': 'Doc1', 'content': 'A Prime minister manages the politics of a country With countries that have king s and queen s or they may be in day to day charge but taking orders from the president as in France Countries with a Prime Minister ', 'path': '1.txt'}</code></p><br/>
<br/>
<p><b>Création de l'index inversé...</b></p>
<p>Nombre de documents dans l'index inversé: 69998</p><br/>
<br/>
<p><b>L'index inversé...</b></p>
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-annexe1.png" />
</p>
<br/>

<p><b>Exemple d’exécution du système:</b></p>
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-annexe2.png" />
</p>
<br/>


## Référence
<p>[01] Livre “Taming Text: How to Find, Organize, and Manipulate It” de Grant S. Ingersoll, Thomas S. Morton et Drew Farris, de 2013, aux éditions Manning. ISBN 9781933988382</p>
<p>[02] Blog ‘’Machine Learning in Action ‘’, l’article ‘’Developing a fast Indexing and Full text Search Engine with Whoosh: A Pure-Python Library’’ écrit par Abhijeet Kumar le 31 juillet 2018 dans la section “Natural Language Processing”.</p>
<p>[03] L'environnement de développement PyCharm</p>
<p>[04] La librairie Whoosh est une bibliothèque de moteur de recherche Python pure et rapide créée par Matt Chaput.</p>
<p>[05] Librairie Spacy pour les entités nommées.</p>
<p>[06] Acétates sur “Watson QA” à la page 22, du cours “CS 124: “From language to information“ de Jurafsky.</p>
<br/>
