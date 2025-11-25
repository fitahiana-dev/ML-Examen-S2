## **Examen Final Machine Learning & Data Science**

Réalisé au sein de ISPM - Madagascar (www.ispm-edu.com)

### **1\. Informations sur le Groupe**

Merci de lister tous les membres de l'équipe ayant participé au Hackathon.

#### Membre 1 : 
* nom : TAKA
* prénom(s) : Fenofitahiana
* classe : IGGLIA 5
* numéro : 26
* rôle : Développeur

#### Membre 2 : 
* nom : ANDRINDRAINY
* prénom(s) : Samy Fanambinantsoa 
* classe : IGGLIA 5
* numéro : 43
* rôle : Développeur

#### Membre 3 : 
* nom : RAMAMONJISOA
* prénom(s) : Nandrianina Kevin
* classe : IGGLIA 5
* numéro : 32
* rôle : Développeur

#### Membre 4 : 
* nom : RAJONSON 
* prénom(s) : Andrianony Harris
* classe : IGGLIA 5
* numéro : 30
* rôle : Analyste

#### Membre 5 : 
* nom : RANDRIANJARIHANTA 
* prénom(s) : Solofoniaina Diary Sarobidy
* classe : IGGLIA 5
* numéro : 25
* rôle : Analyste

#### Membre 6 : 
* nom : RABENJASON 
* prénom(s) : Tojosoa 
* classe : IGGLIA 5
* numéro : 46
* rôle : Analyste


### **2\. Résumé du Travail**

Problématique :  
PoketraFinday permet à la population ne pouvant accéder aux solutions bancaires d'effectuer des paiements digitaux et au micro-crédit. Or au fil du temps, on a pu constater une augmentation des fraudes divers dans l'application ce qui met en danger le porte-feuille des utilisateurs. Afin de garantir l'intégrité et d'assurer la confiance du client, il est impératif de résoudre ce problème le plus rapidement possible.

Méthodologie Adoptée :  
Dans la résolution du problème, nous avons procéder à une approche permettant de comparer des modèles divers afin de choisir le plus adéquat. Avant cela, nous aons effecuter l'EDA et la préparation initiale des données. Tout d'abord, nous avons chargés le dataset train.csv contenant les données de plus de 30000 transactions avec les résultats si cette transaction a été une fraude.
Nous avons créés les colonnes "type_encode"(type de transaction) et aussi des colonnes dates et heures. De ce fait, nous avons pu effectuer le plot de nos données et afficher la matrice de correlation.
Au niveau du modèle, nous avons en premier lieu effectuer l'entrainement avec une Régression Logistique, ensuite nous l'avons comparer avec les performances de Random Forest et de SMOTE. Au niveau de la stratégie de validation, nous avons optés pour une division de 20 % pour le test et 80 % pour l'entrainement.    

Résultats Obtenus :  
Le F1-score de Random-forest tourne alentour de 72% et celui de SMOTE est de 68%. Mais le score du Logistic Regression est moins de 6 %. Cela nous montre que il n'y a aucun équilibre entre le recall et la précision.
Mots-clés :  
Fraude,Classification, Random Forest, SMOTE, Mobile Money

### **3\. Contenu du Repository**

Voici la liste des fichiers et liens importants pour évaluer notre travail :

* **notebook.ipynb** : Le code complet (EDA, Preprocessing, Modélisation) avec commentaires.  
* **submission.csv** : Nos prédictions sur le fichier test.csv.  
* **readme.md** : Ce présent rapport.

* *(Ajoutez ici d'autres fichiers si nécessaire, ex: requirements.txt)*

**🔗 Liens Utiles :**

* [**LIEN VERS LA VIDÉO DE PRÉSENTATION** (Google Drive / YouTube)](https://www.youtube.com/)  
* [Lien vers d'autres ressources (Optionnel)](https://www.google.com/)

### **4\. Réponses aux Questions d'Analyse**

*Répondez de manière précise aux questions posées dans le sujet. Utilisez des chiffres ou des références à vos graphiques pour justifier vos réponses.*

**Q1. Pourquoi on utilise F1-Score au lieu de accuracy ?**

Pour minimiser les faux positifs et les faux négatifs.

**Q2. Qu'est ce qui est plus grave ici, les Faux Positifs ou les Faux Négatifs ?**

Faux Négatifs

**Q3. Stratégie de Modélisation : Quelles nouvelles variables (Feature Engineering) ont le plus amélioré votre modèle par rapport à la Baseline ?**

Amount (valeur par transaction)

**Q4. Enoncez tous les types de fraudes que vous avez décelé lors de votre analyse**

* *Fraude par transfert*
* *Fraude par crédit*

**Q5. Selon vous, quelle décision prendre si une transaction *en cours* est détectée comme *fraude* par le modèle ?**
*On attend que la transaction d'arrête mais dès lors qu"elle s'arrête, on bloque l'utilisateur via son ID*

