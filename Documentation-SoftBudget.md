# SoftBudget (profil « Entité publique ») — Guide du menu, bouton par bouton

> Ce guide suit **le menu de gauche, dans l'ordre**. Pour chaque entrée : **à quoi elle sert**, **d'où viennent les informations affichées**, **ce qu'on voit à l'écran**, puis **chaque bouton** et ce qu'il fait ou vers où il redirige.
> Les règles communes à tous les écrans (Filtrer, tri, export…) sont en fin de document (chapitre 11) ; chaque écran y renvoie quand c'est utile.
> Les données de la maquette sont **simulées** et perdues au rechargement de la page. Le profil **Entreprise** n'est pas décrit ici.
> Description du **mode Avancé** ; les différences avec le mode **Simple** sont au chapitre 12.

> **Version retenue** : la maquette de référence est le SoftBudget de la Suite SoftAppli. Les évolutions (engagements en liste unique avec circuit d'approbation, PPM synchronisé, ajout de ligne, comptes du portail, profils de droits, purge du journal…) sont décrites dans la section « Version retenue » avant le chapitre 15 et priment sur les chapitres plus anciens.

**Schéma général des flux d'information** (pour comprendre d'où vient chaque donnée) :

```
Cadre du projet (bailleurs, sources, PAD, avance, taux, résultats, cadre budgétaire)
        │  définit les règles et les enveloppes
        ▼
Élaboration (campagne → collecte → validation)
        │  produit le budget validé
        ▼
Plans annuels : PTBA ─► PTA (indicateurs) ─► PPM (marchés) ─► Plan de décaissement
        │  puis Révisions (nouvelles versions) et Report / clôture
        ▼
Compte administratif (engagement → liquidation → ordonnancement → paiement)
        │  + Exécution (engagements, réalisations, décaissements, encaissements, avancement physique)
        ▼
Analyses et Tableau de bord  (comparent l'exécuté aux plans)
```

---

## 0. Barre haute et pied de page (présentes sur tous les écrans)

| Élément | Ce que c'est | Effet du clic |
|---|---|---|
| Sélecteur de profil « SoftBudget Entité publique / SoftWell Madagascar » | Profil et entité actifs. | Permet de changer de profil ; **tout le menu et les données changent** avec lui. |
| Champ « Rechercher un budget, une campagne, un… » | Recherche transversale. | Saisir un mot ouvre une liste de résultats ; un résultat ouvre l'écran concerné. |
| **SoftAppli** | Retour au portail des applications. | Quitte SoftBudget. |
| **FR** | Langue. | Ouvre le choix de langue. |
| Cloche | Notifications. | Ouvre la liste des notifications de l'utilisateur. |
| Nom de l'utilisateur et bouton de sortie | Utilisateur connecté (« Super Administrateur »). | La flèche déconnecte. |
| **Fil d'Ariane** (sous la barre) | Chemin de l'écran, ex. `Plans annuels › Révisions › Révision REV-2026-01`. | Chaque élément ramène à l'écran correspondant. |
| **Replier la barre latérale** (bas du menu) | — | Réduit le menu à ses icônes. |
| Pied : « Recette », « Contacter le support » | Version de l'environnement, accès au support. | — |

Un clic sur le titre d'un groupe du menu l'ouvre ou le referme. L'entrée active est surlignée.

---

## 1. Tableau de bord

**À quoi ça sert.** Donner en un coup d'œil la situation de l'exercice : combien est budgété, engagé, payé, ce qu'il reste sur le compte spécial, et ce qui demande l'attention.

**D'où viennent les informations.**
- *Budget validé (PTBA)* : total du PTBA de l'exercice (écran Plans annuels › PTBA).
- *Engagé / Payé* : engagements et paiements saisis ou récupérés dans Exécution et Compte administratif.
- *Solde du compte spécial* : avance reçue (Cadre du projet › Avance et paiement direct) moins les paiements faits sur ce compte.
- *Alertes* : dépassement et seuil de consommation des lignes du PTBA (règle A1 de Paramètres › Alertes et dépassements), rejets de dossiers, solde bas du compte spécial, rejets du bailleur, solde négatif prévu au plan de décaissement, lignes du PTBA sans marché au PPM, et règles d'Analyses › Alertes.
- *Tâches et échéances* : écran Tâches.
Les chiffres sont calculés avec les mêmes données que les écrans de détail : ils concordent.

**Ce qu'on voit.** Quatre chiffres clés (Budget validé · Engagé avec % · Payé avec % · Solde du compte spécial) ; graphique « Réalisation et prévision de l'exercice » ; « Axes d'amélioration » ; « Chaîne de la dépense » (nombre de dossiers à chaque étape) ; « Engagement par ligne du PTBA » ; « Alertes » ; « Tâches et échéances ».

**Boutons.**
- **Liste en haut** : choix de l'exercice affiché ; tous les chiffres se recalculent.
- **Voir les révisions des plans** → ouvre *Plans annuels › Révisions*.
- **Ouvrir** (sur une alerte ou une tâche) → ouvre l'écran concerné.

---

## 2. Tâches

**À quoi ça sert.** Chaque utilisateur y voit ce qu'il doit faire (saisir, viser, valider, corriger), ce qui lui a été notifié et ce qui est en retard — selon son **rôle et ses droits**.

**D'où viennent les informations.** Des règles de *Paramètres › Notifications* et *Échéances*, des droits de *Groupes de rôles* et *Utilisateurs et droits*, et de l'état réel des dossiers (campagnes à valider, engagements à viser…).

**Boutons (quatre onglets).**
- **Mes tâches** : les actions attendues de moi ; un bouton sur chaque ligne ouvre le dossier concerné. Parmi elles, **« Valider le compte de … »** (type *Partenaire*) : une tâche est créée pour chaque compte partenaire technique en attente (échéance : 3 jours après la demande) ; elle est réservée au **Super Administrateur** (les autres rôles voient « Droit requis ») ; le bouton **Ouvrir** mène à Paramètres › Partenaires techniques avec la demande sélectionnée, et la tâche disparaît dès que le compte est validé ou rejeté.
- **Notifications** : messages reçus.
- **Retards et escalades** : ce qui a dépassé son délai et vers qui cela remonte.
- **Droit requis** : explique pourquoi une action n'est pas accessible (droit manquant).
- C'est ici que le validateur **prend sa décision de validation** d'une campagne (l'écran Élaboration › Validation ne fait que l'historique).

---

## 3. Cadre du projet

Ce groupe contient les **référentiels** : ils ne changent presque jamais en cours d'année et alimentent tout le reste. Tous suivent le même principe : un tableau, un bouton principal « + Nouveau… » en haut à droite, et **Modifier / Supprimer** qui agissent sur **la ligne sélectionnée** (cliquer une ligne la sélectionne).

### 3.1 Bailleurs
- **Sert à** : lister les organismes qui financent le projet (bailleurs de fonds, État).
- **Alimente** : les sources de financement (chaque source se rattache à un bailleur), le dossier envoyé au bailleur pour approbation (PTBA, révisions).
- **Affiché** : Code · Bailleur · Type · Sources · Actions.
- **Boutons** : **+ Nouveau bailleur** (fenêtre de création) · **Modifier** · **Supprimer** (confirmation ; refusé si des sources y sont rattachées).

### 3.2 Sources de financement
- **Sert à** : enregistrer les accords de financement (prêts, dons), la contrepartie de l'État et les taxes.
- **D'où viennent les infos** : saisies ici ; le bailleur vient de 3.1, la devise du taux de change (3.3).
- **Alimente** : le Plan de financement (PAD), les encaissements et le Tableau de bord (financement prévu).
- **Affiché** : Code · Source · Bailleur · Type · Plan financier (niv. 1) · N° d'accord · Montant de l'accord · Signature → clôture · Actions.
- **Boutons** : **+ Nouvelle source** · **Modifier** · **Supprimer** · *Filtrer les colonnes* · tri des colonnes.

### 3.3 Taux de change
- **Sert à** : convertir les montants en devises des accords vers l'ariary (MGA).
- **Alimente** (vérifié dans la maquette) : la conversion en MGA des engagements et paiements en devise (avec l'écart de change par rapport à l'engagement), le seuil de paiement direct exprimé en UC, la valeur du solde du compte spécial en USD, et la réévaluation de clôture dans Analyses.
- **Affiché** : Devise · Date d'effet · MGA pour 1 unité · Statut.
- **Boutons** : **+ Nouveau taux** (devise, date d'effet, valeur) · **Convertir un montant** (calculette : on saisit un montant et une devise, l'écran affiche la valeur en MGA au taux en vigueur).

