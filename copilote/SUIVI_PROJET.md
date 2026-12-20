# COPILOTE — Suivi du projet

> Mis à jour à chaque session de travail. Dernière mise à jour : **20 décembre 2026**.

## Où en sommes-nous ?

**Étape actuelle : 1 — Audit et conception** → proposition rédigée, **en attente de votre validation**.

| Étape | Statut |
|---|---|
| 1. Audit et conception | 🟡 Proposition livrée, en attente de validation |
| 2. Conception UX/UI | ⚪ Non commencée |
| 3. Premier prototype | ⚪ Non commencée |
| 4. Assistants intelligents | ⚪ Non commencée |
| 5. IA locale | ⚪ Non commencée |
| 6. Fiabilisation | ⚪ Non commencée |
| 7. Préparation à la distribution | ⚪ Non commencée |

## Fonctionnalités terminées
_Aucune pour l'instant. Rien ne sera noté ici sans avoir été testé._

## Fonctionnalités en cours
_Aucune._

## Fonctionnalités à développer
Voir le plan au § 16 de [`docs/01-AUDIT-ET-PROPOSITION.md`](./docs/01-AUDIT-ET-PROPOSITION.md).

## Décisions techniques

| # | Décision | Statut | Date |
|---|---|---|---|
| D1 | Pile : Tauri 2 + React/TypeScript (Vite) + SQLite + Ollama | Proposée | 20/12/2026 |
| D2 | Dépôt GitHub dédié « copilote » (le code est provisoirement dans `M-ra-STUDIO/copilote/`) | Proposée | 20/12/2026 |
| D3 | Développement dans le cloud + compilation Windows sur GitHub ; rien sur le PC pro sans accord de l'informatique | Proposée | 20/12/2026 |
| D4 | Logiciel utile sans IA d'abord, IA ensuite | Proposée | 20/12/2026 |
| D5 | Un fichier SQLite par espace de travail | Proposée | 20/12/2026 |
| D6 | Montants en centimes entiers, calculés uniquement par le moteur métier | Proposée | 20/12/2026 |
| D7 | Pas de Python au départ | Proposée | 20/12/2026 |

## Informations en attente de votre part
- [ ] Processeur, carte graphique, espace disque libre, version de Windows (voir § 3.1 de l'audit)
- [ ] Validation des décisions D1 à D7
- [ ] Secteur d'activité pour les données fictives
- [ ] Disposez-vous d'un PC Windows personnel pour les premiers tests ?

## Problèmes connus
_Aucun pour l'instant._

## Tests réalisés
_Aucun : pas encore de code._

## Journal des sessions
| Date | Ce qui a été fait |
|---|---|
| 20/12/2026 | Audit et proposition technique (17 points), modèle de données v1, création de ce fichier de suivi |
