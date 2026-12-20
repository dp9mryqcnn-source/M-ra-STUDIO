# COPILOTE — Modèle de données (proposition v1)

> Statut : **proposition**, à valider. Il évoluera par « migrations » numérotées. Aucune donnée existante ne sera jamais perdue lors d'une évolution.

## Conventions

| Convention | Explication pour débutante |
|---|---|
| **Un fichier SQLite par espace de travail** | `espaces/demo.sqlite`, `espaces/mon-activite.sqlite`… Les données de deux espaces ne peuvent pas se mélanger. |
| `id` en texte (UUID) | Identifiant unique, généré par l'application. Il permet de fusionner ou d'importer sans conflit. |
| Montants en **centimes entiers** (`_cts`) | `1840` = 18,40 €. On évite ainsi les erreurs d'arrondi des nombres à virgule. |
| Taux en **points de base** (`_pb`) | `2000` = 20,00 % de TVA ; `550` = 5,5 %. Même raison. |
| Dates au format ISO texte | `2026-12-20` ou `2026-12-20T14:30:00Z`. Lisibles et triables. |
| `cree_le`, `modifie_le` | Présents sur toutes les tables principales |
| `archive_le` | Rempli quand l'élément est archivé : on n'efface pas, on range |
| Noms en français, sans accents | `adresse_ligne1`, `date_echeance`… |

## Bloc « provenance » (réutilisé partout)

Chaque information importante porte ces colonnes :

| Colonne | Valeurs | Rôle |
|---|---|---|
| `source_type` | `saisie_utilisateur`, `document`, `import`, `ia`, `calcul` | D'où vient l'info |
| `source_ref` | id du document, du fichier d'import, de la conversation… | Pour remonter à l'origine |
| `enregistre_le` | date | Quand elle est entrée en base |
| `valide_du`, `valide_au` | dates (facultatives) | Période de validité |
| `confirmation` | `confirmee`, `extraite_document`, `deduite_ia`, `a_verifier`, `obsolete` | Niveau de confiance |
| `confirme_par`, `confirme_le` | | Qui a validé et quand |

**Règle du moteur métier (testée) :** passer de `deduite_ia` ou `a_verifier` à `confirmee` exige une action explicite de l'utilisateur.

---

## 1. Espace de travail et paramètres

```
espace (1 seule ligne par fichier)
  id, nom, est_demo (bool), secteur, devise ('EUR'), langue ('fr'),
  modules_actifs (JSON), cree_le

parametre
  cle (PK), valeur (JSON), modifie_le
  ex. 'tva_par_defaut_pb'=2000, 'disponibilite_perime_apres_jours'=7

preference          -- préférences d'affichage de l'utilisateur
  cle (PK), valeur (JSON)
  ex. theme, couleur_accent, densite, modules_favoris, objectifs_quotidiens
```

## 2. Clients

```
client
  id, nom, categorie, siret?, adresse_ligne1, adresse_ligne2, code_postal,
  ville, pays, telephone, email, site_web, notes,
  cree_le, modifie_le, archive_le

contact
  id, client_id → client, prenom, nom, fonction, telephone, email,
  est_principal (bool), notes, cree_le, modifie_le, archive_le

information          -- connaissances sourcées sur un client
  id, client_id → client,
  categorie  ('conditions_commerciales' | 'livraison' | 'preference'
              | 'habitude' | 'reglement' | 'particularite' | 'autre'),
  libelle    (ex. « Jour de livraison »),
  valeur     (ex. « Mardi matin uniquement »),
  + bloc provenance,
  remplace_id → information   -- l'info plus ancienne qu'elle remplace
```

Pourquoi une table `information` plutôt que des colonnes ? Parce que chaque information commerciale doit avoir **sa propre** source et **sa propre** validité. Une colonne « conditions » unique ne permettrait pas de savoir d'où elle vient.

## 3. Produits et tarifs

```
fournisseur
  id, nom, contact, telephone, email, notes, archive_le

produit
  id, reference (unique), designation, categorie, description,
  conditionnement (ex. « Sac de 25 kg »), unite (ex. 'sac', 'kg', 'piece'),
  quantite_par_conditionnement?, tva_pb, fournisseur_id → fournisseur,
  statut ('actif' | 'indisponible' | 'archive'),
  cree_le, modifie_le, archive_le

tarif_produit        -- HISTORIQUE : on ajoute, on ne modifie jamais
  id, produit_id → produit,
  prix_achat_ht_cts?, prix_vente_ht_cts,
  + bloc provenance (valide_du / valide_au = période du tarif)

tarif_client         -- prix négociés
  id, client_id → client, produit_id → produit,
  prix_vente_ht_cts, remise_pb?,
  + bloc provenance

disponibilite
  id, produit_id → produit,
  etat ('disponible' | 'rupture' | 'sur_commande' | 'inconnue'),
  delai_jours?, verifie_le, + bloc provenance

substitution
  id, produit_id → produit, remplacant_id → produit,
  commentaire, + bloc provenance
```

**Calculé, jamais stocké :** prix actuel, marge, taux de marque, disponibilité « fraîche ou périmée ».

## 4. Devis

