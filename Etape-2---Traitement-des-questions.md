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
<br/>

### Détection du type de réponse
<p align="justify"><i>( Voir fichier question_analizer.py et annexe - Résultats )</i></p>
<p align="justify">On essaie de déterminer si la question est de type LOCATION, HUMAN, NUMERIC, ENTITY en utilisant un enum permettant de remplacer les catégories par des nombres. Nous avons réduit le nombre de catégorie pour améliorer le score de la classification de nos questions. Nous sommes passés de 14 à seulement 4 labels.</p>
<p align="center">
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-etape2.png" />
</p>
<p align="center"><i>Figure 2: Taxonomie des types de questions [06]</i>i></p>

<p align="justify">Tout d’abord la question est traitée avec des RegExpr qui vont détecter la présence de trois mots clefs - “Who”, “When” et "Where”, qui, s’ils sont présents, vont renvoyer respectivement le type de question HUMAN, NUMERIC ou LOCATION. Si les mots clefs ne sont pas présent un classifieur prend le relai pour détecter le type de question.</p>
<p align="justify">Nous avons utilisé un dataset (Data/question-train.txt) avec des questions annotées afin d’entrainer notre classifieur à reconnaitre le type de la question données en entrée. Il y a 1888 questions labelisées. Quelques extraits ici:</p>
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
<br/>

<p align="justify">Nous avons simplifié les labels pour en garder les plus génériques en regroupant certaines catégories similaires comme dans le tableau suivant. Ici, le nom de nos catégories et leur correspondance en chiffres. Nous nous sommes basés sur les catégories des acétates du cours de Jurafsky [06]</p>
<code>'P' : 1 # Human 'A' : 2 # Numeric</code><br/>
<code>'L' : 0 # Location 'D' : 2 # Numeric</code><br/>
<code>'O' : 1 # Human 'F' : 4 # Description</code><br/>
<code>'T' : 2 # Numeric 'W' : 1 # Human</code><br/>
<code>'R' : 2 # Numeric 'B' : 4 # Description</code><br/>
<code>'M' : 2 # Numeric 'Y' : 2 # Description</code><br/>
<code>'C' : 2 # Numeric 'X' : 3 # Entity</code><br/>
<br/>

<p align="justify">On accomplit cette tâche en utilisant un classificateur RNN avec une couche d’embedding, une couche de LSTM bidirectionnel et une couche Dense pour déterminer le type de question.</p>
<code>L = 0 # Location H = 1 # Human N = 2 # Numeric E = 3 # Entity</code><br/>
<code>Score:[[8.3583714e-03 9.8471791e-01 1.9226498e-04 5.6428262e-03 1.0886363e-03]]</code><br/>
<code>Question Type: QuestionType.H</code><br/>
<br/>

### Extraction des termes de requête
<p align="justify"><i>( Voir fichier question_analizer.py et annexe - Résultats )</i></p>
<p align="justify">Pour extraire l’information, nous produisons deux listes</p>
<ul>
    <li><b>words_question</b>: Une liste de mots clés pour les questions types.</li>
    <code>Question words: ['how','what','when','where','which','who','whom','whose','why']</code>
    <li><b>word_list</b>: Une liste des mots principaux de la question reçu en la segmentant.</li>
    <code>Question words: ['president', 'united', 'states]</code>
</ul>
<br/>

<p align="justify">Pour la liste des mots principaux de la question, on a supprimé les mots inutiles comme les mots outils (stopwords), les symboles de ponctuation, les déterminants et les verbes auxiliaires comme “être” et “avoir” et on s’est assuré de renvoyer une liste de mots en minuscules.</p><br/>
<code> &nbsp;  &nbsp; [ 'who', 'is', 'the', 'president', 'of', 'the', 'united', 'states', '?' ]</code><br/>
<code> &nbsp;-> [ 'president', 'united', 'states' ]</code><br/>
<br/>
