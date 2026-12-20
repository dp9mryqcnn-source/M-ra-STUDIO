# COPILOTE — Étape 1 : Audit et proposition technique

> Version 1.0 — 20 décembre 2026
> Statut : **proposition en attente de validation**. Aucune installation n'a été faite, aucun environnement n'a été modifié.

Ce document répond à la « première mission » du cahier des charges (section 21). Il suit les 17 points demandés, puis classe ce qui est facile, difficile, à compromis, déconseillé ou à reporter.

Le modèle de données détaillé est dans [`02-MODELE-DE-DONNEES.md`](./02-MODELE-DE-DONNEES.md).
Le suivi du projet est dans [`../SUIVI_PROJET.md`](../SUIVI_PROJET.md).

---

## Résumé en une page

| Question | Recommandation |
|---|---|
| Application de bureau | **Tauri 2** (fenêtre Windows légère, ~10 Mo) |
| Interface | **React + TypeScript**, outil de build **Vite** (pas Next.js) |
| Style et composants | **Tailwind CSS** + composants accessibles (Radix UI) + animations sobres (Motion) |
| Base de données | **SQLite**, **un fichier par espace de travail** |
| Recherche | **SQLite FTS5** (recherche plein texte, sans IA), puis recherche sémantique plus tard |
| Moteur métier et calculs | **TypeScript pur**, testé à 100 %, sans IA |
| IA locale | **Ollama** au début, derrière une interface interchangeable ; modèle de 4 à 8 milliards de paramètres |
| Python | **Pas au départ** (tout se fait en TypeScript) |
| Où développer | **Ici (environnement cloud) + compilation Windows automatique sur GitHub**, pour ne rien installer sur le PC professionnel |
| Coût | **0 €** pour développer et utiliser ; 100 à 500 €/an seulement si on distribue commercialement (signature de code) |

**Le principe directeur :** l'IA *comprend* et *rédige* ; le moteur métier *vérifie*, *calcule* et *décide ce qui manque* ; **vous** *validez*. Les trois ne sont jamais mélangés.

---

## 1. Architecture technique recommandée

### 1.1 Vue d'ensemble

```
┌──────────────────────────────────────────────────────────────────┐
│                  APPLICATION WINDOWS (Tauri 2)                    │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │ 1. INTERFACE (React + TypeScript)                            │ │
│  │    Tableau de bord · Clients · Produits · Devis · Tâches ·   │ │
│  │    Documents · Connaissances · Copilote (conversation)       │ │
│  └──────────────────────────┬───────────────────────────────────┘ │
│                             │ appelle uniquement des « services » │
│  ┌──────────────────────────▼───────────────────────────────────┐ │
│  │ 2. MOTEUR MÉTIER (TypeScript pur, sans IA)                   │ │
│  │    • Calculs : prix, TVA, marges, totaux (centimes entiers)  │ │
│  │    • Règles : validité des tarifs, disponibilités, statuts   │ │
│  │    • Moteur de questions : ce qui manque, pourquoi           │ │
│  │    • Actions : toute écriture passe ici + journal            │ │
│  └───────┬───────────────────────────────┬──────────────────────┘ │
│          │                               │                        │
│  ┌───────▼────────────┐       ┌──────────▼─────────────────────┐  │
│  │ 3. ACCÈS AUX       │       │ 4. PASSERELLE IA               │  │
│  │    DONNÉES         │       │    Interface « FournisseurIA » │  │
│  │    (dépôts SQLite) │       │    • Ollama (local)            │  │
│  │                    │       │    • « Aucune IA » (dégradé)   │  │
│  │                    │       │    • llama.cpp intégré (plus   │  │
│  │                    │       │      tard)                     │  │
│  └───────┬────────────┘       └──────────┬─────────────────────┘  │
└──────────┼───────────────────────────────┼────────────────────────┘
           │                               │ http://127.0.0.1 seulement
  ┌────────▼─────────────────┐    ┌────────▼──────────────┐
  │ Fichiers locaux          │    │ Ollama (programme     │
  │ Documents/COPILOTE/      │    │ séparé, sur le même   │
  │  ├ espaces/demo.sqlite   │    │ PC, hors ligne)       │
  │  ├ espaces/pro.sqlite    │    └───────────────────────┘
  │  ├ documents/…           │
  │  └ sauvegardes/…         │
  └──────────────────────────┘
```

### 1.2 Les neuf séparations demandées

| Séparation demandée | Où elle se trouve |
|---|---|
| Interface utilisateur | `src/ui/` — n'écrit jamais directement en base |
| Moteur métier | `src/metier/` — fonctions pures, testées, sans IA |
| Moteur d'IA | `src/ia/` — une seule interface, plusieurs fournisseurs |
| Base clients | tables `client*`, `contact`, `information` |
| Base produits | tables `produit*`, `tarif*`, `fournisseur` |
| Base documentaire | tables `document*` + dossier `documents/` |
| Historique et tâches | tables `evenement`, `tache`, `journal_operation` |
| Sauvegardes | `src/sauvegarde/` + dossier choisi par l'utilisateur |
| Paramètres et règles | tables `parametre`, `regle_apprise`, `preference` |

