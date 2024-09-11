<h1 align='center'>Système de Question / Réponse avec corpus Wikipedia<br><i>Système expert avec corpus</i></h1>

<p align='center'>
  <img src=https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-etape5.png" alt="Expert System with Corpus"/>
</p>

<h2 align="center">    

  <!-- GitHub -->
  <a href="https://github.com/isabelleysseric/">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" >
  </a>  

  <!-- Project Repo -->
  <a href="https://github.com/isabelleysseric/Question-Answering/">
    <img src="https://img.shields.io/badge/Repo-Question_Answering-green?style=for-the-badge&logo={Question-Answering}&logoColor=white" >
  </a>

  <!-- Wiki Project -->
  <a href="https://github.com/isabelleysseric/Question-Answering/wiki/">
    <img src="https://img.shields.io/badge/Wiki-Question_Answering-green?style=for-the-badge&logo={Question-Answering}&logoColor=white" >
  </a><br>
    
  <!-- AI Page -->
  <a href="https://isabelleysseric.ai/">
    <img src="https://img.shields.io/badge/AI-Page-blue?style=for-the-badge&logo={AI-Page}&logoColor=white" >
  </a>
    
  <!-- Portfollio -->
  <a href="https://isabelleysseric.com/Resume.html">
    <img src="https://img.shields.io/badge/Portfollio-bfbfbf?style=for-the-badge&logo={Portfollio}&logoColor=white" >
  </a>
    
  <!-- LinkedIn -->
  <a href="https://www.linkedin.com/in/isabelleysseric/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" >
  </a>
  <!-- GMAIL -->
  <a href="mailto: isabelleysseric@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" >
  </a>
  
  <!-- Docker Hub -->
  <a href="https://hub.docker.com/u/isabelleysseric">
    <img src="https://img.shields.io/badge/Docker_Hub-2496ED?style=for-the-badge&logo={dockerhub}&logoColor=#2496ed" >
  </a>

  <!-- Gazebo Sim -->
  <a href="https://hub.docker.com/u/isabelleysseric">
    <img src="https://img.shields.io/badge/Gazebo_Sim-orange?style=for-the-badge&logo={gazebosim}&logoColor=#2496ed" >
  </a><br>
  
</h2>
<br>


