---
title: Score et XP
description: Découvrez comment FlyHub note les vols, applique les pénalités, attribue l'XP et classe les pilotes en suivi en ligne et en mode hors ligne.
icon: "star"
sidebarTitle: "Score et XP"
---

FlyHub utilise le score pour mesurer le degré de sécurité et de réalisme avec lequel un vol a été effectué.

Il existe deux résultats distincts :

- **Score de vol** : le score de performance du vol, affiché sur 10.
- **XP** : l'expérience gagnée grâce au vol, calculée à partir des heures effectuées, du score final et des modificateurs d'XP.

Les vols en ligne sont notés à partir de la télémétrie du simulateur. Les vols hors ligne sont notés à partir de vos points de contrôle, de votre debriefing, de votre confiance, de la vraisemblance et de la ponctualité.

## Notation en ligne et hors ligne

| Mode de suivi | Mode de notation | Comportement de l'XP |
| :--- | :--- | :--- |
| Suivi en ligne | FlyHub lit la télémétrie du simulateur pendant le vol. Il peut noter l'atterrissage, l'utilisation de la piste, les limites de décollage et d'atterrissage propres à l'avion, la conformité de l'OFP en masse et en carburant, les limites de vitesse, la vitesse de roulage, les feux, le train, l'altimètre, la stabilité en approche, les rebonds, les crashs et les événements de télémétrie. | L'XP complète est disponible, sauf si des pénalités, la détection de crash, le SimRate ou d'autres modificateurs la réduisent. |
| Mode manuel et hors ligne | Vous terminez le vol grâce aux points de contrôle obligatoires et à un debriefing final. FlyHub note le vol à partir de vos saisies, de la vraisemblance de la route, du timing et de la confiance. | L'XP hors ligne est réduite, car FlyHub ne peut pas vérifier la télémétrie complète. La ponctualité et la confiance peuvent améliorer le multiplicateur hors ligne. |

## Ce que signifie le score de vol

FlyHub part de l'atterrissage, puis ajuste le score pour le reste du vol.

Le score affiché dans le carnet de vol est le **score final**, et non seulement le score brut du toucher des roues.

Le score final peut inclure :

- La déduction liée au toucher des roues (selon la force G à l'atterrissage, voir [Score d'atterrissage](/fr/scoring-xp)).
- L'analyse de l'alignement sur la piste et de la zone de toucher des roues.
- Les pénalités opérationnelles.
- Les pénalités d'approche et d'atterrissage.
- La détection de crash ou de triche.
- La compensation pour conditions difficiles lorsque le vol était plus exigeant que la normale.

Le score final est limité à la plage normale de 0 à 10. Un crash grave ou une détection de triche peut ramener le score à 0.

## Formule de l'XP

FlyHub calcule l'XP de base à partir des heures réellement volées et de votre score final. La même formule est utilisée en Vol libre, en Mode Carrière et dans le VA World.

```text
Hours = time in the air, capped at (Distance NM / 250) + 0.5
XP    = (270 + 345 x Hours^0.75) x (Final Score / 9)^2
```

Exemple :

```text
1000 NM flight, 2 h 20 min in the air, 9.5 final score

(270 + 345 x 2.33^0.75) x (9.5 / 9)^2 = 1027 XP
```

- **Ce sont les heures réelles qui comptent, pas la distance.** Voler plus vite ou utiliser l'accélération du temps ne rapporte pas d'XP supplémentaire. Le plafond de distance empêche seulement les attentes en circuit ou les tours d'attente d'ajouter des heures.
- **Les longs vols rapportent davantage, avec des rendements décroissants.** Un vol de 12 heures rapporte environ quatre fois plus d'XP qu'un vol de 1 heure, et non douze fois plus.
- **Le score multiplie l'XP.** Un 9 est le score de référence :

| Score final | 10 | 9,5 | 9 | 8 | 7 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Multiplicateur d'XP | x1,23 | x1,11 | x1,00 | x0,79 | x0,60 | x0,31 |

L'XP est enregistrée avec chaque vol lorsque celui-ci est terminé. Les vols terminés avant l'introduction de cette formule conservent l'XP qu'ils ont gagnée.

## Modificateurs d'XP

L'XP peut être modifiée après le calcul de l'XP de base.

| Modificateur | Ce qu'il fait |
| :--- | :--- |
| Vol en ligne sans pénalité d'XP | Utilise l'XP de base complète. |
| Vol hors ligne | Applique un multiplicateur hors ligne fondé sur la confiance, la vraisemblance, la qualité du debriefing et la ponctualité. |
| SimRate ou compression du temps | Réduit l'XP lorsque le vol est terminé beaucoup plus vite que le temps en l'air prévu. |
| Bonus réseau VATSIM ou IVAO | Ajoute un bonus d'XP de +10 % lorsque FlyHub peut vérifier qu'au moins 80 % du vol a été effectué en ligne sur le compte réseau correspondant. |
| Crash | Attribue 0 XP pour le vol. |
| Détection de triche | Peut ramener le score et l'XP à 0. |

## Score d'atterrissage

Pour les vols en ligne, FlyHub évalue principalement l'impact de l'atterrissage à travers la **force G au toucher des roues**.

La vitesse verticale reste affichée dans le rapport de vol, mais la force G est une meilleure mesure de ce que l'avion a réellement subi au toucher des roues. Un toucher des roues peut paraître doux en pieds par minute mais être dur à cause de l'attitude de l'avion, d'un rebond, de changements de taux de descente, de la pente de la piste ou de la compression du train.

Chaque vol part de **10,00**. La force G au toucher des roues fixe le score d'atterrissage, puis chaque autre pénalité est soustraite. Dans le rapport de vol, les points perdus au toucher des roues apparaissent sur leur propre carte **Toucher des roues**, sous Ajustements du score, à côté de cartes comme Calage altimétrique ou Précision d'atterrissage. Les cartes sont triées selon le nombre de points qu'elles coûtent. Chacune indique ce qui s'est passé, affiche les chiffres clés, donne un conseil pour la prochaine fois et conserve les données brutes sous **Données techniques**.

