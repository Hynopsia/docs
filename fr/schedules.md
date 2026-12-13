---
title: "Horaires des vols"
description: "Recherchez les routes officielles actuelles, réservez des vols, générez des itinéraires et proposez les routes récentes manquantes."
icon: "calendar-search"
sidebarTitle: "Horaires des vols"
---

<iframe src="https://www.youtube.com/embed/2-IlgTrcdRw" title="Lecteur vidéo YouTube" frameborder="0" className="w-full aspect-video rounded-xl" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen />

<iframe src="https://www.youtube.com/embed/JtnQWu_GHqM" title="Lecteur vidéo YouTube" frameborder="0" className="w-full aspect-video rounded-xl" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen />

Horaires des vols est la page principale du Vol libre pour les routes officielles actuelles des compagnies aériennes.

Utilisez-la pour rechercher des routes manuellement, générer un itinéraire et soumettre les routes récentes manquantes à examen.

<Note>
Cette page concerne le Vol libre. Le Mode Carrière dispose de son propre [processus de dispatch](/fr/career-dispatch).
</Note>

## Modes

Horaires des vols propose trois modes :

| Mode | Utilisez-le quand |
| --- | --- |
| Manual Bid | Vous voulez rechercher des routes précises et réserver un vol à la fois. |
| Weather Scout | Vous voulez que FlyHub trouve des routes actuelles grâce à la météo METAR en direct, aux fenêtres VFR, aux arrivées difficiles, à la scènerie et à des cartes de routes classées par météo. |
| Scheduler | Vous voulez que FlyHub génère un itinéraire multi-étapes à partir de vos filtres. |

Vous pouvez passer d'un mode à l'autre (Manual Bid, Weather Scout, Scheduler) depuis le haut de la page.

Pour le guide complet de la recherche par météo, consultez [Weather Scout](/fr/weather-scout).

## Accès gratuit et premium

Les utilisateurs gratuits peuvent réserver des routes parmi :

- Les cinq compagnies en rotation hebdomadaire.
- Leur unique choix mensuel de compagnie.

Les utilisateurs premium peuvent réserver sur toutes les compagnies officielles actives de FlyHub.

<Info>
Horaires des vols n'utilise que les compagnies de la liste officielle de FlyHub. Si vous voulez voler avec une compagnie hors liste, utilisez les [Vols manuels](/fr/manual-flights) en tant qu'utilisateur premium.
</Info>

## Aperçu de Manual Bid