### 3.4 Plan de financement (PAD)
- **Sert à** : garder le référentiel financier approuvé à la conception du projet : composantes, enveloppes par exercice, répartition par source.
- **Alimente** : le Plan de décaissement (enveloppes par composante), les Analyses pluriannuelles (cumul depuis le début du projet).
- **Affiché** : Composante · 2025 · 2026 · 2027 · 2028 · Total · Part.
- **Boutons** : **Exporter** · **Historique des versions** (liste des versions antérieures du PAD) · **Nouvelle version (avenant)** (crée une nouvelle version après un avenant ; l'ancienne reste consultable).

### 3.5 Avance et paiement direct
- **Sert à** : fixer les conditions de décaissement négociées avec le bailleur : avance initiale, plafond du compte spécial, délai, seuil du paiement direct.
- **Alimente** : le Plan de décaissement (demandes de réapprovisionnement), le solde du compte spécial du Tableau de bord, le choix « compte spécial / paiement direct » sur les marchés.
- **Affiché** : une fiche de paramètres.
- **Bouton** : **Modifier les conditions** (fenêtre d'édition).

### 3.6 Cadre de résultats
- **Sert à** : définir l'objectif général du projet et les indicateurs d'objectif de développement.
- **Alimente** : les indicateurs choisis dans le PTA (« Indicateur servi ») et l'écran Analyses › Physique et PTA.
- **Affiché** : Code · Indicateur · Unité · Valeur de départ · Cible de fin de projet · Actions.
- **Boutons** : **+ Nouvel indicateur** · **Modifier** · **Supprimer** · **Modifier l'objectif général** (dans la fiche en haut).

### 3.7 Cadre budgétaire
- **Sert à** : définir **la structure d'un budget** : nature, devise, périodicité, ventilation, sources couvertes, périmètre de collecte. C'est le « modèle » sur lequel on lance une campagne.
- **Alimente** : le choix **« Cadre budgétaire »** de toutes les fenêtres de filtre, le paramétrage des campagnes (Élaboration), les lignes des plans.
- **Affiché** : Cadre budgétaire · Périodicité · Ventilation · Sources couvertes · Périmètre de collecte.
- **Boutons** : **+ Nouveau cadre budgétaire** · **Actions ▾** : *Consulter*, *Modifier*, *Dupliquer*, *Supprimer* (grisés tant qu'aucune ligne n'est sélectionnée).

---

## 4. Élaboration (mode Avancé uniquement)

Principe : une **campagne** invite des contributeurs à saisir leurs besoins ; on **suit** la collecte, on la **consolide**, puis elle est **validée** ; le résultat devient le **PTBA**.

### 4.1 Campagnes
- **Sert à** : lancer et suivre les campagnes d'élaboration budgétaire.
- **D'où viennent les infos** : le paramétrage vient du Cadre budgétaire (3.7) ; l'avancement vient de la Collecte (4.2) et de la Validation (4.3).
- **À l'entrée** : fenêtre de filtre (cadre, exercice).
- **Affiché** : Code · Libellé · Paramétrage · Exercice · Parcours · Collecte · Statut · Avancement · Actions.
- **Boutons** :
  - **Filtrer** : rouvre la fenêtre cadre/exercice.
  - **+ Lancer une campagne** : fenêtre de création (paramétrage, exercice, parcours, périmètres). Pour chaque périmètre, le champ **Contributeur** propose uniquement les **partenaires techniques validés** (Paramètres › Partenaires techniques, 9.2 bis) ; le détail de la campagne permet de le changer. Le partenaire rattaché reçoit ensuite une tâche et retrouve le périmètre dans le portail.
  - **Actions ▾** (sur la campagne sélectionnée) : *Consulter* (détail), *Prolonger* (repousse la date de clôture), *Annuler*.

### 4.2 Collecte (« Suivi de la collecte et contrôle »)
- **Sert à** : suivre les contributions reçues, les contrôler et les consolider. Les contributeurs saisissent depuis leurs **Tâches** (ou le portail Partenaire technique, chapitre 10).
- **D'où viennent les infos** : les saisies des contributeurs (partenaires techniques validés), par périmètre.
- **Boutons** :
  - **Filtrer** · **liste de la campagne** (choix de la campagne suivie).
  - **Actions ▾** : *Détails* (contributions d'un périmètre) · *Relancer* (rappel aux contributeurs en retard) · *Vérifier* (contrôle de cohérence : enveloppe min/max, pièces) · *Clôturer* (arrête la collecte) · *Retourner* (renvoie une contribution à son auteur pour correction).
  - **Consolider** : rassemble les contributions en un budget unique et l'envoie à la validation.

### 4.3 Validation
- **Sert à** : conserver l'historique des validations et le détail des campagnes consolidées. **La décision se prend depuis Tâches.**
- **D'où viennent les infos** : budgets consolidés en 4.2.
- **Affiché** : Cadre budgétaire · Campagne consolidée · Montant consolidé · Étape · Validateur · Statut · Dernière action · Actions.
- **Boutons** : **Consulter** (détail de la campagne) · **Relancer** (rappelle le validateur).
- **Après validation** : le budget validé devient le **PTBA** (chapitre 5.1).

---

## 5. Plans annuels

### 5.1 PTBA (Plan de travail et budget annuel)
- **Sert à** : disposer du budget annuel validé, ligne par ligne, avec sa répartition mensuelle ; c'est la **référence** de tout le suivi.
- **D'où viennent les infos** : de la campagne validée (Élaboration), du cadre budgétaire choisi, des composantes et sources du Cadre du projet. En mode Simple, saisie directe.
- **À l'entrée** : fenêtre de filtre (cadre, exercice) avec un résumé (« PTBA 2026 : 4 lignes · 1 030 000 000 MGA au total »). Puis la page s'ouvre directement sur le plan.
- **Affiché** : titre « PTBA 2026 — DECIM » + badge de statut (Généré, Envoyé au bailleur, Clôturé…) ; quatre chiffres (configuration, exercice·version, montant validé, statut) ; tableau Périmètre de collecte · Ligne · Période · Site · Financier · Géographique · Montant annuel · Janvier à Décembre · Total ; en dessous : comparaison de versions, « Versions du budget », « Suivi du PTBA » (historique des actions).
- **Sélection** : cliquer une ligne la sélectionne (un second clic désélectionne).
- **Verrouillage** : un plan issu de l'élaboration est **verrouillé par défaut** (bandeau d'information). Si la configuration ne contient **aucune donnée**, il démarre déverrouillé.
- **Boutons** :
  - **Filtrer** : rouvre la fenêtre cadre/exercice.
  - **🔒 Déverrouiller / 🔓 Verrouiller** : lève ou remet le verrou (grisé si le PTBA est clôturé).
  - **+ Ajouter une ligne** (grisé si verrouillé) : fenêtre « Ajouter une ligne au PTBA » — activité du plan analytique ou activité libre, libellé*, nature de dépense, **montant de l'exercice précédent**, **calcul du montant** (quantité × coût unitaire, avec l'unité, ou montant direct), montant annuel* (> 0, calculé automatiquement), **justification**, début/fin du travail, répartition mensuelle (équitable par défaut, grille de 12 mois modifiable), indicateur servi (existant ou « + Nouvel indicateur… ») et volume prévu, répartition entre sites. Bouton **Ajouter la ligne**. Ce sont les mêmes données que celles de la collecte budgétaire et de la validation.
  - **Générer le PTA** (bouton à côté de « + Ajouter une ligne », mode Simple) : crée ou complète une tâche du PTA par ligne (libellé, dates de l'exercice, indicateur et volume = quantité de la ligne). Les lignes saisies en montant direct, sans quantité, n'ont pas d'indicateur : elles restent à compléter dans le PTA.
  - **Actions ▾** :
    - *Modifier la ligne …* (ligne sélectionnée, plan déverrouillé) : même fenêtre en modification.
    - *Supprimer la ligne …* : confirmation, puis retrait **du PTBA et du PTA**.
    - *Rattacher aux autres plans* : ouvre le panneau qui rattache chaque ligne aux plans de la configuration (obligatoire avant envoi).
    - *Marquer envoyé au bailleur* : demande un commentaire (mode d'envoi, référence du courrier) → statut « Envoyé au bailleur ». Bloqué s'il reste des lignes à rattacher ou des activités sans indicateur.
    - *Notifier le retour du bailleur* : décision « Approuvé » ou « Correction demandée » (avis obligatoire dans ce cas).
    - *Clôturer le PTBA* : possible après un retour « approuvé » ; verrouille définitivement le PTBA, qui devient la version de référence et alimente le suivi.
  - **Filtrer les colonnes · Exporter ▾** (barre au-dessus du tableau) : voir 11.

### 5.2 PTA (Plan de travail annuel)
- **Sert à** : suivre **ce qui doit être réalisé physiquement** : indicateurs, cibles annuelles et mensuelles.
- **D'où viennent les infos** : les mêmes lignes que le PTBA (c'est la **même page**, vue « indicateurs »), reliées aux indicateurs du Cadre de résultats.
- **Affiché** : Périmètre de collecte · Indicateur / travail · Site · Unité · Cible annuelle · Janvier à Décembre · Total.
- **Boutons** : identiques au PTBA (Filtrer, Déverrouiller, Ajouter une ligne, Actions ▾, Exporter). Ajouter ou supprimer une ligne agit sur les deux plans.
- **Alimente** : Analyses › Physique et PTA, Exécution › Avancement physique (comparaison réalisé / cible).

### 5.3 PPM — Besoins identifiés
- **Sert à** : transformer les besoins du PTBA en marchés à passer. Le système **propose** ce qu'il faut acquérir et la méthode de passation.
- **D'où viennent les infos** : lignes du PTBA validé.
- **À l'entrée** : fenêtre de filtre avec résumé (« PPM 2026 : 3 marchés · 770 000 000 MGA estimés »).
- **Affiché** : Ligne du PTBA · Besoin · Coût au PTBA · Programmé · Reste · Couverture (part du coût déjà couverte par des marchés).
- **Boutons** : **Filtrer** · **Détail de la collecte** (d'où vient le besoin) · **Ajouter un marché** (fenêtre de création) · **Planifier** (transforme le besoin sélectionné en marché du plan).

### 5.4 PPM — Marchés du plan
- **Sert à** : suivre les marchés retenus, leurs dates de lancement, d'attribution et de signature, et leur mode de paiement.
- **D'où viennent les infos** : besoins planifiés en 5.3.
- **Affiché** : Référence · Désignation · Catégorie · méthode · Estimatif · Paiement · Lancement · attribution · signature.
- **Boutons** : **Filtrer** · **Changer le mode de paiement** (compte spécial ↔ paiement direct du bailleur, sur le marché sélectionné) · **Retirer du plan**.
- **Alimente** : le Plan de décaissement (5.5), Analyses › Engagements et PPM.

### 5.5 Plan de décaissement
- **Sert à** : prévoir les demandes de réapprovisionnement au bailleur, trimestre par trimestre.
- **D'où viennent les infos** : avance initiale (3.5), PTBA (5.1), marchés du PPM (5.4) et leur mode de paiement.
- **À l'entrée** : fenêtre de filtre avec résumé, **et** six choix supplémentaires : *Affichage* (tableau, graphique des cumuls, liste des marchés, liste hors marché, solde du compte spécial, détail mensuel), *Regrouper par* (composante, catégorie, nature), *Présentation* (regroupement puis marché/hors marché, ou l'inverse), *Type de dépense*, *Mode de paiement*, *Période* (trimestre ou mois). Aucun onglet : tout se règle dans le filtre.
- **Affiché** (tableau par défaut) : groupes en gras (composante…) avec deux sous-lignes « Passation de marché » / « Hors passation de marché » ; colonnes T1 à T4 et Total ; en bas : totaux, cumul, « dont payé par le projet », « dont directement par le bailleur ».
- **Boutons** : **Filtrer** (rouvre la fenêtre pour changer l'affichage) · **Exporter ▾ → Excel / PDF** (exporte le tableau **tel qu'affiché**, avec ses lignes en gras et ses totaux) · *Filtrer les colonnes*.
- **Alimente** : Analyses › Décaissements et plan.

### 5.6 Révisions
- **Sert à** : modifier le PTBA, le PTA et le PPM **en cours d'exercice** de façon contrôlée : brouillon → validation → approbation du bailleur → nouvelle version.
- **D'où viennent les infos** : les plans actuels (versions en vigueur) et les modifications saisies dans la révision.
- **Affiché** : tableau des révisions (N° · Exercice · Motif · Modifications · Écart sur le PTBA · Statut · Depuis) ; tableau « Versions » (Version · Date · Auteur · Motif et modification · PTBA · Écart avec la précédente ; la dernière porte le badge « Référence »).
- **Boutons de la liste** :
  - **Filtrer** (cadre, exercice).
  - **+ Nouvelle révision** : fenêtre demandant le **motif** (obligatoire) ; **Créer le brouillon** ouvre aussitôt le détail.
  - **Consulter** (sur une révision) : ouvre le détail.
  - *Retour* / fil d'Ariane : retour à la liste.
- **Détail d'une révision** : ligne unique en haut (statut · Exercice · Créée par · Motif · ANO du bailleur), puis **5 étapes numérotées** cliquables :

| Étape | Ce qu'on y fait | Boutons |
|---|---|---|
| 1. Modifications | Lister les changements : Élément · Actuel · Révisé · Écart · Cible ou date. | **Modifier une ligne ou un marché**, **+ Créer une nouvelle ligne** ; par ligne **Modifier** et **Retirer** |
| 2. Impact | Lire les conséquences calculées (budget libéré, dépassements, marchés non couverts) | **Corriger** (quand une correction est proposée), **Augmenter une ligne / Créer une nouvelle ligne** pour réaffecter un montant libéré |
| 3. Répartition | Ajuster la répartition mensuelle du nouveau montant et les marchés du PPM rattachés | Cases mensuelles modifiables, **Ajuster décembre**, **Répartir au prorata** |
| 4. Versions des plans | Comparer version officielle / version projetée | **PTBA** (par défaut) · **PTA** · **PPM** · **Plan de décaissement** : un seul plan affiché à la fois |
| 5. Historique | Voir les événements | — |

  Les étapes 2 et 3 n'existent que tant que la révision n'est pas approuvée ou rejetée.
- **Navigation** : **← Précédent** (grisé à l'étape 1) · « Étape X sur 5 » · **Suivant →**. À la **dernière étape**, « Suivant » est **remplacé par « Soumettre »** (grisé s'il n'y a aucune modification ou si l'impact bloque).
- **Boutons du pied selon le statut** : *Brouillon* → Fermer, Supprimer le brouillon · *Soumise* → Fermer, Rejeter, **Valider** (observation facultative) · *Validée* → Fermer, Rejeter, **Préparer le dossier du bailleur** · *Envoyée au bailleur* → Fermer, Rejeter, Dossier du bailleur, Correction demandée, **Enregistrer l'approbation du bailleur** (référence ANO, document, date) · *Approuvée* → Fermer : la révision crée une **nouvelle version (V2, V3…)**, devenue la référence du suivi.

### 5.7 Report et clôture
- **Sert à** : en fin d'exercice, décider du sort de ce qui n'est pas réalisé : **reporter** sur l'exercice suivant, **réviser** ou **abandonner**.
- **D'où viennent les infos** : PTBA, PPM et engagements de l'exercice comparés au réalisé (Exécution, Compte administratif).
- **Affiché** : trois tableaux — lignes du PTBA (PTBA · Réalisé · Reste · Cible physique restante · Décision · Reporté), marchés (Estimatif · Engagé · Reste · Décision · Reporté), engagements (Reste à réaliser · Prévu · Réalisé · Reporté sur 2027).
- **Boutons** : **Filtrer** · **Décider** (sur la ligne sélectionnée : reporter / réviser / abandonner et montant reporté) · **Clôturer l'exercice 2026** (vérifie les conditions, reporte les engagements ouverts sur l'exercice suivant).

---

## 6. Compte administratif (mode Avancé)

Cette partie est le **circuit de la dépense**. Elle alimente l'Exécution, les Analyses et le Tableau de bord. Pas de fenêtre de filtre à l'entrée. Chaîne : **Engagement → (visa) → Liquidation → Ordonnancement (mandat) → Paiement** ; chaque étape ne travaille que sur les éléments validés à l'étape précédente. Les rôles (visa, ordonnateur, comptable…) viennent de *Paramètres › Groupes de rôles*.

### 6.1 Engagements
> *Version retenue : écran remplacé par une liste unique avec circuit d'approbation, voir la section « Version retenue ».*

- **Sert à** : réserver du crédit sur une ligne du PTBA validé, enregistrer l'engagement juridique et obtenir le visa du Contrôle financier.
- **D'où viennent les infos** : lignes et crédits du PTBA, marchés du PPM.
- **Onglets** : *En attente de visa* · *Suivi des engagements* · *Avances sur mission*.
- **Affiché** : N° · Tiers · objet · Ligne du PTBA · Acte · Montant · Statut · Site.
- **Boutons** : **Nouvel engagement** (fenêtre de saisie ; refusé si le crédit de la ligne est insuffisant) · **Viser (Contrôle financier)** (sur l'engagement sélectionné).

### 6.2 Liquidations
- **Sert à** : constater le **service fait** et arrêter le montant dû, pour chaque engagement visé.
- **D'où viennent les infos** : engagements visés (6.1).
- **Boutons** : **Liquider** (engagement sélectionné) · **Liquider l'avance** (cas des avances sur mission).

### 6.3 Ordonnancement
- **Sert à** : émettre et imprimer les **mandats de paiement** des liquidations.
- **D'où viennent les infos** : liquidations (6.2) ; cases à cocher en première colonne pour choisir celles à ordonnancer.
- **Boutons** : **Émettre les mandats** (sur les liquidations cochées) · **Imprimer les mandats**.

### 6.4 Paiements
- **Sert à** : la prise en charge des mandats par le comptable, les contrôles et le paiement.
- **D'où viennent les infos** : mandats émis (6.3).
- **Bouton** : **Ouvrir le mandat** (fiche du mandat sélectionné : contrôles puis paiement).

### 6.5 Tableau de restitution
- **Sert à** : voir, ligne par ligne du PTBA, où en est l'exécution : crédit, engagé, liquidé, mandaté, payé, disponible.
- **D'où viennent les infos** : PTBA + toutes les opérations 6.1 à 6.4.
- **Affiché** : Ligne du PTBA · Composante · Crédit ouvert · Engagé · Payé · Disponible · Taux d'engagement · Taux de paiement · Alerte.
- **Boutons** : **Ouvrir la ligne** (détail des opérations de la ligne) · *Filtrer les colonnes* · **Exporter ▾**.

### 6.6 Clôture
- **Sert à** : clôturer l'exercice du compte administratif : validation par le RAF, adoption par le Directeur de projet, **verrouillage** de l'exercice.
- **Affiché** : la liste des étapes de clôture, à dérouler dans l'ordre. Bouton d'en-tête : « Sélectionnez une étape ».
- **Effet** : un exercice clôturé passe en **lecture seule** (taux, saisies bloqués).

### 6.7 Fichiers d'interface
- **Sert à** : produire les fichiers d'échange : écritures d'engagement et de prise en charge des factures pour la comptabilité, fichier des marchés pour le système d'information des marchés publics.
- **D'où viennent les infos** : opérations du compte administratif et marchés du PPM.

---

## 7. Exécution

**À quoi ça sert.** Suivre ce qui est **réellement** engagé, réalisé, décaissé, encaissé et mesuré sur le terrain, pour le comparer aux plans.

**D'où viennent les informations (commun aux cinq écrans).** Trois origines, indiquées dans la colonne **Source** : *récupéré de la comptabilité*, *importé d'un fichier*, ou *saisi directement*. L'avancement physique peut aussi venir de **SoftSE**. Pas de fenêtre de filtre à l'entrée.

**Boutons communs aux cinq écrans.**
- **Liste « site »** : limite l'affichage à un site (coordination, antenne).
- **Actions ▾** : *Consulter* (ligne sélectionnée) · *Importer un fichier* (rapprochement d'un fichier de la comptabilité) · *Synchroniser* (récupère les écritures de la comptabilité).
- **Bouton principal « + Saisir… »** : fenêtre de saisie directe.
- *Filtrer les colonnes* · tri.

| Écran | Rôle | Bouton principal | Colonnes | Alimente |
|---|---|---|---|---|
| **Engagements** | Engagements récupérés de la comptabilité, importés ou saisis, **rapprochés** de ceux du compte administratif. | + Saisir un engagement | Date · Référence · Bénéficiaire · Ligne du PTBA · Site · Période · Montant · Réalisé · Reste à réaliser · Statut · Source | Analyses › Engagements et PPM ; Dashboard (Engagé) |
| **Réalisations** | Service fait / factures. | + Saisir une réalisation | Date · Référence · Fournisseur · Ligne du PTBA · Site · Engagement · Montant · Source | Analyses › Réalisations et PTBA |
| **Décaissements** | Paiements effectués. | + Saisir un décaissement | Date · Référence · Bénéficiaire · Ligne · Site · Engagement · Montant · Source | Analyses › Décaissements ; Dashboard (Payé, compte spécial) |
| **Encaissements** | Fonds reçus du bailleur et autres recettes. | + Saisir un encaissement | Date · Référence · Origine · Compte · Site · Montant · Source | Analyses › Vue d'ensemble |
| **Avancement physique** | Quantités réalisées sur chaque travail prévu au PTBA. | + Saisir une mesure | Date · Référence · Travail mesuré · Ligne du PTBA · Site · Quantité réalisée · Source | Analyses › Physique et PTA |

---

## 8. Analyses

**À quoi ça sert.** Comparer ce qui a été fait (Exécution) à ce qui était prévu (plans) et repérer les écarts. **Lecture seule.**

**D'où viennent les informations.** PTBA, PTA, PPM, Plan de décaissement d'un côté ; Exécution et Compte administratif de l'autre. Les chiffres sont recalculés à chaque ouverture.

**Filtre (commun).** Le bouton **Filtrer** ouvre une fenêtre : **Cadre budgétaire**, **Exercice**, **Du / Au** (deux dates au choix dans l'exercice ; sur Engagements, Physique et PTA, Finances et physique : une seule date, **Situation au**, qui fixe le prévu à date et le réalisé à cette date ; l'analyse montre la **situation à la date « Au »** et ne compte que les écritures entre les deux dates — pour Vue d'ensemble, Réalisations et Décaissements), **Projeter jusqu'au** (date au choix, Engagements, Réalisations, Décaissements ; vide = fin d'exercice), **Comparer avec** (un ou plusieurs autres exercices, par cases à cocher ; absent pour Alertes). Dans les tableaux (Engagements, Réalisations, Décaissements, Physique), chaque colonne chiffrée est suivie d'une colonne par exercice comparé, par exemple « Prévu à date 2026 » puis « Prévu à date 2025 », avec une ligne Total ; les lignes qui n'existent pas dans l'exercice comparé affichent « — », **Affichage** (le tableau ou graphique à montrer). L'écran **n'affiche qu'un seul bloc à la fois**, choisi dans le filtre, pour éviter un chargement lent.

**Filtres avancés (facultatifs, selon l'écran).** Sous « Affichage », la fenêtre propose : **Site** (Réalisations, Engagements) ; **Périmètre (composante)** (Vue d'ensemble, Réalisations, Physique, Finances et physique : limite l'analyse aux lignes du PTBA de ce périmètre) ; **Écart toléré (%)** (remplace pour cette analyse le seuil des règles d'alerte) ; **Situation à afficher** (Engagements, Réalisations, Décaissements : retards, conformes ou au-dessus du prévu — seul le tableau est filtré, pas les totaux). **Répartition** et **Niveau** (Réalisations et PTBA) : le tableau peut être présenté *ligne par ligne*, *par composante* ou *par catégorie de dépense* (nature : investissements, fonctionnement, personnel…) ; le niveau choisit *Détail* (les lignes), *Synthèse* (un total par composante ou catégorie, avec écart, taux et situation) ou *Groupé* (le total de chaque groupe suivi de ses lignes). Les totaux du haut et le graphique ne changent pas. Le résumé en haut de l'écran rappelle les filtres actifs. La fenêtre tient sur un seul écran, sans défilement, et se lit en **quatre blocs** : *Que voulez-vous voir ?* (le type d'affichage n'a que deux valeurs, **Graphique** ou **Tableau** ; la liste voisine, « Nature de l'affichage », donne le détail : pour un graphique, prévu et réalisé cumulés ou projection à la fin de l'exercice ; pour un tableau, écarts à date, engagements sur plusieurs exercices, etc.), *Période et comparaison* (exercice, comparaison, dates **Du** et **Au**, projection), *Périmètre* (cadre budgétaire, site, composante) et *Lecture des résultats* (écart toléré, situation, répartition, niveau). Les choix se font par **listes déroulantes**. Les filtres qui ne servent pas à l'affichage choisi sont **grisés** : par exemple, avec « Graphique », l'écart toléré, la situation, la répartition et le niveau sont inactifs ; ils ne s'activent qu'avec « Tableau » (et l'écart toléré avec « Projection », qui active aussi « Projeter jusqu'au »). Les valeurs déjà choisies sont conservées. Boutons en bas : **Annuler**, **Réinitialiser** (efface les filtres avancés, la comparaison et la période) et **Afficher l'analyse**.

| Entrée | Question à laquelle l'écran répond | Compare |
|---|---|---|
| Vue d'ensemble | Du financement prévu aux encaissements, où en est l'exercice ? | Financement, PTBA, encaissements, engagements, paiements |
| Engagements et PPM | Les engagements suivent-ils les marchés planifiés ? | Engagements ↔ PPM |
| Réalisations et PTBA | Les réalisations ligne par ligne par rapport au PTBA (liste « site » en plus) | Réalisations ↔ PTBA |
| Décaissements et plan | Décaissements et paiements directs par rapport au plan de décaissement | Décaissements ↔ plan de décaissement |
| Physique et PTA | Quantités réalisées par rapport aux cibles | Avancement physique ↔ PTA |
| Finances et physique | Ce qui est dépensé comparé à ce qui est réalisé sur le terrain | Dépenses ↔ avancement physique |
| Par site | Prévu et réalisé de la coordination et de chaque antenne | Sites entre eux |
| Pluriannuel | Cumul depuis le début du projet, exercice par exercice (l'état se choisit dans le filtre) | Exercices entre eux ; PAD |
| Alertes | Règles de surveillance : quoi, par rapport à quel plan, à partir de quel écart | Seuils ↔ écarts constatés |
| Rapport de clôture | Bilan de fin d'exercice en lecture seule, à télécharger (PDF, Excel, CSV) : synthèse, écarts par ligne du PTBA et du PPM, avancement physique, reports et abandons décidés, et lecture ligne par ligne pour ajuster l'exercice suivant (reconduire, réduire, prévoir davantage). On choisit seulement l'exercice ; rien n'est généré ni enregistré | Écarts et décisions de l'exercice |

**Projection (Engagements et PPM, Réalisations et PTBA, Décaissements et plan).** Chacun de ces écrans prolonge le graphique en pointillés jusqu'à la date « Projeter jusqu'au » (31/12 par défaut) et propose, dans « Affichage », un bloc **Projection à la fin de l'exercice** : où en sera-t-on à la date de projection si la situation à la date choisie se poursuit ? Deux hypothèses : **Reste du plan** (réalisé à date + ce qui reste prévu jusqu'à la date de projection) et **Rythme actuel** (le prévu restant est réalisé au même taux que jusqu'ici). Chacune est comparée au prévu de l'exercice **après les décisions de glissement** déjà prises, avec écart, taux et situation (Conforme, Léger retard, En retard, Au-dessus du prévu). La projection est indicative : elle est moins fiable en début d'exercice, et n'existe pas pour les exercices futurs ni pour Physique et PTA.

**Bouton propre à Alertes** : **+ Nouvelle règle** (choisir l'élément surveillé, le plan de référence et le seuil d'écart). Les alertes déclenchées remontent au Tableau de bord (pas dans Tâches pour ce profil).

---

## 9. Paramètres

### 9.1 Général
- **Sert à** : choisir le **mode de gestion** du projet (**Simple** ou **Avancé**) et les modules activés. Ce choix **modifie le menu** (chapitre 12).
- **Boutons** : **Simple / Avancé** (sélection) · **Enregistrer** · **Annuler**. Le choix du profil lui-même se fait avec le sélecteur en haut de l'écran.
- **Licence** : la ligne « Licence » est rappelée sous le choix du mode. Le mode **Avancé** ne s'active que si la licence est **Avancée** ; avec une licence **Standard**, le bouton Avancé est grisé (infobulle « Non inclus dans votre licence ») et le projet reste en Simple. Même règle dans Paramètres › Profils et modes. Dans la maquette, un lien « simuler une licence Standard / Avancée » permet de tester les deux cas (repasser en Standard ramène le mode à Simple).

### 9.2 Sites
- **Sert à** : définir les centres de saisie du projet (coordination, antennes). Chaque écriture porte le site qui l'a saisie.
- **Alimente** : la colonne « Site » des plans et de l'exécution, les filtres par site, Analyses › Par site.
- **Onglets** : *Sites* (Site · Responsable · Part du PTBA 2026 · Écritures · Statut) et *Répartition du PTBA par site*.
- **Boutons** : **+ Nouveau site** · **Modifier** · **Désactiver** (le site n'est plus proposé mais son historique reste).

### 9.2 bis Partenaires techniques
- **Sert à** : valider les comptes que les partenaires techniques créent eux-mêmes depuis le portail de services (espace « Partenaire technique »), puis les proposer comme **contributeurs** des périmètres d'une campagne.
- **D'où viennent les infos** : la demande de compte faite par le partenaire dans le portail (nom, organisation, e-mail, téléphone). Le menu affiche le nombre de demandes en attente : « Partenaires techniques (3) ».
- **Alimente** : la liste « Contributeur » de chaque périmètre dans Élaboration › Campagnes (création et détail) ; seuls les partenaires **validés** y apparaissent. Elle conditionne aussi la connexion au portail : un compte en attente, rejeté ou suspendu ne peut pas se connecter.
- **Affiché** : onglets Tous · En attente · Validés · Rejetés · Suspendus (avec les effectifs) ; tableau Nom · Organisation · E-mail · Téléphone · Demande du · Statut · Périmètres rattachés · Traité par. Cliquer une ligne la sélectionne.
- **Boutons** (sur la ligne sélectionnée ; grisés sinon) : **Valider** (principal, comptes en attente ; observation facultative) · **Actions ▾** : *Consulter* (fiche : coordonnées, périmètres de campagne rattachés, historique) · *Rejeter* (motif obligatoire, comptes en attente) · *Suspendre* (motif obligatoire ; indique combien de périmètres devront être réaffectés) · *Réactiver* (comptes suspendus).

### 9.2 ter Unités

- **Sert à** : gérer la liste unique des **unités de mesure** (salle, kit, enseignant, hectare…). Partout où une unité est demandée (ligne du PTBA, travail du PTA, indicateur, cadre de résultats, collecte des partenaires), elle se choisit dans une **liste déroulante** alimentée par cette liste.
- **Tableau** : unité, nombre d'utilisations, actions.
- **Boutons** : **+ Nouvelle unité** · **Renommer** (le nouveau nom est repris partout où l'unité est utilisée) · **Supprimer** (impossible tant que l'unité est utilisée ; l'infobulle indique le nombre d'utilisations).
- Une unité déjà présente dans une donnée mais absente de la liste reste affichée dans la liste de cette donnée.

### 9.3 Groupes de rôles
- **Sert à** : fixer ce que peut faire chaque groupe (préparamétré), y compris son **rôle dans le circuit du compte administratif** (visa, ordonnancement, paiement).
- **Alimente** : les droits visibles dans Utilisateurs et droits, les boutons actifs ou grisés dans tous les écrans, les tâches proposées.
- **Affiché** : Groupe de rôles · Utilisateurs · Actions du projet · Rôle du circuit.
- **Bouton** : **Configurer** (sur le groupe sélectionné).

### 9.4 Utilisateurs et droits
- **Sert à** : gérer les comptes et leurs droits.
- **Onglets** : *Utilisateurs* (Nom · Utilisateur · Groupe · Site · E-mail · Statut) · *Permissions* · *Privilèges*.
- **Boutons** : **+ Nouveau** · **Modifier** · **Retirer**.

### 9.5 Notifications
- **Sert à** : créer les règles « quand un événement se produit, qui est prévenu, pour faire quoi, par quel canal ».
- **Alimente** : l'écran Tâches (onglet Notifications) et la cloche.
- **Affiché** : Quand · Qui est prévenu · Action attendue · Canal · Active. Deux listes en haut (compte, service) filtrent les règles.
- **Boutons** : **Modifier** · **Supprimer** (sur la règle sélectionnée).

### 9.6 Échéances
- **Sert à** : fixer les délais standard, les rappels avant échéance et les escalades en cas de retard.
- **Alimente** : « Retards et escalades » de l'écran Tâches.
- **Affiché** : Type d'échéance · Délai standard · Rappel avant échéance · Escalade après retard · Escalade vers · Actif.

### 9.7 Alertes et dépassements
- **Sert à** : décider de la réaction quand un seuil est dépassé : informer, notifier, escalader ou **bloquer**.
- **Alimente** : les règles de cet écran (A1 « Dépassement d'une ligne du PTBA », A2 « Engagement supérieur au crédit disponible », etc.). **Vérifié** : la règle A1 pilote l'alerte « Dépassement » du Tableau de bord (désactivée, elle n'alerte plus ; le seuil modifié change le déclenchement) ; l'alerte « Alerte seuil » apparaît dès 90 % de consommation d'une ligne. Les alertes ne créent **pas** de tâche dans Tâches pour le profil Entité publique (seulement pour le profil Entreprise). Les autres règles (retards, avances…) sont des règles de paramétrage dont le déclenchement n'est pas toutes simulé.
- **Affiché** : Situation · Seuil · Réaction · Destinataires · Active.
- **Bouton** : **Destinataires** (choisir qui est prévenu).

---

## 10. Portail de services — espace « Partenaire technique »

**À quoi ça sert.** Permettre aux partenaires techniques (hors équipe du projet) de renseigner leurs données **sans accéder à la console**. Le portail de services (accessible depuis SoftAppli) propose plusieurs espaces ; celui-ci se nomme **Partenaire technique**.

**Parcours.**
1. Portail de services → carte **Partenaire technique** → **Accéder à l'espace**.
2. Écran « Bienvenue dans l'espace Partenaire technique » : le partenaire **crée son compte** (nom, e-mail, téléphone, organisation) ; la demande passe **« En attente de validation »** jusqu'à sa validation dans Paramètres › Partenaires techniques (9.2 bis). Une fois validé, il se connecte avec son e-mail et son mot de passe. Un compte en attente, rejeté ou suspendu reçoit un message explicite à la connexion. Le lien **Télécharger le guide** est sur la carte.
3. Écran **« Que souhaitez-vous renseigner ? »** avec deux blocs centrés :
   - **Indicateur** : au clic, un message indique **« en attente de SoftMeal »** (l'espace sera ouvert quand SoftMeal sera connecté).
   - **Budget** : ouvre SoftBudget avec **3 onglets**.
4. Dans Budget :

| Onglet | Contenu | D'où viennent les infos | Boutons |
|---|---|---|---|
| **À faire** (avec compteur) | Chiffres clés (périmètres à compléter, contributions retournées, envois) et liste des tâches | Campagne en cours et périmètres affectés au partenaire | **Ouvrir / Corriger / Relire** : ouvre la saisie du périmètre |
| **Collecte budgétaire** | Un bloc par périmètre affecté : montant saisi, enveloppe attendue (min–max), nombre de lignes, statut | Campagne (Élaboration › Campagnes) | **Saisir / Corriger / Consulter** : ouvre la saisie du périmètre (lignes, pièces) ; la soumission renvoie la contribution à la Collecte (4.2) |
| **Mes envois** | Historique des contributions envoyées et retours du responsable | Soumissions faites | — |

   Boutons de l'en-tête : **← Choix de l'espace** (retour aux deux blocs) · **Déconnexion** (retour au portail de services).

---

## 11. Règles communes à tous les écrans

1. **Un seul bouton principal** (couleur pleine, tout à droite de l'en-tête, ex. « + Nouveau bailleur »). Les autres actions sont rangées dans **« Actions ▾ »** ; si un écran n'a que deux boutons, ils restent visibles.
2. **Fenêtre de filtre « Choisir les données à afficher »** : s'ouvre à l'entrée de Campagnes, Collecte, Validation, PTBA, PTA, PPM (2 écrans), Plan de décaissement, Révisions, Report et clôture. Pas pour Exécution ni Compte administratif. Champs : **1. Cadre budgétaire**, **2. Exercice** (le dernier exercice du cadre est proposé quand on change de cadre) + un **petit résumé** du contenu choisi. Boutons **Annuler** (retour à l'écran précédent) et **Afficher**. Le bouton **Filtrer** de l'en-tête rouvre la fenêtre (infobulle : cadre et exercice en cours). Le Plan de décaissement y ajoute six choix (5.5).
3. **Barre au-dessus des tableaux** : **Filtrer les colonnes** (affiche un champ sous chaque en-tête ; taper garde les lignes qui contiennent le texte ; second clic = masque) et **Exporter ▾** à droite (Excel ou PDF ; le PDF passe par l'impression du navigateur).
4. **Tri** : clic sur un en-tête (⇅), second clic pour inverser (▲/▼) ; les nombres sont triés comme des nombres ; les totaux restent en bas. Filtre et tri ne s'activent que pour les tableaux d'au moins 3 colonnes et 4 lignes.
5. **Mise en forme** : en-têtes bleu clair ; lignes de regroupement en gras ; lignes de total plus soutenues ; sous-lignes en retrait.
6. **Fenêtres** : pied identique partout — **Annuler** à gauche, action à droite ; Échap ou un clic à côté la ferme.
7. **Sélection avant action** : les boutons « Modifier / Supprimer / Consulter… » sont **grisés tant qu'aucune ligne n'est sélectionnée**.

---

## 12. Mode Simple et mode Avancé

Le mode se choisit dans **Paramètres › Général**. Le mode **Avancé** exige une **licence Avancée** (sinon il n'est pas activable).

| Sujet | Mode Simple | Mode Avancé |
|---|---|---|
| Menu « Élaboration » | **Absent** | Campagnes · Collecte · Validation |
| Menu « Compte administratif » | **Absent** | 7 écrans |
| Rattachement des contributeurs | Sans objet (pas de campagne) | Partenaires techniques validés, choisis par périmètre |
| Origine du PTBA / PTA | **Saisie directe** (pas de campagne ni de collecte) | Généré depuis la campagne validée |
| Ajout de lignes | **+ Ajouter une ligne** actif ; import CSV possible ; modification/suppression par ligne sélectionnée | Plan **verrouillé par défaut** ; bouton Déverrouiller ; ajout actif d'emblée si le plan est vide |
| Verrouillage du budget | « En saisie » puis « Verrouillé » (aucune validation) | Circuit de validation et approbation du bailleur |
| Révision | Verrouillage direct de la révision | Soumission au circuit de validation |
| Tâches | Pas de tâche de validation de budget | Tâches de contrôle et d'approbation selon le circuit ; tâche de validation des comptes partenaires |
| Verrou des plans | Aucun (saisie libre) | Verrou PTBA et PTA seulement ; PPM et plan de décaissement sans verrou |

En mode Simple, un exercice sans donnée affiche : « Pas de collecte. Ajoutez directement les lignes du plan avec « + Ajouter une ligne », puis cliquez sur une ligne pour la modifier ou la supprimer. » Les exercices proposés vont de 2024 à 2030.

---

## 13. Parcours types

**Produire un plan annuel (Avancé).** Cadre budgétaire (3.7) → Partenaires techniques : *Valider* les comptes demandés (9.2 bis) → Campagnes : *+ Lancer une campagne* et rattacher un partenaire à chaque périmètre (4.1) → les contributeurs saisissent (Tâches ou portail) → Collecte : *Relancer, Vérifier, Consolider* (4.2) → décision dans *Tâches* → PTBA généré et verrouillé (5.1) → *Rattacher aux autres plans*, *Marquer envoyé au bailleur*, *Notifier le retour*, *Clôturer le PTBA* → PPM (5.3, 5.4) → Plan de décaissement (5.5).

**Modifier un plan en cours d'année.** Révisions → *+ Nouvelle révision* (motif) → étapes 1 à 4 (modifications, impact, répartition, versions) → *Soumettre* à l'étape 5 → direction : *Valider* → *Préparer le dossier du bailleur* → *Enregistrer l'approbation du bailleur* → nouvelle version de référence.

**Suivre la dépense.** Compte administratif : Engagement → Liquidation → Ordonnancement → Paiement → Tableau de restitution ; Exécution pour consulter ou importer ; Analyses pour comparer ; Report et clôture puis Compte administratif › Clôture en fin d'exercice.

---

## 14. Limites connues et réserves

- Données simulées ; modifications perdues au rechargement.
- Les groupes « États financiers prévisionnels » et « Trésorerie » n'ont pas d'entrées détaillées dans ce profil.
- Le verrouillage des plans s'applique au PTBA et au PTA ; PPM et plan de décaissement n'ont pas de verrou.
- **Fiabilité de ce guide.** Ont été vérifiés dans la maquette : le menu, les titres, sous-titres, colonnes et boutons de chaque écran ; le détail du PTBA/PTA, des révisions, des filtres, du portail Partenaire technique. Ont aussi été vérifiés dans le code : *Taux de change → conversions des engagements et paiements*, *Alertes (règle A1) → Tableau de bord*, *comptes partenaires → tâche de validation*. Les autres rubriques **« D'où viennent les informations »** et **« Alimente »** décrivent la logique de la maquette telle que ses écrans et leurs sous-titres l'indiquent et sont **déduites de la logique des écrans** (non rejouées une à une). De même, l'effet précis de certains boutons secondaires (Relancer, Retourner, Décider, Synchroniser, Ouvrir…) est déduit de leur libellé.

---

## SoftBudget EP V2 (version affichée par défaut)

**Sert à** : proposer, pour une entité publique financée par des bailleurs, le parcours complet dans l'ordre naturel du budget : Accueil · Financement · Préparer le PTBA · Exécuter la dépense · Suivre le budget · Compte administratif et RFI · Analyser · Clôturer l'exercice · Budget AI · Paramètres.

**Où** : le sélecteur en haut à gauche propose **SoftBudget EP V2**, **SoftBudget Entité publique** et **SoftBudget Entreprise**. EP V2 s'ouvre au démarrage ; les deux autres restent disponibles et inchangés.

**Fonctionnement** : la barre latérale et le fil d'Ariane sont ceux de la maquette ; le contenu est celui de la version V3 (données simulées du projet PAEPA : lignes budgétaires, engagements, mandats, devises et cours). Un bandeau fin au-dessus de chaque écran donne le choix **Simple / Avancé** (Avancé selon la licence), le **site** de saisie et les exercices. Les filtres s'ouvrent dans une fenêtre (bouton **Filtrer**, à droite) ; les boutons d'action (Saisie manuelle, Import Excel, Synchronisation, Exporter) sont alignés à droite de l'en-tête ; il n'y a pas de texte explicatif sous les titres. Le choix Simple / Avancé et du site se trouve à droite du fil d'Ariane ; les compteurs des onglets, les pastilles de source et les lignes de rappel sont retirés.

**Simple et Avancé** : en Simple, le PTBA se saisit directement (« Saisie du PTBA 2027 »). En Avancé, la saisie directe disparaît : le PTBA passe par la campagne, les propositions des responsables et partenaires, l'arbitrage puis la demande d'ANO du bailleur. « Compte administratif et RFI » n'apparaît qu'en Avancé.

**Site** : au site « Consolidation », tout est en lecture seule ; il faut choisir un site de saisie pour modifier.

**Entrée dans un écran (EP V2).** Avant d'afficher des données, chaque écran de travail ouvre la fenêtre **« Choisir les données à afficher »** : l’exercice (le cadre budgétaire est commun, il n’est plus à choisir), puis les filtres propres à l'écran (période, périmètre, regroupement, devise, etc.). Tant que l'on n'a pas cliqué sur **Afficher**, aucune donnée n'apparaît ; **Annuler** ramène à l'écran précédent. Une fois les données affichées, le bouton **Filtrer** (à droite de l'en-tête) rouvre la même fenêtre. Le tableau de bord, Mes validations, les états personnalisés, Budget AI et Paramètres s'ouvrent directement.

**Conventions de financement (EP V2).** Dans *Financement › Conventions* (groupe placé juste après Accueil), on saisit chaque convention ou dotation de l’entité (intitulé, financeur, montant, dates de signature et de clôture) puis sa répartition, dans une fenêtre ouverte par le bouton « Répartir » de la ligne : on choisit le plan de répartition (composantes, catégories de dépenses, zones d'intervention…) et on renseigne le montant de chaque poste. Le total réparti et le reste à répartir se mettent à jour à chaque saisie ; « Répartir également » remplit les postes à parts égales.

**Révision d'une convention (EP V2).** Le bouton « Réviser » d'une convention ouvre une fenêtre : nouveau montant, date, motif (avenant, annulation partielle, effet de change, réallocation entre catégories) et référence du document signé. Chaque révision crée une nouvelle version (V1, V2…) ; l'historique reste consultable dans la même fenêtre. Une révision en dessous du montant déjà décaissé est refusée. Après application, la fenêtre de répartition s'ouvre : le reste à répartir indique ce qu'il faut réaffecter. Une alerte apparaît sur la ligne si le PTBA 2027 dépasse le solde de la convention.

**Conventions et plan de financement (EP V2).** La liste « Conventions » est alimentée par le plan de financement du paramétrage : niveau 1 = convention, niveau 2 = catégorie. Une convention ajoutée dans le plan apparaît dans la liste sans montant, avec un bouton « Saisir le montant ». La fenêtre permet alors de saisir le montant, les dates de signature et de clôture, puis la répartition par catégories de la convention, composantes ou autres plans actifs. Il n'y a donc plus de création de convention hors du plan : le bouton « Ajouter dans le plan de financement » renvoie au paramétrage.

**Base commune avec SoftAccounting (EP V2).** SoftAccounting et SoftBudget partagent une seule base de données : il n'y a plus de synchronisation des plans. Chaque application garde ses propres écrans, identiques : Paramètres › Gestion des plans › « Configuration des plans » (code, libellé, abréviation, niveaux avec format, nombre de caractères et type de niveau) et « Saisie des plans » (ajout, modification, suppression, import, export des postes). Un plan saisi d'un côté est donc immédiatement visible de l'autre. Le plan de financement reprend la configuration de SoftAccounting (PLAN3 : niveau 1 « Source de financement », niveau 2 « Catégorie ») et ses 47 postes ; l'écran « Conventions » en lit les conventions.

**Gestion des plans (EP V2).** Le menu Paramètres reprend l'organisation de SoftAccounting : « Gestion des plans » contient « Configuration des plans » et « Saisie des plans », cette dernière ayant une entrée par plan (Plan comptable, Activité, Budget, Géo, Financier). Chaque plan s'ouvre dans une liste identique à celle de SoftAccounting : colonnes Code, Libellé, Niveau, Code parent, colonne propre au plan (Bailleur pour le plan Financier, Sens habituel pour le plan comptable) et Statut, avec une ligne de filtres, « + Nouvel élément de niveau 1 », le choix du nombre de lignes par page et la pagination. La barre d'actions comprend Ajouter, Modifier, Supprimer, Enregistrer, Annuler, Importer, Imprimer et Exporter, avec les modes Saisie et Liste.

**Actions de la gestion des plans (EP V2).** Comme dans SoftAccounting, toutes les actions sont opérantes : ajouter, modifier, supprimer (avec confirmation) et enregistrer un poste, annuler, importer un fichier, imprimer et exporter. « Imprimer » ouvre l'impression de la liste affichée, avec les filtres appliqués. « Exporter » propose le PDF (mise en page A4) ou Excel, avec les filtres appliqués. Les mêmes boutons Modifier, Enregistrer, Annuler, Imprimer et Exporter existent sur « Configuration des plans ».

**Présentation alignée sur SoftAccounting (EP V2).** Sur « Configuration des plans » et « Saisie des plans », la disposition est celle de SoftAccounting : la barre d'actions se place en haut à droite sous le fil d'Ariane (Importer, Imprimer, Exporter, Modifier, Supprimer, Annuler, Enregistrer, puis « + Ajouter » en bouton principal), les boutons inutilisables restent visibles en grisé, et le contenu est dans une carte à onglets « Saisie » et « Liste » avec le nombre de lignes. Dans la liste : sous-titre du plan, en-têtes triables, ligne de filtres, ligne « + Nouvel élément de niveau 1 », choix du nombre de lignes par page et pagination numérotée.

**Menu latéral à navigation par module (EP V2).** Comme dans SoftAccounting, un clic sur un groupe du menu (par exemple « Financement ») remplace le menu par les écrans de ce groupe, précédés d'une ligne de retour « ‹ Financement ». La ligne de retour ramène à la liste des groupes. Les sous-groupes (par exemple Gestion des plans › Saisie des plans) restent dépliables dans le module. Quand on arrive sur un écran par un lien ou la recherche, le menu s'ouvre directement sur le module de cet écran.


**Structure (EP V2).** Paramètres › Gestion des plans › « Structure » permet de créer plusieurs structures budgétaires, chacune avec son nom (par exemple « Structure standard », « Structure investissement »). La liste affiche pour chaque structure les plans à renseigner (* = obligatoire) avec les boutons Modifier, Dupliquer et Supprimer ; « Nouvelle structure » ouvre un écran de saisie séparé. Dans la structure, on définit pour chaque plan : s'il est utilisé, obligatoire ou facultatif, et le niveau à renseigner lors de la saisie du budget. Le plan principal est toujours utilisé et obligatoire. Le nom est obligatoire et unique ; on ne peut pas supprimer la dernière structure.

**Structure budgétaire d'une campagne (EP V2).** À l'étape 1 de « Nouvelle campagne », le champ « Cadre budgétaire » est remplacé par **« Structure budgétaire »** : on choisit l'une des structures créées dans Paramètres › Gestion des plans › Structure. La structure retenue est rappelée dans la fiche de la campagne (onglet Instructions).

**Responsable par élément du plan Activité (EP V2).** Dans Paramètres › Gestion des plans › Saisie des plans › Activité (le plan analytique principal), chaque élément peut recevoir un **responsable**, à n'importe quel niveau. La liste affiche une colonne « Responsable » (filtrable, imprimable, exportable) ; la fiche de saisie propose le champ « Responsable ». Un élément sans responsable propre hérite de celui de son parent le plus proche, à défaut du responsable de la composante (ou de la direction). Ce responsable reçoit dans « Mes validations » les propositions des partenaires sur l'activité et son nom s'affiche dans le portail de services.

**Création d'une campagne en écrans (EP V2).** « Nouvelle campagne » n'ouvre plus de fenêtre : c'est un écran en deux étapes (Paramètres, puis Périmètres de contribution) avec un indicateur d'étapes et les boutons en haut à droite. À l'étape 1, le choix de la **structure budgétaire** affiche aussitôt la liste des plans à renseigner de cette structure (obligatoire ou facultatif, niveau). À l'étape 2, chaque périmètre indique le nombre d'**activités du plan Activité** dont son contributeur est responsable (responsable défini ou hérité dans le plan).

**Situation budgétaire : un seul menu (EP V2).** Les écrans de situation sont regroupés dans **Suivre le budget › Situation budgétaire**, avec trois onglets : *Par critère et période*, *Depuis le démarrage* (pluriannuelle en mode entreprise) et *Par financement et catégorie* (projet seulement). Les anciennes entrées « Budget par financement et par catégorie » (Financement) et « Exécution depuis le démarrage » / « Analyse pluriannuelle » (Analyser) disparaissent du menu.

**Ouverture de l'interface (EP V2).** À l'ouverture, le tableau de bord s'affiche et le menu latéral présente la liste des grands modules ; un clic sur un module ouvre ses écrans.

**Plan Financier simplifié.** Pour la maquette, le plan Financier ne compte plus que 4 conventions et 10 catégories (FIDA01, Gouvernement malagasy, IDA01, BAD01) au lieu de 47 postes.

**Devises et cours.** L'écran « Devises et cours » est conservé, mais il se trouve désormais dans Paramètres › Organisation ; le groupe « Plans et référentiels » n'existe plus dans le menu.

**Saisie en site consolidé (EP V2).** La vue « 00 Consolidation » n'est plus en lecture seule : on peut y saisir (engagements, liquidations, etc.). Chaque opération est rattachée au premier site de saisie du regroupement sur lequel l'utilisateur a le droit de saisir ; un utilisateur en consultation seule ne peut toujours pas saisir. Le site de rattachement est rappelé quand on change de site dans l'en-tête.

**Répartir ne modifie pas le montant.** Dans Financement › Conventions, la fenêtre « Répartir » affiche le montant de la convention en lecture seule : seule la répartition entre les postes se modifie. Le montant ne se change que par « Réviser » (avenant, avec historique). Le montant se saisit librement uniquement la première fois, avec « Saisir le montant ».

**Exports, impressions et imports réels (EP V2).** Les boutons qui affichaient « simulé » fonctionnent maintenant :
- **Exporter / Export Excel** (suivi, répartition, atterrissage, compte administratif…) : télécharge un fichier Excel (.xls) du tableau affiché. **Imprimer / Impression** : ouvre l'impression du tableau.
- **Aperçu** (RFI, rapports) : fenêtre d'aperçu du document avec boutons Excel et Imprimer/PDF. **Générer** (rapports) : télécharge le rapport en Excel. **Envoi programmé** : bascule l'envoi mensuel (le bouton indique l'état).
- **Imports (Importer…)** : « Télécharger le modèle » fournit un vrai fichier Excel (.xls) avec les colonnes attendues ; « Choisir un fichier… » lit le fichier (modèle .xls ou CSV), contrôle les colonnes et les valeurs obligatoires, affiche les lignes valides et rejetées avec leur motif, puis intègre uniquement les lignes valides. Le format .xlsx binaire n'est pas lu dans la maquette.
- **Cours de change** : « Import Excel » lit un fichier aux colonnes Date, Devise, Cours. **Portail partenaire** : « Importer depuis Excel » propose le modèle puis ajoute les lignes du fichier (activité inconnue ou verrouillée rejetée).
- **Ouvrir une proposition** (suivi de la collecte) ouvre l'écran des propositions.

**Fenêtre « Choisir les données à afficher » (EP V2).** Pour la situation budgétaire, la fenêtre est plus large et équilibrée : Période, Périmètre et Consommé sur une première ligne, Regroupement (deux critères et leurs niveaux) sur toute la largeur en dessous, puis les vues rapides. Plus aucun champ n'est tronqué. Par ailleurs, la ventilation par source de financement (par exemple « Depuis le démarrage ») s'appuie sur les conventions du plan Financier.

**Propositions : une seule liste (EP V2).** L'écran « Propositions des responsables et partenaires » regroupe en un seul tableau les propositions des **directions** (responsables internes, saisie dans SoftBudget) et des **partenaires techniques** (organismes externes, saisie dans le portail de services). Le tableau indique le contributeur, son type, son périmètre, le budget ou l'enveloppe, le montant demandé ou proposé, la variation et le statut. Des filtres « Tous / Directions / Partenaires techniques » permettent de restreindre la liste ; un clic sur un partenaire ouvre sa proposition pour examen, validation ou retour par activité.


**Ordre du menu (EP V2).** Le menu suit l'ordre logique du budget d'un projet : on **exécute la dépense avant de la suivre**. Ordre : Accueil · Financement · Préparer le PTBA · Exécuter la dépense · Suivre le budget · Compte administratif et RFI · Analyser · Clôturer l'exercice · Budget AI · Paramètres.

**Propositions par campagne (EP V2).** À l'ouverture de l'écran « Propositions des responsables et partenaires », une **fenêtre « Choisir la campagne »** liste les campagnes (code, libellé, type, collecte, statut, contributions soumises) ; un clic sur une ligne affiche les propositions de cette campagne seule (directions et partenaires techniques en un tableau, avec filtres). Le bouton « Changer de campagne » rouvre la fenêtre. Le bouton d'ouverture du portail de services a été retiré de cet écran.

**Clôturer la campagne.** Le passage à l'arbitrage s'appelle **« Clôturer la campagne »** (avec le nombre de contributions à traiter). Si toutes les contributions sont soumises, il clôture la collecte et ouvre l'arbitrage ; sinon une fenêtre demande une justification de dérogation, tracée dans l'historique de la campagne. Une fois la campagne clôturée, le bouton devient « Ouvrir l'arbitrage » ; il est grisé pour une campagne planifiée ou approuvée.

**Fenêtres de choix (EP V2).** (1) **Arbitrage** : comme pour les propositions, une fenêtre « Choisir la campagne » s'ouvre à l'arrivée ; le bouton « Changer de campagne » la rouvre. (2) **Fenêtre « Choisir les données à afficher »** (écrans de suivi) : elle propose désormais l'**exercice**, le **site** (identique au sélecteur de site du bandeau) et, pour la Situation budgétaire, la **vue** (par critère et période, depuis le démarrage, par financement et catégorie) à la place des onglets de la page ; le bouton « Filtrer » rouvre la même fenêtre. Les boutons de la fenêtre (T1–T4, type de dépense, vues rapides…) mettent maintenant à jour leur état à l'écran. (3) Les fenêtres sont centrées sur l'écran autant que la place le permet. (4) Dans les saisies manuelles, les champs à valeurs fermées (par exemple « Type » : Demandé / Reçu) sont des listes déroulantes.

**Révision budgétaire (EP V2).** Le menu « Réaménagements budgétaires » devient **« Révision budgétaire »**. Le bouton « Nouvelle révision » demande la **nature** de la révision : **virement** (transfert d'une ligne à une autre, le total ne change pas), **augmentation** (crédits ajoutés à une ligne) ou **diminution** (crédits retirés à une ligne, dans la limite du disponible). Une augmentation ou une diminution change le total du budget : elle est de type « budget rectificatif » (approbation du comité de pilotage, puis ANO du bailleur). La liste indique la nature de chaque révision ; à l'approbation, les crédits ouverts de la ligne sont mis à jour.

**Périmètre = plan analytique (EP V2).** Dans la création et le détail d'une campagne, dans le suivi de la collecte et dans les propositions, la colonne « Périmètre » affiche l'**élément du plan analytique** concerné (par exemple C1 Infrastructures d'eau potable, C3-3.1 Fonctionnement de l'UGP), et non plus le code du responsable ; pour un partenaire, ce sont les **activités** qui lui sont affectées. Le responsable reste indiqué dans la colonne « Contributeur ». La fenêtre « Choisir la campagne » demande maintenant de sélectionner une campagne puis de cliquer sur **« Afficher »**.

**Périmètre = dernier niveau du plan analytique (EP V2).** Un périmètre de contribution est une **activité** (dernier niveau du plan analytique), avec son responsable (hérité du plan, modifiable) et son enveloppe minimale et maximale ; les partenaires gardent leurs activités affectées. Sur l'écran des propositions, la colonne « Périmètre » d'un responsable liste ses activités, et le bouton **« Ouvrir »** affiche **la contribution de la personne** (activités, voté, demandé, variation, total) dans une fenêtre. Dans la fenêtre de filtrage, les boutons (T1 à T4, type de dépense…) mettent à jour leur état immédiatement.

**Contribution détaillée et filtrage en direct (EP V2).** Le bouton **« Ouvrir »** d'un responsable affiche sa contribution complète : statut, voté 2026, demandé, variation, nombre d'activités, **détail par activité avec le phasage trimestriel (T1 à T4)**, puis la **répartition de la demande par financeur, par catégorie de dépense et par site**. Dans la fenêtre « Choisir les données à afficher », les données de la page en arrière-plan se mettent à jour **dès chaque choix** (exercice, site, vue, période, type de dépense…) ; le bouton « Afficher » ferme simplement la fenêtre.

**Répartition mensuelle à l'arbitrage (EP V2).** Sous le tableau d'arbitrage, une carte **« Répartition mensuelle du montant retenu »** affiche, pour chaque ligne, le montant de **janvier à décembre** (en millions de MGA) selon la clé de répartition choisie (linéaire, saisonnière, plan de passation…), avec le total par ligne, le total du mois et le cumul. Elle se recalcule quand le montant retenu ou la clé change.

**Menu : versions et budget par période (EP V2).** « PTBA approuvé et versions » et « Budget par période » quittent « Préparer le PTBA » (qui s'arrête à l'arbitrage et à l'ANO du bailleur) pour **« Suivre le budget »**, à côté de la situation budgétaire et de la révision budgétaire. Ordre : Situation budgétaire · Disponible par activité · Révision budgétaire · PTBA approuvé et versions · Budget par période · États personnalisés.

**Partenaires rattachés au plan analytique (EP V2).** Les affectations faites dans **Paramètres › Comptes du portail et affectations** apparaissent dans le **plan analytique** : la liste du plan comporte une colonne **« Partenaires (portail) »** (pour chaque activité, et cumulée sur ses éléments parents), et la fiche d'un élément indique ses partenaires rattachés avec un lien vers les comptes du portail. Une activité a ainsi un responsable (défini dans le plan) et, le cas échéant, un ou plusieurs partenaires (définis dans les comptes du portail).

**Périmètres de campagne : une ligne par activité (EP V2).** Dans la création et le détail d'une campagne, il n'y a plus de distinction « responsable / partenaire (portail) » : chaque **activité** du plan analytique est un périmètre, avec une colonne **« Contributeurs »** qui indique son responsable (modifiable pour la campagne) et, en dessous, les **partenaires** rattachés à cette activité dans « Comptes du portail et affectations » (« + ONG Rano Soa »). Le statut d'une activité est complet quand son responsable et ses partenaires ont soumis ; la colonne « Type » disparaît.

**Un seul menu « Suivre et analyser le budget » (EP V2).** Les anciens menus « Suivre le budget », « Compte administratif et RFI » et « Analyser » sont regroupés en **un grand menu** à quatre rubriques repliables : **Budget approuvé** (PTBA approuvé et versions, révision budgétaire, budget par période), **Exécution et analyse** (situation, disponible, atterrissage, écarts et alertes), **Compte administratif et RFI** (tableau de restitution, concordance, RFI, édition et transmission) et **États personnalisés**. L'écran « Rapports et exports », qui ne faisait que renvoyer vers d'autres écrans, est supprimé : chaque écran garde ses propres exports. Les boutons et liens qui envoyaient vers un autre menu (cohérence, types de révision, configuration des plans, « Éditer le compte administratif », « Corriger », « Gérer les modèles ») sont retirés.

**Menu « Budget approuvé » à part (EP V2).** « PTBA approuvé et versions », « Révision budgétaire » et « Budget par période » forment un **grand menu à part**, placé entre « Préparer le PTBA » et « Exécuter la dépense ». Le menu « Suivre et analyser » garde l'exécution et l'analyse (situation, disponible, atterrissage, écarts et alertes), le compte administratif et RFI, et les états personnalisés. Ordre du menu : Accueil · Financement · Préparer le PTBA · Budget approuvé · Exécuter la dépense · Suivre et analyser · Clôturer l'exercice.

**Balayage des renvois entre menus (EP V2).** Tous les écrans ont été parcourus : plus aucun bouton ni lien d'un écran n'envoie vers un écran d'un autre menu. Seuls restent les raccourcis du **tableau de bord** et de **« Mes validations »**, dont c'est le rôle de mener à ce qu'il y a à traiter. Dans « Clôturer l'exercice », les points de la liste de contrôle indiquent seulement leur état (« Fait » ou « À traiter »).

**Budget approuvé : répartition par période intégrée et filtre par structure (EP V2).** Un budget approuvé est déjà réparti : l'écran « Budget par période » n'existe plus à part. Il devient l'onglet **« Répartition par période »** de « PTBA approuvé et versions », à côté de « Versions » et « Comparer deux versions » (clé de répartition par ligne, trimestres ou mois, ajustement manuel). Le menu « Budget approuvé » ne compte donc plus que deux écrans : PTBA approuvé et versions, Révision budgétaire.

La fenêtre **Filtrer** de ces écrans propose aussi la **Structure budgétaire** (« Toutes les structures » ou l'une des structures créées dans Paramètres › Structure). Chaque ligne budgétaire est rattachée à une structure (par défaut la première) ; ce rattachement se change ligne par ligne dans la colonne « Structure » de l’onglet « Répartition par période » dès qu’il existe plusieurs structures. Le filtre limite alors aux lignes de la structure choisie : répartition par période, budget en vigueur par ligne, montants des versions, comparaison de versions et révisions budgétaires.

**Comparer deux versions : tuiles de synthèse (EP V2).** L'onglet « Comparer deux versions » affiche en haut les quatre chiffres clés : version de départ, version comparée, **écart total en montant et en pourcentage** (par exemple « +160 M · 1,9 % ») et nombre de lignes modifiées.

**Du PTBA arbitré au PTBA approuvé (EP V2).** Le cycle est maintenant bouclé. « Valider et demander l'ANO » (écran d'arbitrage) transmet le PTBA au bailleur : une version **« V1 (2027) »** est créée dans « PTBA approuvé et versions », avec le montant retenu, l'origine « Campagne CP-2027-01 » et le statut **« En attente d'ANO »** ; la campagne passe elle aussi « En attente d'ANO » (tracé dans son historique) et le bouton de l'arbitrage devient « Transmis au bailleur ». À la réception de l'avis de non-objection, le bouton **« Enregistrer l'ANO du bailleur »** de la ligne de la version la fait passer à **« Approuvé »**, clôt la campagne (« Approuvée ») et l'onglet « Répartition par période » indique alors « Budget 2027 — approuvé ».

**Origine des données affichée sur chaque écran (EP V2).** L'en-tête de chaque écran de suivi, d'exécution et de restitution porte désormais des **pastilles de source** : SoftBudget, Soft Accounting, Soft e-procurement, SoftDocs ou portail de services, avec, pour les applications connectées, la date et l'heure de la dernière synchronisation (ex. « Soft Accounting · 20/12 06:45 »). On voit ainsi d'un coup d'œil d'où vient chaque chiffre : par exemple, la situation budgétaire combine le budget de SoftBudget, le réalisé de Soft Accounting et les engagements de Soft e-procurement.

**Le PTBA approuvé affiché en tant que tel, réparti (EP V2).** L'écran « PTBA approuvé et versions » s'ouvre maintenant sur l'onglet **« PTBA en vigueur et répartition »** : le PTBA lui-même, ligne par ligne, avec la catégorie de dépense, les financements, le montant en vigueur et sa **répartition par trimestre ou par mois** (clé de répartition modifiable, « Ajuster » pour une répartition personnalisée), regroupé par composante avec le total et le cumul. Il s'ouvre sur le **budget 2026 en vigueur** ; le budget 2027 (en préparation, puis approuvé après l'ANO) se choisit à côté. L'historique des versions et leur comparaison sont les deux autres onglets.

**Compte administratif et RFI : menu à part (EP V2).** Les quatre écrans (tableau de restitution, concordance, RFI, édition et transmission) forment de nouveau un **menu à part**, placé après « Suivre et analyser ». Ordre du menu : Accueil · Financement · Préparer le PTBA · Budget approuvé · Exécuter la dépense · Suivre et analyser · Compte administratif et RFI · Clôturer l'exercice.

**Portail de services relié à la campagne (EP V2).** L'espace « Partenaire technique » du portail est maintenant lié à la **campagne en cours** : l'écran « À faire » indique la campagne (« Proposition budgétaire — PTBA 2027 ») et la date de clôture de la collecte, et l'onglet « Collecte budgétaire » rappelle la campagne et son statut. La saisie n'est possible que pendant la **collecte ouverte**. Ensuite le portail passe en lecture seule avec un message qui suit la campagne : collecte pas encore ouverte, collecte clôturée (examen à l'arbitrage), PTBA transmis au bailleur (en attente d'ANO) puis PTBA approuvé. Le périmètre du partenaire (activités du plan analytique, responsable de chaque activité, sites, enveloppe) vient toujours de « Comptes du portail et affectations ».

**Menus et fenêtres (EP V2).** « Compte administratif et RFI » passe **avant** « Suivre et analyser » dans le menu. Pendant le choix d'une campagne (propositions, arbitrage), l'arrière-plan est **blanc** : les données de l'ancienne campagne ne s'affichent qu'après « Afficher ».

**Arbitrage : répartition mensuelle alignée sur chaque ligne (EP V2).** La répartition mensuelle du montant retenu n'est plus une carte séparée : les colonnes **Janvier à Décembre** (en millions de MGA) prolongent le tableau d'arbitrage, **sur la ligne de chaque activité**, avec le total du mois et le cumul en bas. La colonne des lignes reste fixe à gauche quand on fait défiler les mois. La colonne « Répartition dans l'année » devient **« Clé de répartition »** : elle indique comment le montant retenu est étalé sur les mois (linéaire, trimestrielle, semestrielle, saisonnière, ou « Plan de passation » : selon les dates prévues des marchés dans Soft e-procurement).

**Répartition personnalisée en pourcentage ou en montant (EP V2).** La fenêtre « Répartition personnalisée » d'une ligne propose deux modes de saisie du mois par mois : **« En pourcentage »** ou **« En montant (MGA) »**. En montant, chaque mois reçoit directement une somme (espacée automatiquement) ; le total indique ce qui reste à répartir ou le dépassement, « Répartir le reste également » complète les mois vides, et le pourcentage équivalent s'affiche sous chaque mois. On peut passer d'un mode à l'autre sans perdre la saisie ; la répartition ne se valide que quand tout le montant de la ligne est réparti.

**Menu : libellé « Propositions ».** Le libellé de l'écran des propositions est raccourci (« Propositions ») pour tenir dans le menu à côté de sa pastille de compteur, qui ne chevauche plus le texte.

**Concordance et cohérence réunies (EP V2).** « Concordance avec la comptabilité » regroupe désormais deux onglets : « Paiements et mandats » (rapprochement des mandats et des paiements) et « Plans et écritures » (ancienne « Cohérence avec Soft Accounting »). L’entrée de menu « Cohérence avec Soft Accounting » disparaît de Paramètres ; la pastille de l’écran additionne les écarts des deux onglets.

**Fenêtre de filtre : tous les choix au même endroit (EP V2).** Les boutons « Budget 2026 / Budget 2027 » et « Par trimestre / Par mois » de « PTBA approuvé et versions » ne sont plus dans la page : ce sont les champs « Budget » et « Périodicité » de la fenêtre « Choisir les données à afficher », avec l’exercice, le site, la structure et la vue. Pendant le choix, l’arrière-plan reste blanc, sans donnée.

**Saisie du PTBA allégée (EP V2).** L’écran de saisie ne garde que le tableau et un bandeau : rappel du cadre, de l’exercice et de la devise, avec deux boutons. « Devise et taux » ouvre une fenêtre (devise de saisie, taux budgétaires) et « Outils de saisie » une autre (recopier le budget 2026, appliquer une variation en pourcentage).

**Mode et site (EP V2).** Le choix Simple / Avancé n’est plus dans l’en-tête : il se fait uniquement dans Paramètres › Profil et mode de gestion. À l’ouverture, le tableau de bord s’affiche directement sur la Consolidation, sans choix de site ; une fenêtre à fond blanc ne demande le site que si l’utilisateur n’a pas accès au site consolidé et en a plusieurs (le menu reste alors inaccessible tant qu’il n’est pas choisi).

**Portail : consignes de la collecte.** Les consignes n’affichent plus que ce qui est renseigné à la création de la campagne : instructions, pièce justificative, sites, clôture et enveloppe minimale et maximale. Les objectifs chiffrés et le niveau de collecte, qui ne sont pas saisis à la création, sont retirés. Les pastilles d’origine des données n’apparaissent plus que pour les données reçues d’une autre application ; le libellé « Conventions et dotations » devient « Conventions ».

**Validation des partenaires dans le portail (EP V2).** Les partenaires techniques saisissent la collecte ; la validation est faite par le responsable de chaque activité depuis le portail de services (nouvel espace « Responsable budgétaire » : propositions à valider, validation ou retour avec commentaire, liste des activités déjà traitées). La console n’affiche plus qu’un message d’attente (« En attente de validation par … depuis le portail ») : elle ne permet plus de valider ni de retourner.

**Détail de la contribution d’une direction (EP V2).** La fenêtre montre le phasage de la demande **mois par mois** (janvier à décembre) et la répartition **ligne par ligne** : un tableau par site et un par financeur, avec le voté 2026 en première colonne, de sorte qu’une ligne sans demande apparaisse quand même (tirets) avec son montant de l’exercice précédent.

**Propositions par périmètre ; structure unique (EP V2).** Sur l’écran des propositions, la première colonne est le **périmètre** (direction et ses activités, ou activités du partenaire) ; le contributeur vient en troisième colonne. Dans la fenêtre de filtre, la structure budgétaire se choisit **une à la fois** (plus de « Toutes les structures »), la première étant retenue par défaut. La pastille de provenance des données se place sous le titre de l’écran, pour ne pas séparer les boutons d’action.

**Propositions selon le plan d’activités ; Rapports et exports (EP V2).** L’écran des propositions liste les **activités du plan**, une ligne chacune (code, libellé, composante), au lieu de regrouper par direction ou partenaire. Chaque ligne indique le ou les contributeurs (direction, partenaires), le budget 2026, le montant demandé ou proposé, la variation et le statut ; les onglets Directions et Partenaires filtrent les contributions. L’entrée « Rapports et exports », oubliée lors de la fusion des menus, revient dans « Suivre et analyser ».

**Budget approuvé en lecture seule ; répartition par révision (EP V2).** Dans « PTBA approuvé et versions », la clé de répartition ne se modifie plus : plus de liste déroulante, plus d’« Appliquer à toutes les lignes », plus de bouton « Ajuster » ni d’envoi au visa. Pour changer la répartition d’une ligne du budget en vigueur, on crée dans **Révision budgétaire** une révision de nature **« Répartition »** (ligne concernée, nouvelle clé, motif). Elle suit le circuit de visa (type RR, approbation du responsable budgétaire) ; à l’approbation, la nouvelle clé s’applique et le montant annuel ne change pas.

**Nettoyage après test de bout en bout (EP V2).** Retraits : les boutons « Saisie manuelle », « Import Excel » et « Synchronisation » de « PTBA approuvé et versions » et de « Révision budgétaire » (budget approuvé en lecture seule, révision par « Nouvelle révision ») ; l’onglet « Mes validations » du tableau de bord (l’écran du menu Accueil reste, avec sa pastille) ; la carte « Entreprise » de « Profil et mode de gestion » (seul le profil actif est montré). Les onglets de « Propositions » comptent désormais des activités : « Toutes les activités », « Directions », « Avec partenaires techniques ».

**Préparation par campagne ou par saisie directe, même en mode Avancé (EP V2).** Dans Paramètres › Profil et mode de gestion, le mode Avancé propose « Préparation du budget » : **Par campagne** (campagnes, propositions, arbitrage et ANO du bailleur) ou **Par saisie directe** (écran « Saisie du PTBA 2027 »). Un seul parcours est actif à la fois : le menu « Préparer le PTBA » n’affiche que celui qui est choisi, et les montants 2027 (versions, répartition, plans, alertes) suivent ce choix. En mode Simple, la préparation se fait toujours par saisie directe.

**Écrans d’exécution allégés (EP V2).** Sur les écrans de la chaîne de la dépense, les boutons « Saisie manuelle », « Import Excel », « Synchronisation » et « Récupérer … » sont regroupés derrière un seul bouton **« Alimenter »**, qui ouvre une fenêtre avec ces choix. « Doublons » n’apparaît dans l’en-tête que lorsqu’il y en a (il reste dans la fenêtre sinon).

**Colonnes selon les plans actifs de la structure (EP V2).** Les tableaux de « Propositions » et de « PTBA approuvé et versions » affichent les colonnes des plans actifs de la structure budgétaire choisie : catégorie, plan comptable (compte et libellé), financement et zone (sites). Désactiver un plan dans Paramètres › Structure retire sa colonne.

**Détail de collecte en un seul tableau (EP V2).** Dans la fenêtre de contribution d'une direction, le détail par activité est un tableau unique dont les colonnes suivent les plans actifs de la structure (catégorie, plan comptable, financement, zone) ; le financement et la zone y sont ventilés en montants. Les tableaux « Par site » et « Par financeur » séparés sont supprimés.

**Une ligne = un financement et une zone (EP V2).** Dans le détail de contribution, les propositions et le PTBA approuvé, une activité répartie sur plusieurs zones ou financeurs est affichée en autant de lignes que de combinaisons (financement, zone). Chaque ligne porte un seul financement et une seule zone, avec son voté, sa demande et son phasage ; les totaux restent inchangés.

**Versions masquées (EP V2).** Le sélecteur de SoftBudget de l'en-tête ne propose plus que « SoftBudget EP V2 » : les versions « Entité publique » (ancienne) et « Entreprise » sont masquées, sans être supprimées. Leur code reste dans le fichier et peut être réaffiché en rétablissant les deux entrées du sélecteur.

**Charte graphique alignée sur la maquette SoftAccounting (EP V2).** Le cadre reprend celui de SoftAccounting : en-tête de la barre latérale (pastille logo, nom, sous-titre, « Par SoftWell »), entrées de menu à 13,5 px avec repère doré sur l'entrée active, boutons arrondis de la barre du haut sur fond #F5F7F9, bandeau marine (#18244F) de titre de page avec surtitre doré et boutons translucides, cartes arrondies à 16 px, et pied de page « Applications · Environnement · Éditeur ».

**Monnaie des conventions et répartition sur tous les plans (EP V2).** Chaque convention porte sa **devise** (MGA, USD, EUR…) : la fiche saisit le montant dans cette devise avec son taux ; l'équivalent en MGA, avec lequel le budget est tenu, est calculé et affiché. La liste des conventions montre la devise, le montant en devise et l'équivalent MGA. La répartition d'une convention se fait par défaut sur le plan financier (catégories de la convention) et peut se faire sur n'importe quel plan (analytique, comptable, catégories de dépenses, zones) et à n'importe quel niveau, au choix.

**Administration et gestion des accès, comme SoftAccounting (EP V2).** Dans Paramètres, un sous-menu **Administration** (même présentation que SoftAccounting) regroupe : **Gestion des accès**, **Comptes du portail** et **Journal de traces**. « Sites et autorisations » et « Utilisateurs et droits » disparaissent du menu : leur contenu devient les onglets **Utilisateurs** et **Sites** de la Gestion des accès, à côté d'un nouvel onglet **Permissions**. Les permissions se règlent par groupe (Administrateur, Gestionnaire budgétaire, Responsable, Consultation) et par menu : visible, voir, créer, modifier, supprimer, valider, imprimer, export, avec « Accès tout », « Aucun accès », « Réinitialiser » et « Enregistrer ».

**Marché, clôtures et validation des partenaires (EP V2).**
- *Marché par ligne.* Chaque ligne du PTBA dit si elle est rattachée à un marché (colonne « Marché » : Oui/Non, dans la saisie et dans les propositions). Seules les lignes de marché proposent « Plan de passation » dans la liste de répartition ; passer une ligne à « Non » ramène sa répartition à « Linéaire ».
- *RFI retirés.* Les rapports financiers intermédiaires disparaissent du profil public : le groupe devient « Compte administratif », et ils ne figurent plus dans les rapports ni dans les échéances.
- *Clôture.* « Clôture des dépenses » verrouille l'exercice : plus de saisie, d'engagement, de liquidation, de paiement ni de révision. « Clôture du budget » génère ensuite les restes du PTBA (crédits restants par activité, engagements non soldés) vers l'exercice suivant.
- *Validation des partenaires.* Toute proposition d'un partenaire technique passe par le responsable dans le portail avant de remonter au back office ; chaque activité a un responsable (sinon elle ne peut pas être soumise). Le back office peut changer le validateur d'une proposition (l'ancien et le nouveau responsable sont notifiés) et retourner la proposition pour modification avec un commentaire obligatoire (le partenaire et le responsable sont notifiés).

**Validation par le portail ou par courriel interactif (EP V2).** Le responsable valide les propositions des partenaires techniques soit dans le portail de services, soit directement depuis le courriel interactif envoyé à chaque soumission (boutons « Valider la proposition » et « Retourner avec un commentaire », commentaire obligatoire en cas de retour). Les deux voies produisent le même résultat ; l'historique indique « par courriel » quand c'est le cas. Le back office peut consulter l'aperçu du courriel depuis la proposition.

**Onglet Permissions identique à SoftAccounting (EP V2).** La Gestion des accès reprend la présentation de SoftAccounting : onglets à icônes (Utilisateurs, Sites, Permissions), barre de recherche avec Exporter, Réinitialiser et Enregistrer, liste des groupes avec leur code (ADMIN, GESTION, RESP, CONSULT), « Droits — groupe », et une grille à onze colonnes (Visible en interrupteur, Voir, Créer, Modifier, Supprimer, Valider, Annuler, Imprimer, Import, Export XLS, Export PDF) avec les menus repliables par groupe, « Accès tout » / « Aucun accès » et la pagination par lignes.

**Gestion des accès : détails alignés sur SoftAccounting (EP V2).** La barre de recherche et les boutons Exporter (menu PDF / Excel), Réinitialiser et Enregistrer sont dans une barre propre au-dessus de la carte, comme dans SoftAccounting. La carte « Permissions » contient ses onglets, la liste des groupes, les icônes de menu, les flèches de tri, la ligne de filtres par colonne et la pagination alignée à droite.

**En-têtes de page, menu Simple et Gestion des accès (EP V2).** Comme dans SoftAccounting, le bandeau marine n'est affiché que sur le tableau de bord ; les autres écrans ont un titre simple, avec les boutons d'action à droite. En mode Simple, « Exécuter la dépense » ne contient que « Exécution du PPM » et « Ordonnancement et paiements » (deux onglets : Ordonnancement, Paiements). La Gestion des accès ne traite que des accès : la colonne et le bouton « Circuits de visa » ont été retirés de la liste des utilisateurs (les circuits restent dans Paramètres, Circuits et règles).

**Circuits de visa, délégations et types de révision (EP V2).** Les circuits de visa s'ouvrent sur la liste des éléments soumis à validation (engagement, liquidation, ordonnancement, réaménagement, proposition budgétaire), avec leur condition, leurs étapes, le nombre d'opérations en cours et un interrupteur Actif. Un circuit doit d'abord être activé ; son bouton « Configurer » ouvre alors un écran de détail distinct où l'on définit, étape par étape, l'intitulé, le valideur, le suppléant et le délai. Un circuit inactif n'impose plus de visa. Les délégations ont leur propre menu (Circuits et règles › Délégations). Les types de révision ne désignent plus de valideur : cela se gère uniquement dans les circuits (seuls restent l'ANO du bailleur et l'activation). Les Seuils d'alerte sont présentés sur deux colonnes pleine largeur. Règle des boutons : l'action principale d'un écran est bleue, les autres sont blanches ; un bouton seul dans l'en-tête est donc toujours bleu.

### Contribution retournée ou modifiée, fenêtre de sélection, dates exactes

- Dans le détail d'une contribution, le pied de fenêtre propose **Modifier** (ajuster les montants) et **Retourner pour correction** (motif obligatoire, le contributeur est notifié et la contribution passe au statut « Retourné »).
- La fenêtre « Choisir les données à afficher » est regroupée en blocs avec icônes, sur fond flouté.
- La période du suivi accepte une **date exacte** de début et de fin (en plus des raccourcis T1 à T4 et Année).

### Connexion et portail de services (charte PIC)

La connexion, le portail de services, les espaces (fournisseurs, soumissionnaires, candidats, partenaires techniques, salariés) et le portail de collecte partagent la même charte : en-tête blanc avec logo et nom de l'organisation, bandeau bleu nuit avec titre, cartes à bordure colorée, boutons bleu nuit, pied « Propulsé par SoftAppli | Une solution Softwell ». La connexion présente le formulaire à gauche et le message de bienvenue sur panneau bleu nuit à droite.

### Circuit Propositions → Arbitrage → Budget approuvé

- **Propositions** : plus d'onglets de filtre ; l'écran liste toutes les activités avec leurs contributeurs (direction ou partenaire). Le sélecteur de campagne ne propose que les campagnes en collecte (planifiées ou ouvertes) ; une campagne clôturée en disparaît.
- **Arbitrage et ANO du bailleur** : le sélecteur ne propose que les campagnes à arbitrer ; la colonne « Direction » et le lien « Gérer les taux » sont retirés. Le bouton **Valider l'ANO** approuve le PTBA, passe la campagne à « Approuvée », crée la version V1 de l'exercice dans **Budget approuvé** et y renvoie l'utilisateur. La campagne quitte alors l'arbitrage.

### Onglet « Validation » du portail pour les responsables

Le portail de collecte comporte un onglet **Validation** (avec compteur). Le responsable budgétaire y voit les propositions soumises par les partenaires techniques sur les activités qu'il suit : lignes détaillées, montant, justification. Il saisit un commentaire (obligatoire pour retourner), puis **valide** (l'activité est reprise dans l'arbitrage) ou **retourne pour modification** (le partenaire corrige dans son portail). Les décisions déjà prises sont listées dessous. Dans la maquette, le sélecteur « Vous agissez en tant que » simule l'identification du responsable.

### Détail d'une campagne

Le détail d'une campagne s'ouvre sur **Paramètres de la campagne** : exactement les données saisies à la création (libellé, code, type, structure budgétaire, exercice, dates de collecte, sites, pièce justificative, reports, instructions). **Périmètres et contributeurs** reprend les périmètres choisis avec leurs enveloppes. **Avancement par contributeur** montre, pour chacun, le nombre de périmètres non commencés, en cours, soumis et validés, avec une barre d'avancement et la possibilité de relancer, puis le détail par périmètre. Cet écran est en lecture seule : les contributions s'examinent dans Propositions et les propositions des partenaires se valident dans le portail.

### Propositions : carte de campagne et saisie directe

Propositions s'ouvre sur une **carte de campagne** (libellé, code, statut, dates de collecte, contributions soumises avec barre d'avancement, montant demandé). Le bouton **Alimenter › Saisie manuelle** ajoute une **ligne vide en tête du tableau** : on choisit l'activité dans la liste déroulante, le contributeur et le budget 2026 s'affichent automatiquement, on saisit le montant demandé (espacé automatiquement, variation calculée en direct) et une justification. Dans la dernière colonne, toujours visible : **Enregistrer**, **Saisir un autre** (enregistre et rouvre une ligne vide) et **Supprimer**.

### Arbitrage : montant retenu modifiable au clic

Dans Arbitrage et ANO du bailleur, le montant retenu s'affiche comme une valeur : on clique dessus (icône crayon) pour la modifier, Entrée valide, Échap annule. Une ligne dont le montant diffère de la proposition retenue par défaut est surlignée en jaune avec la mention « Modifié ». Alimenter de Propositions ne propose plus la synchronisation avec le portail, qui est automatique. Les petits boutons Excel et PDF en pied de tableau sont supprimés.

Dans Propositions et Arbitrage, la campagne en cours est présentée dans un **bloc distinct** (libellé, code, statut, dates, avancement, montant) avec, à droite, le bouton **Changer de campagne**.

### Circuits de visa : valideur par groupe ou par utilisateur

Dans le détail d'un circuit, chaque étape peut avoir pour **valideur** un **groupe** créé dans la Gestion des accès (Administrateur, Gestionnaire budgétaire, Responsable, Consultation), un **utilisateur** précis, ou le responsable de l'activité ou de la composante concernée. Avec un groupe, tout membre du groupe peut donner le visa. L'interrupteur d'activation des circuits est ramené à une taille normale (le même que dans les permissions).

### Comptes du portail : contributeur ou responsable

Chaque compte du portail a un **rôle** : **Contributeur** (il saisit ses propositions) ou **Responsable** (il valide aussi les propositions). Le rôle se règle dans la fiche du compte (« Rôle dans le portail » et « Valide en tant que », qui désigne le responsable dont il valide le périmètre) et s'affiche dans la colonne **Rôle** de la liste. Dans le portail, l'onglet **Validation** n'apparaît que pour un compte responsable, et affiche uniquement les propositions de son périmètre.

### Propositions : bloc campagne repliable, saisie par ligne complète

Le bloc de la campagne en cours est réduit à l'essentiel (libellé, statut, contributions soumises) ; une flèche affiche les dates, l'avancement et le montant demandé. La colonne **Marché** est un interrupteur Oui/Non. La ligne de saisie vide en tête du tableau ne comporte plus de justification : on choisit l'activité, puis on renseigne le montant, la catégorie, le plan comptable, le financement et la zone (listes déroulantes préremplies d'après l'activité), la **répartition** (clé de répartition dans le temps : linéaire, trimestrielle, semestrielle, saisonnière, plan de passation…) et l'interrupteur Marché. Le petit compteur rouge du menu latéral est recentré verticalement.

### Clôture des dépenses : report d'un point sur l'exercice suivant

Un point de la liste de contrôle encore « À traiter » (engagements non visés, propositions e-procurement, mandats non transmis, écarts de concordance, virements en attente) peut être **reporté sur 2027** avec un motif obligatoire. Il ne bloque alors plus la clôture et sera repris sur l'exercice suivant ; le report peut être annulé tant que l'exercice n'est pas clôturé. La transmission du compte administratif ne peut pas être reportée.

### Paramètres : Pays

À côté de « Devises et cours » (groupe Organisation), un écran **Pays** liste les pays (code ISO, indicatif, devise), permet d'en ajouter, de les activer ou désactiver et de les supprimer. Madagascar, pays de tenue, est verrouillé.

### Versions du budget après une révision

Chaque révision ou réaménagement approuvé fait passer le budget à la version suivante (V2.1, V2.2, V2.3…). La version en vigueur s'affiche en permanence en haut de l'écran (« Budget V2.2 », un clic ouvre l'historique) et sur l'écran Révision budgétaire. L'historique des versions (Budget approuvé) liste chaque version avec sa date, la révision d'origine, son statut et son montant total, et permet de comparer deux versions.

### Exports multi-formats

Les écrans qui présentent un tableau ont un bouton **Exporter** en haut à droite, avec quatre formats : Excel, CSV, Word et PDF (impression). L'export reprend le tableau principal de l'écran.

### Paramètres : Numérotation automatique et Unités de mesure

L'écran **Numérotation automatique** (groupe Organisation) définit, par type de document (engagement, liquidation, mandat, paiement, révision, DRF), le préfixe, la présence de l'année, le séparateur, le nombre de chiffres, le prochain numéro et la remise à zéro, avec un exemple en direct. C'est ce réglage qui s'applique quand on laisse vide le numéro d'une saisie manuelle ou d'un import. L'écran **Unités de mesure** gère la liste des unités proposées dans les lignes. Les renvois « Paramètres › … » des textes d'aide ont été alignés sur les noms réels des menus.

Le repère « Budget V2.x » est un simple indicateur (non cliquable) qui n'apparaît que dans le menu Budget approuvé. Le **tableau de bord** propose, en plus de l'exercice, un choix de **structure budgétaire** (Entité publique) : chaque structure ayant son propre budget, les indicateurs, alertes et lignes les plus consommées sont ceux de la structure choisie.

Dans la maquette, le compte du portail connecté (RAKOTO Hanta, ONG Rano Soa) est réglé comme **responsable** de Tiana ANDRIANINA : l'onglet Validation s'affiche donc dans le portail. Un responsable ne valide jamais ses propres propositions. Les cartes de chiffres des onglets du portail occupent toute la largeur du bloc, quel que soit leur nombre.

Annuler (ou fermer par la croix) la fenêtre « Choisir les données à afficher » ne change pas d'écran : on reste sur l'écran où l'on se trouve, qui s'affiche avec les choix en cours. Le bouton « Filtrer » permet de rouvrir la fenêtre.

## Parcours de bout en bout (simulation testée)

- **Campagne et portail** : la campagne ouverte (la plus récente) alimente le portail du partenaire technique : libellé, clôture, pièce justificative, périmètres (activités du compte) et enveloppes min/max. Les lignes saisies dans le portail sont celles de SoftBudget ; « Soumettre » envoie l'activité au responsable (circuit de visa) et elle apparaît dans Propositions.
- **Retour et correction** : le retour pour modification (avec commentaire) rouvre l'activité dans le portail avec le motif ; une fois corrigée et renvoyée, elle repasse au visa. Le back-office peut ouvrir la proposition dès qu'une des activités du partenaire est soumise.
- **Clôture → arbitrage → ANO** : le statut des périmètres suit les envois des partenaires ; clôturer ouvre l'arbitrage ; le montant retenu validé par l'ANO devient le budget approuvé de l'exercice (V1) et la version « PTBA 2027 approuvé — V1 (2027) ».
- **Révision budgétaire** : un montant supérieur au disponible est refusé ; chaque révision approuvée (par le bouton ou par le circuit de visa) crée une nouvelle version (V2.2, V2.3…).
- **Exécution** : un engagement supérieur au crédit disponible est refusé (« Crédit insuffisant » : faire d'abord un réaménagement) ; une liquidation ou un paiement supérieur au reste à traiter est refusé.
- **Situation budgétaire** : le budget affiché suit l'exercice choisi (2026 = budget en vigueur ; 2027 = budget approuvé par l'ANO, sans exécution ; 2025 = exercice clôturé) et les types de dépense (ordonnancé, payé, mandats non engagés, marchés en cours) s'additionnent correctement.
- **Financement** : le tableau des catégories des accords de financement (montant alloué, décaissé antérieur, décaissé de l'exercice, solde, taux) suit les paiements.
- **États** : « Générer » (Rapports) et « Aperçu » (Édition et transmission) produisent de vrais fichiers/aperçus à partir des tableaux ; « Signer et transmettre » reste bloqué tant qu'un mandat n'est pas transmis ou qu'un engagement n'est pas approuvé (dans la version retenue, un écart de concordance ne bloque plus).

## Version retenue : SoftBudget issu de la Suite SoftAppli

La version de référence de la maquette est désormais le **SoftBudget de la Suite SoftAppli** (fichier `index.html`). Elle reprend tout ce qui précède dans ce guide et y ajoute ou modifie ce qui suit. En cas de contradiction avec un chapitre plus haut, **cette section fait foi**. Les données restent simulées. L'ancienne version est conservée dans `Sauvegardes/SoftBudget_derniere_version_avant_Suite.html` (et dans git, étiquette `sauvegarde-avant-suite`).

### Menu de gauche (profil Entité publique)
Accueil (Tableau de bord, Mes validations) · Financement (Conventions, Ressources reçues) · Préparer le PTBA (Campagnes PTBA, Propositions, Arbitrage et ANO du bailleur) · Budget approuvé (PTBA approuvé et versions, Révision budgétaire) · Exécuter la dépense (Engagements, Liquidations, Ordonnancement, Paiements) · Compte administratif (Tableau de restitution, Édition et transmission) · Suivre et analyser (Exécution et analyse, États personnalisés) · Clôturer l'exercice (Clôture des dépenses, Clôture du budget) · Budget AI (Assistance budgétaire, financière, fonctionnelle) · Paramètres (Administration, Organisation, Gestion des plans, Intégration SoftAppli, Circuits et règles).
Changements de libellé : « Saisie du PTBA » et « Saisie du budget » ne portent plus l'année ; le **PPM** quitte « Exécuter la dépense » pour **Exécution et analyse** (écran « Exécution du PPM »).

### Engagements : liste unique avec stades et circuit d'approbation
- L'écran n'a plus d'onglets « En attente de visa / Suivi ». C'est **une liste unique** avec des cartes de filtre : **À traiter** · **Crédits réservés** · **Engagés** · **Tous les dossiers** · **Libérés**, chacune avec son nombre et son montant. Colonnes : N° (origine et suivi) · Date · Ligne budgétaire · Tiers et objet · Stade · Montant.
- **Deux origines** : les contrats signés proposés par Soft e-procurement (bouton **Intégrer**, avec l'indication « disponible après » qui devient rouge si le crédit manque) et la saisie dans SoftBudget. Un dossier en consultation apparaît comme **crédit réservé**.
- Le **visa du Contrôle financier** devient une **approbation par le circuit « Engagement »** : l'engagement créé est « En attente d'approbation », il apparaît dans *Mes validations* de chaque valideur, et passe à « Engagement approuvé » à la dernière étape. Un **rejet** supprime l'engagement et **libère le crédit**.
- Un engagement ou une intégration qui dépasse le disponible est refusé : « Crédit insuffisant sur <ligne> … dépasse le disponible de <montant> MGA ».
- La liquidation ne porte que sur les engagements approuvés ; une liquidation au-delà du reste à traiter de l'engagement est refusée.

#### Les cinq cartes de l'écran Engagements
Les cartes sont des **filtres sur une même liste**, qui suivent la vie d'un crédit, de la réservation à l'engagement. Elles se chevauchent : un engagement en attente d'approbation compte à la fois dans « À traiter » et dans « Engagés ».

| Carte | Contenu | Effet sur le crédit de la ligne |
|---|---|---|
| **À traiter** | Ce qui attend une action : contrats signés à **intégrer** (bouton *Intégrer*) et engagements **en attente d'approbation** (bouton *Approuver*). | Rien n'est consommé tant qu'on n'a pas agi. |
| **Crédits réservés** | Dossiers de passation en cours dans Soft e-procurement (consultation lancée, marché pas encore attribué). | Crédit **mis de côté**, sans être un engagement. |
| **Engagés** | Engagements en attente d'approbation et engagements approuvés. | Crédit **consommé**. |
| **Tous les dossiers** | Somme des réservés, à intégrer et engagés ; les libérés n'y figurent pas. | Total des crédits mobilisés. |
| **Libérés** | Dossiers infructueux ou annulés. | Crédit réservé **rendu** à la ligne. |

Cycle d'un dossier : crédit réservé (mise en concurrence) → contrat signé « à intégrer » (dans À traiter) → *Intégrer* crée l'engagement « En attente d'approbation » (dans À traiter et Engagés) → *Approuver* le rend « Engagé » et le sort de À traiter → s'il échoue ou est annulé, il est **libéré**. Exemple : 4 à traiter, 8 réservés et 31 engagés donnent 41 dossiers au total (8 + 2 à intégrer + 31), car les engagements en attente comptent à la fois dans À traiter et Engagés.
Profil Entreprise : mêmes cartes avec les libellés « Demandes d'achat en cours », « Bons de commande à intégrer », « Bons de commande validés » et « Demandes annulées ».

#### De l'engagement au paiement : comment on passe d'une étape à l'autre
Chaque étape ne travaille que sur ce que l'étape précédente a validé.

| Passage | Condition | Action | Contrôle |
|---|---|---|---|
| **Engagement → Liquidation** | L'engagement est **approuvé** (ceux « En attente d'approbation » sont exclus). | Écran Liquidations › **Alimenter** (saisie manuelle ou import Excel). La liquidation constate le **service fait** ; la facture et le procès-verbal de réception sont lus dans SoftDocs. | Montant ≤ **reste à liquider** de l'engagement (engagé moins liquidations déjà faites), sinon « Le montant dépasse le reste à traiter de ENG-… ». Plusieurs liquidations partielles sont possibles. |
| **Liquidation → Mandat** | La liquidation existe et n'est pas déjà mandatée. | Écran Liquidations › **Mandater** : crée un mandat « Prêt à transmettre » (ligne, tiers et montant repris). Une liquidation mandatée affiche « Mandaté ». | — |
| **Mandat → Soft Accounting** | Le mandat est « Prêt à transmettre ». | Écran Ordonnancement (Mandats) › **Transmettre**, ou **Transmettre les mandats prêts** pour tous. Le mandat passe à « Pris en charge ». | — |
| **Mandat → Paiement** | Le mandat est pris en charge. | Le paiement est fait par l'agent comptable dans **Soft Accounting** et remonte mandat par mandat (le mandat passe de « Reste à payer » à « Payé »). Sans Soft Accounting : saisie manuelle ou import Excel dans l'écran Paiements. | Montant ≤ reste à payer du mandat. |

**Effet sur les chiffres** : le crédit est consommé dès l'**engagement**. Les étapes suivantes ne modifient pas le disponible ; elles alimentent le **réalisé ordonnancé**, le **payé** et les **mandats en attente de prise en charge** de la Situation budgétaire, qui s'additionnent selon les options choisies. Les engagements non liquidés au 31 décembre apparaissent dans la **Clôture des dépenses**, où ils peuvent être reportés sur l'exercice suivant.

### Exécution du PPM et synchronisation avec les autres applications
- **Synchroniser** (menu déroulant) propose Soft e-procurement (PPM approuvé et révisions) et Soft Accounting (marchés et contrats signés). L'application ouvre la liste des changements (nouveau, modifié, retiré/annulé) avec le détail avant/après ; **Appliquer N changement(s)** les intègre.
- La synchronisation **contrôle le crédit** : une réservation qui dépasse le disponible est refusée et signalée dans le message de fin.
- Chaque synchronisation est tracée dans un **journal** (date, application, opération, résultat). Si une application est « Injoignable », le bouton l'indique, aucune donnée n'est modifiée, et la **saisie manuelle** (« Saisir un marché ») reste possible ; elle est rapprochée à la prochaine synchronisation. Autres incidents simulés : authentification refusée, délai dépassé, versions incompatibles, synchronisation partielle (données rejetées).
- Boutons de l'écran : Filtrer · Plus d'actions · Synchroniser · Saisir un marché · Vérifier la cohérence (nombre d'anomalies) · Exporter.

### Préparation du budget
- **Saisie du PTBA** : bouton **Ajouter une ligne** (site, programme, sous-programme, code proposé automatiquement, libellé, montant, nature, catégorie, compte, financeur) ; la ligne est ajoutée au budget en préparation, entre dans le total et devient disponible en révision. Autres boutons : Alimenter · Devise et taux · Outils de saisie · Valider le budget · Par site / Consolidé.
- **Portail de services** : le partenaire peut **importer ses lignes depuis un fichier Excel** (contrôle des lignes, rejets listés) avant d'enregistrer et de soumettre.
- **Comptes du portail** : statuts **À valider · Actif · Inactif · Suspendu · Rejeté**. Une inscription faite depuis le portail arrive « À valider » ; le back-office la valide ou la rejette (le portail passe à « Validé » / « Rejeté »), et peut ensuite suspendre (motif obligatoire), désactiver ou modifier. Le statut est le même côté portail et côté back-office.

### Tableaux : confort de lecture
- Tous les grands tableaux ont : **ligne de filtres par colonne**, **pagination** (20, 50, 100 lignes ou toutes), bouton **Colonnes** (masquer ou afficher), séparateur de milliers dans les montants.
- **Tout montant d'un tableau est cliquable** : une fenêtre liste les données qui le composent (nature, numéro, date, ligne, tiers, objet, origine, site, financeur, devise, montant), avec **Exporter vers Excel** et **PDF**.
- Exports : Excel, CSV, Word, PDF sur les écrans de liste.
- Affichage adapté à la tablette et au téléphone.

### Situation, atterrissage et clôture
- **Situation budgétaire** : suit l'exercice choisi (2026 en vigueur, 2027 approuvé sans exécution, 2025 clôturé) et les options de consommé (mandats en attente de prise en charge, marchés et engagements en cours, déduction des parts déjà comptées). Le libellé « Mandats en attente de prise en charge » remplace « Mandats non engagés ».
- **Atterrissage budgétaire** (mode expert) : recalcul automatique, versions enregistrées (la dernière devient la référence de comparaison), analyse par financier, composante, catégorie ou zone, réallocations proposées, création des révisions sélectionnées, soumission.
- **Clôture des dépenses** : une liste de points de contrôle (engagements non approuvés, propositions e-procurement non traitées, mandats non transmis, virements en attente…). Chaque point s'ouvre pour montrer les éléments concernés et propose **Reporter sur l'exercice suivant**. **Clôture du budget** : génère les restes vers l'exercice suivant (version « Restes ») après la clôture des dépenses.
- **Édition et transmission** : le contrôle de concordance est affiché mais **ne bloque plus** la signature ; l'écran liste les « mandats en attente de prise en charge ».

### Gestion des accès et traçabilité
- **Permissions** : en plus des groupes préparamétrés (Administrateur, Gestionnaire budgétaire, Responsable, Consultation), on peut **créer un profil de droits** (libellé, code, description, profil de départ à copier), le **dupliquer** ou le **supprimer**. Un profil créé est proposé comme valideur dans les circuits. Boutons : Exporter · Réinitialiser · Enregistrer.
- **Journal de traces** : **Purger le journal** en trois temps : choix de la date limite (nombre d'actions concernées), **export Excel obligatoire** des actions à purger, puis **code reçu par e-mail** (3 essais). Une trace de la purge est conservée.

### Parcours de bout en bout : points de contrôle propres à cette version
Mêmes contrôles que dans « Parcours de bout en bout » ci-dessus, avec en plus : intégration d'un contrat → engagement « En attente d'approbation » → approbation par le circuit (ou rejet qui libère le crédit) ; synchronisation du PPM avec refus des réservations sans crédit ; création d'un compte du portail puis validation puis suspension ; création d'un profil de droits ; purge sécurisée du journal. Résultat du contrôle fonctionnel : aucune erreur de script, 20 écrans du menu renseignés, 26 exports produits.

## 15. Base de données (à l'attention du développeur)

### 15.1 Principe : la même base SQL que Soft Accounting

SoftBudget et Soft Accounting partagent **une seule base de données SQL** (même instance, même schéma de sécurité, mêmes utilisateurs). SoftBudget n'a pas de copie des données de Soft Accounting : il lit et écrit dans les mêmes tables de référence.

| Tables communes (propriété de Soft Accounting, lues par SoftBudget) | Rôle |
|---|---|
| `exercice` | Exercices (2025 clôturé, 2026 en exécution, 2027 en préparation), dates, statut |
| `site` | Sites de saisie et consolidations |
| `plan_comptable` | Comptes (ex. 231300) ; la catégorie budgétaire pointe vers un compte |
| `tiers` | Fournisseurs, bénéficiaires, partenaires techniques |
| `devise`, `taux_change` | Devises et cours (par convention, par date) |
| `utilisateur`, `groupe`, `droit` | Gestion des accès (groupes de rôles, accès par site) |
| `source_financement`, `convention` | Bailleurs, accords de financement, catégories du plan de financement (PAD) |
| `piece` (SoftDocs) | Pièces justificatives (facture, PV de réception, devis) |

Les tables propres à SoftBudget sont préfixées `bud_`. Une facture comptabilisée dans Soft Accounting devient une réalisation de SoftBudget **sans ressaisie**, parce que les deux modules écrivent dans la même table de mouvements (voir 15.2).

### 15.2 Données : une table unique de mouvements, en double entrée

Toute opération budgétaire est un **mouvement** enregistré dans **une seule table**, `bud_mouvement`. Chaque mouvement est à **double entrée** : il a un côté **débit** (la ligne budgétaire ou le compte qui reçoit / consomme) et un côté **crédit** (la ligne ou la source qui donne / alimente), pour le **même montant**. Le total des débits est donc toujours égal au total des crédits, et une opération ne peut pas être « à moitié » enregistrée.

| Type de mouvement | Côté crédit (donne) | Côté débit (reçoit) |
|---|---|---|
| `BUDGET_INITIAL` (ANO) | Source de financement / enveloppe | Ligne budgétaire |
| `REVISION_TRANSFERT` | Ligne de départ | Ligne d'arrivée |
| `REVISION_AUGMENTATION` | Crédits complémentaires | Ligne budgétaire |
| `REVISION_DIMINUTION` | Ligne budgétaire | Crédits libérés |
| `RESERVATION` | Disponible de la ligne | Crédit réservé (dossier de passation) |
| `ENGAGEMENT` | Disponible (ou réservation) | Engagé |
| `LIQUIDATION` | Engagé | Liquidé |
| `MANDAT` | Liquidé | Mandaté |
| `PAIEMENT` | Mandaté | Payé |
| `REPORT` | Engagé / restes à payer 2026 | Crédits ouverts 2027 |

La situation d'une ligne (budget, réservé, engagé, liquidé, mandaté, payé, disponible) est **toujours calculée** par somme des mouvements, jamais stockée : le disponible est le budget moins le réservé moins l'engagé.

```sql
-- Table unique des mouvements (double entrée) — schéma commun avec Soft Accounting
CREATE TABLE bud_mouvement (
  id               BIGINT        PRIMARY KEY,
  piece_groupe     BIGINT        NOT NULL,   -- regroupe les deux côtés d'une même opération
  exercice_id      INT           NOT NULL REFERENCES exercice(id),
  site_id          INT           NOT NULL REFERENCES site(id),
  version_id       VARCHAR(12)   NOT NULL,   -- V1, V2, V2.1, V2.2 ... (budget en vigueur à la date du mouvement)
  type_mvt         VARCHAR(30)   NOT NULL,   -- BUDGET_INITIAL, REVISION_*, ENGAGEMENT, LIQUIDATION, MANDAT, PAIEMENT, REPORT
  sens             CHAR(1)       NOT NULL CHECK (sens IN ('D','C')),   -- D = débit, C = crédit
  ligne_code       VARCHAR(30)   NOT NULL,   -- ligne budgétaire / activité (ex. C1-1.1.1) ou compte technique
  financement_id   INT           REFERENCES source_financement(id),
  convention_id    INT           REFERENCES convention(id),
  categorie_conv   VARCHAR(20),              -- catégorie du plan de financement (PAD)
  compte_id        INT           REFERENCES plan_comptable(id),
  tiers_id         INT           REFERENCES tiers(id),
  reference        VARCHAR(40),              -- N° engagement, liquidation, mandat, paiement, révision
  origine_ref      VARCHAR(40),              -- pièce d'origine (ENG -> LIQ -> MDT -> PAY)
  montant          NUMERIC(18,2) NOT NULL CHECK (montant > 0),   -- toujours positif ; le sens porte le signe
  devise_id        INT           NOT NULL REFERENCES devise(id),
  montant_devise   NUMERIC(18,2),
  taux             NUMERIC(18,6),
  date_op          DATE          NOT NULL,
  statut           VARCHAR(20)   NOT NULL,   -- BROUILLON, A_VISER, VISE, VALIDE, ANNULE
  source_app       VARCHAR(10)   NOT NULL,   -- SB, SA, EP, DOCS, PORTAIL (qui a produit la ligne)
  piece_id         INT           REFERENCES piece(id),
  cree_par         INT           NOT NULL REFERENCES utilisateur(id),
  cree_le          TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX ix_mvt_ligne  ON bud_mouvement (exercice_id, ligne_code, type_mvt);
CREATE INDEX ix_mvt_groupe ON bud_mouvement (piece_groupe);

-- Contrôle de la double entrée : chaque groupe doit être équilibré
CREATE VIEW bud_v_desequilibre AS
SELECT piece_groupe,
       SUM(CASE WHEN sens='D' THEN montant ELSE 0 END) AS debit,
       SUM(CASE WHEN sens='C' THEN montant ELSE 0 END) AS credit
FROM bud_mouvement WHERE statut <> 'ANNULE'
GROUP BY piece_groupe
HAVING SUM(CASE WHEN sens='D' THEN montant ELSE -montant END) <> 0;

-- Situation d'une ligne (jamais stockée)
CREATE VIEW bud_v_situation AS
SELECT exercice_id, ligne_code,
  SUM(CASE WHEN type_mvt IN ('BUDGET_INITIAL','REVISION_TRANSFERT','REVISION_AUGMENTATION','REVISION_DIMINUTION','REPORT') AND sens='D' THEN montant
           WHEN type_mvt IN ('REVISION_TRANSFERT','REVISION_DIMINUTION') AND sens='C' THEN -montant ELSE 0 END) AS budget_vigueur,
  SUM(CASE WHEN type_mvt='RESERVATION' AND sens='D' THEN montant ELSE 0 END) AS reserve,
  SUM(CASE WHEN type_mvt='ENGAGEMENT'  AND sens='D' THEN montant ELSE 0 END) AS engage,
  SUM(CASE WHEN type_mvt='LIQUIDATION' AND sens='D' THEN montant ELSE 0 END) AS liquide,
  SUM(CASE WHEN type_mvt='MANDAT'      AND sens='D' THEN montant ELSE 0 END) AS mandate,
  SUM(CASE WHEN type_mvt='PAIEMENT'    AND sens='D' THEN montant ELSE 0 END) AS paye
FROM bud_mouvement WHERE statut IN ('VISE','VALIDE') GROUP BY exercice_id, ligne_code;
```

**Règles à respecter dans le code**
1. Un mouvement n'est jamais modifié ni supprimé après validation : on l'annule (`statut = 'ANNULE'`) et on passe un mouvement inverse. L'historique reste complet (piste d'audit).
2. Un engagement, une liquidation, un mandat ou un paiement est refusé si le montant dépasse le disponible de la ligne, ou le reste à traiter de la pièce d'origine (`origine_ref`).
3. Les deux côtés d'une opération sont écrits dans **la même transaction SQL** ; la vue `bud_v_desequilibre` doit toujours être vide (contrôle de nuit et alerte).
4. Le budget approuvé est la somme des mouvements `BUDGET_INITIAL` du dernier exercice approuvé ; chaque révision approuvée crée une nouvelle `version_id` (V2.2, V2.3…) sans toucher aux anciens mouvements, ce qui permet de comparer les versions.
5. L'exercice et le site portent chaque mouvement : le tableau de bord, la situation budgétaire et la consolidation se font par simple regroupement.

### 15.3 Tables propres à SoftBudget (non comptables)

Ces tables décrivent le processus, pas les montants : les montants approuvés et exécutés restent uniquement dans `bud_mouvement`.

| Table | Contenu |
|---|---|
| `bud_campagne` | Campagne (libellé, type, exercice préparé, ouverture, clôture, structure budgétaire, pièce justificative demandée, statut) |
| `bud_perimetre` | Périmètre de la campagne (activité ou direction), contributeur, enveloppes min et max, statut de collecte |
| `bud_contribution` | Contribution d'un partenaire ou d'un agent sur un périmètre (statut brouillon, soumis, retourné, validé ; commentaire de retour) |
| `bud_contribution_ligne` | Lignes proposées (libellé, catégorie, unité, quantité, coût unitaire, clé de répartition, sites, justification, pièces) |
| `bud_arbitrage` | Montant demandé, montant retenu, auteur et date par ligne et par campagne |
| `bud_version` | Versions du budget (V1, V2, V2.1…) : date, motif, révision d'origine |
| `bud_revision` | Demande de révision (transfert, augmentation, diminution, clé de répartition), motif, statut |
| `bud_circuit`, `bud_circuit_etape`, `bud_visa` | Circuits de visa, étapes (utilisateur ou groupe), visas donnés ou refusés |
| `bud_compte_portail` | Comptes du portail (partenaire, rôle contributeur ou responsable, « valide pour ») |
| `bud_numerotation` | Préfixe, séparateur, largeur, prochain numéro par type de pièce |
| `bud_phasage` | Clé de répartition dans le temps (T1 à T4, mois) par ligne et par exercice |
| `bud_report` | Points reportés à l'exercice suivant lors de la clôture des dépenses, avec motif |

### 15.4 Échanges avec les autres applications

| Application | Sens | Ce qui passe par la base |
|---|---|---|
| Soft Accounting | Écriture et lecture communes | Réalisations (factures) et paiements écrits en `LIQUIDATION` / `PAIEMENT` avec `source_app = 'SA'` ; mandats pris en charge ; plan comptable, tiers, conventions partagés |
| Soft e-procurement | Entrée | Contrats signés proposés en engagements (`source_app = 'EP'`), dossiers en cours en `RESERVATION` |
| SoftDocs | Lecture | Pièces justificatives liées par `piece_id` |
| Portail de services | Entrée | Contributions des partenaires (tables `bud_contribution*`) ; aucune écriture directe dans `bud_mouvement` |

### 15.5 Points de vigilance

- **Un seul référentiel** : ne jamais dupliquer tiers, comptes, devises ou conventions dans SoftBudget ; toute modification se fait côté Soft Accounting.
- **Montants** : `NUMERIC(18,2)` en devise de base (MGA), la devise d'origine et le taux sont conservés pour recalculer les écarts de change.
- **Sécurité** : les droits d'accès par site de la base commune s'appliquent aux mouvements SoftBudget ; la séparation ordonnateur / comptable est contrôlée par groupe de rôles.
- **Performances** : indexer par exercice, ligne et type de mouvement ; si le volume l'exige, matérialiser `bud_v_situation` (rafraîchie à chaque validation) sans jamais la considérer comme source de vérité.
