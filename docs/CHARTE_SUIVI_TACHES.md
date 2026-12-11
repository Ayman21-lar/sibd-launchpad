# Charte de suivi des tâches - équipe LaunchPad SI&BD

> Document interne de l'équipe. Il fixe **qui fait quoi, quand et comment on le trace**.
> Tableau de suivi : https://github.com/users/Ayman21-lar/projects/1

## 1. Équipe et rôles transverses

| Membre | Compte GitHub | Rôle transverse |
|---|---|---|
| Largou Ayman | Ayman21-lar | Gardien du dépôt : README, structure, invitations, fusion des contributions |
| Rhahla Mohammed-ihab | medihabrhahla | Gardien du tableau : met à jour le tableau à chaque séance, relance les cartes bloquées |
| Laabarta Meriem | … | Gardienne des règles de gestion : cohérence entre RG, MCD et triggers |
| Amiry Aya | … | Gardienne des indicateurs : cohérence entre Q1-Q8, requêtes et tableau de bord |

*Les rôles transverses sont une proposition, à valider en équipe.*

## 2. Règles du tableau GitHub Projects

1. **Une tâche = une issue = une carte.** Pas de travail sans carte ; si une tâche manque, on crée l'issue.
2. **Chaque carte a un seul responsable** (champ *Assignees*) et un relecteur, nommé dans un commentaire.
3. **Colonnes :**
   - **Todo** : tâche prévue, pas commencée ;
   - **In Progress** : quelqu'un travaille dessus (au plus 2 cartes *In Progress* par personne) ;
   - **Done** : tâche terminée **et relue** (voir § 4).
4. **Une carte bloquée** reste en *In Progress* avec un commentaire « Bloqué : raison » et est signalée au point d'équipe.
5. Le gardien du tableau vérifie le tableau **au début et à la fin de chaque séance**.

## 3. Règles Git