<Frame>
  ![Capture d'écran 2026 05 02 202008](/images/Screenshot-2026-05-02-202008.png)
</Frame>

Manual Bid vous permet de rechercher dans la base d'horaires actuelle.

Utilisez-le lorsque vous savez déjà ce que vous voulez voler, ou lorsque vous voulez parcourir les routes par compagnie, avion, aéroport, distance ou durée de vol.

## Filtres de Manual Bid

### Compagnie

Utilisez Compagnie pour sélectionner une ou plusieurs compagnies.

Les utilisateurs gratuits ne peuvent sélectionner que les compagnies disponibles via la rotation hebdomadaire ou le choix mensuel. Les compagnies verrouillées peuvent apparaître comme indisponibles ou afficher une invitation à passer premium.

Les utilisateurs premium peuvent sélectionner n'importe quelle compagnie officielle active.

### Type de compagnie

Vous pouvez réduire la liste des compagnies selon le type d'exploitation :

- Passagers.
- Cargo.
- Passagers et cargo.

Utilisez cette option si vous voulez éviter les exploitants uniquement cargo ou uniquement passagers.

### Avion

Utilisez Avion pour sélectionner les types d'avions que vous voulez piloter.

La liste des avions dépend des compagnies sélectionnées et des données de flotte disponibles dans les horaires.

Si vous ne sélectionnez aucun avion, FlyHub recherche tous les types d'avions qui correspondent à vos autres filtres.

### Correspondance d'avion

Correspondance d'avion filtre la liste des compagnies selon l'avion sélectionné.

Utilisez-la lorsque vous voulez que la liste n'affiche que les transporteurs qui exploitent les types d'avions choisis.

Exemple : si vous sélectionnez A320 et activez Correspondance d'avion, FlyHub masque les compagnies qui n'ont pas de routes A320 dans les données d'horaires disponibles.

### Départ et arrivée

Utilisez Départ et Arrivée pour rechercher par aéroport.

Vous pouvez saisir :

- Un code OACI complet, comme `KJFK`.
- Un préfixe partiel, comme `KJ`, pour parcourir les aéroports dont le code commence par ce préfixe.

Utilisez le bouton d'inversion pour échanger le départ et l'arrivée.

### Plage de distance

Plage de distance filtre les routes en milles nautiques.

Utilisez-la pour trouver :

- Les petits sauts.
- Les routes moyen-courriers.
- Les routes long-courriers.

### Durée de vol

Durée de vol filtre selon la durée estimée.

Utilisez-la lorsque vous savez combien de temps vous avez pour voler.

Lorsque des filtres d'avion sont sélectionnés, FlyHub vérifie aussi les estimations de durée propres à l'avion, lorsqu'elles sont disponibles.

## Manual Bid étape par étape

<Steps>
  <Step title="Ouvrez Manual Bid">
    Ouvrez Horaires des vols et choisissez **Manual Bid**.
  </Step>
  <Step title="Définissez vos filtres">
    Sélectionnez les filtres de compagnie, d'avion, de départ, d'arrivée, de distance ou de durée de vol.
  </Step>
  <Step title="Recherchez des routes">
    Cliquez sur **Rechercher des routes** et examinez les résultats.
  </Step>
  <Step title="Réservez une route">
    Cliquez sur **Réserver** pour la route souhaitée. Si la route propose plusieurs types d'avions, choisissez celui que vous piloterez, puis confirmez la réservation.
  </Step>
  <Step title="Volez depuis Mes vols">
    Ouvrez [Mes vols](/fr/my-flights) lorsque vous êtes prêt à commencer.
  </Step>
</Steps>

## Résultats de routes

Les résultats peuvent afficher :

- La compagnie.
- Le numéro de vol.
- L'origine.
- La destination.
- La distance.
- La durée de vol estimée.
- Les options d'avion.
- L'action Réserver.

Si une route propose plus d'une option d'avion, FlyHub vous demande d'en sélectionner une avant la réservation.

## Aperçu du Scheduler

<Frame>
  ![Capture d'écran 2026 05 02 202110](/images/Screenshot-2026-05-02-202110.png)
</Frame>

Scheduler génère un itinéraire multi-étapes à partir de vos règles.

Utilisez-le lorsque vous voulez que FlyHub construise un voyage au lieu de rechercher une route à la fois.

## Paramètres du Scheduler

### Nombre d'étapes

Choisissez le nombre de vols souhaité dans l'itinéraire.

Chaque étape générée devient une réservation lorsque vous enregistrez l'itinéraire.

### Type de routage

| Type | Ce qu'il fait |
| --- | --- |
| Aléatoire | Construit un ensemble de routes valides à partir de vos filtres. |
| Continu | Construit une chaîne où chaque étape repart de l'aéroport d'arrivée précédent, lorsque c'est possible. |
| Aller-retour | Construit des paires basées sur un hub qui reviennent au même hub. |

### Aéroports de départ et d'arrivée

Pour le routage continu, vous pouvez saisir un aéroport de départ et un aéroport d'arrivée.

Utilisez-les lorsque vous voulez que l'itinéraire commence ou se termine à un endroit précis.

### Hub d'aller-retour

Pour le routage aller-retour, saisissez l'aéroport hub.

<Warning>
Les itinéraires aller-retour exigent un nombre pair d'étapes, car chaque étape aller a besoin d'une étape retour.
</Warning>

### Éviter les doublons aller-retour

Cette option évite les paires inverses en double lors de la génération d'itinéraires qui ne sont pas des aller-retour.

Exemple : si FlyHub a déjà utilisé `KJFK -> KBOS`, il essaie de ne pas utiliser aussi `KBOS -> KJFK` dans le même itinéraire.

### Compagnie et avion

Sélectionnez les compagnies et les avions avant de générer.

Le Scheduler a besoin d'au moins une compagnie éligible. Les filtres d'avion restreignent les routes générées aux types correspondants.

### Distance et durée de vol

La distance et la durée de vol fonctionnent comme les filtres de Manual Bid, mais elles s'appliquent à chaque étape générée.

### Règles d'aéroport

<Frame>
  ![Image](/images/image.png)
</Frame>

Les règles d'aéroport vous permettent de contrôler les aéroports que le générateur peut utiliser.

Vous pouvez :

- Inclure des aéroports obligatoires.
- Exclure des aéroports.
- Enregistrer des préréglages.
- Charger des préréglages plus tard.
- Utiliser des règles de préférence de scènerie.

Les règles d'aéroport et les préférences de scènerie utilisent la même liste d'aéroports de scènerie expliquée dans le [Scenery Scanner](/fr/scenery-scanner).

Les aéroports inclus demandent à FlyHub d'essayer de les intégrer à l'itinéraire.

Les aéroports exclus demandent à FlyHub de ne pas les utiliser.

Un aéroport ne peut pas être à la fois inclus et exclu.

### Préférence de scènerie

Si vous utilisez le [Scenery Scanner](/fr/scenery-scanner), le Scheduler peut utiliser les aéroports de scènerie que vous avez scannés ou ajoutés manuellement.

Les options sont :

- Désactivé : aucun filtrage par scènerie.
- Préférer : FlyHub privilégie les aéroports pour lesquels vous avez de la scènerie.
- Uniquement : FlyHub n'utilise que les aéroports présents dans votre liste de scènerie, lorsque c'est possible.

Vous pouvez aussi choisir les sources de scènerie qui comptent, comme MSFS, X-Plane ou les saisies manuelles. Consultez le [Scenery Scanner](/fr/scenery-scanner) pour le tutoriel de configuration.

## Scheduler étape par étape

<Steps>
  <Step title="Ouvrez le Scheduler">
    Ouvrez Horaires des vols et choisissez **Scheduler**.
  </Step>
  <Step title="Façonnez l'itinéraire">
    Sélectionnez le nombre d'étapes et choisissez Aléatoire, Continu ou Aller-retour. Définissez l'aéroport de départ, d'arrivée ou le hub si nécessaire.
  </Step>
  <Step title="Choisissez compagnies et avions">
    Choisissez les compagnies. Choisissez les types d'avions si vous voulez restreindre la flotte.
  </Step>
  <Step title="Définissez plages et règles">
    Définissez les plages de distance et de durée de vol. Ajoutez des règles d'aéroport et choisissez les préférences de scènerie si nécessaire.
  </Step>
  <Step title="Générez et vérifiez">
    Cliquez sur **Générer l'itinéraire** et examinez les étapes générées sur la carte et dans la liste.
  </Step>
  <Step title="Enregistrez dans Mes vols">
    Sélectionnez un avion pour chaque étape qui en nécessite encore un, puis cliquez sur **Enregistrer dans Mes vols**.
  </Step>
</Steps>

## Enregistrer un itinéraire

Lorsque vous enregistrez un itinéraire, FlyHub ajoute toutes les étapes générées à Mes vols.

Chaque étape devient une réservation à venir. Vous pouvez ensuite les planifier dans le Calendrier ou les démarrer dans l'ordre depuis Mes vols.

## Proposer une route

<Frame>
  ![Capture d'écran 2026 05 02 202218](/images/Screenshot-2026-05-02-202218.png)
</Frame>

Utilisez Proposer une route uniquement pour les routes officielles actuelles.

Soumettez une suggestion dans Horaires lorsque :

- La route a été exploitée au cours des 2 derniers mois.
- La compagnie fait déjà partie de la liste officielle de FlyHub.
- La route manque dans la dernière mise à jour des données.

<Warning>
N'utilisez pas les suggestions d'Horaires pour les anciennes routes. Les anciennes routes relèvent des [Routes historiques](/fr/historical-routes).

Ne soumettez pas de suggestions d'Horaires pour des compagnies qui ne font pas partie de la liste officielle de FlyHub. Les utilisateurs premium qui veulent voler avec une compagnie hors liste doivent utiliser les [Vols manuels](/fr/manual-flights).
</Warning>

## Proposer une route étape par étape

<Steps>
  <Step title="Cliquez sur Proposer une route">
    Cliquez sur **Proposer une route**.
  </Step>
  <Step title="Saisissez la route">
    Saisissez le code OACI de la compagnie, le numéro de vol, ainsi que les codes OACI de départ et d'arrivée.
  </Step>
  <Step title="Ajoutez avion et preuve">
    Saisissez le ou les types d'avions. Ajoutez un lien de preuve si vous en avez un.
  </Step>
  <Step title="Soumettez">
    Soumettez la suggestion. Les administrateurs examinent les suggestions avant qu'elles n'apparaissent dans FlyHub.
  </Step>
</Steps>

## Erreurs courantes

<Warning>
- Proposer une ancienne route dans Horaires au lieu de Routes historiques.
- Proposer une route pour une compagnie absente de la liste officielle de FlyHub.
- Oublier de sélectionner un avion avant d'enregistrer un itinéraire généré.
- Utiliser l'aller-retour avec un nombre impair d'étapes.
- Exclure le même aéroport que celui saisi comme départ, arrivée ou hub.

</Warning>

## Voir aussi

<CardGroup cols={2}>
  <Card title="Weather Scout" icon="cloud-sun" href="/fr/weather-scout">
    Trouvez des routes selon la météo en direct.
  </Card>
  <Card title="Mes vols" icon="list-checks" href="/fr/my-flights">
    Démarrez les vols que vous avez réservés.
  </Card>
  <Card title="Routes historiques" icon="history" href="/fr/historical-routes">
    Volez des routes qui ne sont plus exploitées.
  </Card>
  <Card title="Scanner de scènerie" icon="scan-search" href="/fr/scenery-scanner">
    Privilégiez les aéroports dont vous avez la scènerie.
  </Card>
</CardGroup>
