# 🚀 Email Sender pour Replit

Application simple pour envoyer des emails en masse via SparkPost, optimisée pour Replit.

## 🔒 **Sécurité**
- **Aucune clé API** dans le code source
- Configuration via variables d'environnement Replit
- Clés sensibles stockées de manière sécurisée

## 📁 Structure du projet

```
email-sender-replit/
├── main.py              # Serveur Flask principal
├── template.html        # Template HTML des emails
├── recipients.txt       # Liste des destinataires
├── requirements.txt     # Dépendances Python
├── templates/          # Interface web
│   └── index.html     # Page d'accueil
└── README.md          # Ce fichier
```

## 🎯 Déploiement sur Replit

### Étape 1 : Créer un nouveau Repl
1. Allez sur https://replit.com
2. Cliquez sur "Create Repl"
3. Choisissez "Python" comme langage
4. Donnez un nom à votre projet

### Étape 2 : Copier les fichiers
Copiez tous les fichiers de ce dossier dans votre Repl :
- `main.py`
- `template.html`
- `recipients.txt`
- `requirements.txt`
- `templates/index.html`

### Étape 3 : Configurer la clé API (OBLIGATOIRE)
1. Dans votre Repl, allez dans "Tools" → "Secrets"
2. Ajoutez une nouvelle variable :
   - **Key** : `SPARKPOST_API_KEY`
   - **Value** : Votre clé API SparkPost (ex: `votre_clé_sparkpost_ici`)

### Étape 4 : Lancer l'application
1. Cliquez sur "Run" dans Replit
2. L'application sera accessible via l'URL fournie

## ⚙️ Configuration

### Modifier les destinataires
Éditez `recipients.txt` - un email par ligne :
```
email1@domaine.com
email2@domaine.com
email3@domaine.com
```

### Modifier le template
Éditez `template.html` pour changer le design de vos emails.

### Changer la clé API
1. Obtenez votre clé sur https://sparkpost.com
2. Modifiez la valeur dans Replit → Tools → Secrets

## 🔧 Fonctionnalités

- ✅ Envoi en masse à tous les destinataires
- ✅ Template HTML personnalisable
- ✅ Nom d'affichage optionnel
- ✅ Interface web simple
- ✅ Logs détaillés dans la console
- ✅ Gestion des erreurs
- ✅ Sécurité renforcée (clés API externes)

## 🚨 Important

- **OBLIGATOIRE** : Configurez `SPARKPOST_API_KEY` dans Replit → Tools → Secrets
- Utilisez un email vérifié comme `sandbox@sparkpostbox.com` pour les tests
- Ou vérifiez votre domaine sur https://sparkpost.com/domains
- L'application ne fonctionnera PAS sans la clé API configurée

## 📞 Support

En cas de problème :
1. Vérifiez que tous les fichiers sont copiés
2. **Vérifiez que la clé API est configurée dans Secrets**
3. Consultez les logs dans la console Replit 