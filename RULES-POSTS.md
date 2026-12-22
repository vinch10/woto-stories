# Projet 2 : publications annonces Woto (fil Facebook et Instagram)

Séparé du projet 1 (stories : `RULES.md`, `state.json`, `README.md`). Ne jamais modifier les fichiers du projet 1 depuis ce projet.

Créneaux, heure de Bruxelles : 7h30, 12h15, 17h00, 19h30 et 21h30, tous les jours (5 par jour, décision de Vincent du 23 novembre 2026). Une publication Facebook et une publication Instagram par créneau. Programmation 48 h à l'avance : chaque passage remplit tous les créneaux vides d'aujourd'hui (pas encore passés), de demain et du surlendemain. Planning dans `POSTS.md` (aujourd'hui, demain, après-demain), suivi dans `state-posts.json`.

## Rotation des garages : règle absolue (Vincent, 12 décembre 2026)
Cette règle passe AVANT toutes les autres règles de choix (priorité aux voitures jamais montrées, nouveaux arrivages, boucle). Le 12 et le 13/12, 15 stories d'affilée sont parties chez Siyam Cars et Kia - La Louvière Motors n'était plus passé depuis le 4/12 : c'est exactement ce qui est interdit. Un garage favorisé, c'est tous les autres défavorisés.
- Jamais deux fois de suite le même garage. Jamais deux fois le même garage le même jour.
- On choisit d'abord le GARAGE, ensuite la voiture. Tour complet : tous les garages qui ont au moins une voiture au stock (scan) passent une fois, dans un ordre aléatoire, avant qu'un garage ne repasse. Le garage dont la dernière apparition est la plus ancienne passe en premier.
- Un garage n'est jamais sauté parce que toutes ses voitures ont déjà été montrées : il prend une voiture en boucle (dernière apparition la plus ancienne, pas vue depuis 7 jours). Si toutes ses voitures sont passées il y a moins de 7 jours, il prend celle dont l'apparition est la plus ancienne, plutôt que de rendre la place à un autre garage.
- Un garage avec beaucoup de stock (ex. Siyam Cars, 75 voitures) n'a pas plus de passages qu'un autre : un passage par tour, comme tout le monde.
- Les nouveaux garages passent en tête du tour en cours, une seule fois, puis rentrent dans la rotation normale. Les nouveaux arrivages d'un garage sont prioritaires DANS ce garage, pas sur la rotation.
- Seule exception : un garage sans logo utilisable ou sans aucune fiche valable est sauté, et le résumé le dit.
- Kia - La Louvière Motors (kia-la-louvire-motors) doit repasser au plus vite : premier créneau libre de chaque projet.
- Contrôle à chaque passage : relire la suite des garages programmés à venir. Tout créneau à venir qui viole cette règle (même garage que le créneau précédent ou suivant, ou deuxième fois dans la journée) est supprimé dans Meta et reprogrammé avec le bon garage. C'est, avec le doublon de voiture, la seule suppression autorisée. Ne jamais toucher un créneau déjà sorti.
- Le résumé de fin liste la suite des garages de la journée pour vérification.

## Choix de la voiture
- Scan complet : `python3 scripts/scan.py --out inventory.json`. Ne jamais choisir depuis la page d'accueil.
- Garages : `garages.json` est partagé avec le projet 1 (lecture). Tout vendeur du scan absent de `garages.json` est un nouveau garage : l'ajouter avec son logo recadré sur le nom dans `assets/logos/`, il passe en priorité.
- Garage : voir « Rotation des garages » ci-dessus (règle absolue).
- Une voiture présente dans `state-posts.json` OU dans `state.json` (stories) ne passe pas, sauf en boucle (voir Boucle sans fin).
- Réservation (règle de Vincent du 23 novembre 2026, après le doublon Renault Espace) : dès qu'une voiture est choisie, `git pull`, revérifier `state.json` et `state-posts.json`, puis ajouter l'entrée avec `"status": "reserve"` et pousser sur main AVANT de rendre les visuels. Si le push est refusé, `git pull --rebase` et revérifier. Les publications ont la priorité sur les stories : en cas de doublon, c'est la story qui change (la tâche stories s'en charge).
- Écarter : vendue ou indisponible, prix ou kilométrage absent, écart de kilométrage fiche/description sans explication, aucune photo correcte. Car-Pass dans la description : afficher ce chiffre.

## Même véhicule : comparer par identifiant (règle de Vincent du 23 novembre 2026)
- Une voiture = l'identifiant à la fin de l'URL de la fiche (ex. `9dfe015d-25c0-4077-b7c8-ff6c181996ce`). Comparer `state.json` et `state-posts.json` sur cet identifiant seulement : le début de l'URL varie (`www.woto.be` ou `app.woto.be`, `listings` ou `utilitaires`) et ne doit jamais faire croire à deux voitures différentes.
- Deux fiches différentes du même modèle (ex. deux Maserati Levante de garages différents) sont deux voitures différentes.

