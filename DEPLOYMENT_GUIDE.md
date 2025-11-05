# 🚀 Guide de Déploiement Replit - Étape par Étape

## 🔒 **Sécurité Renforcée**
- **Aucune clé API** dans le code source
- Configuration obligatoire via variables d'environnement Replit
- Clés sensibles stockées de manière sécurisée

## 📋 Prérequis

- Compte Replit (gratuit)
- Clé API SparkPost (obligatoire)
- Navigateur web

## 🎯 Déploiement Complet

### **Étape 1 : Créer le Repl**

1. **Allez sur https://replit.com**
2. **Connectez-vous** ou créez un compte
3. **Cliquez "Create Repl"**
4. **Choisissez :**
   - **Template** : "Python"
   - **Title** : "email-sender" (ou votre nom)
   - **Description** : "Application d'envoi d'emails"

### **Étape 2 : Nettoyer le Repl**

1. **Supprimez** `main.py` (fichier par défaut)
2. **Supprimez** `README.md` (optionnel)

### **Étape 3 : Créer les fichiers**

**📁 `main.py`** - Copiez le contenu du fichier fourni

**📁 `template.html`** - Copiez le contenu du fichier fourni

**📁 `recipients.txt`** - Copiez le contenu du fichier fourni

**📁 `requirements.txt`** - Copiez le contenu du fichier fourni

**📁 Créez le dossier `templates`**
- Cliquez sur l'icône "New Folder"
- Nommez-le `templates`

**📁 `templates/index.html`** - Copiez le contenu du fichier fourni

### **Étape 4 : Configurer la clé API (OBLIGATOIRE)**

⚠️ **ATTENTION : Cette étape est OBLIGATOIRE !**

1. **Dans votre Repl, cliquez sur "Tools"**
2. **Sélectionnez "Secrets"**
3. **Cliquez "New Secret"**
4. **Remplissez exactement :**
   - **Key** : `SPARKPOST_API_KEY`
   - **Value** : Votre clé API SparkPost (ex: `votre_clé_sparkpost_ici`)

**❌ SANS cette configuration, l'application ne fonctionnera PAS !**

### **Étape 5 : Lancer l'application**

1. **Cliquez sur "Run"** (bouton vert)
2. **Attendez** que l'application démarre
3. **Cliquez sur l'URL** qui apparaît (ex: `https://email-sender.votre-username.repl.co`)

## ✅ Vérification

### **✅ Fichiers présents :**
- [ ] `main.py`
- [ ] `template.html`
- [ ] `recipients.txt`
- [ ] `requirements.txt`
- [ ] `templates/index.html`

### **✅ Configuration OBLIGATOIRE :**
- [ ] **Clé API dans Secrets** : `SPARKPOST_API_KEY`
- [ ] Application démarre sans erreur
- [ ] Interface web accessible

### **✅ Test :**
- [ ] Formulaire s'affiche
- [ ] Envoi d'emails fonctionne
- [ ] Logs apparaissent dans la console

## 🔧 Personnalisation

### **Modifier les destinataires :**
1. Ouvrez `recipients.txt`
2. Remplacez les emails par les vôtres
3. Un email par ligne

### **Modifier le template :**
1. Ouvrez `template.html`
2. Modifiez le HTML/CSS
3. Sauvegardez

### **Changer la clé API :**
1. Allez dans Tools → Secrets
2. Modifiez la valeur de `SPARKPOST_API_KEY`

## 🚨 Dépannage

### **❌ Erreur "Module not found"**
- Vérifiez que `requirements.txt` est présent
- Replit installe automatiquement les dépendances

### **❌ Erreur "API key missing"**
- **OBLIGATOIRE** : Vérifiez que la clé est dans Secrets
- Vérifiez le nom exact : `SPARKPOST_API_KEY`
- L'application ne fonctionne PAS sans cette configuration

### **❌ Erreur "Domain not verified"**
- Utilisez `sandbox@sparkpostbox.com` pour les tests
- Ou vérifiez votre domaine sur SparkPost

### **❌ Application ne démarre pas**
- Vérifiez que tous les fichiers sont copiés
- **Vérifiez que la clé API est configurée dans Secrets**
- Regardez les logs dans la console

## 🔑 **Obtention de la clé API SparkPost**

1. **Allez sur https://sparkpost.com**
2. **Créez un compte** ou connectez-vous
3. **Générez une clé API** dans votre dashboard
4. **Copiez la clé** (commence par `re_...`)
5. **Collez-la** dans Replit → Tools → Secrets

## 🎉 Félicitations !

Votre application est maintenant déployée sur Replit et accessible depuis n'importe où !

**URL de votre application :** `https://votre-repl-name.votre-username.repl.co`

**🔒 Sécurité garantie :** Votre clé API est stockée de manière sécurisée dans Replit ! 