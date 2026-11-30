# Étape 1 — Base Airtable (créée le 30/11)

Base : **Projet 5 – Portail recrutement (fictif)** — `appCTd4S5kavBeZUu` (workspace « My First Workspace »)

## Tables et rôle
| Table | Rôle | Champ principal | Liens |
|---|---|---|---|
| Offres | Offres affichées sur le portail | Intitulé | Candidatures, Créneaux |
| Candidats | Personnes (minimisation RGPD : identité, contact, ville) | Nom complet | Candidatures |
| Candidatures | Le dossier : 1 candidat × 1 offre | ID (auto) → **N° dossier** DLP-0001 | Candidat, Offre, Recruteur assigné, Entretiens, Journal |
| Recruteurs | Équipe recrutement fictive | Nom | Candidatures, Créneaux |
| Créneaux | Créneaux d'entretien proposés | Début (date-heure) | Recruteur, Offre, Entretiens |
| Entretiens | Réservation = 1 candidature × 1 créneau | ID (auto) | Candidature, Créneau |
| Journal | Historique des événements | ID (auto) | Candidature |
| FAQ | Base de connaissances du chatbot | Question | — |

## Champs clés
- **Statut** (Candidatures) : Candidature envoyée → Dossier reçu → Entretien proposé → Rendez-vous confirmé → Dossier clôturé. Décisions saisies par un humain.
- **N° dossier** = `"DLP-" & RIGHT("0000" & {ID}, 4)` — unique, automatique. Le suivi exige N° dossier **+** e-mail (le numéro seul, séquentiel, ne suffit pas).
- **Peut réserver** (Candidatures) = « Oui » seulement si Statut = Entretien proposé → contrôle de W4.
- **Disponibilité** (Créneaux) = Passé / Réservé / Libre, à partir du nombre d'entretiens « Confirmé » liés → W4 ne bloque qu'un créneau Libre.
- **Libellé** (Créneaux) : texte prêt à afficher au candidat (« 09/12/2026 à 10:00 – Visio »).
- Lookups dans Candidatures : E-mail candidat, Nom candidat, Intitulé offre, Famille. Dates : Date de candidature (création), Dernier changement de statut, Jours sans changement.
- Case **Données de test** (Candidats, Candidatures) : sert à la procédure de suppression après soutenance.
- **Annonce réelle de référence** (Offres) et **Source** (FAQ) : traçabilité des informations publiques (ajoutés le 30/11).

## Offres alignées sur de vraies annonces Disneyland Paris (30/11)
Contenu reformulé, offres toujours fictives ; l'annonce modèle est notée dans le champ « Annonce réelle de référence ».
| Réf. | Intitulé | Famille | Contrat / lieu | Modèle réel |
|---|---|---|---|---|
| OFF-ACC-01 | Opérateur animateur attractions (F/H/NB) | Accueil & exploitation | CDD saisonnier 35 h, Chessy | Opérateur Animateur Attractions CDD-CDI, réf. 1364177BR |
| OFF-RES-01 | Serveur / Serveuse (F/H/NB) | Restauration | CDD 35 h, Marne-la-Vallée | Serveur CDD-CDI, réf. 1360433BR + Saison 2026 Serveur, réf. 1327031BR |
| OFF-HOT-01 | Employé(e) de service – Hôtellerie (F/H/NB) | Hôtellerie | CDI 35 h, Chessy | Employé de service CDI-CDD, réf. 1389404BR (publiée le 27/11/2026) |

Repères repris des annonces : niveaux de langue (FR B1/EN A2 pour le service en salle, FR B2/EN B1 pour les attractions), amplitude 6 h–2 h, week-ends et fériés, 35 h, postes physiques, expérience non indispensable en hôtellerie, CAP ou 3 mois d'expérience en salle, entretiens à distance pour certains postes.

## FAQ (18 questions, toutes avec une Source)
- 10 questions d'origine (fonctionnement du portail, RGPD, statuts) → Source « Fictive – projet pédagogique ».
- Mises à jour avec les annonces : « Faut-il parler anglais ? » (niveaux par poste), « Comment se déroule l'entretien ? » (visio possible).
- 8 ajoutées : horaires, durée hebdo (35 h), durée d'un CDD saisonnier (4 à 8 mois, juillet-août), expérience/diplôme, postes physiques, entretien à distance, journées de recrutement / Casting Tour, logement et avantages.
- Garde-fous : salaire, logement et avantages → l'assistant renvoie vers l'équipe recrutement (Source « Règle du projet »).

## Données fictives chargées
- 3 offres ouvertes (voir ci-dessus).
- 3 recruteurs, 10 candidats (e-mails @example.com, téléphones 06 00 00 00 xx).
- 10 candidatures DLP-0001 à DLP-0010 couvrant les 5 statuts. Dossiers utiles pour la démo :
  - **DLP-0002** (Karim Haddad, karim.haddad@example.com) et **DLP-0005** (Inès Diallo) : « Entretien proposé » → peuvent réserver.
  - DLP-0003 et DLP-0008 : « Rendez-vous confirmé » (entretiens créés).
  - DLP-0009 : resté « Candidature envoyée » + ligne Journal « Erreur » → cas de panne à expliquer.
  - DLP-0001 / 0004 / 0007 : « Dossier reçu » → candidats pour « Inviter à un entretien » en direct.
- 10 créneaux du 9 au 11/12 (après la soutenance, donc encore libres le jour J) ; 2 réservés.
- 6 lignes de Journal.

## Vues (créées par Nadine le 30/11, vérifiées)
| Table | Vue | ID | Réglage |
|---|---|---|---|
| Offres | Offres ouvertes | `viwxoLMdSEbWxhwGm` | Statut offre = Ouverte — **à utiliser par W1** |
| Candidatures | Candidatures _ A traiter | `viw6QpD3cLXIeahJv` | Statut = Dossier reçu, tri date de candidature |
| Candidatures | Candidature _ Entretien à venir | `viw90RpLpYDedfSKW` | Statut = Rendez-vous confirmé |
| Candidatures | Candidature _ Suivi par statut | `viwnUMIkWdloKxsiP` | Kanban sur Statut |
| Créneaux | Créneaux _ créneaux Libres | `viwVJ0taECNAY9qjc` | Disponibilité = Libre |
| Créneaux | Créneaux _ calendrier | `viw6rMjac57P7Is7x` | Calendrier sur Début |

Retouches conseillées : cartes du Kanban → afficher N° dossier, Nom candidat, Intitulé offre ; trier « créneaux Libres » par Début.

## Limites connues
- Date de candidature = date de création de la ligne : les données de démo sont toutes datées du 30/11.
- Le N° dossier est séquentiel : la sécurité repose sur la vérification combinée numéro + e-mail par Make.
- Les candidatures de démo gardent leurs messages de motivation d'origine : à relire si l'un d'eux cite l'ancien intitulé (réceptionniste, équipier).
