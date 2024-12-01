# Objet composite

---

## 1 - Comprendre l'objet composite

L'objet composite est un **design pattern structurel** qui permet de manipuler un ensemble d’objets comme s’il s’agissait d’un seul objet. Ce modèle est particulièrement utile pour représenter des **structures hiérarchiques**, telles que des arbres ou des graphes. En l'utilisant, les opérations comme l’ajout, la suppression ou le traitement de sous-ensembles deviennent plus uniformes et cohérentes.

### **Forces :**
- Simplifie la gestion des **structures complexes**.
- Offre une **extensibilité dynamique** pour ajouter ou retirer des éléments.
- Favorise la **réutilisation et l’uniformité du code**.

### **Faiblesses :**
- La gestion devient coûteuse si la hiérarchie est **très profonde**.
- Difficile à appliquer si les objets de la structure ont des comportements **très différents**.

### **Principe :**
1. Les objets dans la hiérarchie partagent une **interface commune**.
2. Deux types d’objets :
   - **Composants simples (Leaf)** : éléments terminaux sans sous-composants.
   - **Composants composites (Composite)** : conteneurs regroupant d’autres composants (simples ou composites).

---

## 2 - Pseudo-code

![image](https://github.com/user-attachments/assets/ca0c77fd-ae53-453a-a7f0-e6a2f9073e09)

```java
// Interface commune
interface Composant {
    void operation();
}

// Composant simple
class Feuille implements Composant {
    private String nom;
    public Feuille(String nom) { this.nom = nom; }
    public void operation() {
        System.out.println("Opération sur la feuille : " + nom);
    }
}

// Composant composite
class Composite implements Composant {
    private String nom;
    private List<Composant> enfants = new ArrayList<>();
    public Composite(String nom) { this.nom = nom; }
    public void ajouter(Composant composant) { enfants.add(composant); }
    public void retirer(Composant composant) { enfants.remove(composant); }
    public void operation() {
        System.out.println("Opération sur le composite : " + nom);
        for (Composant enfant : enfants) {
            enfant.operation();
        }
    }
}
```

---

## 3 - Contexte concret

### **Exemple : arborescence de fichiers et de dossiers**

- **Dossier Racine**
  - **Dossier “Documents”**
    - **Fichier “CV.pdf”**
    - **Fichier “Rapport.docx”**
  - **Dossier “Images”**
    - **Fichier “photo.jpg”**

Chaque fichier ou dossier est un composant dans la structure. Les fichiers sont des **feuilles**, tandis que les dossiers sont des **composites** pouvant contenir d’autres composants.

---

## 4 - Contexte d’application

### **Cas pratiques :**
1. **Interface graphique :** conteneurs, boutons, champs texte.
2. **Menus dynamiques** dans une application web ou mobile.
3. **Structures organisationnelles** comme les organigrammes d’entreprise.
4. **Jeux vidéo :** gestion hiérarchique des objets graphiques (groupes, objets individuels).

---

## 5 - Problématique

- Comment structurer et gérer efficacement des données **hiérarchiques** dans un projet ?
- Quels avantages offre le modèle composite par rapport aux **structures imbriquées simples** ?
- Comment maintenir une **modularité** tout en simplifiant la manipulation des objets ?

---

## 6 - Solutions

L’utilisation du patron composite est une bonne approche à ces problématiques. Elle permet de regrouper tous les objets sous un même schéma d’implémentation, avec un comportement par défaut défini par le composant, ainsi que de conserver une hiérarchisation des éléments.

### **Comparaison avec d'autres approches :**

| Critère                 | Modèle Composite          | Structures imbriquées simples | Listes ou Tableaux             | Approches orientées procédure |
|-------------------------|---------------------------|--------------------------------|--------------------------------|--------------------------------|
| **Gestion hiérarchique** | Uniforme                 | Complexe                      | Faible, non intuitive          | Difficile et non réutilisable |
| **Ajout/retrait d’éléments** | Dynamique                | Limitée                       | Nécessite beaucoup de logique  | Peu flexible                  |
| **Réutilisation**       | Élevée                   | Faible                        | Moyen                         | Très faible                   |
| **Lisibilité du code**   | Bonne avec des interfaces | Complexe avec imbriquements   | Lisible pour des structures simples | Faible en cas de logique complexe |
| **Maintenance**         | Facile                   | Difficile                     | Moyen                         | Difficile                     |
| **Performances**        | Bonne pour hiérarchies raisonnables | Bonne pour structures simples | Bonne, mais limité en scalabilité | Dépend de la logique appliquée |

### **Analyse supplémentaire :**
- **Structures imbriquées simples** : adaptées aux structures peu profondes mais deviennent rapidement complexes avec des hiérarchies complexes.
- **Listes ou Tableaux** : efficaces pour stocker des éléments mais offrent peu de flexibilité pour représenter des relations hiérarchiques ou pour manipuler des groupes d’éléments uniformément.
- **Approches orientées procédure** : difficiles à maintenir et à faire évoluer dans des projets où la modularité est importante.

### **Meilleures pratiques :**
1. **Utiliser des interfaces claires** pour unifier les comportements.
2. Minimiser la profondeur de la hiérarchie pour réduire la complexité.
3. Isoler les comportements spécifiques dans des classes distinctes.

---

### **Infos supplémentaires :**
- **Limitations :** le modèle peut devenir complexe si les composants diffèrent beaucoup ou si la structure est profonde. Il serait donc nécessaire de trop généraliser le comportement "par défaut" (l'interface) et la rendrait plus difficile à comprendre.
- **Recommandation :** adopter le modèle composite lorsque les éléments partagent un comportement cohérent et une logique hiérarchique.

### **Sources :**
[Wikipedia - Composite (patron de conception)](https://fr.wikipedia.org/wiki/Composite_(patron_de_conception))  
[Refactoring Guru - Composite](https://refactoring.guru/design-patterns/composite)