| Plage de toucher des roues | Force G au toucher des roues | Déduction |
| :--- | :--- | :--- |
| Butter (trop doux) | En dessous de 1,05 G | 0 à 0,50, qui augmente à mesure que le toucher devient plus doux. Atteint 0,50 à 0,85 G ou moins. Voir [Pourquoi les atterrissages butter sont pénalisés](/fr/scoring-xp). |
| Excellent | De 1,05 G à 1,40 G | Aucune. C'est la plage cible. |
| Bon | De 1,40 G à 1,70 G | 0 à 1,00, qui augmente avec la force G. |
| Ferme | De 1,70 G à 2,00 G | 1,00 à 1,30. |
| Dur | De 2,00 G à 2,20 G | 1,30 à 1,60. |
| Très dur | De 2,20 G à 2,50 G | 1,60 à 2,00. |
| Sévère | De 2,50 G à 3,00 G | 3,00. |
| Structurel | Au-delà de 3,00 G | Le score d'atterrissage tombe à 0. |

Le score d'atterrissage est arrondi à une décimale. Par exemple, un toucher « greased » de 1,00 G se situe dans la plage Butter et perd 0,10, si bien que le vol part de 9,90 avant toute autre pénalité.

Lorsque des conditions difficiles sont détectées au toucher des roues, la plage Excellent s'étend jusqu'à 1,50 G et la plage Bon jusqu'à 1,80 G. Voir [Compensation pour conditions difficiles](/fr/scoring-xp).

### Remises des gaz

Si vous effectuez une remise des gaz après avoir touché la piste, FlyHub ne note que votre atterrissage final. Le toucher dont vous êtes remonté ne compte pas.

L'exception est le crash. Si le toucher précédent remplissait déjà les conditions d'un crash, il reste l'atterrissage noté même si vous remontez puis atterrissez à nouveau. Voir [Détection de crash](/fr/scoring-xp).

FlyHub vérifie aussi si le toucher était utilisable et sûr. Un toucher doux n'est pas automatiquement parfait s'il entraîne un long flottement, un mauvais placement sur la piste, un risque de sortie de piste ou une faible maîtrise directionnelle.

## Pourquoi les atterrissages butter sont pénalisés

