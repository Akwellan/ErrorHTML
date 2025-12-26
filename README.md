# Pages d’erreur CloudPanel (502 / 503 / 504)

Design **premium cloud / neon / glassmorphism**, optimisé pour **CloudPanel** et serveurs Nginx.
Ce pack fournit des pages d’erreur modernes, lisibles et professionnelles, avec animations douces et logos personnalisés.

---

## ✨ Fonctionnalités

- Pages séparées **502 / 503 / 504**
- Design sombre premium (bleu / violet)
- Animations de flou dynamiques (non agressives)
- Logos bien visibles avec fond clair
- Responsive (desktop & mobile)
- Aucun framework requis (HTML + CSS pur)

---

## 📁 Arborescence

```
/errors/
│
├── 502.html
├── 503.html
├── 504.html
├── style.css
│
└── /img/
    ├── benclub.png
    └── sin2p.png
```

> Vous pouvez renommer les logos, pensez simplement à adapter les chemins dans les fichiers HTML.

---

## ⚙️ Installation CloudPanel

1. Copier le dossier `errors/` sur le serveur (exemple):
   ```
   /home/cloudpanel/htdocs/errors/
   ```

2. Dans CloudPanel :
   - Aller dans **Domains**
   - Sélectionner votre site
   - Section **Error Pages**
   - Associer :
     - 502 → `502.html`
     - 503 → `503.html`
     - 504 → `504.html`

3. Vérifier que les chemins relatifs fonctionnent :
   - `./style.css`
   - `./img/benclub.png`
   - `./img/sin2p.png`

---

## 🖼️ Personnalisation

### Logos
- Remplacer les fichiers dans `/img/`
- Ajuster la taille via :
```css
footer img {
  height: 58px;
}
```

### Couleurs
Les couleurs principales sont définies dans `:root` :
```css
--neon1: #00e5ff;
--neon2: #b100ff;
--neon3: #ff4fd8;
```

### Animation
Vitesse de l’animation de flou :
```css
animation: blurMove 6s ease-in-out infinite alternate;
```

- 4s → plus dynamique
- 6s → équilibre parfait
- 0s → animation désactivée

---

## ♿ Accessibilité

Pour respecter les préférences système (réduction des animations), vous pouvez ajouter :

```css
@media (prefers-reduced-motion: reduce) {
  .bgfx::after {
    animation: none;
  }
}
```

---

## 🔐 Sécurité

- Aucun JavaScript externe
- Aucune requête réseau
- Compatible CSP strict

---

## 📄 Licence

Libre d’utilisation pour projets personnels et professionnels.
Modification et redistribution autorisées.

---

**Design & intégration :**
Cloud-ready – propre – professionnel
