# Atelier n8n · IEEE Student Branch EMSI Marrakech

Supports de l'atelier **« Build your first AI workflow with n8n »**, animé par **Abdellah Zahid** pour l'IEEE Student Branch EMSI Marrakech.

| Contenu | Thème | Fichier |
|---|---|---|
| **Présentation** | L'automatisation et n8n | [Presentation](https://ieee-sb-emsi-marrakech.github.io/N8N-Workshop/presentation/presentation.html) |
| **Workflow 1** | Démo en direct : note en étoiles + mur en direct | [1-rate-my-interest-live-wall.json](workflows/1-rate-my-interest-live-wall.json) |
| **Workflow 2** | Exercice : un coach d'étude IA | [2-ai-study-coach-pdf.json](workflows/2-ai-study-coach-pdf.json) |

> Pour la présentation, télécharge `presentation.html` et ouvre-le dans ton navigateur (les diapositives sont en anglais).

---

## Atelier · Créer son premier workflow IA

**Mercredi 16 décembre 2026 · EMSI Marrakech**

Une introduction à l'automatisation, sans prérequis en programmation, puis une démo en direct et un exercice où chacun construit son propre workflow.

### La présentation

- **L'automatisation** : « quand ceci arrive, fais cela »
- **n8n** : des blocs que l'on relie
- **Les pièces** : déclencheurs, logique et données, IA, applications
- **La démo en direct** et son fonctionnement
- **L'exercice** : le coach d'étude IA, en 8 étapes

### Workflow 1 · How ready are you for n8n?

On répond à un formulaire, l'IA donne une note en étoiles et la réponse s'affiche à l'écran.

- **Formulaire** : prénom, e-mail, année d'étude, intérêt pour n8n
- **IA** : note, commentaire et filtrage des réponses grossières
- **Google Sheets** : enregistrement de chaque réponse
- **Gmail** : e-mail de remerciement
- **Mur en direct** : page web avec les noms, réponses et notes

**Il faut :** un modèle IA (OpenAI pendant l'atelier), Google Sheets et Gmail.

### Workflow 2 · AI Study Coach

On indique ce qu'on veut apprendre et pour quand, et on reçoit un plan d'étude en PDF par e-mail. C'est la solution de l'exercice : essaie de le construire toi-même avant de l'ouvrir.

- **Formulaire** : nom, e-mail, âge, sujet, date limite, heures par semaine
- **IA** : plan d'étude personnalisé
- **Google Docs** puis **Google Drive** : document converti en PDF
- **Gmail** : envoi du PDF

**Il faut :** un modèle IA, Google Docs, Google Drive et Gmail (le même compte Google).

---

## Utiliser un workflow

1. Télécharge le fichier `.json`.
2. Dans n8n, crée un nouveau workflow.
3. Menu `...` en haut à droite → **Import from file**.
4. Connecte tes propres comptes (aucune clé n'est incluse), puis enregistre.
5. Teste, puis active (publie) le workflow pour obtenir le lien du formulaire.

**Workflow 1 seulement :** crée une feuille Google avec les colonnes `Time`, `Name`, `Email`, `Year`, `Interest`, `Stars`, `Comment`, `Show`, puis sélectionne-la dans **Append row in sheet** et **Get row(s) in sheet**. Le mur est à l'adresse `/webhook/n8n-live-wall` de ton n8n ; écris `no` dans `Show` pour masquer une réponse.

> Les formulaires et le mur sont publics pour toute personne qui a le lien, et chaque envoi consomme des crédits IA. Désactive le workflow quand tu ne l'utilises pas.

---

## Organisation du dépôt

```
.
├── README.md
├── presentation.html
└── workflows/
    ├── 1-rate-my-interest-live-wall.json
    └── 2-ai-study-coach-pdf.json
```

---

## Crédits

Contenu, présentation et workflows réalisés par **Abdellah Zahid**, IT & Website Manager de l'IEEE Student Branch EMSI Marrakech.

[LinkedIn](https://www.linkedin.com/in/abdellah-zahid)
