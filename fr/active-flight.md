---
title: "Vol actif"
description: "Utilisez la page Vol actif pour préparer, déposer, suivre et gérer un vol réservé sur FlyHub."
icon: "gauge"
sidebarTitle: "Vol actif"
---

La page Vol actif vous permet de gérer le vol que vous allez effectuer ou que vous suivez actuellement.

Utilisez cette page pour vérifier la route, déposer votre plan de vol, connecter la télémétrie, lire l'OFP, changer d'avion avant le dispatch, prendre des notes, démarrer le suivi, puis terminer ou annuler le vol.

<Frame>
  ![Page Vol actif](/images/Screenshot-2026-05-02-203247.png)
</Frame>

## Quand utiliser Vol actif

Ouvrez Vol actif après avoir réservé un vol dans Mes vols.

Vous pouvez y accéder depuis :

- Mes vols.
- Une route d'horaire réservée.
- Une réservation de route historique.
- Un vol manuel.
- Une réservation VIP.
- Une étape d'un tour.

La page change selon le type de vol, selon qu'un OFP a été généré ou non, et selon que le suivi a commencé ou non.

## En-tête du vol

Le haut de la page affiche les informations principales du vol.

On peut y trouver :

- La compagnie ou l'exploitant.
- Le numéro de vol.
- L'aéroport de départ.
- L'aéroport d'arrivée.
- Le type d'avion.
- L'immatriculation de l'avion, lorsqu'elle est disponible.
- Les actions de suivi en cours.

Utilisez cette section pour vérifier que vous ouvrez le bon vol avant de commencer.

## Informations de départ et d'arrivée

Les panneaux de départ et d'arrivée affichent les principales informations sur les aéroports et les horaires.

On peut y trouver :

- L'heure de départ en Zulu.
- L'heure d'arrivée en Zulu.
- Le terminal.
- La porte.
- L'aéroport d'origine.
- L'aéroport de destination.

Utilisez ces informations pour configurer votre vol dans le simulateur, choisir le bon aéroport et préparer la route.

Si les informations de terminal ou de porte sont disponibles, FlyHub les affiche ici pour que vous puissiez démarrer et stationner au bon endroit.

<Note>
Tous les vols ne disposent pas d'informations de porte ou de terminal.
</Note>

## Outils de vol externes

La page Vol actif comprend des boutons rapides vers des services de vol externes.

Selon le vol, vous pouvez voir des boutons pour :

- FlightAware.
- VATSIM.
- IVAO.
- PilotEdge.

### FlightAware

Utilisez FlightAware pour consulter les informations de vol réelles concernant la route ou le numéro de vol.

C'est utile pour comparer les horaires, le contexte de la route ou les détails d'exploitation réels, lorsqu'ils sont disponibles.

### VATSIM

Utilisez VATSIM pour déposer ou pré-remplir le plan de vol pour les vols en ligne sur VATSIM.

Avant de le déposer, vérifiez l'avion, la route, le départ, l'arrivée, l'indicatif d'appel et les remarques.

### IVAO

Utilisez IVAO pour déposer ou pré-remplir le plan de vol pour IVAO.

Vérifiez la route et les détails de l'avion avant de l'envoyer.

### PilotEdge

Utilisez PilotEdge si vous volez sur PilotEdge et souhaitez déposer ou préparer le vol pour ce réseau.

<Warning>
Ces boutons sont des raccourcis. Vérifiez toujours les informations avant d'envoyer quoi que ce soit à un réseau en ligne.
</Warning>

## Changer d'avion

La page Vol actif vous permet de changer l'avion de la réservation avant que le vol ne soit dispatché.

Utilisez Changer d'avion si :

- Vous avez réservé une route avec plusieurs avions valides.
- Vous avez sélectionné le mauvais avion.
- Vous souhaitez voler avec un autre type d'avion compatible.
- Vous devez correspondre à l'avion que vous avez réellement chargé dans le simulateur.

<Warning>
Les changements d'avion ne sont disponibles qu'avant certaines étapes.

Une fois qu'un OFP a été généré ou importé, FlyHub peut verrouiller l'avion, car la planification de la route, les masses, le carburant et les données propres à l'avion sont déjà liés à cet appareil.

Si vous devez changer d'avion après ce point, vous devrez peut-être actualiser ou recréer les données de planification, selon le type de vol.
</Warning>

## Connexion télémétrie

La section Télémétrie indique si FlyHub est connecté à votre simulateur.