## Boucle sans fin (règle de Vincent du 23 novembre 2026)
- La diffusion ne s'arrête jamais. Priorité 1 : les voitures jamais montrées (ni dans `state.json`, ni dans `state-posts.json`), et parmi elles les nouveaux arrivages repérés au scan, en premier.
- Voiture jamais montrée en priorité, mais DANS le garage dont c'est le tour : la rotation des garages passe avant (règle du 12/12/2026, qui remplace celle du 3/12 qui sautait les garages sans voiture neuve).
- Quand il n'y a plus aucune voiture jamais montrée dans tout le stock, on recommence la boucle : une voiture déjà montrée redevient possible, en prenant celle dont la dernière apparition (story ou publication) est la plus ancienne. Elle doit toujours être au stock, au même prix ou au nouveau prix affiché sur la fiche.
- Même en boucle, une voiture ne repasse pas si elle est apparue (story ou publication) dans les 7 derniers jours, et jamais deux fois le même jour.
- Les nouveaux arrivages restent toujours prioritaires, même au milieu d'une boucle.
- Ne jamais laisser un créneau vide faute de voiture « neuve » : on passe à la boucle.

## Visuel
- `scripts/render_post.py`, gabarit B validé par Vincent le 6 novembre 2026. Deux fichiers par créneau : `--format fb` (1080 × 1080) et `--format ig` (1080 × 1350), dans `posts/AAAA-MM-JJ/woto-<voiture>-<7h30|12h15|17h|19h30|21h30>-<fb|ig>.jpg`.
- Logo de `assets/logos/` et sa bulle blanche. Première photo sans cadre ni bandeau, voiture entière : régler `--focus`, `--vfocus` et `--photo-h` (790 à 850 en ig) pour que toit, roues et pare-chocs ne soient jamais coupés. Regarder chaque JPEG avant publication. Jamais d'image générée par IA.

