# Schéma d'architecture – Magic Talents (E17, 04/12/2026)

Version imprimable d'une page : `architecture.html` (ouvrir dans le navigateur) ou `architecture.pdf` (A4 paysage).
Ci-dessous, la même chose en schéma Mermaid (GitHub l'affiche directement).

```mermaid
flowchart LR
  subgraph SITE["1. Espace candidat – magic-talents.vercel.app (index.html)"]
    O[Offres]:::s
    F[Formulaire 3 étapes]:::s
    S[Mon suivi]:::s
    R[Réserver]:::s
    C[Chatbot]:::s
    CV[Ajouter mon CV]:::s
  end
  subgraph MAKE["2. Make – dossier « P5 – Magic Talents »"]
    W1["W1 Offres (8917069)"]
    W2["W2 Candidature (8927751)"]
    W3["W3 Suivi (8917216)"]
    W4["W4 Réservation (8940571)"]
    W5["W5 Chatbot (8959013) + IA Claude Haiku 4.5"]
    W6["W6 Complément (8952309)"]
    S5["S5 Statuts (8939862) – à la demande"]
    S6["S6 Purge RGPD (8928908) – 03 h 17, OFF"]
    R0["R0 Remise à zéro (8987348) – à la main"]
  end
  subgraph AT["3. Airtable – appCTd4S5kavBeZUu"]
    TO[(Offres)]
    TC[(Candidats)]
    TD[(Candidatures)]
    TCR[(Créneaux)]
    TE[(Entretiens)]
    TJ[(Journal)]
    TF[(FAQ)]
  end
  M["4. E-mails – Gmail 12778212 (@example.com → boîte de test)"]
  REC["Interface Airtable – Espace recruteur (boutons CV LU, INVITER, RETENU, NON RETENU)"]

  O --> W1 --> TO
  F --> W2 --> TC & TD & TJ
  S --> W3 --> TD & TCR & TE
  R --> W4 --> TE & TD & TJ
  C --> W5 --> TF & TO
  CV --> W6 --> TD & TJ
  REC -- "change le Statut" --> TD
  TD -- "Statut ≠ Dernier statut notifié" --> S5 --> TJ
  S6 --> TE & TD & TC & TJ
  R0 --> TD & TE & TC & TJ
  W2 & W4 & W6 & S5 --> M
  classDef s fill:#E6F9F7,stroke:#634198;
```

| Bloc | Rôle | Choix (phrase jury) |
|---|---|---|
| Site | Un seul fichier HTML sans dépendance, hébergé sur Vercel | Je peux expliquer chaque ligne ; aucune clé dans le code. |
| Webhooks W1-W6 | Un webhook par service | Une panne sur l'un ne bloque pas les autres. |
| S5 | E-mails après un clic recruteur, « Exécuter une fois » | Le clic est montré en direct, sans attendre ni payer des passages à vide. |
| S6 | Purge RGPD (12 mois, 8 jours), désactivée jusqu'après la soutenance | Personne de l'extérieur ne peut déclencher une suppression : pas de webhook. |
| R0 | Remise à zéro de la démo, à la main | Je répète autant que je veux et je repars toujours du même état, sans toucher aux dossiers protégés. |
| Airtable | Seule source de vérité, Journal de chaque étape | Le Journal prouve qu'une décision vient toujours d'un humain. |