1. **Chacun committe son propre travail depuis son compte** (l'historique GitHub compte dans la note individuelle, ±2 points).
2. **Message de commit :** `S<n> - <ce qui a été fait> (#<issue>)`.
   Exemple : `S2 - MCD : ajout de l'association Évaluer (#12)`.
   Pour fermer l'issue automatiquement : `... (closes #12)`.
3. **Avant de travailler :** `git pull`. **Après :** `git add`, `git commit`, `git push`.
4. **Jamais de mot de passe** ni de `secrets.toml` dans le dépôt.
5. Les fichiers fournis par le kit ne sont jamais modifiés : on travaille sur des copies.

## 4. Définition de « terminé »

Une carte passe en **Done** seulement si :

- le livrable est **dans le dépôt** (bon dossier : `docs/`, `sql/`, `app/`, `bi/`) ;
- chaque affirmation tirée du dossier **cite sa pièce source** (P01 à P12) ;
- un **autre membre l'a relu** et l'a écrit en commentaire de l'issue ;
- si une IA a servi, la **ligne correspondante est ajoutée** dans la déclaration IA du README ;
- pour le SQL : le script **s'exécute sans erreur** sur une base vide ;
- pour une règle programmée : une **tentative de violation est refusée** par la base.

## 5. Rituels

| Moment | Durée | Contenu |
|---|---|---|
| Début de séance | 10 min | Chacun dit : fait / à faire / bloqué. Le gardien du tableau met à jour les cartes. |
| Fin de séance | 10 min | Vérifier les critères de validation de l'énoncé ; noter ce qui reste hors séance. |
| Entre deux séances | 15 min (en ligne) | Point rapide d'avancement, au moins une fois par semaine. |
| Veille de soutenance | 1 h | Réactiver Supabase, répétition de la démo, questions croisées. |

## 6. Planning et répartition des tâches

*Répartition proposée, à ajuster ensemble.* R = responsable, L = relecteur.
Initiales : **AL** Ayman Largou, **MR** Mohammed-ihab Rhahla, **ML** Meriem Laabarta, **AA** Aya Amiry.

### Séance 1 - Cadrage (cahier des charges v1)
Validé si : flux complet, au moins 15 règles sourcées, contradictions signalées, 8 indicateurs définis.

| Issue | Tâche | R | L | Statut |
|---|---|---|---|---|
| #1 | Inviter les coéquipiers sur le dépôt | AL | - | ☐ |
| #2 | Acteurs et diagramme de flux (draw.io) | MR | AL | ☐ |
| #3 | Règles de gestion RG01 à RG17 (avec sources) | ML | AA | ☐ |
| #4 | Règles de gestion RG18 et suivantes (avec sources) | AL | ML | ☐ |
| #5 | Contradictions et points à clarifier (section 6) | AA | MR | ☐ |
| #6 | Indicateurs Q1 à Q8 | AA | ML | ☐ |
| #7 | Variante : règle et indicateur imposés | Tous | - | ☐ |
| #8 | README : équipe, variante, liens, déclaration IA | AL | MR | ☐ |

### Séance 2 - MCT et MCD
Validé si : chaque indicateur est calculable à partir du MCD, statuts historisés, ternaires et CIF justifiées.

| Issue | Tâche | R | L | Statut |
|---|---|---|---|---|
| #9 | Dictionnaire des données | ML | AA | ☐ |
| #10 | Dépendances fonctionnelles et GDF | AA | ML | ☐ |
| #11 | MCT (synchronisations incubation et Demo Day) | MR | AL | ☐ |
| #12 | MCD avec Mocodo | AL | Tous | ☐ |

### Séance 3 - MOT et MLD
Validé si : MLD en 3FN justifiée, esquisse de la requête de chaque indicateur.

| Issue | Tâche | R | L | Statut |
|---|---|---|---|---|
| #13 | MOT | MR | ML | ☐ |
| #14 | MLD en 3FN et script SQL v1 | ML | AL | ☐ |
| #15 | Esquisse des requêtes des indicateurs | AA | MR | ☐ |

### Séance 4 - Base de données
Validé si : les règles sont refusées par la base (démonstration), l'historique est chargé.

| Issue | Tâche | R | L | Statut |
|---|---|---|---|---|
| #16 | Base Supabase : tables, contraintes, séquences | AL | ML | ☐ |
| #17 | Triggers PL/pgSQL (au moins 5 règles) | ML | AL | ☐ |
| #18 | Rôles et RLS | MR | AA | ☐ |
| #19 | Reprise de l'historique P12 (stg_ puis INSERT ... SELECT) | AL | MR | ☐ |
| #20 | Rapport de qualité des données (P06 à P09) | AA | ML | ☐ |
| #21 | Maquettes et premières pages Streamlit | MR | AA | ☐ |

### Séance 5 - Application et tableau de bord
Validé si : chaque indicateur affiché a une définition écrite et se recalcule à partir de la base.

| Issue | Tâche | R | L | Statut |
|---|---|---|---|---|
| #22 | Application Streamlit : authentification, CRUD, rôles | AL | MR | ☐ |
| #23 | Traitement automatisé (note finale, 3e évaluateur, classement) | MR | ML | ☐ |
| #24 | Vues SQL des indicateurs et modèle en étoile | AA | AL | ☐ |
| #25 | Tableau de bord Power BI et fiche des indicateurs | AA | MR | ☐ |

### Soutenance (format Demo Day, 10 min)

| Issue | Tâche | R | L | Statut |
|---|---|---|---|---|
| #26 | Pitch (2 min), démo (4 min), tableau de bord et enseignement (2 min), rétrospective (2 min) | Tous | - | ☐ |

## 7. Préparation individuelle

Chaque membre doit pouvoir expliquer, sans aide : **le MCD**, **une règle de gestion** (et le trigger qui l'applique) et **un indicateur** (définition, formule, requête). Avant la soutenance, chacun présente ces trois points aux autres au moins une fois.

## 8. En cas de problème

- **Retard :** prévenir l'équipe dès qu'une carte risque de ne pas être finie avant la séance suivante ; on réaffecte ou on se met en binôme.
- **Désaccord :** on revient au texte (énoncé, règlement P03, convention P04) ; sinon, décision à la majorité au point d'équipe, notée en commentaire de l'issue.
- **Absence :** les cartes de la personne absente sont reprises par son relecteur.

## 9. Engagement

En rejoignant le dépôt, chaque membre accepte cette charte.
