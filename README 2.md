
# CASA BESPORTS — Site Web (V3 prêt à déployer)

## Déploiement rapide

### Option A — Netlify (recommandé)
1. Crée un compte sur Netlify.
2. **Drag & drop** le dossier ou le ZIP dans *Add new site → Deploy manually*.
3. (Option domaine) Ajoute ton domaine (ex. `casabesports.fr`) → suivez l'assistant DNS.
4. Les formulaires (`contact`, `devis`) sont déjà compatibles Netlify Forms.

### Option B — GitHub Pages
1. Crée un repo `casa-besports-site` et envoie tous les fichiers à la racine.
2. *Settings → Pages*: **Deploy from branch** (`main`), **root**.
3. L'URL sera `https://<ton-user>.github.io/casa-besports-site/`.

### Option C — Hébergeur (OVH/Hostinger)
1. Envoie les fichiers via FTP dans `www` ou `public_html`.
2. Assure-toi que `index.html` est bien à la racine.

## Configuration
- **Instagram** : intégré via `iframe` responsive vers `@casa_besports`.
- **Devis** : calcule base + caméras + heures + km + options, TVA 20%.
- **Boutique** : panier front-end (paiements à brancher plus tard).
- **SEO** : `sitemap.xml`, `robots.txt`, metas OG, manifest PWA.
- **Performance** : service worker simple (cache offline de base).

## Personnalisation
- Modifie les contenus (textes, images) dans `index.html`, `shop.html`, `devis.html` et `assets/`.
- Pour YouTube/Vimeo, remplace l'URL de l'iframe dans la section "Vidéos".
- Pour Stripe/PayPal, ajoute le script dans `shop.html` et le flux de paiement côté Stripe Checkout.

Bon déploiement !


## Paiement en ligne (Stripe Payment Links)
1. Créez un compte Stripe et des **Payment Links** pour chaque produit/service.
2. Ouvrez `config/stripe.json` et remplacez les URLs de `payment_links` (tee-shirt, mug, prestation résumé...).
3. Déployez : les boutons **Payer** redirigeront vers vos pages Stripe sécurisées.


## V5 — Ajouts
- **Presse** : page dédiée avec embeds & logos partenaires.
- **Brief Projet** : formulaire Netlify + upload fichiers, page **merci**.
- **Boutique** : + Hoodie & Casquette (Stripe links prêts dans `config/stripe.json`).
- **Facture pro forma** depuis **Devis** (impression PDF côté navigateur).



## V7 — Personnalisation CASA
- Storytelling **À propos** mis à jour (lion, or/noir, Voyageur de Feu).
- **Devis** avec remises (clubs abonnés, volume, engagement annuel).
- **Sponsors** : page dédiée + CTA partenariat.
- **Galerie** : page pour embeds YouTube/Vimeo + vidéos locales.
- Thème or/noir peaufiné (overlay hero, accents).