Pour le suivi sur PC, c'est ici que vous vérifiez que FlyHub peut lire les données du simulateur.

Vous pouvez voir un fournisseur de télémétrie tel que :

- SimConnect pour Microsoft Flight Simulator.
- La télémétrie du plugin X-Plane pour X-Plane.

L'état de la connexion indique si la télémétrie est connectée ou déconnectée.

Si la télémétrie est déconnectée, utilisez le bouton Connecter.

Avant de démarrer le suivi en ligne, assurez-vous que :

- Le simulateur est lancé.
- Le bon avion est chargé.
- L'application de bureau FlyHub est ouverte.
- La connexion au simulateur fonctionne.
- Le plugin X-Plane est installé si vous utilisez X-Plane.
- SimConnect est disponible si vous utilisez Microsoft Flight Simulator.

<Warning>
Si la télémétrie n'est pas connectée, FlyHub ne peut pas suivre le vol en ligne.
</Warning>

Pour une explication complète des options de suivi, consultez [Méthodes de suivi](/fr/tracking-methods), [Suivi en ligne](/fr/online-tracking) et [Mode manuel et hors ligne](/fr/manual-mode).

## Annonces cabine

FlyHub Desktop peut diffuser automatiquement des annonces cabine pendant un vol actif.

Utilisez le panneau Annonces cabine dans la barre latérale de Vol actif pour choisir le périphérique audio, sélectionner ou rechercher des packs sonores, lancer des annonces manuellement, forcer des phases d'annonces, régler le comportement des déclencheurs et activer l'intégration GSX pour MSFS.

Pour la configuration, les règles de dossiers de packs personnalisés, les noms de fichiers requis, l'utilisation de l'overlay et chaque paramètre de la barre latérale, consultez [Annonces cabine](/fr/cabin-announcements).

## Plan de vol opérationnel

La section OFP présente le briefing de route du vol.

Utilisez l'OFP pour préparer le vol avant le départ.

L'OFP peut comprendre :

- Le résumé de la route.
- La planification du carburant.
- Le routage.
- Les impacts sur le vol.
- Les heures et les masses.
- Le journal de vol.
- Les informations de vent.
- L'analyse des pistes.
- La météo des aéroports.
- Les informations NOTAM.
- Les NOTAM de la compagnie, lorsqu'ils sont disponibles.

L'OFP est généré à partir des données du vol et de l'avion sélectionné.

Vérifiez-le avant de démarrer le vol pour bien comprendre la route, le carburant, la planification de croisière et la durée prévue.

<Tip>
Si vous avez enregistré des profils de cellule SimBrief personnalisés pour l'avion actif, FlyHub vous demande quel profil utiliser avant de générer l'OFP. Choisissez Par défaut pour utiliser le code ICAO habituel de l'avion, ou choisissez un profil enregistré pour utiliser l'identifiant interne SimBrief correspondant.

Consultez [Profils de cellule personnalisés SimBrief](/fr/simbrief-custom-profiles) pour la configuration.
</Tip>

## Actualiser l'OFP

Utilisez Actualiser l'OFP lorsque vous avez besoin que FlyHub régénère le plan de vol opérationnel.

C'est utile si :

- L'OFP est absent.
- L'OFP n'a pas pu se charger.
- Vous avez modifié les informations de planification avant que l'OFP ne soit verrouillé.
- Vous souhaitez régénérer le dossier de dispatch.

Si l'avion ou la route est déjà verrouillé, certaines modifications peuvent ne plus être disponibles.

## Unités de l'OFP

L'OFP peut utiliser les unités que vous avez sélectionnées.

Par exemple, le carburant et les masses peuvent s'afficher en kilogrammes ou en livres, selon le paramètre d'unités de SimBrief ou de FlyHub.

Vous pouvez modifier vos unités SimBrief par défaut dans les Paramètres.

## Sommaire de l'OFP

Le sommaire à gauche vous permet d'accéder rapidement aux sections de l'OFP.

Utilisez-le lorsque vous n'avez besoin que d'une partie précise du briefing, par exemple :

- Résumé et carburant.
- Routage.
- Heures et masses.
- Journal de vol.
- Informations de vent.
- Analyse des pistes.
- Météo.
- NOTAM.

C'est pratique sur les longs OFP, où faire défiler l'intégralité du dossier de dispatch prendrait trop de temps.

## Zoom de l'OFP

Les commandes de zoom vous permettent de modifier la taille du texte de l'OFP.

Utilisez-les si l'OFP est trop petit ou trop grand pour votre écran.