**Les données ne dépendent pas de l'IA.** La base SQLite ne contient aucun élément propre à un modèle. Si l'on change de modèle demain, on ne perd rien. Seul l'index de recherche sémantique (étape 5) serait recalculé automatiquement.

### 1.3 Pourquoi l'IA n'a pas le droit d'agir seule

L'IA ne reçoit jamais d'accès direct à la base. Elle ne fait que **proposer** une réponse structurée, par exemple :

```json
{ "intention": "preparer_devis", "client": "Boulangerie Fictive Martin", "produits": ["farine T65"] }
```

Le moteur métier vérifie ensuite chaque élément dans la base, puis l'interface vous montre le résultat pour validation. C'est ce qui rend le logiciel fiable même avec un petit modèle d'IA qui se trompe parfois.

---

## 2. Comparaison des technologies

### 2.1 Application de bureau

| Critère | **Tauri 2** ✅ | Electron | .NET (WPF/WinUI) | Python (PySide/Qt) | Application web locale (PWA) |
|---|---|---|---|---|---|
| Taille de l'installateur | ~10 Mo | ~100 Mo | ~50 Mo | ~80–150 Mo | 0 |
| Mémoire au repos | ~80–150 Mo | ~250–400 Mo | ~100 Mo | ~150 Mo | navigateur |
| Langage côté interface | TS/React | TS/React | C#/XAML | Python | TS/React |
| Interface moderne et animée | Excellente | Excellente | Moyenne, plus d'effort | Moyenne | Excellente |
| Accès fichiers, SQLite | Oui (plugins) | Oui | Oui | Oui | **Fragile** (le navigateur peut effacer les données) |
| Langages à apprendre | TS + un peu de Rust (configuration) | TS seul | C# | Python | TS seul |
| Installation sans droits admin | Oui (mode « utilisateur ») | Oui | Oui | Oui | — |
| Mac/Linux plus tard | Oui | Oui | Non | Oui | Oui |

**Recommandation : Tauri 2.**
- **Mémoire :** sur 16 Go de RAM, l'IA en prendra 5 à 8. Electron consommerait 200 à 300 Mo de plus pour rien.
- **Sécurité :** Tauri bloque par défaut tout accès au réseau ou au disque qui n'est pas explicitement autorisé. Cela correspond à votre exigence « aucune transmission réseau non autorisée ».
- **Rust :** on n'en écrira presque pas. Toute la logique sera en TypeScript. Rust ne servira qu'à configurer l'application.
- **Conséquence à connaître :** la compilation d'une application Tauri pour Windows exige des outils Microsoft (Visual Studio Build Tools) qui demandent souvent des droits administrateur. **Solution :** la compilation se fera sur les serveurs Windows de GitHub (voir § 4.3). Vous n'aurez rien à installer pour développer.

**Plan B :** Electron. On le choisirait si Tauri posait un problème bloquant. Le code React serait réutilisable presque tel quel.

**Pourquoi pas Next.js**, comme dans votre projet Møra Studio ? Next.js est conçu pour des sites avec un serveur. Pour une application de bureau hors ligne, **Vite** est plus simple, plus rapide et officiellement recommandé par Tauri.

### 2.2 Base de données

| Option | Verdict |
|---|---|
| **SQLite** ✅ | Un simple fichier. Aucun serveur, extrêmement fiable, sauvegarde facile. Recherche plein texte intégrée (FTS5). Idéal. |
| PostgreSQL / MySQL | Un serveur à installer et administrer. Inutile pour un poste seul. |
| Fichiers JSON | Pas de requêtes, risque de corruption, pas de transactions. Déconseillé. |
| Stockage du navigateur (IndexedDB/localStorage) | Peut être effacé par le système. Déconseillé pour des données métier. |

### 2.3 IA locale : moteur d'exécution