## Equipe
- [Isabelle Eysseric](https://github.com/isabelleysseric)
- David Poisson
- Nicolas Garde
<br/>
<br/>


## Introduction

### Mise en situation

<p align="justify">Reproduire le système de questions/réponses dans le langage Java du livre Taming Text [01] et de le reproduire en Python.</p>
<p align="justify">Comme données, nous avons utilisé un sous-ensemble des données de Wikipédia [02] afin d’avoir un corpus gratuit et non un moteur de recherche qui utilise l’API de Google qui est payante.</p>
<p align="justify">Nous avons utilisé l'environnement de développement PyCharm [03] avec la version 3.7 de Python, la librairie Whoosh [04] comme moteur de recherche dans notre corpus et Spacy [05] pour les entités nommées.</p>
<p align="justify">Pour le développement du système, nous avons utilisé la méthode du livre Taming Text pour le construire</p>
<p align="center">
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-intro.png" />
</p>  

<p align="justify">L’application compte deux phases distinctes, soit celle de l’indexation des documents du corpus ainsi que la phase de recherche dans les documents à l’aide de l’index inversé (voir Figure 1).</p>  
<p align="justify">Dans le livre Taming Text, leur implémentation de la phase d’indexation consiste à effectuer de la détection de phrases et d’entités nommées, pour ensuite inscrire l’information dans l’index inversé.</p>  
<p align="justify">Lors des recherches, la question est décortiquée et le type de question est déduite. Une requête est générée et exécuté et une fois les résultats obtenus, ceux-ci sont classés par ordre de pertinence.</p>  
<br/>

## Conclusion
<p align="justify">Le temps nous manque pour ce projet, mais il serait intéressant d’améliorer quelques détails</p>
<br/>

### Étape 1 – Indexation
<p align="justify"><b>Corpus</b>: Prendre le temps d’examiner plus de textes du corpus pour se faire une meilleure idée du type de documents que l’on a pour cibler le genre de questions et déterminer celles qui ne peuvent pas être posé. Le corpus actuel a quelques lacunes sur différents sujets. Il répond bien aux questions sur des films mais moins bien sur celles de sciences par exemple. Essayer différents corpus, sur divers sujets afin d’éviter d’avoir des résultats nuls. Aussi avec un volume d’articles beaucoup plus important, nous aurions plus de chance d’obtenir un résultat positif.</p>
<p align="justify"><b>Document</b>: Il faut écrire la liste de documents dans un fichier texte de façon à l‘appeler et non la créer à chaque exécution.</p>
<p align="justify"><b>Indexe</b>: Il faudrait également stocker l’index inversé et non le créer à chaque fois, ce qui permettrait de gagner beaucoup de temps car on le perd principalement dans la création de l’index.</p>
<br/>

### Étape 2 – Traitement des questions
<p align="justify"><b>Type</b>: La prédiction du type de questions est bonne, je ne ferai pas de changements dessus.</p>
<p align="justify"><b>Extraction</b>: Par contre, pour l’extraction, il serait intéressant d’utiliser le pos tagging sur les mots extraits de la requête afin d’affiner les passages et détecter la bonne phrase parmi le passage extrait.</p>
<br/>

### Étape 3 – Recherche de passages textuels
<p align="justify"><b>Segmentation</b>: Prendre le temps de jouer avec la taille de la fenêtre pour voir si la réponse finale est plus raffinée.</p>
<p align="justify"><b>Priorisation</b>: Je ne changerai pas cette partie car elle est bien automatisée.</p>
<br/>

### Étape 4 – Extraction de réponses
<p align="justify">Le système affiche bien la bonne réponse dans le passage par contre, il serait intéressant de raffiner le résultat en éliminant les parties qui ne font pas partie de la réponse. La réponse idéale serait seulement: The current President is Barack Obama.</p>
<p align="justify">La boucle doit être améliorée afin de prendre en compte tous les NER des mots clés et non seulement le 1er qui renvoie True.</p>
<p align="justify">Il faudrait également mettre un poids sur les mots clés en fonction de leur importance dans la séquence afin d’améliorer la pertinence des résultats.</p>
<br/>

### Étape 5 – Évaluation des réponses
<p align="justify">Prendre le temps d’essayer beaucoup de questions diverses et d’examiner les réponses pour s’assurer d’avoir un système beaucoup plus robuste et éviter d’avoir trop de réponses inattendues.</p><br/>
<br/>

## Annexes - Résultats
<p align="justify">Exemple d’un document du corpus :</p>
<p align="justify"><b>0.txt</b></p>
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-annexe0.png" />
</p>
<p align="justify"><b>Création de la liste de documents...</b></p>
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-annexe1.png" />
</p>
<p align="justify"><b>Création de l'index inversé...</b></p>
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-annexe2.png" />
</p>
<p align="justify"><b>L'index inversé...</b></p>
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-annexe3.png" />
</p>
<p align="justify"><b>Exemple d’exécution du système:</b></p>
<p>
  <img src="https://github.com/isabelleysseric/Question-Answering/blob/master/images/nlp-qa-annexe4.png" />
</p>
<br/>


## Référence
<p align="justify">[01] Livre “Taming Text: How to Find, Organize, and Manipulate It” de Grant S. Ingersoll, Thomas S. Morton et Drew Farris, de 2013, aux éditions Manning. ISBN 9781933988382</p>
<p align="justify">[02] Blog ‘’Machine Learning in Action ‘’, l’article ‘’Developing a fast Indexing and Full text Search Engine with Whoosh: A Pure-Python Library’’ écrit par Abhijeet Kumar le 31 juillet 2018 dans la section “Natural Language Processing”.</p>
<p align="justify">[03] L'environnement de développement PyCharm</p>
<p align="justify">[04] La librairie Whoosh est une bibliothèque de moteur de recherche Python pure et rapide créée par Matt Chaput.</p>
<p align="justify">[05] Librairie Spacy pour les entités nommées.</p>
<p align="justify">[06] Acétates sur “Watson QA” à la page 22, du cours “CS 124: “From language to information“ de Jurafsky.</p>
<br/>
