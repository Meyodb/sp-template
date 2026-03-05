# Guide : Boutique Shopify type iD Gaming (dropshipping)

Ce guide vous permet de reproduire la structure et l’expérience du site [iD Gaming](https://www.idgaming.co.uk/) sur votre boutique Shopify.

---

## 1. Thème Shopify à utiliser

### Option A – Gratuit (recommandé pour démarrer)
- **Thème Dawn** (Shopify 2.0)  
  - Thème officiel, rapide, bien documenté.  
  - Personnalisable via l’éditeur de thème + sections.  
  - Idéal pour ajouter une barre d’annonce, un mega menu, grilles produits, etc.

### Option B – Payant (style gaming)
- **GameWar** (ThemeForest) – thème gaming responsive Shopify 2.0.  
- Ou tout thème « custom / print-on-demand » avec bon support des variantes et des options.

**Conseil :** Partir sur **Dawn**, puis ajouter les sections et apps ci-dessous pour coller au modèle iD Gaming.

---

## 2. Structure de pages à reproduire

| Élément iD Gaming | À faire dans Shopify |
|------------------|----------------------|
| Bandeau « Free shipping » défilant | Section **Announcement bar** (Dawn) ou section custom |
| Menu avec catégories (Passion, Culture, etc.) | **Mega menu** (app ou code custom dans le header) |
| Bloc « Design Your Own » + tailles (Lite, Precision, Guardian…) | Page dédiée + **app configurateur** (voir § 4) |
| « See our hot picks » (produits vedettes) | Section **Featured collection** |
| « Shop by trending categories » (icônes/liens) | Section **Collection list** ou **Image with text** |
| Collection « Monochrome » avec grille produits | **Collection** + section **Collection grid** |
| Bloc « Love at first glide » (4 avantages) | Section **Multi-column** ou **Icon with text** |
| Pied de page (Bulk, Brand, Support, réseaux) | **Footer** du thème + menus |

Les fichiers dans le dossier `theme-sections` de ce projet peuvent être importés ou recopiés dans votre thème Dawn pour approcher cette structure.

---

## 3. Barre d’annonce (type « Free shipping »)

Dans l’éditeur de thème Dawn :
- **Theme settings → Announcement bar** : activer, texte du type « Free shipping on orders over €50 ».
- Pour un bandeau défilant : utiliser une section custom (voir `theme-sections/announcement-bar-scroll.liquid`) ou une app « Announcement bar ».

---

## 4. « Design Your Own » (configurateur)

iD Gaming repose sur un **configurateur de tapis personnalisés** (tailles, visuel, options).

À faire :
1. **Créer une page** « Design Your Own » (ou « Créez le vôtre »).
2. **Installer une app configurateur** sur Shopify, par exemple :
   - **Customily** – design your own, très utilisé pour tapis et goodies.
   - **Qstomizer** – à partir de ~9,99 €/mois, templates et options multiples.
   - **Zepto Product Personalizer** – personnalisation produit.
   - **Printful / Printify** – si vous êtes en print-on-demand, ils proposent des outils de personnalisation.

3. Sur la page d’accueil, ajouter une **section** avec :
   - Titre : « Our Pads, Your iDeas » (ou équivalent).
   - Liens ou boutons vers les tailles (Lite, Precision, Guardian, Colossus, etc.) qui mènent vers le configurateur ou des produits avec variantes.

---

## 5. Mega menu (catégories type iD Gaming)

iD Gaming a un menu avec sous-menus (Passion, Culture, Nature, etc.).

- **Sans app** : modifier le fichier `header.liquid` de Dawn et ajouter un mega menu en Liquid/CSS (voir [eCommerce Thesis](https://www.ecommercethesis.com/how-to-add-a-mega-menu-with-images-in-shopify-dawn-theme), [Made4Uo](https://made4uo.com/blogs/journey-to-awesome-shopify-website/mega-menu-in-dawn-theme)).
- **Avec app** : Mega Menu (Hulk, Pagefly, etc.), puis structurer vos collections (Anime, Gaming, TV & Film, etc.) comme dans le menu.

---

## 6. Produits et collections

- **Hot picks** : une collection « Best selling » ou « Featured » en section **Featured collection** sur la home.
- **Trending categories** : une **Collection list** avec les collections (Asian, Landscape, Anime, Pattern, TV & Film, Cars, Gaming, Monochrome).
- **Monochrome (ou autre)** : une page collection avec grille standard Dawn.

Organisez vos produits en **collections** et **tags** pour filtrer par thème (anime, gaming, nature, etc.).

---

## 7. Preuve sociale et confiance

- **« 5,000+ 5-star reviews »** : app **Judge.me**, **Loox** ou **Reviews** Shopify.
- **« Trusted in 60+ countries »** : bloc texte ou icônes dans une section « Icon with text » ou « Multi-column ».
- **Livraison / douanes** : texte type « TAXES & DUTIES Included », « Low EU shipping » dans le footer ou une section dédiée.

---

## 8. Dropshipping / print-on-demand

Pour du dropshipping de tapis personnalisés comme iD Gaming :

- **Printful**, **Printify**, **Gelato** : intégrations Shopify, tapis personnalisables, livraison depuis leurs entrepôts.
- Créer des **produits** avec variantes (taille, modèle) et connecter l’app configurateur pour l’upload d’image / texte.

---

## 9. Checklist rapide

- [ ] Thème Dawn (ou thème gaming) installé
- [ ] Barre d’annonce « Free shipping » activée
- [ ] Mega menu (custom ou app) avec vos catégories
- [ ] Page « Design Your Own » + app configurateur
- [ ] Section « Hot picks » (featured collection)
- [ ] Section « Shop by categories » (collection list)
- [ ] Bloc 4 avantages (reviews, green, shipping, support)
- [ ] App d’avis (Judge.me / Loox)
- [ ] Print-on-demand (Printful/Printify) si besoin
- [ ] Domaine et devise (€/£) configurés

---

## 10. Fichiers fournis dans ce projet

- `theme-sections/` – exemples de sections Liquid/JSON pour Dawn.
- `theme-sections/README.md` – comment les ajouter à votre thème.

Vous pouvez dupliquer Dawn dans **Boutique en ligne → Thèmes → Ajouter un thème**, puis **Modifier le code** et coller/adapter les sections.
