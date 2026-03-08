# مُنظِّمي — Mon Organiseur · Stage Tesca

Application web de planification quotidienne, conçue pour un stage en Santé & Sécurité au Travail (SST) pendant le Ramadan.

## ✨ Fonctionnalités

- 📅 **Planning heure par heure** — généré automatiquement selon le jour (semaine / week-end)
- 🌙 **Ramadan** — bannière jeûne, horaires Fajr / Dhohr / Maghreb
- 💤 **Suivi du sommeil** — heures dormies, qualité, histogramme semaine
- ⭐ **Système XP & Niveaux** — chaque tâche cochée rapporte des points
- 🏅 **Badges** — 12 accomplissements à débloquer
- 🕌 **Suivi des prières** — 5 prières + 2 prières de nuit (+15 XP chacune)
- 🏢 **Suivi de stage Tesca SST** — modules de formation, réalisations, rapports
- 📊 **Vue semaine** — historique XP par jour
- 📝 **Notes** — sauvegardées localement
- ⚙️ **Réglages** — douche, sport, skin care, hair care, ménage…

## 🚀 Utilisation

### Option 1 — GitHub Pages (recommandé)

1. Fork ce dépôt
2. Va dans **Settings → Pages**
3. Source : `main` branch, dossier `/root`
4. Ton app sera accessible sur `https://ton-username.github.io/munazzimi`

### Option 2 — Local

Clone le dépôt et ouvre `index.html` directement dans ton navigateur :

```bash
git clone https://github.com/TON_USERNAME/munazzimi.git
cd munazzimi
open index.html   # macOS
# ou double-clique sur index.html sous Windows
```

## 📁 Structure

```
munazzimi/
├── index.html      # Application complète (HTML + CSS + JS en un seul fichier)
└── README.md       # Ce fichier
```

## 💾 Données

Les données sont sauvegardées dans le **localStorage** du navigateur (sur l'appareil). Elles persistent entre les sessions sur le même appareil et navigateur.

## 🛠 Technologies

- HTML5 / CSS3 / JavaScript vanilla
- Aucune dépendance externe (sauf Google Fonts)
- Fonctionne hors-ligne

## 📱 Compatible

- Chrome, Firefox, Safari, Edge
- Mobile et desktop

---

*Fait avec ❤️ pendant le Ramadan — Stage SST Tesca*