## Texte de la publication (nouveau format validé par Vincent le 7 décembre 2026)
Facebook :
```
<Marque Modèle complet>
💚 Disponible sur Woto

<année> · <km> km
<carburant> · <Boîte automatique|Boîte manuelle>
<prix>

✅ Chez <nom du garage, tagué si page vérifiée>
🟢 L'annonce complète et le contact du vendeur sur Woto : lien en commentaire

#Woto #VoitureOccasion #Belgique #<Marque> #<Modèle>
```
Exemple : « Kia Stonic 1.0 T-GDi DCT / 💚 Disponible sur Woto / 2020 · 42 590 km / Essence · Boîte automatique DCT / 15 490 € / ✅ Chez @Salaz Motors / 🟢 L'annonce complète et le contact du vendeur sur Woto : lien en commentaire / #Woto #VoitureOccasion #Belgique #Kia #Stonic ».
- Vouvoiement. Trois émojis verts seulement (💚 ✅ 🟢), jamais un émoji par ligne.
- Lignes facultatives, uniquement si l'info figure sur la fiche Woto (jamais inventée) : nombre de propriétaires, Car-Pass, puissance, 3 options principales maximum, ville du garage. Après la ligne du prix, sans émoji.
- Hashtags marque et modèle sans espace ni accent (#Kia #Stonic, #MercedesBenz #ClasseA).
- Instagram : même texte, « Chez @<compte Instagram du garage> » seulement si ce compte est confirmé (lien depuis son site ou sa page Facebook vérifiée), sinon le nom du garage en texte simple.
Pas de lien dans le texte : la page a épuisé son quota mensuel de liens dans les publications (Meta, compte sans Meta One, retour le 1er de chaque mois). Même « woto.be » écrit seul est détecté et bloque la programmation. Les liens Woto vont donc dans le premier commentaire, où ils restent cliquables (vérifié le 6 novembre 2026).

### Tag et like du garage (règle de Vincent du 7 décembre 2026, remplace l'ancienne règle « jamais de tag »)
- But : le pro est notifié à chaque publication et voit que ça bouge pour lui.
- Taguer la page Facebook du garage dans la ligne « Chez … » : taper @ puis le nom, et ne choisir la suggestion que si c'est bien la page du garage (même nom, même ville ou adresse, logo identique à `assets/logos/`). Noter la page dans `garages.json` (champ `fb_page`).
- Page introuvable ou incertaine : pas de tag (Échap, nom en texte simple), et le signaler dans le résumé. Ne jamais taguer une mauvaise page.
- Page confirmée : la page Woto aime (ou suit) la page du garage, une seule fois, noté dans `garages.json` (`fb_like`: true).
- Après programmation, rouvrir la publication Facebook avec « Modifier la publication » et vérifier le texte et le tag.
- Le premier commentaire, lui, ne tague jamais de page. Tous les liens écrits mènent à woto.be.
Ne jamais citer AutoScout24 ni un autre site d'annonces.

## Programmation (Meta Business Suite, Claude in Chrome)
Compositeur : `https://business.facebook.com/latest/composer/?asset_id=1202971056232237&business_id=1632957036893573`
1. Deux publications séparées par créneau : une avec « Publier dans » = Woto seul (visuel fb), une avec woto_app seul (visuel ig).
2. Visuel : copier le JPEG dans `/mnt/user-data/outputs/` et le passer directement à `file_upload` depuis ce chemin (vérifié le 12 novembre 2026). Plus besoin du dossier Mac `Woto Stories` : c'est lui qui a bloqué le créneau du 12/11 7h30. Astuce `HTMLInputElement.prototype.click` : surcharger pour garder le champ dans `window.__fi`, cliquer « Ajouter une photo/vidéo », rattacher le champ à `document.body`, le trouver avec `find`.
3. Facebook : désactiver « Partager dans la story Facebook » et confirmer « Ne pas partager cette publication ».
4. « Définir la date et l'heure » : heures, minutes, puis date. Vérifier par capture date et heure, puis « Programmer ». Fenêtre boost : « Peut-être plus tard ». Ne jamais cliquer « Publier » pour un créneau futur, ne jamais booster.
5. Vérifier dans l'agenda que chaque créneau a ses deux publications (icônes Facebook et Instagram).
6. Attention (constaté le 22/12/2026) : l'onglet Programmé n'affiche que les 20 publications les plus lointaines (aujourd'hui disparaît du bas de la liste quand demain et le surlendemain sont pleins). Avant de conclure qu'un créneau est vide, chercher la voiture dans « Rechercher par ID ou légende ». Le 22/12 à 18h40, ce piège a fait reprogrammer en double la GLC (19h30) et la Golf (21h30) ; doublons supprimés aussitôt, originaux gardés.

## Jamais de créneau vide (règle de Vincent du 12 novembre 2026)
- Chaque passage de programmation remplit tous les créneaux vides d'aujourd'hui (pas encore passés), de demain et du surlendemain, pas seulement le surlendemain.
- Créneau du jour manqué (visuel prêt mais rien dans Meta) : la tâche du premier commentaire le publie tout de suite (« Publier », Woto seul puis woto_app seul, story Facebook désactivée, « Peut-être plus tard » au boost), puis poste le commentaire. Si aucun visuel n'est prêt, elle prévient Vincent.
- Ne jamais laisser à Vincent une action « à faire à la main ».

## Premier commentaire (posté à la sortie, tâches de 7h35, puis 12h35, 17h35, 19h35 et 21h35)
Meta Business Suite ne programme pas de commentaire : il est posté par une tâche planifiée, sur la publication sortie, depuis Statistiques de la publication (Contenu > Publications et reels).
- Facebook, créneau de 7h30 seulement : `@followers` (choisir la suggestion « @followers » dans la liste) puis :
  `La <modèle>, c'est une entrée en matière. Voir l'annonce sur Woto : https://www.woto.be/<chemin de la fiche> — Tout le stock de <garage> : https://www.woto.be/professional/<slug>`
- Facebook, autres créneaux (12h15, 17h, 19h30, 21h30) : même texte sans `@followers`.
- Liens toujours sur `https://www.woto.be/...` (chemin de la fiche = URL du scan sans `https://app.woto.be/`). Échap après le nom du garage pour éviter un tag de page.
- Instagram : `La <modèle>, c'est une entrée en matière. L'annonce et tout le stock de <garage> sont sur Woto.` (sans @followers, liens non cliquables sur Instagram).
- Accord : « La » ou « Le » selon le modèle (la Porsche, la Maserati, le Kia Sportage...).
- Ne poster un commentaire qu'une fois par publication : vérifier qu'il n'existe pas déjà. Vérifier après envoi que les liens sont bleus (cliquables).

- Rattrapage (règle de Vincent du 15 novembre 2026, « comme tous les jours, ne change jamais ») : chaque passage (tâches de commentaire et programmation) vérifie aussi les créneaux d'aujourd'hui et d'hier déjà sortis dont l'entrée de state-posts.json n'a pas `"comment": "ok"`, et poste leur commentaire de la même façon (avec `@followers` pour un créneau de 7h30), jusqu'au bout, sans demander. Vu le 15/11 : Mac éteint à 7h35, commentaire de la Panda posté à 10h30 en rattrapage.

Si le Mac, Chrome ou Meta ne répond pas : ne rien contourner, prévenir Vincent ; le passage suivant rattrape.
