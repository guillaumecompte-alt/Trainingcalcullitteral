# Entraînement au calcul littéral

Application web d'entraînement pour le collège, pensée pour le téléphone :

- **Exercice 1** : écrire plus simplement (avec la touche « Rien » quand on ne peut pas réduire)
- **Exercice 2** : développer
- **Exercice 3** : factoriser

Chaque session compte 8 questions tirées au hasard (niveaux 1, 2, 3 et Contrôle). Un pavé de saisie dédié (x, y, x², y², ×, parenthèses…) remplace le clavier du téléphone, et la note sur 20 s'affiche à la fin.

Tout le code tient dans `public/index.html` (HTML, CSS et JavaScript, sans dépendance).

## Déploiement (Cloudflare Workers, fichiers statiques)

```bash
npx wrangler deploy
```

Adresse : https://calcul.outilotheque.fr (domaine personnalisé déclaré dans `wrangler.jsonc`).

Ou bien connecter ce dépôt dans le tableau de bord Cloudflare (Workers & Pages → Créer → Importer un dépôt Git) : chaque push sur `main` redéploie l'appli.
