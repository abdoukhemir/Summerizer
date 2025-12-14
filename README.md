# 🚀 Système de Résumé Automatique Personnalisé (IA Générative)

[cite_start]**Développé par :** Khemir Abderrahmen & Eya Ben Fredj [cite: 8]
[cite_start]**Filière :** Informatique Appliquée IA3.1, École Nationale d'Ingénieurs de Sousse (ENISo) [cite: 5, 10]

---

## 💡 Introduction

[cite_start]Ce projet propose une solution innovante utilisant l'Intelligence Artificielle (IA) générative pour créer des résumés automatiques et **personnalisés** d'articles scientifiques en français[cite: 16].

[cite_start]Face à la surcharge informationnelle, notre système vise à faciliter l'accès à l'information en adaptant le contenu du résumé aux besoins spécifiques de l'utilisateur (persona)[cite: 15, 17].

## ✨ Fonctionnalités Principales

[cite_start]Le système intègre un pipeline complet, de l'extraction de données à la génération de contenu adapté[cite: 19].

* [cite_start]**Extraction PDF :** Conversion de documents PDF en texte structuré[cite: 24].
* [cite_start]**Nettoyage automatique :** Préparation avancée du texte pour l'analyse par le modèle d'IA[cite: 25].
* [cite_start]**Résumé Personnalisé (Abstractif) :** Génération d'un résumé original (paraphrase et synthèse) adapté à un profil utilisateur spécifique[cite: 26, 50, 53].
* [cite_start]**Interface Interactive :** Permet de tester et de générer facilement les résumés pour différents personas[cite: 27, 176].
* [cite_start]**Export des résultats :** Sauvegarde des résumés générés dans un fichier texte[cite: 28, 196].

## 👤 Personas Implémentés

[cite_start]L'originalité du projet repose sur la personnalisation du résumé selon le profil de l'utilisateur[cite: 17]. [cite_start]Le système supporte 7 profils distincts[cite: 30]:

| Persona | Objectif du Résumé |
| :--- | :--- |
| **Étudiant** | [cite_start]Apprentissage des concepts fondamentaux et explications pédagogiques [cite: 31, 18] |
| **Professeur** | [cite_start]Préparation de contenu pédagogique [cite: 31] |
| **Chercheur** | [cite_start]Analyse méthodologique détaillée [cite: 31, 18] |
| **Technicien** | [cite_start]Aspects pratiques d'implémentation [cite: 31] |
| **Docteur** | [cite_start]Applications cliniques [cite: 31] |
| **Manager** | [cite_start]Implications stratégiques et financières [cite: 32, 18] |
| **Journaliste** | [cite_start]Vulgarisation pour grand public [cite: 32] |

## ⚙️ Technologies et Modèle

### Architecture

[cite_start]L'architecture est modulaire, suivant un pipeline allant du chargement du PDF à l'affichage du résultat[cite: 84]:
1.  [cite_start]Chargement du PDF [cite: 85]
2.  [cite_start]Extraction du texte brut [cite: 86]
3.  [cite_start]Nettoyage et Prétraitement [cite: 87]
4.  [cite_start]Découpage en *chunks* (si nécessaire) [cite: 88, 153]
5.  [cite_start]Génération de résumé (selon le persona) [cite: 89]
6.  [cite_start]Agrégation des résultats [cite: 90]
7.  [cite_start]Affichage [cite: 91]

### Modèle d'IA

[cite_start]Le projet utilise l'IA Générative pour la production de contenu nouveau et l'adaptation stylistique[cite: 42, 44].

* [cite_start]**Modèle Principal :** `barthez-orangesum-abstract` [cite: 55]
    * [cite_start]**Architecture :** Basé sur BART[cite: 59].
    * [cite_start]**Spécificité :** Fine-tuné pour le français et spécialisé dans le résumé scientifique[cite: 57, 58].
    * [cite_start]**Raison du choix :** Qualité du résumé abstractif et performance en français[cite: 62, 64].
* [cite_start]**Modèle de Secours :** `distilbart-cnn-12-6` (utilisé comme solution de *fallback*)[cite: 67, 69].

### Dépendances Techniques

| Dépendance | Version Minimale | Rôle |
| :--- | :--- | :--- |
| `transformers` | [cite_start]$>=4.57.1$ [cite: 307] | [cite_start]Chargement et utilisation des modèles BART [cite: 93] |
| `PyPDF2` | [cite_start]$>=3.0.1$ [cite: 309] | [cite_start]Algorithme d'extraction PDF [cite: 93] |
| `ipywidgets` | [cite_start]$>=8.0.0$ [cite: 309] | [cite_start]Développement de l'interface utilisateur [cite: 176, 93] |
| `nltk` | [cite_start]$>=3.9.2$ [cite: 309] | [cite_start]Traitement du langage et nettoyage de texte [cite: 93] |
| `torch` | [cite_start]$>=2.9.1$ [cite: 309] | Framework de Machine Learning (Backend) |

---

## 🛠️ Installation et Utilisation

### 1. Prérequis

Assurez-vous d'avoir Python installé.

### 2. Installation des Dépendances

Installez toutes les bibliothèques requises :

```bash
pip install -r requirements.txt
# (Si un fichier requirements.txt n'est pas disponible, utilisez les versions minimales listées ci-dessus)