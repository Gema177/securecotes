# Configuration OpenAI pour Netlify

## 🔑 Configuration de la clé API

### Pour Netlify (Production) :
1. Allez dans Netlify Dashboard → Site Settings → Environment Variables
2. Ajoutez : `OPENAI_API_KEY` = `votre-vraie-cle-api`
3. Redéployez le site

### Pour le développement local :
1. Installez Netlify CLI : `npm install -g netlify-cli`
2. Connectez-vous : `netlify login`
3. Lancez le serveur local : `netlify dev`

## ⚠️ Important
- Ne jamais commiter la vraie clé API
- Utiliser les variables d'environnement
- GitHub bloque automatiquement les clés exposées

## 🚀 Déploiement
```bash
git add .
git commit -m "Configuration sécurisée"
git push
```
