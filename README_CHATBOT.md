# 🤖 Assistant Real Viz - Configuration OpenAI

## ✨ Nouvelles Fonctionnalités

### 🧠 **Intelligence Artificielle Intégrée**
- **OpenAI GPT-3.5-turbo** pour des réponses intelligentes
- **Mode hybride** : IA + réponses locales de secours
- **Réponses concises** (2-3 phrases maximum)
- **Contexte spécialisé** selon le profil utilisateur

### 🎯 **Profils Intelligents**
- **Jury** : Évaluation, rigueur scientifique, impact social
- **Experts** : Méthodologie DGPS, NDVI, NDWI, RMSE
- **Collectivités** : PLU, financement, gouvernance
- **Populations** : Protection, alertes, solutions pratiques
- **Général** : SAP, simulation, cartes prédictives

## 🔧 Configuration

### 1. **Mode Local (Par défaut)**
- Fonctionne immédiatement sans configuration
- Réponses prédéfinies optimisées
- Pas de coût API

### 2. **Mode OpenAI (Optionnel)**
1. Cliquez sur le bouton **🔧 API** dans le chat
2. Entrez votre clé API OpenAI
3. Le chatbot utilisera l'IA pour des réponses personnalisées

### 3. **Obtenir une clé API OpenAI**
- Visitez [platform.openai.com](https://platform.openai.com)
- Créez un compte et ajoutez des crédits
- Générez une clé API dans la section "API Keys"

## 💡 **Avantages du Mode Hybride**

### ✅ **Fiabilité**
- Fallback automatique vers réponses locales
- Pas de panne si l'API est indisponible
- Gestion d'erreurs intelligente

### ✅ **Économie**
- Mode local gratuit
- OpenAI uniquement si configuré
- Réponses courtes = coûts réduits

### ✅ **Performance**
- Réponses rapides (mode local)
- IA pour questions complexes
- Mémoire contextuelle (4 derniers échanges)

## 🎮 **Utilisation**

1. **Sélectionnez un profil** selon votre rôle
2. **Posez votre question** (ex: "Comment fonctionne le SAP ?")
3. **Le chatbot** répond selon le contexte
4. **Exportez** la conversation si besoin

## 🔒 **Sécurité**
- Clé API stockée localement (localStorage)
- Pas de transmission vers serveurs tiers
- Mode local sécurisé par défaut

## 📊 **Optimisations**
- **max_tokens: 150** (réponses courtes)
- **temperature: 0.7** (équilibre créativité/précision)
- **Mémoire limitée** (3 tours par profil)
- **Fallback intelligent** en cas d'erreur

---
*Assistant Real Viz - Solution Express • MOUTSOU Jaurès*