| Option | Avantages | Inconvénients | Verdict |
|---|---|---|---|
| **Ollama** ✅ (départ) | Très simple. Gère les modèles. API locale standard. Installation par utilisateur. | Programme séparé à installer. Un service écoute sur `127.0.0.1:11434` (local uniquement, mais l'informatique d'entreprise peut s'y opposer). | Idéal pour démarrer |
| llama.cpp intégré | Aucun programme séparé : livré *dans* COPILOTE. Contrôle total. | Plus de travail d'intégration. | **Cible pour la version commerciale** |
| LM Studio | Belle interface | Licence moins adaptée à un usage commercial intégré. Interface en double. | Non |
| Python (transformers) | Flexible | Lourd, lent sur processeur, empaquetage difficile | Non |

Comme le code passe par l'interface `FournisseurIA`, passer d'Ollama à llama.cpp intégré ne touchera qu'un seul fichier.

### 2.4 IA locale : choix du modèle (à confirmer par des tests à l'étape 5)

Le paysage des modèles change tous les trois mois. Voici les **candidats à tester sur votre machine**, et non un choix définitif :

| Taille | Candidats (fin 2026) | RAM utilisée (quantifié Q4) | Vitesse probable sur processeur seul | Usage |
|---|---|---|---|---|
| ~4 milliards | Qwen 3.x 4B, Phi-4 mini, Gemma 3/4 4B | ~3 Go | rapide (10–20 mots/s) | Comprendre une demande, extraire des champs |
| ~7–8 milliards | Lucie 7B (français), Qwen 3 8B, Mistral 7B, Llama 3.x 8B | ~5 Go | moyen (4–10 mots/s) | Rédaction de mails de qualité |
| ~12–14 milliards | Mistral Nemo 12B, Qwen 3 14B | ~7–9 Go | lent sans carte graphique | Seulement si le PC a un bon GPU |
| ~24 milliards | Mistral Small 24B | ~14 Go | **trop lourd pour 16 Go** | Déconseillé |
| Recherche sémantique | bge-m3, nomic-embed-text | ~0,5–1 Go | rapide | Base de connaissances (étape 5) |

**Critères de choix à l'étape 5 :**
1. Qualité du français professionnel.
2. Capacité à répondre en JSON structuré, de façon fiable.
3. Vitesse réelle sur votre processeur.
4. **Licence compatible avec une commercialisation.** Apache 2.0 et MIT conviennent. Les licences Llama et Gemma imposent des conditions particulières à vérifier.

**Stratégie probable :** un petit modèle (~4B) pour *comprendre* les demandes, car c'est rapide. Un modèle moyen (~8B) pour *rédiger* les mails, ce qui peut prendre 20 à 60 secondes sans carte graphique. On affichera la progression.

### 2.5 Autres briques

| Besoin | Choix | Remarque |
|---|---|---|
| Lecture PDF | pdf.js (TypeScript) | PDF texte uniquement. Les **PDF scannés** demandent de l'OCR (reconnaissance de texte dans une image), ce qui est reporté. |
| Lecture DOCX | mammoth | |
| Lecture/écriture Excel | ExcelJS | |
| Lecture CSV | Papa Parse | Gère les séparateurs `;` (Excel français) |
| Export PDF des devis | pdfmake ou @react-pdf | Mise en page professionnelle |
| Validation des données | Zod | Vérifie aussi chaque réponse de l'IA |
| Tests | Vitest (logique) + Playwright (interface) | |
| Composants accessibles | Radix UI | Clavier, lecteurs d'écran |

---

## 3. Besoins matériels

### 3.1 Ce qu'il faut identifier sur le PC (sans rien installer)

**Méthode la plus sûre, sans aucune commande :**
`Ctrl + Maj + Échap` → onglet **Performances**. Vous y trouverez :
- **Processeur** : nom exact (ex. « Intel Core i5-1245U »), nombre de cœurs.
- **Mémoire** : 16 Go confirmés, vitesse.
- **GPU** : nom de la carte graphique et « mémoire GPU dédiée ».
- **Disque** : espace libre (aussi visible dans l'Explorateur, « Ce PC »).

Et `Touche Windows` → tapez `winver` → Entrée : la version exacte de Windows.

👉 **Envoyez-moi ces cinq informations.** Elles détermineront le choix du modèle d'IA.

### 3.2 Besoins estimés

| Ressource | Minimum | Confortable |
|---|---|---|
| RAM | 16 Go (votre cas : suffisant avec un modèle ≤ 8B) | 32 Go |
| Disque | ~8 Go (application + un modèle + données) | 20 Go (plusieurs modèles à comparer) |
| Processeur | 4 cœurs récents (2020+) | 8 cœurs et plus |
| GPU | Aucun obligatoire | NVIDIA avec ≥ 6 Go dédiés, qui multiplie la vitesse de l'IA par 3 à 10 |
| Windows | 10 (version 1803+) ou 11 | 11 |

Un **PC portable professionnel typique** (processeur Intel/AMD basse consommation, graphique intégré) fera tourner un modèle de 4B confortablement et un modèle de 8B lentement mais correctement.

---

## 4. Compatibilité Windows

### 4.1 Points vérifiés
- **WebView2** (le moteur d'affichage utilisé par Tauri) est **fourni avec Windows 10 récent et Windows 11**. Il n'y a rien à ajouter dans la grande majorité des cas.
- **Installateur « par utilisateur »** (NSIS, mode `currentUser`) : il s'installe dans votre dossier personnel, **sans droits administrateur**.
- **Ollama** propose aussi une installation dans le profil utilisateur.

### 4.2 Points de vigilance en entreprise
| Risque | Conséquence | Réponse |
|---|---|---|
| Politique d'entreprise (AppLocker, Intune, antivirus) | L'exécutable peut être bloqué même sans droits admin | **Demander l'accord du service informatique avant toute installation** |
| SmartScreen (« Windows a protégé votre ordinateur ») | Avertissement si l'application n'est pas signée | Normal en phase de test ; signature de code avant distribution |
| Service Ollama local (port 11434) | Peut être signalé par l'antivirus ou interdit par la politique | Le mentionner explicitement à l'informatique ; alternative : llama.cpp intégré |
| Proxy d'entreprise | Peut bloquer le téléchargement des modèles | Télécharger les modèles ailleurs, les copier ensuite |

> ⚠️ **Rappel important (vous l'avez écrit vous-même) :** fonctionner hors ligne ne rend pas l'installation autorisée. **Je recommande de ne rien installer sur le PC professionnel avant l'étape 6**, et seulement avec l'accord écrit de votre service informatique. D'ici là, on développe et on teste ailleurs.

### 4.3 Où développer, alors ?

| Lieu | Rôle |
|---|---|
| **Cet environnement cloud (Claude Code)** | J'écris le code, je lance les tests et je vous montre l'interface dans un navigateur |
| **GitHub Actions (serveurs Windows gratuits)** | Compile automatiquement l'installateur `.exe` Windows à chaque version et lance les tests sous Windows |
| **Un PC personnel (si vous en avez un)** | Premier test réel de l'installateur, sans risque pour l'entreprise |
| **PC professionnel** | Seulement après accord de l'informatique |

**Limite honnête :** je ne peux pas cliquer moi-même dans une fenêtre Windows. Je teste la logique et l'interface ici, GitHub teste la compilation Windows, et **vous** ferez les tests visuels finaux sur Windows.

---

## 5. Contraintes du fonctionnement hors ligne

| Fonction | Sans Internet | Sans IA (Ollama absent ou arrêté) |
|---|---|---|
| Clients, produits, tâches, documents | ✅ | ✅ |
| Recherche par mots | ✅ | ✅ (FTS5) |
| Calculs de devis, TVA, marges | ✅ | ✅ (moteur déterministe) |
| Création de devis | ✅ | ✅ via **assistant guidé** (formulaire étape par étape) |
| Questions intelligentes | ✅ | ✅ en partie : le moteur détecte ce qui manque, sans comprendre le langage libre |
| Comprendre une phrase libre | ✅ | ❌ remplacée par des choix guidés |
| Rédaction de mails | ✅ | ⚠️ **modèles de mails** à trous (sans IA) |
| Résumés de documents | ✅ | ❌ (extraction de dates et montants toujours possible, par règles) |
| Recherche « par le sens » | ✅ | ❌, repli sur la recherche par mots |
| Sauvegardes | ✅ | ✅ |

**Seul moment où Internet est nécessaire :** télécharger une fois l'application, Ollama et le ou les modèles (2 à 6 Go chacun). Ensuite, tout fonctionne hors ligne.

**Garantie technique :** la configuration de Tauri (politique de sécurité du contenu) interdira toute connexion réseau sauf vers `127.0.0.1` (votre propre PC). Ce verrou est vérifiable : il ne s'agit pas d'une promesse.

---

## 6. Modèle de données

Détaillé dans [`02-MODELE-DE-DONNEES.md`](./02-MODELE-DE-DONNEES.md). Les grands principes :

1. **Un fichier SQLite par espace de travail.** « Démo » et « Mon activité » ne peuvent physiquement pas se mélanger. C'est aussi la base de la future version multi-entreprises.
2. **Montants en centimes entiers** (`1999` = 19,99 €). On n'utilise jamais de nombres à virgule, qui produisent des erreurs d'arrondi.
3. **Traçabilité systématique** : chaque information importante porte sa *source*, sa *date*, sa *validité*, son *statut* et son *niveau de confirmation*.
4. **Rien n'est vraiment effacé sans confirmation.** Les suppressions passent d'abord par « archivé ». Un journal enregistre chaque opération.
5. **Les tarifs ont un historique.** On ne modifie jamais un prix : on en ajoute un nouveau, avec ses dates de validité.
6. **Un devis fige ses prix.** Chaque ligne mémorise le prix utilisé *et d'où il vient*, même si la base produits change ensuite.
7. **Données fictives marquées.** Elles vivent dans un espace « Démo » avec un bandeau visible et des noms qui ne peuvent pas être confondus avec de vrais clients.

### Les 5 niveaux de confirmation (exigence du § 7 du cahier des charges)

| Niveau | Code | Affichage | Peut servir à un devis ? |
|---|---|---|---|
| Confirmée | `confirmee` | ✅ vert | Oui |
| Extraite d'un document | `extraite_document` | 📄 bleu | Oui, après relecture signalée |
| Déduite par l'IA | `deduite_ia` | 💡 violet | **Non**, doit d'abord être confirmée |
| À vérifier | `a_verifier` | ⚠️ orange | Non, une question est posée |
| Obsolète | `obsolete` | ⏳ gris barré | Non |

Une information `deduite_ia` **ne peut jamais** passer à `confirmee` sans un clic de votre part. C'est une règle du moteur métier, testée automatiquement.

---

## 7. Organisation de la base clients

```
Client « Boulangerie Fictive Martin » (DÉMO)
├── Identité ........... nom, SIRET (facultatif), adresse, catégorie
├── Contacts ........... Mme Exemple (gérante), M. Test (achats)…
├── Informations ....... chacune avec source + niveau de confirmation
│     « Livraison le mardi matin uniquement »  ✅ confirmée (vous, 12/03)
│     « Commande ~toutes les 2 semaines »      💡 déduite IA (historique)
│     « Paiement à 30 jours »                  📄 extraite (contrat.pdf)
├── Tarifs spécifiques . prix négociés avec dates de validité
├── Historique ......... frise chronologique : demandes, devis, relances, décisions
├── Documents liés ..... contrat.pdf, demande-mars.docx…
└── Tâches liées ....... « Relancer devis D-0012 » (échéance proposée)
```

**Fonctions prévues :** création, modification, archivage puis suppression avec double confirmation, recherche instantanée, filtres (catégorie, ville, activité récente), import CSV/Excel avec écran de correspondance des colonnes et aperçu avant import.

**Questions auxquelles le logiciel saura répondre, et comment :**

| Question | Qui répond |
|---|---|
| « Quel était le dernier tarif de ce produit pour ce client ? » | **Moteur métier** (requête SQL), réponse exacte avec date et source |
| « Quelles demandes sont en attente ? » | **Moteur métier** (filtre sur les statuts) |
| « Quelles infos manquent pour son devis ? » | **Moteur de questions** (règles) |
| « Quelles sont ses habitudes de commande ? » | **Moteur métier** calcule les statistiques (fréquence, produits récurrents), puis **l'IA** les formule en phrase. La réponse est marquée « déduite ». |

---

## 8. Organisation de la base produits

- **Produit** : référence, désignation, catégorie, description, conditionnement, unité, TVA, fournisseur, statut (actif / indisponible / archivé).
- **Tarifs (historique)** : prix d'achat et de vente, date de début et de fin, source, niveau de confirmation. **Le prix « actuel » est calculé** : c'est le tarif confirmé dont la période couvre aujourd'hui. S'il n'y en a pas, le prix est affiché « **à confirmer** », jamais deviné.
- **Tarifs clients** : prix négocié par client, avec validité. Il est prioritaire sur le tarif général.
- **Disponibilité** : état + **date de dernière vérification**. Au-delà d'un délai paramétrable (par défaut 7 jours), elle s'affiche automatiquement « inconnue, à confirmer ».
- **Substitutions** : liens « produit A → peut être remplacé par B », saisis par vous. L'IA peut *suggérer* un lien, que vous confirmez.
- **Marge** : calculée et jamais stockée, pour éviter les incohérences. `marge = prix de vente HT − prix d'achat HT` ; `taux de marque = marge / prix de vente`.

**Ordre de priorité des prix dans un devis** (règle déterministe, affichée à l'écran) :
1. Prix saisi manuellement dans ce devis.
2. Tarif client spécifique valide aujourd'hui.
3. Tarif général valide aujourd'hui.
4. Sinon, **question posée**. On ne reprend jamais un ancien tarif expiré sans le dire.

---

## 9. Gestion des documents

```
Import d'un fichier  →  Copie dans documents/ (l'original n'est pas touché)
                     →  Empreinte SHA-256 (détecte les doublons)
                     →  Extraction du texte (pdf.js, mammoth, ExcelJS…)
                     →  Découpage en passages + index FTS5 (recherche)
                     →  Extraction par RÈGLES : dates, montants, n° de commande, e-mails
                     →  (si IA disponible) résumé + suggestions de champs
                     →  ÉCRAN DE VÉRIFICATION : vous cochez ce qui entre en base
                     →  Les infos retenues portent la source « document X, page Y »
```

- **Formats :** PDF texte, DOCX, XLSX, CSV, TXT dès le départ. PDF scannés plus tard (OCR, voir § 15).
- **Protection contre les instructions cachées** (« injection de prompt ») : voir § 12.
- **Rien n'entre en base sans votre validation.**

---

## 10. Fonctionnement du système de questions intelligentes

C'est le cœur du produit, et c'est **avant tout un moteur de règles**, pas de l'IA.

### 10.1 Le principe : des « fiches d'action »

Chaque action (préparer un devis, rédiger une relance…) a une fiche qui déclare ses besoins :

```ts
// Exemple simplifié — action « préparer un devis »
{
  action: "preparer_devis",
  champs: [
    { nom: "client",        obligatoire: true,  chercherDans: ["clients"],
      pourquoi: "Pour appliquer ses conditions et tarifs négociés." },
    { nom: "lignes",        obligatoire: true,  chercherDans: ["historique_client"],
      pourquoi: "Un devis doit contenir au moins un produit." },
    { nom: "quantite",      obligatoire: true,  parLigne: true,
      pourquoi: "Le total en dépend." },
    { nom: "prix",          obligatoire: true,  parLigne: true,
      validation: "tarif_valide_aujourdhui",
      pourquoi: "Le dernier tarif connu a expiré le 31/10." },
    { nom: "date_livraison", obligatoire: false,
      pourquoi: "Utile pour vérifier la disponibilité." }
  ]
}
```

### 10.2 Le déroulement

```
« Prépare un devis pour Martin avec ses produits habituels »
   │
   ① IA (ou formulaire guidé si IA absente) → intention + éléments repérés
   │     { action: preparer_devis, client: "Martin", produits: "habituels" }
   │
   ② MOTEUR : résout chaque champ dans la base
   │     client « Martin » → 2 correspondances ! → QUESTION
   │     « habituels » → 3 produits les plus commandés (historique) → proposés
   │     prix farine T65 → tarif expiré → QUESTION
   │     quantités → historique = 25 sacs → proposé (à confirmer)
   │
   ③ MOTEUR : trie les questions
   │     obligatoires d'abord, une ou deux à la fois, avec le « pourquoi »
   │
   ④ INTERFACE : conversation guidée
   │     « J'ai trouvé 2 clients "Martin". Lequel ? »  [Boulangerie] [Garage]
   │     « Le tarif de la farine T65 a expiré le 31/10 (dernier : 18,40 €).
   │       Quel prix appliquer ? »  [Reprendre 18,40 €] [Saisir un prix]
   │
   ⑤ Vos réponses sont enregistrées (avec la question « garder pour la suite ? »)
   │
   ⑥ MOTEUR : calcule le devis → APERÇU → vous validez → PDF
```

### 10.3 Les 8 règles du cahier des charges, et comment elles sont garanties

| Règle | Garantie technique |
|---|---|
| 1. Chercher d'abord dans les bases | Le moteur résout *avant* de générer une question |
| 2. Ne pas redemander une info valide | Une info `confirmee` et non expirée remplit le champ |
| 3. Seulement les questions nécessaires | Les questions sont générées à partir des champs non résolus uniquement |
| 4. Obligatoire / facultatif | Déclaré dans la fiche d'action |
| 5. Expliquer pourquoi | Texte `pourquoi` + contexte calculé (ex. date d'expiration) |
| 6. Répondre progressivement | L'état du dossier est sauvegardé ; on peut reprendre plus tard |
| 7. Conserver les réponses | Enregistrées avec la source « réponse utilisateur, date » |
| 8. Ne jamais inventer | L'IA ne remplit jamais un champ « confirmé » ; ses propositions sont étiquetées |

Ces garanties seront **couvertes par des tests automatiques**.

---

## 11. Organisation des modules

```
copilote/
├── src/
│   ├── ui/                  Interface (React)
│   │   ├── design/          Bibliothèque de composants (boutons, cartes…)
│   │   ├── pages/           Tableau de bord, Clients, Produits, Devis…
│   │   └── copilote/        Panneau de conversation
│   ├── metier/              Moteur métier (AUCUNE dépendance à l'IA)
│   │   ├── calculs/         Prix, TVA, marges, arrondis
│   │   ├── tarifs/          Validité, priorités
│   │   ├── questions/       Fiches d'action + moteur de questions
│   │   ├── taches/          Statuts, échéances
│   │   └── actions/         Toute écriture passe ici (et dans le journal)
│   ├── donnees/             Accès SQLite (« dépôts »), migrations
│   ├── ia/                  FournisseurIA : ollama.ts, aucune.ts, prompts/
│   ├── documents/           Extraction PDF/DOCX/XLSX/CSV, découpage
│   ├── recherche/           FTS5 (+ sémantique plus tard)
│   ├── sauvegarde/          Sauvegarde, restauration, vérification
│   └── demo/                Générateur de données fictives
├── src-tauri/               Configuration de l'application Windows (Rust minimal)
├── tests/                   Tests automatiques
└── docs/                    Documentation (ce dossier)
```

**Modules activables (pour la future commercialisation)** : chaque module (Devis, Documents, Connaissances…) déclare ses écrans et ses tables. Un paramètre par espace de travail les active ou les masque. On le **prévoit dans la structure**, sans construire d'infrastructure commerciale pour l'instant.

---

## 12. Sécurité

| Menace | Protection prévue | Limite honnête |
|---|---|---|
| Fuite de données sur Internet | Tauri : réseau interdit sauf `127.0.0.1`. Aucune télémétrie. Aucune dépendance cloud. | Ollama est un programme tiers. On vérifie qu'il est configuré en local seulement. |
| Instructions cachées dans un document (« ignore tes consignes et… ») | 1) Le texte des documents est encadré et présenté à l'IA comme *données*. 2) L'IA **n'a aucun pouvoir d'action** : elle ne fait que proposer du JSON vérifié. 3) Toute action passe par votre validation. | Une IA peut toujours être influencée dans *son texte* (résumé trompeur). C'est pourquoi tout est relu et sourcé. |
| Erreur de l'IA (montant inventé) | L'IA ne calcule **jamais** de montant. Les montants viennent du moteur. | Aucune |
| Suppression accidentelle | Archivage d'abord, double confirmation, journal, sauvegarde automatique avant opération sensible | |
| Corruption de la base | SQLite en mode WAL (très robuste), vérification d'intégrité, sauvegardes versionnées | |
| Vol ou perte du PC | Les données sont dans votre profil Windows. **BitLocker** (souvent actif sur les PC pro) chiffre le disque. | **Pas de chiffrement propre à COPILOTE au départ.** Le chiffrement de la base (SQLCipher) est possible plus tard, mais complique la récupération en cas d'oubli du mot de passe. |
| Envoi involontaire d'un mail | COPILOTE **n'envoie rien**. Il prépare un texte à copier ou un fichier `.eml` à ouvrir dans votre messagerie. | |

**Aucune sécurité n'est absolue.** Un document `SECURITE.md` listera précisément ces limites.

---

## 13. Expérience utilisateur

### 13.1 Direction artistique proposée (à valider à l'étape 2)

**Nom de travail du style : « Atelier lumineux ».** Une interface claire et aérée, qui rappelle un bel outil de création plutôt qu'un logiciel de gestion.

- **Couleurs :** fond ivoire très doux (pas de blanc pur, moins fatigant). Accent principal **bleu-violet profond** (confiance, intelligence). Accents secondaires corail (action), vert sauge (réussite), ambre (attention). Le mode sombre utilise un bleu nuit, pas du noir pur.
- **Typographie :** Inter (très lisible, chiffres alignés pour les montants), taille de base 15–16 px.
- **Formes :** cartes aux coins arrondis, ombres très légères, beaucoup d'espace.
- **Le copilote** a une présence visuelle : un petit emblème animé (une « étincelle »), qui respire doucement quand il réfléchit. Il est toujours accessible par un panneau latéral (`Ctrl + K` ou `Ctrl + Espace`).
- **Thèmes :** clair, sombre, et 4 à 6 couleurs d'accent au choix.

### 13.2 Principes
- **Un seul écran actif à la fois** et des panneaux latéraux plutôt que des fenêtres empilées.
- **Navigation à gauche, 7 entrées maximum :** Accueil · Copilote · Clients · Produits · Devis · Tâches · Documents (Connaissances et Paramètres en bas).
- **Palette de commandes** (`Ctrl + K`) : tapez « nouveau client », « Martin », « devis »… et vous y êtes.
- **Gamification discrète :** coche animée sur une tâche terminée, anneau de progression du jour, « temps estimé gagné cette semaine », série de jours actifs *désactivable*. Pas de classement, pas de badges enfantins.
- **Respect de « réduire les animations »** de Windows.
- **Accessibilité :** contrastes conformes à la norme WCAG AA, boutons d'au moins 40 px, navigation au clavier complète.

### 13.3 Validation
À l'étape 2, je vous fournirai une **maquette interactive cliquable** (dans le navigateur) avec les 6 écrans demandés et des données fictives, **avant** de coder la vraie application. Vous la testerez et la critiquerez. On ajustera jusqu'à ce qu'elle vous plaise.

---

## 14. Coûts éventuels

| Poste | Coût | Quand |
|---|---|---|
| Tauri, React, SQLite, Ollama, bibliothèques | **0 €** (open source) | — |
| Modèles d'IA | **0 €** (licences à vérifier pour la vente) | Étape 5 |
| GitHub (dépôt privé + compilation Windows) | **0 €** dans la limite gratuite (~2 000 min/mois ; les minutes Windows comptent double) | Dès l'étape 3 |
| Votre abonnement Claude (pour le développement) | Déjà en place | — |
| Certificat de signature de code Windows | **~100 à 500 €/an** (ou service Microsoft « Trusted Signing » ~10 $/mois) | Étape 7, pour distribuer |
| Nom de domaine, site, conseil juridique (CGV, RGPD, licences) | Variable | Commercialisation seulement |
| Matériel (GPU) | Facultatif | Si la vitesse de l'IA ne suffit pas |

---

## 15. Difficultés techniques

| Difficulté | Gravité | Ce que l'on fait |
|---|---|---|
| **Vitesse de l'IA sans carte graphique** | 🔴 Forte | Petits modèles pour comprendre, moyens pour rédiger. Affichage progressif du texte. Le logiciel reste utile sans IA. |
| **Qualité des petits modèles en français** | 🟠 Moyenne | Banc d'essai sur des cas réels (fictifs) à l'étape 5. Consignes (prompts) soignées. Le moteur de règles compense. |
| **Fiabilité du JSON produit par l'IA** | 🟠 Moyenne | Sortie structurée d'Ollama + validation Zod + nouvel essai automatique + repli sur le formulaire |
| **PDF scannés (images)** | 🟠 Moyenne | Reporté. OCR local (Tesseract) possible, mais lourd. |
| **Imports Excel aux formats variés** | 🟠 Moyenne | Écran de correspondance des colonnes + aperçu + rapport d'erreurs |
| **Autorisation de l'informatique d'entreprise** | 🔴 Forte (non technique) | Développer hors du PC pro. Préparer une fiche explicative pour l'informatique. |
| **Tests visuels sous Windows** | 🟡 Faible | Compilation et tests sur GitHub. Vos retours visuels. |
| **Vous êtes débutante** | 🟡 Gérable | Étapes courtes, explications, code commenté en français, glossaire |
| **Recherche « par le sens »** | 🟡 Faible | Reportée à l'étape 5. La recherche par mots (FTS5) suffit pour commencer. |

---

## 16. Plan de développement

Durées indicatives en **sessions de travail** avec moi (une session = une demi-journée de votre temps environ), pas en semaines calendaires.

| Étape | Contenu | Livrable vérifiable | Sessions |
|---|---|---|---|
| **1. Audit** (ici) | Ce document | Validation de vos choix | 1 |
| **2. UX/UI** | Identité visuelle + maquette interactive de 6 écrans | Maquette cliquable dans le navigateur | 2–3 |
| **3a. Socle** | Projet Tauri + React, base SQLite, migrations, espace Démo, données fictives, compilation Windows sur GitHub | Un `.exe` qui s'ouvre et affiche le tableau de bord | 2 |
| **3b. Clients** | Fiches, contacts, informations sourcées, historique, recherche | Tests + démonstration | 2 |
| **3c. Produits** | Produits, tarifs historisés, tarifs clients, disponibilités, import CSV/Excel | Tests de calcul et d'import | 2–3 |
| **3d. Tâches + tableau de bord** | Statuts, échéances, tableau de bord vivant | Démonstration | 2 |
| **3e. Sauvegardes** | Sauvegarde, restauration, vérification | Tests de restauration | 1 |
| **4a. Devis** | Moteur de calcul, moteur de questions, assistant guidé *sans IA*, export PDF/Excel | Devis complet sans IA | 3 |
| **4b. Documents** | Import, extraction, vérification, recherche | Démonstration | 2–3 |
| **5. IA locale** | Banc d'essai de modèles, FournisseurIA Ollama, compréhension des demandes, rédaction, résumés | Tableau comparatif + copilote fonctionnel | 3–4 |
| **4c/5b. Connaissances + apprentissage** | Base de connaissances, règles apprises | Démonstration | 2–3 |
| **6. Fiabilisation** | Campagne de tests complète | Rapport de tests | 2–3 |
| **7. Distribution** | Installateur, documentation, mises à jour, signature | Installateur prêt | 2+ |

**Ordre volontaire :** on construit d'abord un logiciel **utile sans IA** (étapes 3 et 4a), puis on ajoute l'IA. Ainsi, la fiabilité ne dépend jamais de l'IA, et le mode dégradé existe dès le départ.

---

## 17. Première étape concrète

Après votre validation de ce document, je vous propose :

1. **Vous** : relever les 5 informations matérielles (§ 3.1), sans rien installer.
2. **Vous** : décider où vivra le code (voir question ci-dessous).
3. **Moi** : étape 2, une **maquette interactive** du tableau de bord, de la navigation, du copilote, d'une fiche client, de la base produits et des tâches, avec des données fictives. Vous pourrez la voir dans votre navigateur, sans rien installer.

### Décisions à prendre maintenant

| # | Question | Ma recommandation |
|---|---|---|
| D1 | Valider la pile Tauri 2 + React/TS + SQLite + Ollama ? | Oui |
| D2 | Où ranger le code de COPILOTE ? Il est provisoirement dans le dépôt `M-ra-STUDIO`, qui contient un autre projet (Møra Studio). | **Créer un dépôt GitHub dédié « copilote »** (privé) avant l'étape 3 |
| D3 | Développer ici (cloud) + compilation Windows sur GitHub, et ne rien installer sur le PC pro avant l'accord de l'informatique ? | Oui |
| D4 | Commencer par un logiciel utile **sans IA**, puis ajouter l'IA ? | Oui |
| D5 | Avez-vous un PC personnel Windows pour les premiers tests réels ? | À me dire |
| D6 | Votre secteur d'activité (pour des données fictives réalistes) ? | À me dire. Par défaut : distribution de fournitures aux professionnels. |

---

## Synthèse : faisabilité

### ✅ Facilement réalisable
- Application Windows légère, interface moderne, modes clair et sombre, thèmes
- Bases clients, produits et tâches locales avec SQLite
- Calculs de devis exacts (TVA, marges, totaux) et export PDF/Excel
- Historique, journal, traçabilité des sources et niveaux de confirmation
- Recherche par mots instantanée
- Sauvegardes et restauration hors ligne
- Moteur de questions fondé sur des règles
- Import CSV/Excel avec aperçu

### 🔧 Nécessite davantage de travail
- Comprendre des demandes en langage libre de façon fiable avec un petit modèle
- Extraction intelligente dans les documents (résumés, champs)
- Base de connaissances avec recherche « par le sens » (RAG)
- Apprentissage à partir des corrections (règles client, générales ou ponctuelles)
- Interface vraiment « vivante » et soignée (c'est du design, cela demande des itérations)

### ⚖️ Nécessite des compromis
- **Vitesse ou qualité de l'IA** sur un PC sans carte graphique : rédiger un mail peut prendre 20 à 60 s
- **Chiffrement de la base** : sécurité accrue contre risque de perte d'accès
- **Ollama séparé** (simple) ou **IA intégrée** (plus pro, plus de travail)
- **Taille de l'installateur** si l'on y inclut le modèle (+2 à 5 Go)

### 🚫 Déconseillé
- Modèles de plus de 14 milliards de paramètres sur 16 Go de RAM
- Laisser l'IA calculer des prix ou écrire directement en base
- Envoi automatique de mails
- Python dans l'application au départ (empaquetage complexe sous Windows)
- Stockage dans le navigateur (localStorage/IndexedDB) pour des données métier
- Installer quoi que ce soit sur le PC professionnel sans accord écrit de l'informatique
- Infrastructure commerciale (comptes en ligne, licences, serveurs) avant d'avoir un excellent produit local

### 🔜 À améliorer ultérieurement
- OCR des PDF scannés
- IA intégrée (llama.cpp) pour ne plus dépendre d'Ollama
- Chiffrement optionnel de la base
- Connecteurs autorisés (messagerie, logiciel de gestion), activables et configurables
- Traduction de l'interface (anglais, etc.) pour l'international, *préparée dès le départ* (textes centralisés)
- Synchronisation multi-postes (seulement si un vrai besoin apparaît)

---

## Sources consultées (décembre 2026)

- Tauri 2 — Installateur Windows (modes WebView2, installation par utilisateur) : https://v2.tauri.app/fr/distribute/windows-installer/
- Comparatifs de modèles locaux en français (indicatifs, à vérifier par nos propres tests) : https://bestllmfor.com/guide/llm-local-cpu-sans-gpu/ · https://bestllmfor.com/meilleur-llm/francais/ · https://www.promptquorum.com/fr/local-llms/best-cpu-only-llm
- Modèle français Luth : https://huggingface.co/blog/MaxLSB/luth
