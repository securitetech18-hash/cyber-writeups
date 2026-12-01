Le lab <<Fake Bank >>
Objectif :Trouver une page cachée du site d'une fausse banque (fakebank.thm), puis l'utiliser pour ajouter de l'argent à mon compte.
Outil utilisé: dirb, qui teste de nombreux noms de pages à partir de l'adresse d'un site pour trouver des pages cachées. 
Les lignes du résultat qui commencent par << + pages trouvées >> correspondent aux pages trouvés.
Commandes: dirb http://fakebank.thm
Etapes:
1- J'ai lancé dirb sur l'adresse du site.
2- J'ai repéré dans les résultats une page d'administration, non visible depuis le site.
3- Je l'ai ouverte dans le navigateur.
4- J'ai ajouté de l'argent à mon compte depuis cette page.
5- Le message BANK-HACKED s'est affiché, ce qui validait l'exercice.

Ce que je retiens:
  . Une page non liée sur un site n'est pas protégée: un attaquant peut la trouver avec un outil.
  . Une page d'administration doit toujours demander une authentification.
  . Ce type de test se fait uniquement dans un lab ou avec une autorisation écrite.
