# Cas d’usage

Les principaux cas d’usage SIRI, dans un environnement national
français, sont synthétisés dans la suite de ce paragraphe. Ils sont
détaillés dans le document d’accompagnement.

Cette liste des cas d’usage ne se veut **pas exhaustive** et peut être
complétée localement pour répondre à des besoins spécifiques.

Pour chaque cas d’usage, une **préconisation** de services SIRI à
implémenter est présentée en conclusion du paragraphe. Les
préconisations s’appuient sur les ‘bonnes pratiques’ d’implémentation
SIRI.

Dans ce cadre, chaque service SIRI d’un cas d’usage est qualifié
‘Indispensable’ ou ‘Facultatif’.

- Indispensable : indique que, pour le cas d’usage identifié, le respect
  des bonnes pratiques d’implémentation tend à l’utilisation de ce
  service. Dans le cas ou un autre service SIRI serait retenu,
  l’implémentation sortirait du contexte d’utilisation et correspondrait
  alors un autre cas d’usage.

- La non-implémentation d’un service ‘Indispensable’ ne veut pas dire
  que cette implémentation n’est pas conforme au profil SIRI France,
  seule la conformité aux règles de gestion et aux règles
  d’implémentation des services le sont.

- ‘Facultatif’ : indique que le service SIRI peut être utilisé en
  complément du ou des services SIRI obligatoires mais que le cas
  d’usage peut être respecté sans son implémentation.

## Diffusion inter systèmes

Ce cas d’usage doit permettre à différents systèmes de transport
d’échanger des flux d’information relatifs à l’information voyageur. Ces
échanges leur permettent de réaliser des traitements de cette
information indépendamment les uns des autres et en parfaite cohérence.

Dans ce cadre, SIRI permet l’échange d’informations multimodales et
multi opérateurs. Ces flux ne sont pas à destination directe des
usagers.

Les systèmes concernés peuvent être des SAE, des SIV, des systèmes
d’affichage, …

Cet alignement repose sur un échange préalable de données théoriques
(topologie et offre de transport) qui sont mises à jour entre les
différents systèmes interconnectés via SIRI.

Ces échanges s’appuient sur le protocole de communication SIRI définis
dans la partie 2 de la spécification.

### Diffusion Terminaux légers

Il s'agit ici de permettre à un utilisateur d'accéder aux informations
horaires temps réel (prochains passages avec indications de ligne, de
direction, ainsi que les éventuels messages) pour n’importe quel point
d’arrêt, indépendamment du transporteur, et ce à partir d'un terminal
mobile de type téléphone portable.

Ce service pourra ainsi être utilisé sur le réseau (à l'arrêt dans le
cas où il n'y aurait pas d'afficheur, permettant ainsi à l'exploitant de
mettre le service à disposition sans que les coûts ne soient trop
importants, autorisant ainsi plus facilement la couverture de ligne ou
zones à faible fréquentation) ou hors réseau (pour synchroniser son
départ avec l'arrivée du train ou du bus par exemple).

SIRI est ici utilisé pour permettre au système de présentation qui gère
le dialogue avec les terminaux mobiles d'accéder aux informations
horaires temps réel de prochain passage.

Ce cas d'utilisation peut être généralisé à un accès avec tout autre
type de terminal, en particulier via un accès de type Web, pour diffuser
les informations horaires et les informations de perturbation.

## Centrale de mobilité

Les centrales de mobilité prennent en compte les transports en commun
sur une échelle relativement large, impliquant ainsi quasi
systématiquement plusieurs transporteurs.

L'un des services clés de ce type de centrale de mobilité est souvent le
calcul d’itinéraires, qui se limite de moins en moins à la prise en
compte des horaires théoriques (pour cause d’indisponibilité des
données, et non pour des raisons techniques).

La prise en compte des informations temps réel est un besoin qui, dans
ce contexte, s'exprime à deux niveaux:

1.  la prise en compte des perturbations (prévues, c'est-à-dire connues
    plus ou moins longtemps avant le départ, ou inopinées) pour, d'une
    part, les signaler à l'usager et, d'autre part, lui proposer des
    solutions alternatives lui permettant de « sécuriser » son trajet,

2.  la prise en compte des informations horaires temps réel pour
    optimiser le déplacement (le train que l'on ne pensait pas pouvoir
    prendre à une correspondance devient disponible suite à un léger
    retard ou encore un retard trop important impliquant une
    modification de l'itinéraire, etc).

L'apport de la norme SIRI est ici clairement de permettre aux SAE de
diffuser vers la centrale de mobilité l'ensemble des informations temps
réel nécessaires pour la mise en place des services.

## Gestion des perturbations

La prise en compte des perturbations telle qu'elle est souvent mise en
oeuvre dans les systèmes actuels se limite souvent à un message textuel
libre ou pré-formaté et associé à un arrêt, une ligne, un itinéraire ou
une mission. La norme SIRI permet de transmettre la perturbation de
manière codifiée ; elle permet :

- de décrire finement la cause de la perturbation,

- de lister les conséquences liées à cette perturbation,

- de permettre une prise en compte par un calculateur d’itinéraires,

- de générer automatiquement des messages, avec prise en compte du type
  de périphérique (petits messages pour les SMS, longs messages pour le
  Web, etc.) ou de générer ces messages en plusieurs langues (il ne
  s’agit naturellement pas d’une fonction de SIRI mais d’une fonction
  qui pourra être mise en œuvre par l’émetteur ou par le récepteur sur
  la base des données structurées),

- d'associer la perturbation à un tronçon de ligne,

- de gérer des périodes de validité complexes (i.e. : du lundi au
  vendredi de 8 h à 18 h),

- de mettre à jour le « fil de perturbation » en ayant la possibilité
  d’identifier les mises à jour d'une perturbation.

## Information PMR

Informer les PMR ou toute personne ayant des besoins particuliers (en
particulier les handicaps auditifs, visuels, moteurs, etc., mais aussi à
tous les besoins particuliers comme « utilisation d'une poussette »,
« lourdement chargé en bagage », « jambe dans le plâtre », etc.) est un
besoin avéré.

Ce type de besoin comporte une composante temps réel afin de pouvoir
informer sur l'état des équipements et des services (i.e. :
disponibilité ou non d'un ascenseur, d'un escalier mécanique, d'une
palette, d'un dispositif visuel, etc.).

Sur la base des services SIRI, des systèmes d'acquisition et de
supervision ou des systèmes impliquant une saisie par un opérateur (la
vérification d'état des équipements est aujourd'hui réalisée de façon
manuelle dans de très nombreux cas) peuvent diffuser leurs informations
de perturbation.

## Concentrateur

Les concentrateurs permettent de rassembler au sein d’un même système un
ensemble d’informations voyageur d’origine et de formes diverses dans un
format pivot (en principe conforme aux concepts Transmodel) pour les
mettre à disposition de systèmes clients.

Le flux entrant et sortant du concentrateur peuvent s’appuyer sur SIRI.
En général les systèmes historiques peuvent fournir aux concentrateurs
les informations dans des formats autres, le concentrateur redistribuant
les données en utilisant SIRI :

- les centrales de mobilité,

- les systèmes pour les agents sur le terrain,

- les afficheurs,

- des terminaux dédiés (système prévu spécifiquement pour gérer un type
  de handicap),

- etc.