```
devis
  id, numero (ex. 'D-2026-0012', unique), client_id → client,
  statut ('brouillon' | 'a_valider' | 'valide' | 'envoye_manuellement'
          | 'accepte' | 'refuse' | 'expire' | 'archive'),
  date_devis, date_validite, date_livraison_souhaitee?,
  conditions_texte, notes_internes,
  total_ht_cts, total_tva_cts, total_ttc_cts,   -- figés à la validation
  regle_arrondi ('par_ligne'),
  cree_le, valide_le?, valide_par?

ligne_devis
  id, devis_id → devis, position,
  produit_id → produit (nullable si ligne libre),
  reference_figee, designation_figee, unite_figee,
  quantite (texte décimal, ex. '25' ou '2.5'),
  prix_unitaire_ht_cts, remise_pb?, tva_pb,
  origine_prix ('manuel' | 'tarif_client' | 'tarif_general'),
  origine_prix_id (id du tarif utilisé),
  montant_ht_cts, montant_tva_cts
```

**Pourquoi « figé » ?** Si le prix d'un produit change le mois prochain, le devis déjà envoyé doit rester identique. La ligne garde une copie du prix *et* la référence du tarif d'où il vient (traçabilité).

## 5. Tâches, dossiers et historique

```
dossier              -- regroupe un sujet (ex. « Commande de Noël Martin »)
  id, titre, client_id?, statut, progression_pct (calculée), cree_le, archive_le

tache
  id, titre, description, client_id?, dossier_id?, devis_id?, document_id?,
  statut ('a_traiter' | 'en_cours' | 'en_attente' | 'a_valider'
          | 'terminee' | 'archivee'),
  priorite ('basse' | 'normale' | 'haute' | 'urgente'),
  date_echeance?, echeance_statut ('confirmee' | 'proposee'),
  origine ('manuelle' | 'copilote' | 'document'),
  terminee_le?, cree_le, modifie_le

evenement            -- frise chronologique client
  id, client_id?, dossier_id?,
  type ('demande_recue' | 'reponse_preparee' | 'devis' | 'commande'
        | 'relance' | 'echange' | 'decision' | 'note'),
  titre, contenu, lie_a_type?, lie_a_id?, survenu_le, cree_le

journal_operation    -- journal technique de TOUTES les modifications
  id, horodatage, action ('creer' | 'modifier' | 'archiver' | 'supprimer'
                         | 'importer' | 'restaurer' | …),
  table_cible, cible_id, avant (JSON), apres (JSON), origine ('utilisateur' | 'copilote')
```

## 6. Documents et recherche

```
document
  id, nom_fichier, chemin_local, type_mime, taille_octets,
  empreinte_sha256 (unique : détecte les doublons),
  client_id?, dossier_id?,
  statut_extraction ('en_attente' | 'ok' | 'partiel' | 'echec'),
  resume?, resume_source ('ia' | null),
  importe_le

passage_document     -- le texte découpé en morceaux
  id, document_id → document, position, page?, texte

passage_fts          -- index de recherche plein texte (SQLite FTS5)
  (texte)  — synchronisé avec passage_document

champ_extrait        -- ce que le logiciel a repéré, EN ATTENTE de validation
  id, document_id, passage_id?, type ('date' | 'montant' | 'reference'
        | 'email' | 'echeance' | 'autre'),
  valeur_brute, valeur_normalisee, methode ('regle' | 'ia'),
  statut ('propose' | 'accepte' | 'rejete'), integre_vers_type?, integre_vers_id?
```

À l'étape 5, on ajoutera une table `vecteur_passage` pour la recherche « par le sens ». Elle sera recalculable à tout moment et ne contiendra donc aucune donnée irremplaçable.

## 7. Base de connaissances, conversation et apprentissage

```
connaissance
  id, type ('procedure' | 'modele' | 'regle_gestion' | 'instruction'
            | 'faq' | 'info_metier' | 'reference'),
  titre, contenu (Markdown), etiquettes, document_id?,
  + bloc provenance, version, archive_le

conversation
  id, titre, client_id?, dossier_id?, cree_le, modifie_le

message
  id, conversation_id, role ('utilisateur' | 'copilote' | 'systeme'),
  contenu, donnees (JSON : questions posées, propositions, sources citées),
  modele_ia? (ex. 'qwen3:4b' ou 'aucun'), cree_le

action_en_cours      -- « reprendre un travail interrompu »
  id, conversation_id, type_action ('preparer_devis' | …),
  etat (JSON : champs résolus, questions en attente), statut, modifie_le

regle_apprise
  id, portee ('generale' | 'client' | 'ponctuelle'),
  client_id?, domaine ('redaction' | 'devis' | 'tache' | …),
  enonce (ex. « Toujours vouvoyer et signer "Cordialement" »),
  exemple_avant?, exemple_apres?,
  active (bool), creee_depuis_message_id?, cree_le, modifie_le
```

**Séparation exigée par le cahier des charges :**
- `preference` = comment **vous** aimez l'interface.
- `regle_apprise` = comment le copilote doit **travailler**.
- `information` / `client` = les **faits** sur les clients.

Ce sont trois tables distinctes, toutes consultables, modifiables et supprimables depuis l'interface.

## 8. Sauvegardes (hors base)

```
<dossier choisi>/COPILOTE-sauvegardes/
  mon-activite_2026-12-20_14-30-00.sqlite     -- copie cohérente (VACUUM INTO)
  mon-activite_2026-12-20_14-30-00.json       -- manifeste : version du schéma,
                                               -- empreinte SHA-256, nb de lignes
  documents_2026-12-20_14-30-00.zip           -- fichiers joints (facultatif)
```

- Le nom contient toujours la date : **on n'écrase jamais** une sauvegarde.
- Avant une restauration, une sauvegarde de l'état actuel est créée automatiquement.
- Vérification : `PRAGMA integrity_check` + comparaison de l'empreinte.