C'est particulièrement utile sur les petits écrans ou les écrans haute résolution.

## Bloc-notes

<Frame>
  ![Capture d'écran 2026 05 02 205343](/images/Screenshot-2026-05-02-205343.png)
</Frame>

Le bouton Bloc-notes ouvre un panneau de notes de vol.

Utilisez le bloc-notes pour écrire tout ce que vous voulez conserver pendant le vol.

Exemples :

- Autorisations ATC.
- Piste attribuée.
- Modifications de SID ou de STAR.
- Altitude de croisière.
- Paliers de montée.
- Notes sur le carburant.
- Instructions VATSIM, IVAO ou PilotEdge.
- Rappels personnels.
- Notes de briefing d'approche.

Le bloc-notes sert à garder des notes opérationnelles rapides sans quitter la page Vol actif.

## Démarrer le suivi

Utilisez Démarrer le suivi lorsque vous êtes prêt à commencer le vol dans FlyHub.

Avant de cliquer sur Démarrer le suivi, vérifiez que :

- Le bon vol est ouvert.
- Le bon avion est sélectionné.
- Votre simulateur est lancé.
- La télémétrie est connectée si vous utilisez le suivi en ligne.
- L'OFP est prêt si vous comptez l'utiliser.
- Vous êtes à l'aéroport de départ prévu.
- Vous êtes prêt à commencer le déroulement du vol.

Une fois le suivi démarré, FlyHub enregistre le vol selon le mode de suivi choisi.

En suivi en ligne, FlyHub enregistre les données de télémétrie du simulateur.

En suivi manuel ou hors ligne, FlyHub suit à la place la procédure de pointage manuel.

## Pendant le vol

Pendant que le vol est actif, FlyHub peut suivre ou afficher la progression du vol selon le mode de suivi.

En suivi en ligne, FlyHub peut enregistrer :

- La position.
- L'altitude.
- La vitesse sol.
- La vitesse verticale.
- Le cap.
- L'état de l'avion.
- Les phases de vol.
- Le décollage.
- L'atterrissage.
- Les données de toucher des roues.
- Les événements de télémétrie.
- Les événements liés au score.

Ces données servent ensuite pour le rapport de vol, l'entrée du carnet de vol, le score, l'XP, les graphiques de télémétrie et l'analyse sur la carte.

## Console et mode hors ligne manuel

Si vous volez sur Xbox ou PlayStation, ou si vous préférez ne pas utiliser la télémétrie, choisissez Hors ligne au moment de démarrer le vol.

Les vols hors ligne utilisent la page Vol actif comme suivi de mission manuel.

Pendant le vol, enregistrez les pointages requis au fil de la progression :

- Avant vol.
- Repoussage ou préparation au départ.
- Décollage.
- Points de passage requis de la route.
- Atterrissage.
- Stationné ou terminé.

Une fois le pointage Stationné enregistré, ouvrez le compte rendu et saisissez le résultat final du vol, la qualité de l'atterrissage et les éventuels problèmes.

Les vols hors ligne sont journalisés et notés à partir de vos pointages et de votre compte rendu. L'XP hors ligne dépend de la confiance, de la vraisemblance, de la ponctualité et des problèmes signalés.

## Terminer le vol

Lorsque le vol est terminé, FlyHub enregistre le résultat et crée une entrée dans le carnet de vol.

<Tabs>
  <Tab title="Suivi en ligne">
    <Steps>
      <Step title="Atterrissez et roulez au parking">
        Atterrissez, roulez jusqu'au parking et effectuez votre procédure normale d'arrêt ou d'arrivée.
      </Step>
      <Step title="Fermez le vol">
        Utilisez l'action **Fermer le vol** ou **Terminer le vol** lorsque FlyHub vous le demande, puis confirmez la fin du vol.
      </Step>
      <Step title="FlyHub enregistre le résultat">
        FlyHub calcule le score, enregistre l'entrée dans le carnet de vol et met à jour l'XP.
      </Step>
    </Steps>
  </Tab>
  <Tab title="Suivi hors ligne">
    <Steps>
      <Step title="Enregistrez les pointages">
        Enregistrez les pointages requis pendant le vol, puis le pointage Stationné ou terminé.
      </Step>
      <Step title="Remplissez le compte rendu">
        Ouvrez le compte rendu et saisissez la qualité de l'atterrissage et les éventuels problèmes.
      </Step>
      <Step title="Vérifiez et envoyez">
        Vérifiez les avertissements d'XP hors ligne ou de vraisemblance affichés, puis envoyez le compte rendu.
      </Step>
    </Steps>
  </Tab>
</Tabs>

Une fois le vol enregistré, vous pouvez ouvrir la fiche du vol depuis votre carnet de vol pour consulter :

- Le score.
- L'XP.
- Les données d'atterrissage.
- Les pénalités.
- La télémétrie.
- Le tracé sur la carte.
- Les marqueurs d'événements.
- Les détails du vol.

## Annuler le vol

Utilisez Annuler le vol uniquement lorsque vous devez annuler le vol en cours.

C'est utile si :

- Vous avez démarré le mauvais vol.
- Vous avez sélectionné la mauvaise réservation.
- Vous devez arrêter avant le départ.
- Vous ne souhaitez plus poursuivre le vol.

<Warning>
Annuler un vol est différent de le terminer. Ne terminez le vol que lorsque vous l'avez réellement effectué.
</Warning>

## Récupération du vol après un CTD

Si votre simulateur plante ou se ferme en cours de vol :

<Steps>
  <Step title="Rouvrez FlyHub">
    Rouvrez FlyHub dès que possible.
  </Step>
  <Step title="Cliquez sur Récupérer le vol">
    Sur le Tableau de bord ou dans Mes vols, cherchez le bouton **Récupérer le vol** et cliquez dessus pour ouvrir le processus de récupération. FlyHub restaure la dernière position et l'état connus du vol lorsqu'un instantané de récupération est disponible.
  </Step>
  <Step title="Alignez le simulateur">
    Chargez le même avion dans le simulateur. Réglez le carburant et la charge utile aussi proches que possible des valeurs affichées par FlyHub.
  </Step>
  <Step title="Placez-vous et reprenez">
    Placez-vous à la position restaurée, ou aussi près que le permet votre simulateur. Poursuivez le vol et terminez-le normalement.
  </Step>
</Steps>

<Warning>
La récupération n'apparaît que si FlyHub disposait de suffisamment de télémétrie pour enregistrer un instantané de récupération. Les instantanés de récupération expirent au bout de 6 heures.
</Warning>

<Info>
Le temps pendant lequel le simulateur n'était pas lancé ne compte pas comme temps de vol. Toute période de plus de 5 minutes sans télémétrie, comme le temps entre un crash et votre récupération, est exclue du temps de bloc journalisé. Après une restauration, le score est brièvement suspendu le temps que vous stabilisiez l'avion.
</Info>

Pour la procédure complète pas à pas, consultez [Assistant de récupération](/fr/recovery-wizard).

## Overlay dans l'application de bureau

Lorsqu'il est activé dans les Paramètres, l'overlay du simulateur peut apparaître dans la fenêtre du simulateur.

L'overlay peut afficher :

- L'état du suivi.
- Les retours sur l'atterrissage.
- Les données de toucher des roues.
- L'invite Fermer le vol après l'arrivée.

Utilisez l'overlay si vous souhaitez terminer le vol sans quitter la fenêtre du simulateur.

Consultez [Overlay du simulateur](/fr/simulator-overlay) pour le guide de configuration.

## Erreurs courantes

- Démarrer le suivi avant que le simulateur ne soit connecté.
- Oublier de vérifier l'avion sélectionné.
- Générer un OFP avant de changer d'avion.
- Déposer un plan de vol sur VATSIM, IVAO ou PilotEdge sans avoir vérifié le plan pré-rempli.
- Ne pas tenir compte des informations de carburant et de route de l'OFP.
- Oublier d'utiliser le bloc-notes pour les changements ATC.
- Annuler alors que vous vouliez terminer le vol.
- Terminer alors que le vol n'a pas réellement été effectué.
- Fermer le simulateur avant d'avoir fermé le vol dans FlyHub.
- Sauter les pointages hors ligne en mode hors ligne.

## Voir aussi

<CardGroup cols={2}>
  <Card title="Mes vols" icon="list-checks" href="/fr/my-flights">
    Votre file de réservations et Démarrer le vol.
  </Card>
  <Card title="Score et XP" icon="star" href="/fr/scoring-xp">
    Comment votre vol terminé est noté.
  </Card>
  <Card title="Assistant de récupération" icon="rotate-ccw" href="/fr/recovery-wizard">
    La procédure complète de récupération après un crash.
  </Card>
  <Card title="Génération d'OFP SimBrief" icon="file-text" href="/fr/simbrief-ofp-generation">
    Générez et actualisez votre OFP.
  </Card>
</CardGroup>
