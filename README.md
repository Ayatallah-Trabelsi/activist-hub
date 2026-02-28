# Activist Hub 🌍

Une plateforme tunisienne qui connecte les jeunes bénévoles aux associations et ONG grâce à un matching intelligent basé sur l'IA.

## 🚀 Fonctionnalités

- **Matching IA** : Recommandations personnalisées de missions basées sur vos compétences et centres d'intérêt
- **Assistant IA** : Chatbot intelligent pour vous guider dans votre engagement citoyen
- **Dashboard interactif** : Découvrez et rejoignez des missions partout en Tunisie
- **Score d'impact** : Suivez votre contribution à la société

## 📋 Prérequis

Pour utiliser les fonctionnalités IA, vous aurez besoin d'une clé API Groq :

1. Créez un compte gratuit sur [Groq Console](https://console.groq.com)
2. Générez une clé API
3. La première fois que vous accédez au chatbot, entrez votre clé lorsque demandé
4. Votre clé sera stockée localement dans votre navigateur (localStorage)

**Note de sécurité** : Ne commitez jamais votre clé API dans le code. Elle est stockée localement et jamais partagée.

## 🛠️ Installation

1. Clonez le dépôt :

```bash
git clone https://github.com/Ayatallah-Trabelsi/activist-hub.git
cd activist-hub
```

2. Ouvrez `index.html` dans votre navigateur, ou utilisez un serveur local :

```bash
# Avec Python
python -m http.server 8000

# Avec Node.js
npx serve
```

3. Accédez à l'application sur `http://localhost:8000`

## 📁 Structure du projet

```
activist-hub/
├── index.html       # Page d'accueil et onboarding
├── dashboard.html   # Dashboard principal avec les missions
├── chatbot.html     # Assistant IA conversationnel
├── .gitignore       # Fichiers à ignorer par Git
└── README.md        # Ce fichier
```

## 🔐 Sécurité

- **Clés API** : Les clés sont stockées dans le localStorage du navigateur et ne sont jamais envoyées au dépôt
- **Données utilisateur** : Les données de profil sont stockées dans sessionStorage
- **Push Protection** : GitHub bloquera automatiquement tout commit contenant des secrets

## 🌐 Déploiement

Le projet peut être déployé sur n'importe quelle plateforme d'hébergement statique :

- **Vercel** : `vercel deploy`
- **Netlify** : Glissez-déposez le dossier
- **GitHub Pages** : Activez dans les paramètres du dépôt

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à :

1. Forker le projet
2. Créer une branche (`git checkout -b feature/nouvelle-fonctionnalite`)
3. Commiter vos changements (`git commit -m 'Ajout d'une nouvelle fonctionnalité'`)
4. Pusher vers la branche (`git push origin feature/nouvelle-fonctionnalite`)
5. Ouvrir une Pull Request

## 📝 License

Ce projet est sous licence MIT.

## 📧 Contact

Pour toute question ou suggestion :

- GitHub : [@Ayatallah-Trabelsi](https://github.com/Ayatallah-Trabelsi)

---

**Fait avec ❤️ pour la jeunesse tunisienne**