Dans la communauté de la simulation, un atterrissage « butter » (un toucher si doux qu'on le sent à peine) est souvent considéré comme le but à atteindre. Les pilotes de ligne réels ne volent pas ainsi. Ils visent un **toucher ferme et positif** au bon endroit de la piste, et la formation des compagnies considère un arrondi long et flottant comme une erreur. FlyHub note les atterrissages comme le ferait une compagnie aérienne : un toucher en dessous de **1,05 G** n'obtient donc jamais un 10 complet.

### Ce qui pose problème dans un atterrissage butter

<AccordionGroup>
  <Accordion title="Vous consommez de la piste en flottant">
    Un toucher très doux signifie généralement qu'on maintient l'arrondi et que l'avion flotte juste au-dessus de la piste. Aux vitesses d'approche typiques d'un avion de ligne, on parcourt environ 70 m (230 ft) chaque seconde. Quelques secondes de flottement peuvent placer le toucher à des centaines de mètres au-delà de la zone de toucher. Les distances d'atterrissage publiées supposent un arrondi et un toucher normaux, si bien que chaque mètre de flottement est retiré de votre marge de sécurité. Les sorties de piste et les dépassements de piste font partie des accidents d'avion de ligne les plus courants, et les atterrissages longs et flottants en sont une cause bien connue.
  </Accordion>
  <Accordion title="L'avion met du temps à « comprendre » qu'il a atterri">
    Les spoilers sol, le freinage automatique et l'inversion de poussée dépendent de la détection par l'avion qu'il est au sol (capteurs de poids sur les roues et mise en rotation des roues). Un toucher à peine perceptible peut retarder cette détection. Tant que les spoilers ne sont pas sortis, les ailes produisent encore de la portance, les roues supportent moins de poids, le freinage est plus faible et l'avion risque davantage de déraper ou de rebondir.
  </Accordion>
  <Accordion title="Moins d'adhérence sur une piste mouillée ou contaminée">
    Sur une piste mouillée, un toucher positif fait traverser le film d'eau aux pneus afin qu'ils accrochent le revêtement. Un toucher délicat laisse les pneus glisser sur l'eau, ce qui augmente le risque d'aquaplanage. Les manuels de formation des constructeurs recommandent précisément un toucher ferme sur les pistes mouillées et contaminées.
  </Accordion>
  <Accordion title="Contrôle moins bon par vent de travers et rafales">
    Flotter par vent de travers laisse plus de temps au vent pour pousser l'avion latéralement ou le faire dériver hors de l'axe. Poser les roues fermement permet aux pneus et à la direction de la roulette de nez de reprendre le contrôle directionnel.
  </Accordion>
  <Accordion title="Risque plus élevé de talonnage et de rebonds">
    Prolonger l'arrondi signifie tirer le nez plus haut pendant que la vitesse diminue. Cela augmente le risque de talonnage, et un toucher tardif et doux, alors que les ailes portent encore, se transforme souvent en rebond.
  </Accordion>
  <Accordion title="Un atterrissage ferme n'est pas un atterrissage dur">
    Les avions de ligne sont conçus pour absorber des touchers positifs normaux à chaque vol. Un atterrissage ferme reste largement dans les limites de conception de l'avion et ne l'endommage pas. Les inspections structurelles ne deviennent nécessaires qu'à des impacts beaucoup plus forts, que FlyHub note dans les plages Sévère et Structurel.
  </Accordion>
</AccordionGroup>

Les passagers apprécient un atterrissage en douceur, et FlyHub ne pénalise pas les touchers doux mais positifs : tout ce qui se situe entre 1,05 G et 1,40 G obtient un 10 complet. Ce qu'il ne récompense pas, c'est la poursuite du chiffre le plus doux possible au détriment de la piste, du freinage et du contrôle.

### Comment FlyHub le note

- En dessous de **1,05 G**, le toucher se situe dans la plage **Butter**. La déduction commence à 0 et augmente à mesure que le toucher devient plus doux, jusqu'à **0,50** à **0,85 G** ou moins.
- Comme le score d'atterrissage est arrondi à une décimale, un toucher juste en dessous de 1,05 G peut quand même être arrondi à 10,00. Autour de 1,00 G, la pénalité est de 0,10.
- La déduction apparaît dans le rapport de vol sous le nom **Toucher des roues (Butter)**, avec un lien vers cette section.
- Le flottement coûte généralement plus que la seule ligne du toucher des roues. Si vous avez touché la piste au-delà de la zone de toucher, la pénalité d'atterrissage long de la [notation de la piste](/fr/scoring-xp) s'ajoute.
- Les conditions difficiles élargissent les plages supérieures, mais la limite inférieure de 1,05 G reste la même.

### Comment atterrir dans la plage cible

<Tip>
- Effectuez une approche stable et visez les repères de la zone de toucher, et non le toucher le plus doux possible.
- Arrondissez pour arrêter la descente, et non pour empêcher l'avion de toucher la piste. Une fois l'attitude fixée, laissez l'avion se poser sur la piste.
- Ne maintenez pas l'avion au-dessus de la piste pour réduire les derniers pieds par minute.
- Sur les pistes mouillées, les pistes courtes ou par rafales de vent de travers, prévoyez un toucher volontairement ferme.
</Tip>

## Notation de la piste

FlyHub examine le comportement sur la piste au décollage et à l'atterrissage lorsque la télémétrie contient assez de données.

### Contrôles de piste à l'atterrissage

FlyHub peut noter :

- Si vous avez atterri sur la surface de piste correcte ou à proximité.
- Si l'avion était aligné sur l'axe de la piste.
- Si le toucher se situait dans une zone de toucher raisonnable.
- Si l'atterrissage était court, long ou au-delà de la zone de toucher sûre.
- Si l'avion a quitté les bords de la piste pendant la course à l'atterrissage.
- Si l'avion a dépassé la piste.
- Si des conditions difficiles, comme le vent de travers, ont affecté l'atterrissage.

Atterrir sur l'axe et toucher dans une zone raisonnable protège le score. Toucher très loin sur la piste, atterrir hors axe, quitter le revêtement ou dépasser la piste peut entraîner des pénalités même si la force G au toucher était faible.

Microsoft Flight Simulator indique souvent qu'une piste se termine exactement à ses seuils, sans le revêtement de dégagement au-delà de ceux-ci. Lorsque les données réelles de la piste montrent plus de 150 m de revêtement au-delà des seuils, FlyHub utilise ce revêtement pour le contrôle de dépassement. Une course normale sur ce revêtement n'est pas comptée comme un dépassement.

### Contrôles de piste au décollage

FlyHub peut aussi examiner la course au décollage.

Il peut détecter :

- L'alignement au décollage sur la piste.
- Un écart trop important par rapport à l'axe.
- Un décollage hors de la surface de la piste.
- Une sortie de piste pendant le décollage.
- Un comportement de dépassement au décollage.
- Des conditions difficiles pendant la course au décollage.

Ces contrôles visent à repérer une utilisation dangereuse de la piste, et non à pénaliser les petites corrections normales.

## Limites de décollage et d'atterrissage propres à l'avion

Lorsque FlyHub peut faire correspondre le titre de l'avion du simulateur à un profil d'avion publié, il applique les limites de cet avion. Les contrôles sont ainsi plus réalistes qu'avec une seule limite générique pour tous les avions.

La correspondance de l'avion repose sur les informations d'avion transmises par le simulateur.

<Note>
Si FlyHub ne peut pas faire la correspondance avec certitude, ces contrôles propres à l'avion sont ignorés. Votre vol n'est pas pénalisé pour une limite que FlyHub ne peut pas vérifier.
</Note>

### Configuration des volets

FlyHub vérifie le réglage des volets utilisé au décollage et à l'atterrissage lorsqu'un profil inclut la plage de volets applicable.

Le rapport de vol utilise ces noms de pénalités :

| Pénalité du rapport | Signification |
| :--- | :--- |
| Configuration des volets au décollage | Le réglage des volets au décollage était en dehors de la plage publiée de l'avion pour le décollage. |
| Configuration des volets à l'atterrissage | Le réglage des volets à l'atterrissage était en dehors de la plage publiée de l'avion pour l'atterrissage. |

FlyHub convertit la commande de volets du simulateur en position normalisée avant de la comparer au profil de l'avion. Cela permet de comparer de manière cohérente différents axes de volets et systèmes de crans. Un profil d'avion absent ou non correspondant ne crée pas de pénalité de volets incorrects.

### Configuration d'atterrissage sous 1 000 pieds

Pour les profils d'avion qui utilisent le contrôle de configuration d'atterrissage, le train doit être sorti et la configuration de volets d'atterrissage requise doit être complète et stable à **1 000 pieds AGL** en finale.

Si la configuration est incomplète sous ce seuil, le rapport peut afficher **Configuration d'atterrissage tardive**. Le contrôle est associé à la tentative d'atterrissage réellement terminée. Une remise des gaz vous donne une nouvelle tentative d'atterrissage, au lieu de reporter définitivement une tentative antérieure sur l'atterrissage final.

### Attitude en tangage et en roulis

FlyHub tient compte de la pente de la piste lors de l'évaluation de l'attitude en tangage de l'avion. Lorsque l'altitude fiable de la piste est disponible, le tangage est interprété par rapport à la piste plutôt que de traiter une piste en montée ou en descente comme horizontale. Si la géométrie fiable de la piste est indisponible, FlyHub n'invente pas de pente et utilise les données d'attitude disponibles de l'avion.

Les pénalités d'attitude propres à l'avion utilisent les noms de rapport suivants :

| Pénalité du rapport | Signification |
| :--- | :--- |
| Talonnage au décollage | Le tangage au décollage a dépassé la limite de garde au sol du profil de l'avion. |
| Talonnage à l'atterrissage | Le tangage au toucher a dépassé la limite de garde au sol du profil de l'avion. |
| Impact aile/nacelle au décollage | Le roulis au décollage a dépassé la limite de garde au sol du profil de l'avion. Selon l'avion, cela correspond à un bout d'aile, une nacelle moteur ou une pièce basse similaire. |
| Impact aile/nacelle à l'atterrissage | Le roulis au toucher a dépassé la limite de garde au sol du profil de l'avion. |

Ces contrôles sont évalués au moment de la transition de décollage ou d'atterrissage, et non en continu, comme une nouvelle pénalité chaque seconde. Chaque contrôle échoué est affiché une seule fois dans le rapport et correspond à un seul marqueur sur la carte.

### Limites de vent arrière et de vent de travers

FlyHub calcule la composante du vent le long de la piste et en travers de la piste au décollage et à l'atterrissage. Il compare ces composantes au profil d'avion correspondant.

| Pénalité du rapport | Signification |
| :--- | :--- |
| Limite de vent arrière au décollage | La composante de vent arrière au décollage a dépassé la limite publiée de l'avion. |
| Limite de vent arrière à l'atterrissage | La composante de vent arrière à l'atterrissage a dépassé la limite publiée de l'avion. |
| Limite de vent de travers au décollage | La composante de vent de travers au décollage a dépassé la limite publiée de l'avion. |
| Limite de vent de travers à l'atterrissage | La composante de vent de travers à l'atterrissage a dépassé la limite publiée de l'avion. |

Le vent de face n'est pas traité comme un vent arrière. Le vent de travers est mesuré comme la composante en travers de la piste, si bien que la direction d'où vient le vent et la direction de la piste comptent toutes deux. Le rapport de vol affiche le vent et les valeurs de composantes utilisées pour la décision.

## Notation de conformité opérationnelle

Les vols suivis en ligne peuvent aussi être vérifiés par rapport aux limites et procédures opérationnelles.

Certains contrôles opérationnels utilisent seulement la télémétrie du simulateur. D'autres nécessitent un OFP SimBrief, car FlyHub doit connaître les limites, le carburant ou l'heure prévue du vol.

La conformité opérationnelle peut affecter le score final du vol. Le rapport de vol affiche le nom de la pénalité, le montant déduit et les valeurs de télémétrie utilisées par FlyHub pour la décision.

### Quand les données de l'OFP sont nécessaires

FlyHub ne peut appliquer des pénalités fondées sur l'OFP que lorsque les données SimBrief nécessaires sont présentes et que FlyHub peut lire les unités en toute sécurité.

L'OFP peut être en kilogrammes ou en livres. FlyHub convertit les valeurs de l'OFP pour les faire correspondre à la télémétrie du simulateur avant de les comparer.

<Note>
Si FlyHub ne dispose pas d'un champ requis de l'OFP, si les unités de l'OFP sont peu claires ou si l'échantillon de télémétrie n'est pas disponible, FlyHub ignore cette pénalité précise au lieu de deviner.
</Note>

Les contrôles fondés sur l'OFP comprennent :

- La masse maximale sans carburant.
- La masse maximale au décollage.
- La masse maximale à l'atterrissage.
- L'écart de carburant au décollage.
- Les réserves de carburant insuffisantes.
- La ponctualité au départ en Mode Carrière.

Les contrôles qui utilisent seulement la télémétrie comprennent :

- La vitesse de roulage.

### Masse maximale sans carburant

Le contrôle de masse maximale sans carburant vérifie si la masse sans carburant de l'avion a dépassé le maximum autorisé par l'OFP SimBrief.

FlyHub effectue ce contrôle pendant le vol lorsque la télémétrie en ligne est disponible.

Le contrôle utilise :

- La limite maximale de masse sans carburant de l'OFP.
- La masse sans carburant de l'avion rapportée par la télémétrie.
- Si la masse sans carburant directe n'est pas disponible, FlyHub peut la déduire de la masse totale moins la masse de carburant, lorsque ces valeurs sont disponibles.

Le rapport de vol peut afficher :

- La masse sans carburant maximale observée dans la télémétrie.
- La limite de masse sans carburant de l'OFP.
- De combien l'avion a dépassé la limite.
- Le moment où l'échantillon maximal a été relevé.
- Le moment où le dépassement a été détecté pour la première fois.

Les petites différences d'arrondi sont ignorées. FlyHub applique une tolérance avant d'appliquer la pénalité.

### Masse maximale au décollage

Le contrôle de masse maximale au décollage vérifie si l'avion était trop lourd pour décoller selon l'OFP SimBrief.

FlyHub effectue ce contrôle avant le décollage et pendant la phase de décollage. Il ne réévalue pas la masse au décollage plus tard en croisière.

Lorsque SimBrief fournit une masse maximale structurelle au décollage, FlyHub utilise la valeur structurelle. Si aucune valeur structurelle n'est disponible, FlyHub utilise la masse maximale au décollage ordinaire de l'OFP.

Le rapport de vol peut afficher :

- La masse maximale au décollage observée par FlyHub.
- La masse maximale au décollage de l'OFP utilisée pour la comparaison.
- Le dépassement de la limite.
- L'heure UTC de l'échantillon maximal.
- L'heure UTC à laquelle le dépassement a été détecté pour la première fois.

### Masse maximale à l'atterrissage

Le contrôle de masse maximale à l'atterrissage vérifie si l'avion était trop lourd à l'atterrissage.

FlyHub ne relève la masse à l'atterrissage qu'après une preuve de toucher des roues ou de roulage d'arrivée. Il n'applique pas de pénalité de masse maximale à l'atterrissage parce que l'avion est lourd alors qu'il est encore en vol sur la finale.

La masse à l'atterrissage peut être relevée lorsque :

- Le vol a déjà décollé.
- L'avion a atterri, se trouve au sol ou est en roulage d'arrivée.
- La télémétrie de la masse totale de l'avion est disponible.

Lorsque SimBrief fournit une masse structurelle à l'atterrissage ou une masse maximale à l'atterrissage structurelle, FlyHub utilise d'abord cette valeur. Si aucune valeur structurelle n'est disponible, FlyHub utilise la masse maximale à l'atterrissage ordinaire de l'OFP.

Le rapport de vol peut afficher :

- La masse maximale à l'atterrissage observée par FlyHub après la preuve d'atterrissage.
- La masse maximale à l'atterrissage de l'OFP utilisée pour la comparaison.
- Le dépassement de la limite.
- L'heure UTC de l'échantillon maximal.
- L'heure UTC à laquelle le dépassement a été détecté pour la première fois.

### Écart de carburant au décollage

Le contrôle d'écart de carburant au décollage vérifie si l'avion a décollé avec moins de carburant que prévu par l'OFP.

FlyHub enregistre le carburant au décollage au premier signe de décollage, de montée ou de vol.

Le contrôle utilise la masse de carburant de l'avion rapportée par la télémétrie et la compare à la meilleure valeur de carburant au décollage disponible dans l'OFP.

FlyHub cherche la valeur de l'OFP dans cet ordre :

1. Carburant minimum au décollage.
2. Carburant prévu au décollage.
3. Carburant prévu au ramp moins le carburant de roulage.

<Note>
La pénalité ne concerne que le sous-approvisionnement. FlyHub ne pénalise pas un pilote qui prend plus de carburant que le minimum ou le carburant prévu au décollage.
</Note>

Le rapport de vol peut afficher :

- Le carburant réel au décollage.
- Le carburant de décollage requis selon l'OFP.
- La source de l'OFP utilisée pour l'exigence.
- Le déficit de carburant.
- L'heure UTC à laquelle le carburant au décollage a été enregistré.

Les petites différences d'arrondi et d'unités sont ignorées avant l'application d'une pénalité.

### Réserves de carburant insuffisantes

Le contrôle des réserves de carburant insuffisantes vérifie si le vol a atterri avec une réserve de carburant suffisante.

FlyHub enregistre le carburant à l'atterrissage seulement après que l'avion a atterri, se trouve au sol ou est en roulage d'arrivée. Il utilise la télémétrie de la masse de carburant du simulateur.

Le contrôle compare le carburant à l'atterrissage à l'exigence de réserve disponible la plus stricte :

- Au moins 90 % de la réserve finale de carburant de l'OFP.
- Au moins 25 minutes de carburant, lorsque la durée de réserve de l'OFP est disponible.

Si la réserve finale de l'OFP est disponible mais que la durée de réserve ne l'est pas, FlyHub peut quand même vérifier l'exigence de 90 % de la réserve finale. Si les données de réserve nécessaires manquent, cette pénalité est ignorée.

Exemple :

```text
OFP final reserve: 1003 kg
90% reserve requirement: 903 kg
Landing fuel: 700 kg

Result: insufficient fuel reserves
```

<Warning>
Les réserves de carburant insuffisantes sont considérées comme un problème majeur de gestion du carburant. Lorsque ce contrôle s'applique, il retire 2,00 points du score de vol.
</Warning>

Le rapport de vol peut afficher :

- Le carburant à l'atterrissage.
- Le carburant requis à l'atterrissage.
- La réserve finale de carburant de l'OFP.
- Le nombre estimé de minutes de réserve restantes.
- L'exigence de réserve qui n'a pas été respectée.

### Vitesse de roulage

FlyHub vérifie la vitesse de roulage pendant le roulage de départ et le roulage d'arrivée.

Le contrôle utilise la vitesse sol lorsque l'avion se trouve au sol.

La notation du roulage de départ est aussi protégée autour de la course au décollage. Si l'avion accélère clairement pour décoller, FlyHub cesse de considérer cette vitesse comme une vitesse de roulage pendant que le détecteur de phase passe du roulage de départ au décollage. Si un décollage est interrompu et que l'avion revient au roulage de départ, la surveillance normale de la vitesse de roulage reprend.

La notation du roulage d'arrivée ne commence pas immédiatement au toucher des roues ni pendant une course à grande vitesse sur la piste. Après l'atterrissage, FlyHub attend que l'avion ait ralenti jusqu'à la vitesse de roulage au moins une fois avant de pouvoir noter la vitesse de roulage d'arrivée. Cela évite que la vitesse normale de course et de dégagement de piste soit considérée comme du roulage.

L'infraction commence lorsque :

- L'avion est en roulage de départ avant la course au décollage, ou en roulage d'arrivée après le ralentissement suivant l'atterrissage.
- L'avion est au sol.
- La vitesse sol est supérieure à 32 nœuds.

L'infraction prend fin lorsque :

- L'avion quitte le roulage de départ ou d'arrivée.
- L'avion n'est plus au sol.
- La vitesse sol descend à 28 nœuds ou moins.

La limite de roulage notée est de 30 nœuds. Les seuils de départ à 32 nœuds et d'arrêt à 28 nœuds servent d'hystérésis pour éviter les déclenchements parasites dus à de brèves fluctuations de vitesse.

FlyHub exige au moins 5 secondes au-dessus du seuil de déclenchement avant que la pénalité de vitesse de roulage ne soit enregistrée.

Le rapport de vol peut afficher :

- La vitesse sol maximale observée pendant l'infraction de roulage.
- La durée de l'infraction au roulage de départ.
- La durée de l'infraction au roulage d'arrivée.
- La durée d'infraction facturable après la période de tolérance.
- L'heure UTC à laquelle l'infraction a commencé pour la première fois.

### Ponctualité au départ en Mode Carrière

Les vols du Mode Carrière peuvent être notés sur la ponctualité au départ.

FlyHub compare l'heure OUT prévue dans l'OFP SimBrief au départ réel détecté par FlyHub.

Ce contrôle utilise toujours l'heure UTC réelle. Il n'utilise pas l'horloge du simulateur, car les pilotes peuvent voler volontairement avec une heure différente dans le simulateur.

L'heure prévue provient de l'heure OUT programmée de l'OFP SimBrief lorsqu'elle est disponible. Si elle ne l'est pas, FlyHub peut utiliser l'heure OUT estimée de l'OFP.

Le départ réel est enregistré lorsque FlyHub détecte que l'avion quitte la porte ou commence son mouvement de départ, comme le repoussage, le roulage de départ, le décollage, la montée ou un mouvement au sol avec les moteurs en marche.

Les départs bénéficient d'une fenêtre de tolérance de 15 minutes de part et d'autre de l'heure OUT de l'OFP.

Si vous partez plus de 15 minutes avant ou après l'heure OUT de l'OFP, FlyHub ne note que les minutes complètes au-delà de cette marge, à raison de 0,05 point par minute.

La pénalité de ponctualité au départ est plafonnée à 2,50 points.

Exemple :

<CodeGroup>
```text À l'heure
Planned OUT: 1930Z
Actual departure: 1944Z
Deviation: 14 minutes
Scored minutes: 0 minutes
Penalty: 0.00 points
```

```text En retard
Planned OUT: 1930Z
Actual departure: 1946Z
Late departure: 16 minutes
Scored minutes: 1 minute
Penalty: 0.05 points
```

```text En avance
Planned OUT: 1930Z
Actual departure: 1914Z
Early departure: 16 minutes
Scored minutes: 1 minute
Penalty: 0.05 points
```
</CodeGroup>

Le rapport de vol peut afficher :

- L'heure OUT prévue en UTC.
- L'heure réelle de départ en UTC.
- Si le départ était anticipé ou tardif.
- Le nombre total de minutes d'écart.
- Les minutes notées au-delà de la fenêtre de tolérance de 15 minutes.
- La pénalité par minute.
- La pénalité maximale de ponctualité au départ.

<Info>
Cette pénalité concerne uniquement le Mode Carrière. Elle ne s'applique pas au suivi du Vol libre standard.
</Info>

### Marqueurs d'événements opérationnels

Les pénalités opérationnelles peuvent créer des marqueurs d'événement sur la carte du carnet de vol.

Les marqueurs indiquent le premier point où une pénalité a été enregistrée. Ils ne sont pas créés de nouveau à chaque échantillon de télémétrie.

FlyHub peut créer ces types de marqueurs opérationnels :

| Marqueur | Quand il apparaît |
| :--- | :--- |
| Dépassement de masse | Premier dépassement confirmé de la masse sans carburant, de la masse au décollage ou de la masse à l'atterrissage. |
| Carburant au décollage | Premier déficit de carburant confirmé au décollage. |
| Vitesse de roulage | Première infraction confirmée de vitesse de roulage après la période de tolérance. |
| Réserve de carburant | Point d'atterrissage ou de roulage d'arrivée où des réserves insuffisantes sont confirmées. |
| Heure de départ | Point de départ en Mode Carrière où l'heure OUT prévue et le départ réel diffèrent suffisamment pour créer une pénalité. |
| Limite de l'avion | Premier dépassement confirmé de limite de volets, de configuration, de talonnage, d'impact aile/nacelle, de vent arrière ou de vent de travers. |

Pour les pénalités de masse, le marqueur indique le moment où le dépassement a été enregistré pour la première fois. Le rapport de vol final peut afficher la valeur maximale de télémétrie réellement notée. Les deux peuvent différer si l'avion est devenu encore plus lourd après le premier déclenchement.

Chaque type de marqueur opérationnel n'est émis qu'une seule fois par règle applicable pour un vol. Par exemple, un vol peut avoir un marqueur de masse maximale sans carburant, un marqueur de masse maximale au décollage et un marqueur de masse maximale à l'atterrissage, mais il ne créera pas un nouveau marqueur chaque seconde tant que la masse dépasse la limite.

## Notation des feux

FlyHub vérifie les procédures usuelles d'éclairage de l'avion pendant le suivi en ligne.

| Feu | Comportement attendu |
| :--- | :--- |
| Balise | Doit être allumée lorsque les moteurs tournent et pendant le repoussage. |
| Stroboscopes | Doivent être allumés en vol et pendant les opérations sur piste. |
| Feux de navigation | Doivent être allumés pendant les opérations de l'avion. |

Si un feu requis est éteint pendant une période surveillée, FlyHub enregistre la durée de l'infraction et applique une pénalité. Les infractions longues sont généralement plus graves que les erreurs brèves.

## Notation du train d'atterrissage

La procédure de train est notée pendant les vols en ligne lorsque les données de train sont disponibles.

FlyHub peut pénaliser :

- La rentrée du train d'atterrissage trop tard après le décollage.
- Un vol avec le train sorti au-delà des limites de sécurité lorsqu'un dépassement de vitesse train sorti est détecté.
- Un atterrissage avec le train rentré.

Les pénalités de train apparaissent dans le rapport de vol lorsque FlyHub détecte le problème.

## Notation de l'altimètre

FlyHub vérifie l'altimètre pendant le suivi en ligne afin de confirmer que l'avion utilise un calage de pression raisonnable.

Le contrôle est généralement effectué autour :

- Du décollage.
- Du toucher final.

FlyHub compare le calage altimétrique de l'avion à la meilleure source de pression ambiante disponible. Cela peut inclure la météo du simulateur et les données METAR de VATSIM lorsqu'elles sont disponibles.

La tolérance normale est d'environ **2 hPa**, soit environ **0,059 inHg**.

Si l'altimètre est hors tolérance pendant la fenêtre surveillée, FlyHub peut appliquer une pénalité d'altimètre. Le rapport de vol peut afficher la pression réglée, la pression attendue, la source utilisée et l'écart.

## Notation de l'approche stable

FlyHub surveille l'approche finale, en particulier en dessous d'environ 1 000 pieds AGL.

Des pénalités pour approche instable peuvent être déclenchées par des problèmes prolongés, comme :

- Une vitesse verticale excessive.
- Une inclinaison excessive.
- Un tangage excessif.
- Un écart de vitesse.
- Une instabilité répétée ou grave proche de l'atterrissage.

Une petite correction isolée ne doit pas être traitée de la même manière qu'une approche instable prolongée. FlyHub recherche une instabilité significative sur la partie surveillée de l'approche.

## Avions légers

Les avions légers ne se pilotent pas comme les avions de ligne, ils ont donc leurs propres règles. Elles s'appliquent en Vol libre, en Mode Carrière et dans les Compagnies virtuelles aux types légers comme le C172, le PA28, le SR22, le DA40, le DA42, le DA62, le Bonanza, le Baron, le TBM, le King Air 350 et le PC-6.

| Règle | Avions légers | Avions de ligne |
| --- | --- | --- |
| Approche stable | Surveillée à partir de 500 pieds au-dessus de la piste. | Surveillée à partir de 1 000 pieds. |
| Meilleur toucher | N'importe où entre les numéros de piste et le premier tiers de la piste, jusqu'à environ 450 m après le seuil. | Autour des marques de zone de toucher. |
| Atterrissage long | Seulement au-delà de la moitié de la piste, ou avec moins de 450 m de piste restante, selon ce qui arrive en premier. | Au-delà de la zone de toucher. |

Sur une piste courte, un avion léger n'est jamais jugé plus sévèrement que ne le serait un avion de ligne.

## Notation des rebonds

FlyHub peut détecter les rebonds à l'atterrissage lorsque la télémétrie montre que l'avion touche la piste, redécolle, puis touche à nouveau.

Les pénalités de rebond dépendent du nombre de rebonds détectés et de la gravité de la séquence d'atterrissage. Un rebond peut réduire le score final même si le premier toucher semblait acceptable.

## Détection de crash

<Warning>
La détection de crash ramène le score de vol et l'XP à 0.
</Warning>

FlyHub peut considérer un vol comme un crash lorsque l'atterrissage ou les données de vol montrent un comportement dangereux grave, comme :

- Un impact extrêmement dur.
- Un taux de descente extrême au toucher.
- Un roulis supérieur à 20° au contact du sol.
- Un tangage supérieur à +20° ou inférieur à -3° au contact du sol. Un tangage inférieur à -3° est signalé comme un **atterrissage nez en premier**.
- Une vitesse verticale positive au contact du sol.
- Une attitude de l'avion gravement anormale au toucher.
- Des signaux de crash venant du simulateur.
- Toute autre télémétrie indiquant que l'avion n'a pas terminé un vol en sécurité.

Si un crash est détecté, le rapport de vol affiche le résultat de crash au lieu de traiter le vol comme un atterrissage normal à faible score.

## Triche et télémétrie invalide

FlyHub peut détecter une télémétrie physiquement impossible.

Par exemple :

- Un comportement de slew.
- La téléportation.
- De grands sauts de position impossibles à voler normalement.
- Une manipulation de la télémétrie qui rend la route impossible.

La détection de triche peut ramener le score à 0 et retirer l'XP du vol.

## Compensation pour conditions difficiles

Certains vols sont plus exigeants que d'autres. FlyHub enregistre les conditions présentes au toucher des roues et applique une indulgence limitée à l'atterrissage lorsqu'une de ces conditions est détectée :

- Une composante de vent de travers de 10 nœuds ou plus.
- Une composante de vent de face de 15 nœuds ou plus.
- Une piste mouillée, flaque, enneigée ou verglacée signalée par le simulateur, lorsque celui-ci fournit des données sur la surface de la piste.
- Une fenêtre active de cisaillement de vent.

Dans des conditions normales, la tolérance d'axe à pleine note reste de 4 mètres. Dans des conditions difficiles, elle passe à 8 mètres. Les plages de notation de l'atterrissage deviennent aussi légèrement plus indulgentes : un atterrissage reste dans la plage Excellent jusqu'à 1,50 G au lieu de 1,40 G, et dans la plage Bon jusqu'à 1,80 G au lieu de 1,70 G. La force G mesurée au toucher n'est pas modifiée ; seule la plage de notation est ajustée.

La pénalité d'axe n'est calculée qu'au-delà de la tolérance applicable et elle est plafonnée. Une fenêtre active de cisaillement de vent supprime totalement la pénalité de précision d'axe. Des données de simulateur manquantes ne créent pas artificiellement un déclencheur de conditions difficiles.

Dans le rapport de vol, une bannière des conditions nomme simplement ce qui a rendu l'atterrissage plus difficile, comme un vent de travers, un cisaillement de vent ou une piste glissante. Lorsque l'indulgence a été appliquée, elle affiche **Notation plus facile** ainsi que la tolérance d'axe élargie, le toucher plus ferme autorisé et les points économisés. Si votre atterrissage était propre de toute façon, elle indique qu'aucune aide n'était nécessaire. Les données brutes de vent, de surface de piste et de déclenchement se trouvent sous **Données techniques**.

<Note>
Cela n'efface pas les manœuvres dangereuses. Les sorties de piste, les dépassements, les impacts sur l'avion, les crashs et les dépassements des limites de vent de l'avion sont toujours évalués normalement.
</Note>

## Revue du score du suivi en ligne

Après un vol en ligne, ouvrez l'entrée du vol depuis votre carnet de vol pour examiner le score.

Vous pouvez consulter :

- Le score final.
- Le score d'atterrissage initial.
- L'XP gagnée.
- La force G au toucher des roues.
- La vitesse verticale au toucher.
- Les pénalités et bonus.
- L'analyse de piste au décollage et à l'atterrissage.
- Les marqueurs d'événement.
- Les graphiques de télémétrie.
- La trajectoire de vol enregistrée.

Consultez [Votre profil et carnet de vol](/fr/profile-logbook) pour savoir comment ouvrir une entrée de vol.

## Notation hors ligne

Le mode Manuel et hors ligne est destiné aux pilotes sur console, aux configurations de simulateur sans télémétrie ou aux utilisateurs qui choisissent de ne pas suivre les données du simulateur en direct.

Les vols hors ligne ne sont pas notés comme les vols en ligne avec télémétrie, car FlyHub ne peut pas vérifier directement l'ensemble de la trajectoire, l'état de l'avion, les feux, le train, l'altimètre, la force G ou l'alignement sur la piste.

La notation hors ligne utilise donc :

- Les points de contrôle obligatoires pendant le vol.
- Les points de passage obligatoires de la route lorsque le type de vol les inclut.
- Les données du debriefing final.
- La qualité d'atterrissage choisie par l'utilisateur.
- Les problèmes signalés, comme une approche instable ou d'autres difficultés.
- La durée de vol et la vraisemblance de la route.
- La ponctualité.
- Le score de confiance.

### Les points de contrôle hors ligne comptent

Les vols hors ligne ne se saisissent pas uniquement à la fin.

Vous devez progresser dans le vol dans FlyHub et effectuer les points de contrôle obligatoires au fur et à mesure. Selon le vol, cela peut inclure :

- Le préparatif de vol.
- Le repoussage ou la préparation du départ.
- Le décollage.
- Les points de contrôle en route.
- L'atterrissage.
- Stationné ou terminé.

Des points de contrôle manquants, un timing irréaliste ou le non-respect du déroulement attendu peuvent réduire la confiance et l'XP.

### Debriefing hors ligne

À la fin d'un vol hors ligne, FlyHub demande les informations de debriefing dont il a besoin pour noter le vol.

Cela peut inclure :

- La durée réelle du vol.
- La qualité de l'atterrissage.
- Les problèmes opérationnels.
- Toute information complémentaire demandée par le déroulement du vol.

<Warning>
Le debriefing doit correspondre à ce qui s'est réellement passé. Saisir un debriefing parfait pour chaque vol ne protégera pas automatiquement le score si le timing, les points de contrôle ou la vraisemblance de la route ne sont pas cohérents.
</Warning>

### Multiplicateur d'XP hors ligne

Les vols hors ligne utilisent un multiplicateur d'XP réduit, par souci d'équité.

Le multiplicateur dépend :

- De votre score de confiance hors ligne.
- Du fait que les points de contrôle ont été effectués correctement.
- Du caractère plausible de la durée de vol.
- De la cohérence de la progression sur la route.
- De la ponctualité.
- De la qualité du debriefing.

Les vols hors ligne à confiance élevée peuvent rapporter plus d'XP que ceux à faible confiance, mais l'XP hors ligne reste plafonnée en dessous d'un vol en ligne entièrement vérifié.

Consultez [Mode manuel et hors ligne](/fr/manual-mode) pour le guide du suivi hors ligne étape par étape.

## SimRate et compression du temps

FlyHub peut réduire l'XP lorsqu'un vol est terminé beaucoup plus vite que prévu.

Pour les vols en ligne disposant de données de plan suffisantes, FlyHub compare :

- Le temps en l'air prévu.
- Le temps en l'air réel.

Si le temps en l'air réel est trop court, FlyHub considère le vol comme compressé dans le temps et réduit l'XP. Plus la compression est importante, plus la réduction est grande.

Ce contrôle vise à garder l'XP équitable entre les pilotes qui volent la route normalement et ceux qui la traversent à toute vitesse.

## Bonus réseau

FlyHub peut attribuer un bonus d'XP de +10 % pour les vols VATSIM ou IVAO vérifiés.

Pour recevoir le bonus :

- Ajoutez votre CID VATSIM ou votre VID IVAO dans les Paramètres.
- Volez en ligne sur ce réseau.
- Assurez-vous que FlyHub peut faire correspondre votre compte réseau au vol.
- Restez connecté pendant au moins 80 % du vol.

Si l'identifiant réseau est absent, erroné, ou si vous n'étiez pas en ligne assez longtemps pendant le vol, le bonus peut ne pas s'appliquer.

## Grades

L'XP fait progresser votre grade de pilote en Vol libre.

| Grade | XP nécessaire |
| :--- | :--- |
| Cadet | 0 |
| Copilote junior | 2 500 |
| Copilote | 7 500 |
| Copilote senior | 17 500 |
| Commandant junior | 35 000 |
| Commandant | 65 000 |
| Commandant senior | 115 000 |
| Commandant instructeur | 190 000 |
| Chef pilote | 300 000 |
| Commandant de flotte | 475 000 |
| Légende | 750 000+ |

Les grades apparaissent sur votre profil et peuvent aussi influencer les badges, l'affichage du profil et le statut au sein de la communauté.

## Erreurs courantes de notation

Voici les raisons les plus fréquentes pour lesquelles un vol obtient un score inférieur à celui attendu :

- Atterrir en douceur mais trop loin sur la piste.
- Flotter pour chercher un toucher très doux.
- Toucher hors axe.
- Sortir de la piste pendant la course à l'atterrissage.
- Oublier la balise, les stroboscopes ou les feux de navigation.
- Garder le train sorti trop longtemps après le décollage.
- Décoller avec une masse supérieure aux limites de l'OFP.
- Décoller avec moins de carburant que ce que l'OFP exigeait.
- Atterrir en dessous de la réserve de carburant de l'OFP.
- Rouler trop vite au roulage de départ ou d'arrivée.
- Partir en avance ou en retard en Mode Carrière.
- Faire une approche instable sous 1 000 pieds AGL.
- Rebondir à l'atterrissage.
- Régler le mauvais altimètre.
- Utiliser le SimRate ou compléter la route de façon irréalistement rapide.
- Oublier des points de contrôle hors ligne.
- Saisir des données de debriefing hors ligne qui ne correspondent pas à la route ou au timing.

<Tip>
La meilleure façon d'améliorer votre score est de voler la procédure complète proprement : planifiez le vol, utilisez le bon mode de suivi, volez stable, gérez les systèmes de l'avion, atterrissez dans la zone de toucher, restez sur la piste et examinez le rapport de vol après coup.

</Tip>

## Voir aussi

<CardGroup cols={2}>
  <Card title="Profil et carnet de vol" icon="book-open" href="/fr/profile-logbook">
    Ouvrez une entrée de vol et consultez son rapport.
  </Card>
  <Card title="Mode manuel et hors ligne" icon="clipboard-check" href="/fr/manual-mode">
    Le suivi hors ligne et les points de contrôle, étape par étape.
  </Card>
  <Card title="Classement" icon="trophy" href="/fr/leaderboard">
    Voyez comment se classent votre XP et vos scores.
  </Card>
  <Card title="OFP SimBrief" icon="file-text" href="/fr/simbrief-ofp-generation">
    Générez l'OFP utilisé pour les contrôles de masse et de carburant.
  </Card>
</CardGroup>
