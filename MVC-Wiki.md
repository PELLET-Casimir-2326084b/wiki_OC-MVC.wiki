 # Modèle MVC

---

## 1 - Comprendre le modèle MVC

Le modèle **MVC (Model-View-Controller)** est un **design pattern architectural** qui sépare une application en trois composantes principales : le **Modèle**, la **Vue**, et le **Contrôleur**. Cette séparation permet de structurer le code, de rendre les applications plus modulaires, et de faciliter leur maintenance.


### **Forces :**
- **Séparation des préoccupations** : chaque composante a un rôle clair et distinct.
- **Extensibilité** : facilité d’ajouter ou de modifier des fonctionnalités.
- **Réutilisabilité** : composants indépendants réutilisables dans différents contextes.
- **Collaboration simplifiée** : développeurs back-end et front-end peuvent travailler séparément.

### **Faiblesses :**
- **Complexité initiale** : nécessite une bonne compréhension du modèle.
- **Risque** : liens trop étroits entre les composants si mal implémenté.
- **Adaptation**: Surcharge cognitive pour des projets très simples, à utiliser dans des moyens ou grands projets.

### **Principe :**
- **Modèle** : gère les données, la logique métier et l’accès à la base de données.
- **Vue** : affiche les données (interface utilisateur) et reste indépendante de la logique métier.
- **Contrôleur** : agit comme un intermédiaire entre le modèle et la vue, gère les entrées utilisateur et met à jour les autres composants.

---

## 2 - Pseudo-code et Schema

### Exemple visuel en PHP

![image](https://user.oc-static.com/upload/2022/05/09/16521047600873_P2C1-3%20%281%29.png)

### Exemple de code en Java

```java
// Modèle : Gestion des données
class Modele {
    private String donnees;

    public String getDonnees() {
        return donnees;
    }

    public void setDonnees(String donnees) {
        this.donnees = donnees;
    }
}

// Vue : Affichage des données
class Vue {
    public void afficher(String donnees) {
        System.out.println("Données affichées : " + donnees);
    }
}

// Contrôleur : Interaction utilisateur
class Controleur {
    private Modele modele;
    private Vue vue;

    public Controleur(Modele modele, Vue vue) {
        this.modele = modele;
        this.vue = vue;
    }

    public void mettreAJourModele(String nouvellesDonnees) {
        modele.setDonnees(nouvellesDonnees);
    }

    public void rafraichirVue() {
        vue.afficher(modele.getDonnees());
    }
}

// Exemple d'utilisation
public class Main {
    public static void main(String[] args) {
        Modele modele = new Modele();
        Vue vue = new Vue();
        Controleur controleur = new Controleur(modele, vue);

        controleur.mettreAJourModele("Hello MVC");
        controleur.rafraichirVue();
    }
}
```

---

## 3 - Contexte concret

### **Exemple : Gestion d'une application de gestion des tâches**

- **Modèle** : gère une liste de tâches, avec leurs états (à faire, en cours, terminée).
- **Vue** : affiche les tâches dans une interface web ou mobile.
- **Contrôleur** : traite les actions utilisateur (ajouter, modifier, supprimer une tâche) et met à jour le modèle et la vue.

---

## 4 - Contexte d’application

### **Cas pratiques :**

- **Applications web** : avec ou sans frameworks comme Spring MVC ou Laravel.
- **Applications desktop** : développement avec des interfaces utilisateur graphiques.
- **Applications mobiles** : architecture pour iOS (MVC classique) ou Android (MVVM dérivé).
- **Jeux vidéo** : gestion de la logique de jeu séparée de l’interface utilisateur.

---

## 5 - Problématique

- Comment organiser efficacement le code pour séparer les préoccupations métier, interface, et interactions utilisateur ?
- Comment améliorer la réutilisabilité et la modularité dans des applications complexes ?
- Quels avantages offre le modèle MVC par rapport aux architectures monolithiques ?

---

## 6 - Solutions

### Comparaison avec d'autres approches :

Le modèle MVC offre une approche modulaire et robuste pour séparer les responsabilités dans une application. Cette séparation rend le développement, la maintenance et la collaboration plus efficaces.

| Critère                | Modèle MVC            | Architecture Monolithique   |
|------------------------|-----------------------|-----------------------------|
| **Séparation du code**  | Très bonne           | Faible                      |
| **Réutilisabilité**     | Élevée               | Moyenne                     |
| **Facilité de test**    | Bonne (surtout le modèle) | Faible                 |
| **Complexité initiale** | Moyenne              | Faible                      |
| **Adaptabilité**        | Élevée               | Faible                      |


### **Meilleures pratiques** :
- Garder le modèle indépendant des autres composants.
- Minimiser les responsabilités du contrôleur (évitons les "contrôleurs obèses").
- Ne pas inclure de logique métier dans la vue.

---

## Infos supplémentaires :
- **Limitations** : MVC peut devenir complexe pour des projets très simples ou des équipes inexpérimentées.
- **Recommandation** : idéal pour des projets évolutifs et collaboratifs, où la modularité et la maintenance sont essentielles.

## **Sources**

- [Wikipedia](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)
- [OpenClassroom](https://openclassrooms.com/fr/courses/4670706-adoptez-une-architecture-mvc-en-php/7847928-decouvrez-comment-fonctionne-une-architecture-mvc)
- Et notre expérience durant les différents projets ...