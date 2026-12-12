# Stories annonces Woto : règles

Créneaux, heure de Bruxelles : 7h30, 9h00, 10h30, 12h00, 13h30, 15h00, 16h30, 18h00, 19h30 et 21h00, tous les jours (10 par jour, décision de Vincent du 23 novembre 2026). Une story par créneau, sur Facebook et Instagram.
Transition : le 24 novembre 2026, les stories déjà programmées à 16h00 et 20h00 comptent pour les créneaux 16h30 et 21h00 (ne pas les déplacer).

Les 10 stories du lendemain sont préparées et programmées chaque jour (deux passages, 8h12 et 14h12 : le second finit ce que le premier n'a pas eu le temps de faire), et affichées dans `README.md` : Vincent voit toujours aujourd'hui et demain, et peut intervenir. Un visuel retiré par Vincent n'est pas reprogrammé.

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
- Avant chaque choix, scanner tout le stock avec `python3 scripts/scan.py` : il lit le sitemap des annonces et des garages, donc toutes les fiches, pas seulement la page d'accueil. Si le nombre de fiches lues diffère du sitemap, le signaler. Ne jamais choisir à partir de la page d'accueil.
- Comparer les vendeurs du scan à `garages.json` : tout vendeur absent est un nouveau garage.
- Garage : voir « Rotation des garages » ci-dessus (règle absolue).
- Garage nouveau repéré sur le site : l'ajouter à `garages.json`, il passe en priorité.
- Voiture au hasard dans le stock du garage. Une voiture déjà montrée ne repasse qu'en boucle (voir Boucle sans fin). Avant de programmer, vérifier l'URL de la fiche dans `state.json`, dans `state-posts.json` (publications fil, y compris les visuels prêts mais pas encore programmés) et dans le calendrier Meta. Une voiture déjà prise par le projet posts ne passe pas en story.
- Priorité aux publications (règle de Vincent du 23 novembre 2026, après le doublon Renault Espace) : en cas de doublon avec `state-posts.json`, c'est la story qui change. À chaque passage, comparer les stories programmées à venir (`state.json`) avec `state-posts.json` : une story en doublon est supprimée dans Meta et son créneau reprogrammé avec une autre voiture. Suppressions autorisées dans Meta : ce doublon et une violation de la rotation des garages.
- Réservation : dès qu'une voiture est choisie, `git pull`, revérifier `state.json` et `state-posts.json`, ajouter l'entrée avec `"status": "reserve"` et pousser sur main AVANT de rendre le visuel. Si le push est refusé, `git pull --rebase` et revérifier.
- Un garage qui n'a plus que des voitures déjà montrées n'est PAS sauté : il passe en boucle à son tour (voir Rotation des garages). Jamais de créneau vide.
- Écarter une fiche si : voiture vendue ou fiche indisponible, prix ou kilométrage absent, écart de kilométrage sans explication, aucune photo correcte.
- Kilométrage : si la description donne un chiffre certifié Car-Pass, afficher ce chiffre, même s'il diffère du champ arrondi de la fiche. Sinon, afficher le champ.

## Même véhicule : comparer par identifiant (règle de Vincent du 23 novembre 2026)
- Une voiture = l'identifiant à la fin de l'URL de la fiche (ex. `9dfe015d-25c0-4077-b7c8-ff6c181996ce`). Comparer `state.json` et `state-posts.json` sur cet identifiant seulement : le début de l'URL varie (`www.woto.be` ou `app.woto.be`, `listings` ou `utilitaires`) et ne doit jamais faire croire à deux voitures différentes.
- Deux fiches différentes du même modèle (ex. deux Maserati Levante de garages différents) sont deux voitures différentes.

## Boucle sans fin (règle de Vincent du 23 novembre 2026)
- La diffusion ne s'arrête jamais. Priorité 1 : les voitures jamais montrées (ni dans `state.json`, ni dans `state-posts.json`), et parmi elles les nouveaux arrivages repérés au scan, en premier.
- Quand il n'y a plus aucune voiture jamais montrée, on recommence la boucle : une voiture déjà montrée redevient possible, en prenant celle dont la dernière apparition (story ou publication) est la plus ancienne. Elle doit toujours être au stock, au même prix ou au nouveau prix affiché sur la fiche.
- Même en boucle, une voiture ne repasse pas si elle est apparue (story ou publication) dans les 7 derniers jours, et jamais deux fois le même jour.
- Les nouveaux arrivages restent toujours prioritaires, même au milieu d'une boucle.
- Ne jamais laisser un créneau vide faute de voiture « neuve » : on passe à la boucle.

## Visuel
- Rendu avec `scripts/render_story.py`, sans changer le gabarit et sans `--cta` : le visuel ne porte aucun bouton dessiné, le bouton est le vrai sticker.
- Photo : première photo de la galerie sans cadre ni bandeau de garage, qui montre la voiture entière. Régler `--focus` pour centrer la voiture.
- Logo : celui de `assets/logos/` s'il existe, sinon celui de la fiche. S'il s'agit d'une affiche, garder seulement le bandeau avec le nom.
- Gabarit validé par Vincent le 4 novembre 2026, référence : `stories/reference-gabarit.jpg`. La bulle verte ne doit jamais écraser la photo : ne pas modifier la courbe, les couleurs, la typo ni les positions.
- Regarder le JPEG avant publication et le comparer à la référence. La voiture doit être entière et bien visible : toit jamais coupé par la courbe, roues et pare-chocs jamais coupés par les bords. Le bas de la photo doit laisser la place au sticker. Texte exact, logo propre. Si ce n'est pas le cas, régler `--focus`, changer de photo ou de voiture. Ne jamais publier un visuel qui ne respecte pas ces points.
- Jamais d'image générée par IA.

## Texte
- Modèle court (`BMW X4`), prix (`24 999 €`), puis `km  ·  année  ·  carburant  ·  boîte`, avec `Auto` ou `Manuelle`.
- Données reprises telles quelles de la fiche, rien d'inventé.
- Ne jamais citer AutoScout24 ni un autre site d'annonces.

## Programmation : Meta Business Suite, avec le vrai sticker
Décision de Vincent du 4 novembre 2026 : une seule story par créneau, Facebook et Instagram ensemble, avec le sticker Lien « Voir l'annonce → » et rien d'autre. Ne jamais utiliser « Ajouter un lien » : le lien « Voir plus » n'apparaît pas sur mobile. GHL n'est plus utilisé pour les stories annonces, car son API ne pose pas de sticker.

Comportement normal du sticker, validé sur téléphone : au premier appui, Facebook affiche une bulle « Consulter le lien » et le deuxième appui, sur la bulle, ouvre l'annonce. Sur ordinateur, il ne réagit pas sur Facebook. Ce n'est pas une panne.

Compositeur : `https://business.facebook.com/latest/story_composer/?asset_id=1202971056232237&business_id=1632957036893573`, via Claude in Chrome, « Partager sur » = Woto et woto_app. Attendre le chargement complet et prendre une capture avant chaque clic : la fenêtre et la mise en page changent.

1. Déposer le JPEG dans le dossier Mac `Woto Stories`, le mettre en attente pour la session, puis l'envoyer depuis `/mnt/user-data/uploads/Woto Stories/` avec `file_upload`. Il n'y a pas de champ fichier avant le clic : surcharger `HTMLInputElement.prototype.click` en JavaScript pour garder le champ dans `window.__fi`, cliquer « Ajouter une photo/vidéo », rattacher ce champ à `document.body`, puis le trouver avec `find`.
2. « Modifier » → « Plus de stickers » → « Lien ».
3. Lien : la fiche sur `https://www.woto.be/...`, pas `app.woto.be`. Texte personnalisé : `Voir l'annonce →`. Le formulaire remonte après la saisie du lien, donc saisir le texte d'abord, puis le lien. Le formulaire peut garder d'anciennes valeurs : tout effacer avant de saisir. « Appliquer ».
4. Cliquer une fois sur le sticker pour le sélectionner, puis le glisser en bas de la photo, sous la voiture, au-dessus du logo. Si le formulaire se rouvre, « Appliquer ». Vérifier au zoom : ni voiture ni logo masqués. « Appliquer ».
5. « Programmer » : pour Facebook et pour Instagram, cliquer les heures et taper l'heure du créneau (`7`, `9`, `10`, `12`, `13`, `15`, `16`, `18`, `19`, `21`), cliquer les minutes et taper `30` ou `00`, puis choisir la date. Le calendrier peut s'ouvrir au-dessus du champ. Vérifier par capture les quatre valeurs, puis « Programmer ». Ne jamais cliquer « Partager maintenant », sauf pour le rattrapage ci-dessous.
6. Contrôler dans l'agenda Meta que la story apparaît deux fois, avec les icônes Facebook et Instagram, au bon créneau, et ouvrir l'aperçu pour voir le sticker.

Des cartes vertes vides peuvent rester dans l'agenda après la suppression d'une story : aperçu indisponible et aucune date de programmation. Ne rien cliquer dessus.

Si le Mac, Chrome ou Meta ne répond pas, ne pas se rabattre sur GHL : prévenir Vincent.

## Rattrapage d'un créneau manqué
Décision de Vincent du 11 novembre 2026, mise à jour le 23 novembre : toujours 10 stories par jour. Si un créneau du jour n'a pas pu être programmé (Mac injoignable, dossier introuvable, Chrome fermé, Meta déconnecté…), dès que la connexion revient :
- Créneau dépassé de moins de 2 heures : publier tout de suite la story manquée, avec « Partager maintenant ». C'est la seule exception à l'interdiction de « Partager maintenant ». Toutes les autres règles s'appliquent : choix du garage, anti-doublon (`state.json` et `state-posts.json`), visuel contrôlé, sticker Lien « Voir l'annonce → ».
- Dépassé de plus de 2 heures : pas de rattrapage, le créneau est perdu ; le signaler.
- Les créneaux encore à venir aujourd'hui sont programmés normalement s'ils sont vides.
- Inscrire la story dans `state.json` avec l'heure réelle de publication, et le signaler dans le résumé.
