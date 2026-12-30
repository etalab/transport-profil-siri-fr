# Description du profil d’échange

## Conventions

Les parties ci-après présentent les services retenus dans le cadre
du profil SIRI France d’un point de vue « description technique des
messages ».

Le principe de ces services a déjà été présenté en amont dans ce
document, ce qui est présenté ici correspond aux tableaux détaillés des
services que l'on trouve dans le document « SIRI-Partie 3 », traduit en
français (seules les descriptions sont traduites, les noms des éléments
et leurs types restent en anglais, car c'est ainsi qu'on les retrouvera
dans l'échange XML) et précisant l'utilisation des différents champs, le
maintien ou non de leur caractère facultatif, etc.

- <span class="mark">Les éléments retenus pour le profil sont surlignés
  en Gris.</span>

- Les éléments non retenus pour le profil sont en
  <span class="m_excl">texte masqué surligné bleu</span>

- Les éléments ne comportant aucune marque font partie du profil
  conformément aux spécifications de la norme SIRI.

L’ensemble des services présentés s’appuie sur la norme SIRI en version
2.3.

Des mises à jour de version de SIRI pourront être envisagées, au fur et
à mesure des évolutions et corrections de SIRI. Toutefois, la prise en
compte d’une nouvelle version de SIRI ne pourra être réalisée que si
elle a été validée par une mise à jour du présent document.

## Règles de gestion du profil

Le present profil contient un ensemble de règles de gestion applicables.
Ces règles de gestion sont présentées sous forme tabulaire et
numérotées.

| Numéro | <span class="mark">Intitulé de la règle</span> |
|--------|------------------------------------------------|

<span class="mark">Des textes explicatifs viennent compléter les règles
d’application du profil FR</span>.

## Conventions & Représention des messages

Les messages constituant ce profil d'échange sont décrits en adoptant un
formalisme tabulaire. Les tableaux proposent ces colonnes:

<table class="mark">
<colgroup>
<col style="width: 15%" />
<col style="width: 14%" />
<col style="width: 14%" />
<col style="width: 21%" />
<col style="width: 34%" />
</colgroup>
<tbody>
<tr>
<th>Classification</th>
<th>Nom de l’élement</th>
<th>Min :<br />
Max</th>
<th>Type de données</th>
<th>Description</th>
</tr>
</tbody>
</table>

La structure des tableaux présentée ici est exactement la même que celle
des tableaux des documents SIRI de référence ceci afin de simplifier le
passage d'un document à l'autre.

Les tableaux sont simplement complétés et enrichis des informations
propres au profil SIRI France.

Une description détaillée de la structure de ces tableaux est présentée
dans le document « SIRI- partie 1 - 4.3-Notation pour les structures de
modélisation XML des messages SIRI ».

Pour mémoire les principaux éléments présentés sont les suivants :

- Dans la documentation SIRI, les structures sont présentées sous forme
  tabulaire. L'en-tête des colonnes est supposé connu et n'est donc pas
  systématiquement répété.

- Les tableaux utilisent un ensemble de conventions pour les éléments
  XML et leurs contraintes.

Les éléments constitutifs de ces tableaux sont présentés ci-dessous.

### Classification (Organisational Group label)

Cette première colonne précise la catégorie de l'élément, par exemple
‘*Payload’* (qui se traduit littéralement par « charge utile », et
correspond à la description de l'objet lui-même indépendamment de toute
donnée d'accompagnement, et autres en-têtes).

Par exemple :

- Attributes,

- Log,

- Endpoint,

- Status,

- Payload.

### Nom de l'élément (*Element Name*)

Cet élément correspond naturellement au nom de l'élément présenté. Si
l'élément appartient à une structure complexe, le nom de l'élément père
(ou racine) est présenté en haut du tableau.

La notation « :: » fait référence à un groupe d'éléments défini à un
autre endroit du document (la colonne Type de Données permettra de
retrouver cette définition).

Dans les cas d'éléments composés, une indication « voir ci-dessous »
figure dans la colonne type et les sous-éléments sont présentés en
dessous avec une indentation (c'est le cas de ***ErrorCondition*** cf
3.2.5).

### Cardinalité et choix (Multiplicity & Choice (Min:Max))

Cette colonne précise la cardinalité de l'élément sous la forme :

- \[nombre minimal d'occurrences\]:\[nombre maximal d'occurrences\],

- Un nombre d'occurrence valant « \* » signifie « nombre illimité ».

Si cet indicateur est préfixé d'un tiret (par exemple « –1:1 ») cela
signifie qu'il faut choisir un élément (ou plusieurs) parmi une liste
indiquée (‘choice’ au niveau XSD).

Si la cardinalité SIRI est précisée pour le profil SIRI France, cela
sera aussi noté, en complément dans cette colonne et
<span class="mark">surligné en gris.</span>

Les différentes possibilités d'exprimer la cardinalité sont donc les
suivantes :

- En noir sur fond blanc : la cardinalité est celle spécifiée par le
  document normatif SIRI (en particulier, toutes les notations de type «
  1:1 » ou « 1:\* » signifient que le champ est obligatoire). Ces champs
  font partie du profil SIRI France.

- En noir <span class="mark">surligné en gris</span>: la cardinalité du
  document normatif SIRI est précisée par le profil SIRI France (pour
  rendre un champ facultatif obligatoire ). C'est alors la version
  <span class="mark">surlignée en gris</span> qui s'applique.

- En noir <span class="m_hub">surligné en vert</span> : la cardinalité du
  document normatif SIRI est précisée par le profil SIRI France pour la
  mise en place des concentrateurs . En effet, les concentrateurs ont
  des spécificités, en particulier en terme de volumétrie et de mise en
  cohérence de données multi-sources qui nécessitent certaines
  adaptations par rapport au cas général. Les commentaires y attenant
  seront aussi surlignés en vert.

### Type de données (*Data Type*)

Cette colonne indique le type de l'élément:

- soit un type simple (SIRI ou XSD) comme *Positive­DurationType* ou
  *xsd:dateTime*

- soit un type structuré, signalé par +*Structure* (la définition de la
  structure porte alors le nom de l'élément suffixé par le terme
  **Structure**),

- les références (par identifiant) sont signalées, sous la forme
  *OperatorCodeRef* (référence à un opérateur, dont on fournit le code
  ou identifiant, dans ce cas),

- dans le cas des énumérations, la liste des valeurs est indiquée
  (éléments séparés par une barre verticale : « **\|** »),

- Pour les types les plus classiques, l'abréviation est autorisée quand
  le nom est long (*NLString* pour *NaturalLanguageString* ou *Error*
  pour *ErrorStructure*).

  Ce type permet de définir les chaines de caractères associées à une
  langue. La structure est la suivante :

<div class="no_h">

| NaturalLanguageStringStructure |
|--------------------------------|

</div>

<table>
<colgroup>
<col style="width: 18%" />
<col style="width: 14%" />
<col style="width: 9%" />
<col style="width: 14%" />
<col style="width: 42%" />
</colgroup>
<thead>
<tr class="header">
<th></th>
<th>Name</th>
<th>Type</th>
<th>Cardinality</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>attribute</td>
<td>Xml :lang</td>
<td>string</td>
<td>0 :1</td>
<td><p>La langue doit etre spécifiée sous la forme d’un code de 3 lettre
conformément à l’ISO 639-3 ou un code sur 2 caractères conformément à
l’ISO 639-1RFC 1766.</p>
<p>Par défaut interprété comme «FRA». Si la langue n’est pas le francais
ce champ <strong>DOIT</strong> être renseigné.</p></td>
</tr>
<tr class="even">
<td>Element</td>
<td>(element content)</td>
<td>String</td>
<td>1:1</td>
<td>Texte du message.</td>
</tr>
</tbody>
</table>

### Description (Description)

On trouve dans cette colonne la description textuelle de l'élément.

Le tableau ci-dessous est un exemple de tableau SIRI (**non traduit**
pour celui-ci, étant donné que son contenu n'a pas d'importance).

<table>
<colgroup>
<col style="width: 13%" />
<col style="width: 20%" />
<col style="width: 6%" />
<col style="width: 12%" />
<col style="width: 46%" />
</colgroup>
<thead>
<tr class="header">
<th><span id="_Toc5293745" class="anchor"></span>Classification</th>
<th>Nom de l’élement</th>
<th>Min :<br />
Max</th>
<th>Type de données</th>
<th>Description</th>
</tr>
<tr class="odd">
<th><em><strong>MyMessageResponse</strong></em></th>
<th></th>
<th></th>
<th><em>+Structure</em></th>
<th>Returns data for a MyMessage Request</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>Attributes</em></td>
<td><em><strong>srsName</strong></em></td>
<td>0:1</td>
<td><em>xsd:string</em></td>
<td>Default GML coordinate format for any spatial points defined in
response by Coordinates parameter.</td>
</tr>
<tr class="even">
<td><em>Log</em></td>
<td><em><strong>Response­Timestamp</strong></em></td>
<td><strong>1:1</strong></td>
<td><em>xsd:dateTime</em></td>
<td>Time individual response element was created.</td>
</tr>
<tr class="odd">
<td><em>Endpoint</em></td>
<td><em><strong>Producer­Ref</strong></em></td>
<td>0:1</td>
<td><em>Participant­Code</em></td>
<td>Participant reference that identifies producer of data. May be
available from context.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>:::</strong></em></td>
<td>0:1</td>
<td><em>MyAdd­Group</em></td>
<td>MyAddress Group elements. See section 101.0.</td>
</tr>
<tr class="odd">
<td><em>Status</em></td>
<td><em><strong>Status</strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td>Whether the complete request could be processed successfully or not.
Default is <em>true</em>.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Error­Condition</strong></em></td>
<td>0:1</td>
<td><em>See below</em></td>
<td>Description of any error or warning conditions that apply to the
overall request.</td>
</tr>
<tr class="odd">
<td></td>
<td>➞ <em>choix</em></td>
<td>-1:1</td>
<td></td>
<td>One of the following error codes.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>a) Capability­Not­Supported­Error</strong></td>
<td>0:1</td>
<td><em>+Error</em></td>
<td>Capability not supported.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>b) Other­Error</strong></td>
<td>0:1</td>
<td><em>+Error</em></td>
<td>Error other than a well defined category.</td>
</tr>
<tr class="even">
<td></td>
<td>➞ <em><strong>Description</strong></em></td>
<td>0:1</td>
<td><em>Error­Description</em></td>
<td>Description of Error.</td>
</tr>
<tr class="odd">
<td><em>Payload</em></td>
<td><em><strong>Expected</strong>­<strong>Life</strong>­<strong>Time</strong></em></td>
<td><strong>1:1</strong></td>
<td><em>Positive­Duration­Type</em></td>
<td>How long I expect to live. Time interval.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>MyWay</strong></em></td>
<td>0:1</td>
<td><em>foo | bar</em></td>
<td>Which way I did it. Default is ‘<em>foo’</em>.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Xxx­Delivery</strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td>See SIRI Part 3 – Functional Service.</td>
</tr>
</tbody>
</table>

### Indentation des données

La représentation des données imbriquées est représentée en utilisant
les symboles ➞ et ⇉ pour indiquer le niveau d’imbrication.

| **Nom**              | **Card** | **Type**   | **Description**                                                                                               |
|----------------------|----------|------------|---------------------------------------------------------------------------------------------------------------|
| **Donnée Niv 1**     |          | +Structure | Cette information est constituée des structure « Donnée 1 Niv 2 » et « Donnée 2 Niv 2 »                       |
| ➞ **Donnée 1 Niv 2** | 1:\*     | +Structure | « Donnée 1 Niv 2 » définie par ailleurs                                                                       |
| ➞ **Donnée 2 Niv 2** | 1:\*     | +Structure | « Donnée 2 Niv 2 » est une structure constituée de « Donnée 1 Niv 3 » et « Donnée 2 Niv 3 » definies ci-apres |
| ⇉ **Donnée 1 Niv 3** | 0:1      | Type 1     | Donnée de « Donnée 2 Niv 2 »                                                                                  |
| ⇉ **Donnée 2 Niv 3** | 0:1      | Type 2     | Donnée de « Donnée 2 Niv 2 »                                                                                  |

# Protocoles d’échange des données SIRI

Les échanges de données SIRI entre Systèmes reposent l’echange de
fichiers XML via la mise en œuvre du protocole SOAP. A noter que la mise
en œuvre d’une interface SIRI Lite repose sur des échanges de fichiers
XML ou JSON via une API REST.

Dans le cadre d’autres usages type OPEN DATA, l’utilisation d’autres
mécanismes est possible : message broker type MQTT, XML sans SOAP, API
REST, ….

## Choix du profil SIRI France

### Gestion des abonnements

La spécification SIRI propose une couche de communication très complète
(décrite dans le document « part-2: Communications infrastructure »),
mais qui, comme le reste de la spécification, est ouverte et nécessite
un certain nombre de précisions dans le cadre du profil France.

Ainsi, la norme SIRI propose deux méthodes pour accéder à l'information
:

* 1 - Les **requêtes directes**, générant immédiatement une, et une seule,
    réponse portant les informations demandées ;
* 2 - Un mécanisme d'abonnement où la même requête est soumise, mais pour laquelle on recevra régulièrement des mises à jour des informations au fur et à mesure de leur évolution. Ce mécanisme d'abonnement propose lui-même deux variantes:
  * a) un mécanisme de notification à deux phases (fetched delivery) : lors d'une évolution des données on reçoit une indication de « mise à jour disponible » et on peut alors aller chercher les données en question auprès du serveur, via une nouvelle requête ;
  * b) un mécanisme de notification à une phase (direct delivery) : lors d'une évolution des données on reçoit directement les données mises à jour.

<table class="no_h">
<colgroup>
<col style="width: 7%" />
<col style="width: 92%" />
</colgroup>
<thead>
<tr class="header">
<th>R001</th>
<th><mark>Dans le cadre du profil SIRI France, tout système implémentant
SIRI devra impérativement, lorsqu’implémenter, utiliser le <u>mécanisme
de requête directe</u>.</mark></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>R005</td>
<td><p><mark>De même, tout nouveau système (en particulier les
concentrateurs) devra proposer un service d’abonnement conformément à la
table suivante :</mark></p>
<table>
<colgroup>
<col style="width: 27%" />
<col style="width: 40%" />
<col style="width: 31%" />
</colgroup>
<thead>
<tr class="header">
<th><p>Mécanisme</p>
<p>Service SIRI</p></th>
<th>Abonnement/Notification</th>
<th>Requête/Réponse</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>SM</td>
<td>Facultatif</td>
<td>Facultatif</td>
</tr>
<tr class="even">
<td>ET</td>
<td>Obligatoire</td>
<td>Facultatif</td>
</tr>
<tr class="odd">
<td>VM</td>
<td>Obligatoire</td>
<td>Facultatif</td>
</tr>
<tr class="even">
<td>SX</td>
<td>Facultatif</td>
<td>Facultatif</td>
</tr>
<tr class="odd">
<td>GM</td>
<td>Facultatif</td>
<td>Facultatif</td>
</tr>
<tr class="even">
<td>FM</td>
<td>Facultatif</td>
<td>Facultatif</td>
</tr>
</tbody>
</table></td>
</tr>
<tr class="even">
<td>R010</td>
<td><mark>Ce mécanisme d'abonnement sera mis en oeuvre en implémentant
impérativement le mécanisme de notification à une phase (moins
consommateur en bande passante réseau, et plus simple à mettre en oeuvre
que le mécanisme à deux phases).</mark></td>
</tr>
<tr class="odd">
<td>R015</td>
<td><mark>De plus, dans le cadre des abonnements, SIRI propose une
gestion des confirmations de réception (lorsque l'on reçoit une
notification, on répond avec un acquittement pour confirmer au serveur
que les données ont bien été reçues) : cette <strong>possibilité n'est
pas retenue</strong> dans le cadre du profil France</mark></td>
</tr>
</tbody>
</table>

<span class="mark">En effet les protocoles de transport permettent
aujourd’hui de s’assurer qu’une requête a bien été transmise, ce qui
supprime tout besoin d’acquittement (il suffit donc de tester le code
retour de l’appel fonctionnel SOAP).</span>

### Gestion de la segmentation des messages

<span class="mark">La spécification SIRI offre la possibilité de
segmenter les messages (découper un grand message en un ensemble de
messages plus petits, qu'il faudra ré-assembler).</span>

<div class="no_h">

| R020 | <span class="mark">La segmentation des messages peut être intéressante si les échanges sont réalisés sur des réseaux de communication fortement contraints, mais ne présente pas d'intérêt dans le cadre du profil France, et n'est donc **pas retenue**.</span> |
|------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

</div>

### Vérification de la disponibilité des partenaires

Lors d'un échange, il est important de savoir si le système avec lequel
on « dialogue » est disponible ou non. Cela est particulièrement
important si un mécanisme d'abonnement est mis en place de façon à
pouvoir faire la différence entre le fait de ne pas recevoir de mise à
jour parce qu'il n'y a pas d'évolution des données, et le fait de ne pas
recevoir de mises à jour parce que le système distant est « en panne »
(ou qu'il y a un problème réseau -. ou toute autre défaillance).

Pour ce faire, la spécification SIRI propose deux mécanismes afin
d’assurer cette surveillance :

1)  Le « check Status » (requête de vérification d'état) : une requête
    spécifique permet de demander au système distant, quand on le
    souhaite, s’il est bien disponible. On déclare le système distant
    indisponible si l'on ne reçoit pas de réponse ou si l'on reçoit une
    erreur en réponse (ce mécanisme est similaire au « ping »
    classiquement utilisé sur les réseaux IP).

2)  Le « heartbeat » (battement de cœur) qui consiste à ce que chacun
    des systèmes émette régulièrement (à intervalle paramétrable) un
    message signalant qu'il est disponible. Si l'on ne reçoit pas ce
    message pendant une durée supérieure au délai paramétré, c'est que
    la communication avec le système distant n'est plus possible.

<table class="no_h">
<colgroup>
<col style="width: 7%" />
<col style="width: 92%" />
</colgroup>
<thead>
<tr class="header">
<th>R025</th>
<th><p><mark>Dans le cadre du profil SIRI France, le <u>mécanisme de
requête de vérification d'état</u> (service CheckStatus) est retenu.
Tout serveur SIRI devra donc implémenter ce mécanisme.</mark></p>
<p><mark>Par contre cela n’est pas une obligation pour les clients :
cela pourra toutefois être envisagé dans la cadre de la gestion
d’abonnement pour vérifier la disponibilité d’un abonné.</mark></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>R030</td>
<td><mark>Les implémentations devront toutefois s'engager à appeler
régulièrement la requête de vérification d'état, au moins dès qu'elles
n'ont plus eu d’échange avec le système distant depuis un certain temps
(fixé par défaut à cinq minutes).</mark></td>
</tr>
</tbody>
</table>

### <span class="mark">Structure du CheckStatus</span>

<span class="mark">Dans le cadre du profil SIRI France :</span>

<div class="no_h">

| R035 | <span class="mark">Le champ facultatif au niveau SIRI «Status» sera toujours présent, dans le profil France, et égal à « true » si le système est parfaitement opérationnel, et à « false » s’il est en mesure de recevoir les requêtes, mais dans l'impossibilité d'y apporter une réponse (contact avec le gestionnaire de données perdu, etc.)</span> |
|------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| R040 | <span class="mark">Le champ facultatif au niveau «ErrorCondition» reste facultatif, au niveau du profil France, si aucune erreur n’est détectée, mais devra obligatoirement être présent et instancié à chaque fois qu'une erreur sera détectée.</span>                                                                                                  |
| R045 | <span class="mark">Les champs facultatifs de «SuccessInfoGroup» restent facultatifs.</span>                                                                                                                                                                                                                                                              |
| R050 | <span class="mark">Le champ facultatif au niveau SIRI «ServiceStartedTime» sera toujours présent dans le profil France, et instancié avec l'heure du dernier démarrage du système.</span>                                                                                                                                                                |

</div>

### Utilisation des WSDL

Les WSDL introduites ci-dessus, permettent de décrire complètement
l'interface des services SIRI dans le contexte de Web Service de type
SOAP.

<div class="no_h">

| R055 | <span class="mark">Dans le cadre du profil France, seuls les encodages *RPC-Literal* et *Document-Literal-Wrapped* sont supportés.</span> |
|------|-------------------------------------------------------------------------------------------------------------------------------------------|

</div>

### Gestion des filtres multiples

Lors de la constitution d'une requête, les différents paramètres
permettent, entre autres, de définir un filtre pour que le client ne
puisse recevoir que les données qui lui sont utiles (« les 3 prochains
passages à l'arrêt AAA dans la direction DDD», « le prochain passage à
l'arrêt BBB », « toutes les informations temps réel pour la ligne LLL »,
etc.).

La gestion d’abonnement utilise le même mécanisme. Le cas des
abonnements est un peu particulier car on peut, par exemple, souhaiter
être abonné avec plusieurs paramètres de filtrage:

- « les 2 prochains passages à l'arrêt AAA dans la direction DDD»

et

- « le prochain passage à l'arrêt BBB ».

Pour limiter les échanges sur le réseau ainsi que la surcharge de
traitement (overhead) pour la gestion de données, la norme SIRI propose
un mécanisme de filtres multiples permettant aux clients de recevoir,
dans une unique notification, les informations issues de l'ensemble des
abonnements : c'est le mécanisme de filtres multiples sur un abonnement.

<div class="no_h">

| R060 | <span class="mark">En cohérence avec le choix des notifications à une phase, le profil SIRI France retient ce <u>mécanisme de filtres multiples</u> qui devra donc être mis en œuvre à chaque fois que les services d'abonnement seront retenus (cela permettra de recevoir plusieurs informations dans une même réponse ou notification, et donc limiter le nombre de messages).</span> |
|------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

</div>

### Structuration XML

La spécification SIRI propose, la possibilité de « déstructurer »
l'arborescence XML pour la rendre « plate » (« flat XML »), et ce, afin
de simplifier la compatibilité avec certains systèmes existants.

<div class="no_h">

| R065 | <span class="mark">Cette option de XML à plat (« flat XML ») n'est pas retenue dans le cadre du profil SIRI France.</span> |
|------|----------------------------------------------------------------------------------------------------------------------------|

</div>

### Identification de la version de SIRI

<div class="no_h">

| R070 | <span class="mark">La version de SIRI utilisée dans le cadre du profil SIRI France est la version 2.1.</span> |
|------|---------------------------------------------------------------------------------------------------------------|

</div>

### Réseau et sécurité

<mark>Cette section du profil France est principalement dédiée à la sécurisation des échanges SIRI entre systèmes, soit les cas d'usage identifiés suivants : Diffusion inter Systèmes, Diffusion Terminaux légers, Centrale de mobilité, Gestion des perturbations, Information PMR et Alimentation d'un concentrateur.</mark>

<mark>La gestion de la sécurité et du contrôle d'accès n'est pas à proprement parler du ressort de SIRI, mais repose sur la couche de transport réseau retenue. Elle doit faire l'objet d'une étude par les reponsables de sécurité du réseau des systèmes échangeant des flux SIRI.</mark>

<mark>SIRI étant un protocole inter-systèmes, la sécurité des échanges sont souvent le fruit d'un accord entre les deux parties prenantes des échanges.</mark>

<div class="no_h">

| R075 | <span class="mark">A minima, la mise en place de filtres sur les adresses IP (ou des plages d'adresses IP), complétés par l'utilisation d'un canal crypté HTTPS, est recommandée.</span> |
|------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

</div>

<mark>Cette solution est peu coûteuse et simple à mettre en oeuvre, car elle ne repose que sur une configuration du serveur HTTP. À noter qu'elle n'est pas suffisante seule, elle doit s'accompagner de la mise en place des autres règles de sécurité standard.</mark>

<mark>Pour les entêtes HTTP, il est fortement conseillé d'utiliser la même structure standard pour tout échange au profil France de type 'X-Siri-Requestor' qui reprend la valeur du 'RequestorRef' (ou celle du 'ProducerRef' dans les notifications), se trouvant dans le contenu XML.</mark>

<mark>Une telle identification, avant la lecture du XML, permet de mettre en place toutes les mesures de sécurité nécessaires en amont du serveur SIRI et la lecture des échanges.</mark>

<mark>Le profil France recommande un paramétrage comme ci-dessous :</mark>

```xml
curl --header 'X-Siri-RequestorRef: diffusion-ecran' --header 'Content-Type: application/xml' -d@- https://serveur.link/exchange.point/siri <<XML
<?xml version='1.0' encoding='utf-8'?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
  <S:Body>
    <sw:CheckStatus xmlns:siri="http://www.siri.org.uk/siri" xmlns:sw="http://wsdl.siri.org.uk">
      <Request>
        <siri:RequestTimestamp>2025-01-27T16:32:13.860+01:00</siri:RequestTimestamp>
        <siri:RequestorRef>diffusion-ecran</siri:RequestorRef>
        <siri:MessageIdentifier>Test</siri:MessageIdentifier>
      </Request>
      <RequestExtension/>
    </sw:CheckStatus>
  </S:Body>
</S:Envelope>
XML
```

<mark>En outre, il est important de rappeler que les valeurs utilisées pour les éléments tels que 'RequestorRef' ou 'ProducerRef', etc. doivent être considérées comme des clés d'accès par les utilisateurs, appplications, etc. <strong>sauf en cas de valeurs publiquement diffusées comme pour l'open data</strong> alimentant le Point d'Accès National aux données de transport (PAN, transport.data.gouv). En tant que clés d'accès, elles doivent donc être créées, stockées, diffusées avec les règles de sécurité qui s'imposent pour ce genre d'objets.</mark>

<mark>Ces valeurs devraient également contenir des caractères aléatoires et il est conseillé qu'elles soient donc de la forme "fluxprive-Pu9kaosh2thu3pohs4chaeph" plutôt que "fluxprive".</mark>

<mark>En complément de ces éléments, on retrouve tous les éléments de sécurité classique du monde du Web : firewall, architecture avec DMZ, etc. Cependant ces éléments n'ont pas d’impact sur les échanges SIRI eux-mêmes et sont du ressort de chaque intervenant (points sur lesquels ils auront une parfaite autonomie).</mark>

<mark>Si certains souhaitent privilégier des mécanismes de sécurité plus robustes pour leurs flux privés, ils pourraient s'inspirer des recommandations faites par le profil [suisse](https://www.oev-info.ch/sites/default/files/2023-04/siri_realisation-guide_pt_ch_v0.9.0.pdf).</mark>

<div class="no_h">

| R080 | <span class="mark">Par contre, dans tous les cas, les services SIRI France seront accessibles à partir d'une liaison Web classique et ne nécessiteront donc pas la mise en place de liaisons spécialisées, d'abonnement à un gestionnaire de réseau spécifique, ni d'utilisation de réseaux point à point (RTC, etc.) sauf accord entre les parties.</span> |
|------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

</div>

Ces recommandations valent de façon générale pour tous les accès SIRI
indépendamment des cas d'utilisation : il est souhaitable que le mode
d'accès soit toujours le même, et sans lien avec l'usage qui sera fait
des données.

Si certains systèmes disposent déjà de mécanismes de gestion des accès
sécurisés et ne correspondent pas à la description ci-dessus (type VPN
par exemple), ils pourront être utilisés dans un premier temps de façon
à ne pas pénaliser les temps de développement (puisque cela n’entraîne
pas d’impact fonctionnel).

### Contrôle d'accès (niveau applicatif)

<mark>La norme SIRI impose que tous les messages échangés
contiennent l'identifiant de celui qui l'a émis.</mark>

<mark>Cet identifiant peut être utilisé pour réaliser un
contrôle d'accès pour, par exemple, ne permettre à un système distant de
n'accéder qu'à certaines lignes ou certains arrêts.</mark>

<div class="no_h">

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 92%" />
</colgroup>
<thead>
<tr>
<th>R085</th>
<th><p><mark>Dans le cadre du profil France, un tel contrôle sera
possible, mais ne pourra porter que :</mark></p>
<ul>
<li><p><mark>sur des <strong>arrêts</strong> identifiés,</mark></p></li>
<li><p><mark>des <strong>lignes</strong> identifiées,</mark></p></li>
<li><p><mark>des <strong>exploitants</strong> identifiés (accès à toutes
les informations fournies par un exploitant donné pour les cas où le
système SIRI propose des informations issues de plusieurs
exploitants).</mark></p></li>
</ul></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

</div>

<span class="mark">Les éventuelles informations de restrictions devront
être communiquées aux personnes en charge de la gestion et de
l'exploitation du système client concerné.</span>

<div class="no_h">

| R090 | <span class="mark">Toutefois, cet échange sera réalisé par courrier ou par mail, mais sans utiliser les structures d'autorisation (« ***permission structures »***) proposées par SIRI et dont l'implémentation ne correspond pas à un besoin exprimé en France (pour mémoire les « ***permission structures »*** permettent à un client de demander **dynamiquement** « quelles sont les informations auxquelles j'ai droit » -.).</span> |
|------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

</div>

### Gestion des erreurs

La gestion des erreurs constitue un point important, auquel SIRI apporte
une réponse claire et précise.

<div class="no_h">

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 92%" />
</colgroup>
<thead>
<tr class="header">
<th>R095</th>
<th><p><mark>Toute anomalie détectée par le serveur devra donner lieu à
la génération d'un message d’erreur précisant le problème (« service
SIRI non implémenté », « accès non autorisé », « service temporairement
indisponible », etc.).</mark></p>
<p><mark>De façon à être précise, toute réponse à une requête devra
indiquer si elle a pu être traitée normalement ou si une quelconque
erreur a été rencontrée.</mark></p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

</div>

Le tableau ci-dessous détaille chacun des codes d'erreur proposés par
SIRI :

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 71%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Erreur SIRI</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em><strong><mark>AccessNotAllowedError</mark></strong></em></td>
<td>Le demandeur n'a pas les droits lui permettant d'accéder à ce
service ou à ces données.</td>
</tr>
<tr class="even">
<td><em><strong><mark>AllowedResourceUsage­ExceededError</mark></strong></em></td>
<td>La requête est valide mais nécessite une charge trop importante pour
pouvoir être traitée.</td>
</tr>
<tr class="odd">
<td><em><strong><mark>BeyondDataHorizon</mark></strong></em></td>
<td>Les données ne sont pas disponibles pour la période demandée.</td>
</tr>
<tr class="even">
<td><em><strong><mark>CapabilityNotSupportedError</mark></strong></em></td>
<td><p>Le serveur ne supporte pas la fonctionnalité demandée.</p>
<p><mark>Le champ « CapabilityNotSupportedError » signalera une erreur
si un service optionnel non implémenté est sollicité.</mark></p></td>
</tr>
<tr class="odd">
<td><em><strong><mark>InvalidDataReferencesError</mark></strong></em></td>
<td>La requête contient des identifiants qui sont inconnus.</td>
</tr>
<tr class="even">
<td><em><strong><mark>NoInfoForTopicError</mark></strong></em></td>
<td>La requête est valide, mais aucune donnée correspondante n'est
disponible sur le serveur.</td>
</tr>
<tr class="odd">
<td><em><strong><mark>OtherError</mark></strong></em></td>
<td>Erreur autre que celles qui sont prédéfinies.</td>
</tr>
<tr class="even">
<td><em><strong><mark>ParametersIgnoredError</mark></strong></em></td>
<td>La requête contient des paramètres qui ne sont pas supportés par le
serveur : une réponse a été fournie, mais les paramètres non supportés
n'ont pas été pris en compte.</td>
</tr>
<tr class="odd">
<td><em><strong><mark>ServiceNotAvailableError</mark></strong></em></td>
<td>Le service est indisponible (mais toutefois capable de fournir cette
réponse …).</td>
</tr>
<tr class="even">
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><em><strong><mark>UnknownExtensionsError</mark></strong></em></td>
<td>La requête contient des extensions qui ne sont pas supportées par le
serveur : une réponse a bien été fournie mais sans tenir compte de ces
extensions.</td>
</tr>
<tr class="even">
<td><em><strong><mark>UnknownParticipantError</mark></strong></em></td>
<td><p>Le destinataire du message (requête) est inconnu.</p>
<p><em><u>Note</u></em>: cette erreur fait echo à la capacité de relais
de requête introduite par SIRI 2.</p></td>
</tr>
</tbody>
</table>

<span class="mark">Dans le cadre du profil SIRI France :</span>

<div class="no_h">

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 92%" />
</colgroup>
<thead>
<tr class="header">
<th>R100</th>
<th><p><mark>Pour les services fonctionnels, le champ facultatif «
<strong>Status</strong> » (dans le
<em><strong>DeliveryStatusGroup</strong></em> défini par la structure
<em><strong>AbstractServiceDeliveryStructure</strong></em> utilisée pour
les réponses de chacun des services) sera :</mark></p>
<ul>
<li><p><mark>toujours présent et égal à « <strong>true »</strong>
(valeur par défaut) si la requête a été traitée
normalement,</mark></p></li>
<li><p><mark>et à « <strong>false »</strong> sinon (dans le cas des
abonnements, un éventuel problème détecté, comme une indisponibilité
temporaire, donnera lieu à l'émission d'une notification sans données,
mais signalant le problème).</mark></p></li>
</ul></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

</div>

<span class="mark">Ce champ signale qu'un problème a été rencontré, et
non qu'il n'y a pas de réponse : il peut donc être positionné à
« **false »** alors qu'une information est bien retournée.</span>

<span class="mark">Plus particulièrement dans le cas de la réponse à un
GetSiri, on obtient un « **Status** » au niveau de l'entête global de la
réponse (dans le ***ServiceDeliveryRequestStatusGroup***) et un autre
pour chacune des réponses aux requêtes élémentaires (typiquement quand
on a utilisé GetSiri pour effectuer une interrogation sur toute une
liste d'arrêts. Dans ce cas aussi, un « **Status** » à « **false »**
dans l'entête signifie qu'il y a une des réponses portant une erreur, et
non qu'il n'y a pas de réponse.</span>

<div class="no_h">

| R105 | <span class="mark">Le champ facultatif « **ErrorCondition** » reste facultatif, mais devra être présent et instancié à chaque fois qu'une erreur sera détectée.</span>           |
|------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| R110 | <span class="mark">La liste des codes erreur à supporter dans le cadre du profil France est détaillée dans le tableau ci-dessous.</span>                                         |
| R115 | <span class="mark">S'il ne s'agit pas d'un service optionnel non implémenté, le champ « **OtherError** » précisera sous forme textuelle la nature de l'erreur rencontrée.</span> |

</div>

<div class="no_h">

| R120 | <span class="mark">Le champ facultatif « Description » reste facultatif et permettra juste de préciser l'erreur (les éléments fondamentaux étant précisés dans l'un des deux champs précédents). Il devra contenir une description de l’erreur ainsi que le champ incriminé, par exemple : "Erreur \[nom du champ\] : \[Raison de l’erreur avec valorisation reçue\]".</span> |
|------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| R130 | <span class="mark">De façon à systématiser les messages d'erreur, le champ « **OtherError** » sera structuré en débutant par un code prédéfini entre crochets, suivi d'un texte explicatif.</span>                                                                                                                                                                            |

</div>

<span class="mark">La liste des codes prédéfinis est la suivante
:</span>

- <span class="mark">**\[BAD_REQUEST\]** : impossible de décoder la
  requête.</span>

- <span class="mark">**\[BAD_PARAMETER\]** : la requête contient un
  paramètre inutilisable (le texte devra alors préciser le paramètre
  posant problème).</span>

- <span class="mark">**\[INTERNAL_ERROR\]** : erreur non identifiée,
  mais empêchant la fourniture d'un résultat.</span>

<div class="no_h">

| R135 | <span class="mark">De façon à assurer une homogénéité de comportement dans le traitement des erreurs, il est convenu des comportements suivants :</span> |
|------|----------------------------------------------------------------------------------------------------------------------------------------------------------|

</div>

| **<span class="mark">Erreur</span>**                              | **<span class="mark">Comportement</span>**                                                                                                                                 |
|-------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *<span class="mark">\[BAD_REQUEST\]</span>*                       | <span class="mark">Rejet complet de la requête, réponse erreur uniquement.</span>                                                                                          |
| ***<span class="mark">InvalidDataReferencesError</span>***        | <span class="mark">Rejet de la requête ; en cas de multiples requêtes, rejet de la seule requête en erreur.</span>                                                         |
| *<span class="mark">\[BAD_PARAMETER\]</span>*                     | <span class="mark">Rejet complet de la requête, réponse erreur uniquement.</span>                                                                                          |
| ***<span class="mark">ParametersIgnoredError</span>***            | <span class="mark">Réponse en ignorant le paramètre incriminé.</span>                                                                                                      |
| ***<span class="mark">NoInfoForTopicError</span>***               | <span class="mark">Réponse uniquement sur la base des informations effectivement disponibles (pas de réponse autre que l'erreur si aucune donnée n'est disponible).</span> |
| ***<span class="mark">ServiceNotAvailableError</span>***          | <span class="mark">Rejet complet de la requête, réponse erreur uniquement.</span>                                                                                          |
| ***<span class="mark">AccessNotAllowedError</span>***             | <span class="mark">Rejet complet de la requête, réponse erreur uniquement.</span>                                                                                          |
| *<span class="mark">\[INTERNAL_ERROR\]</span>*                    | <span class="mark">Réponse erreur uniquement.</span>                                                                                                                       |
| ***<span class="mark">AllowedResourceUsageExceededError</span>*** | <span class="mark">Réponse erreur uniquement.</span>                                                                                                                       |
| ***<span class="mark">BeyondDataHorizon</span>***                 | <span class="mark">Réponse erreur uniquement.</span>                                                                                                                       |
| ***<span class="mark">UnknownExtensionsError</span>***            | <span class="mark">Réponse uniquement sur la base des paramètres effectivement reconnus.</span>                                                                            |

<span class="mark">Il n'y a pas d'obligation pour un système d'être en
mesure de remonter chacune de ces erreurs.</span>

<div class="no_h">

| R140 | <span class="mark">Toutefois, en cas d'anomalie, les systèmes devront s'astreindre à utiliser le code correspondant au problème rencontré pour le signaler (et ce en rapport avec leurs capacités et limitations de détection d'anomalie, ce qui signifie qu'ils ne sont pas tenus de remonter une erreur qu'ils ne savent pas identifier).</span> |
|------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| R145 | <span class="mark">Les erreurs rencontrées devront de plus être conservées dans des fichiers (fichier type « log ») tant au niveau des systèmes serveurs que des systèmes clients, de façon à permettre une analyse « post-mortem » et d’envisager d'éventuels correctifs ultérieurs.</span>                                                       |
| R150 | <span class="mark">La durée minimale de conservation des fichiers « log » sera définie dans le cadre des projets ; on peut toutefois considérer que **3** mois est une valeur acceptable et **1** an une valeur maximale.</span>                                                                                                                   |

</div>

<span class="mark">La remontée d'erreur n'a en effet d'intérêt que si on
l’utilise pour comprendre et corriger les causes des anomalies. Cela
implique que ces erreurs soient reçues et traitées par les équipes
d’exploitation puis dispatchées, après une première analyse, vers les
partenaires, les industriels ou tout intervenant susceptible d’y
apporter un remède.</span>

<div class="no_h">

| R155 | <span class="mark">Dans le cas où une requête ne reçoit pas de réponse, une erreur pourra être déclarée. Cette anomalie sera mentionnée dans le « log » d'erreur du client. Le délai d'attente (« timeout » avant identification d'une panne) est fixé par défaut à une minute (cette valeur « par défaut » pourra être ajustée localement, notamment au regard du délai « normal » de rafraîchissement des données).</span> |
|------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| R160 | <span class="mark">*ATTENTION* : il est tout à fait possible que la réponse arrive finalement, mais après le délai imparti, le système client pourra alors décider de la prendre en compte ou de l'ignorer (à définir localement dans l'implémentation du système).</span>                                                                                                                                                   |

</div>

### Identification des services disponibles

<span class="mark">La norme SIRI offre la possibilité de demander à un
système la liste des services qu'il implémente (ceux qu’ils doivent
normalement implémenter, indépendamment des éventuelles pannes), ce qui
peut s'avérer utile du fait du caractère facultif d'implémentation de
certains services (se référer à la partie 1 pour la liste des services à
caractère obligatoire ou facultatif).</span>

<span class="mark">Il peut être utile pour des systèmes concentrateurs
de pouvoir demander à un système distant les services qu'il implémente
et ainsi se configurer automatiquement pour la gestion de
l'échange.</span>

<span class="mark">Toutefois, cela peut aussi être réalisé au travers
d'un simple mécanisme de configuration du serveur, qui sera de toute
façon indispensable pour identifier la liste des serveurs SIRI à
contacter (il suffit alors, pour chaque serveur, de préciser la liste
des services disponibles).</span>

<div class="no_h">

| R165 | <span class="mark">De façon à ne pas alourdir le développement des systèmes la possibilité de « **Capability Checking** » proposée par SIRI n'est pas retenue, au profit d'un système non dynamique basé sur des fichiers de configuration (l'aspect dynamique et automatique ne présente pas d'intérêt particulier dans le cadre France).</span> |
|------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

</div>

### Compression

<div class="no_h">

<table>
<colgroup>
<col style="width: 7%" />
<col style="width: 92%" />
</colgroup>
<thead>
<tr class="header">
<th>R170</th>
<th><p><mark>De façon à limiter la taille des messages, une compression
de type Gzip (proposée par SIRI) sera utilisée.</mark></p>
<p><mark>Dans le contexte de l'utilisation de SOAP sur le protocole
HTTP, elle sera mise en œuvre par les serveurs HTTP généralement par
simple configuration.</mark></p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

</div>

### Encodage des caractères

<div class="no_h">

| R175 | <span class="mark">Les différentes chaines de caractères présentent dans les données XML seront encodées exclusivement en UTF-8 (abréviation de l’anglais Universal Character Set Transformation Format - 8 bits sans Bit-Order-Mark (BOM)).</span> |
|------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

</div>

<span class="mark">Techniquement cela se traduira, si l'on souhaite
être explicite, par un `<?xml version="1.0"
encoding="UTF-8"?>` en entête du document. Mais cela n'est pas
indispensable car l'UTF-8 est la valeur par défaut quand l'encodage
n'est pas précisé.</span>

<span class="mark">Voir <https://fr.wikipedia.org/wiki/UTF-8> pour plus
de détail sur UTF-8.</span>

##  Modalité d'utilisation des versions

<span class="mark">Les principales règles d'utilisation des versions
sont les suivantes. Soit deux versions de profil N et N+ (N+ étant une
version postérieure à N).</span>

- <span class="mark">Un client N peut s'adresser à un serveur N+. Le
  serveur N+ peut alors :</span>

- <span class="mark">(*solution non recommandée*) Indiquer qu'il ne
  supporte pas cette version en utilisant le code d'erreur
  ***CapabilityNotSupportedError*** en précisant dans le champ
  ***CapabilityRef*** le numéro de version qui a été demandé (donc N
  ici),</span>

- <span class="mark">adapter sa réponse pour la rendre conforme à la
  version N,</span>

- <span class="mark">Transférer la requête à un serveur en version N (le
  "transfert" peut, techniquement, être réalisé de différentes façons,
  comme l'*URL Forwarding*, mais ceci relève du choix d'implémentation
  technique),</span>

- <span class="mark">Un client N+ ne peut pas s'adresser à un serveur N
  en demandant la version N+ (le serveur ne supportant pas cette version
  N+). Si toutefois cela se produisait et que le serveur soit en mesure
  de décoder la requête sans générer d'erreur, il est recommandé de
  répondre qu'il ne supporte pas cette version en utilisant le code
  d'erreur ***CapabilityNotSupportedError*** en précisant dans le champ
  ***CapabilityRef*** le numéro de version qui a été demandé (donc N+
  ici),</span>

- <span class="mark">Un client N+ peut s'adresser à un serveur N en
  demandant la version N. La réponse lui est alors retournée en version
  N.</span>

*<u>Note</u>*: Cette gestion de version n'est en rien incompatible avec
l'insertion d'un numéro de version dans l'URL d'accès au service (avec
éventuellement plusieurs URL si plusieurs versions sont disponibles). Ce
type de gestion des versions à travers les URL est à négocier entre les
partenaires impliqués dans l'échange.

## Gestion des versions du profil SIRI FR

<span class="mark">L’évolution des normes et du profil SIRI France dans
le temps nécéssite de définir les règles permettant d’identifier la
version d’un profil France SIRI.</span>

<span class="mark">Une compatibilité ascendante devra être assurée entre
les versions du profil. Il n'y a par contre aucune garantie de
compatibilité "descendante" : on peut assurer qu'un client de version
antérieure puisse toujours s'adresser à un serveur de version
postérieure, mais l'inverse ne peut être réalisé.</span>

<span class="mark">Le profil SIRI France intègre un mécanisme de gestion
de version qui a plusieurs objectifs:</span>

- <span class="mark">Permettre à un serveur de savoir suivant quel
  profil il doit répondre à une requête client (en supportant plusieurs
  versions ou en redirigeant les requêtes et donc sans contraindre
  tousles clients à changer de version en même temps que lui) ;</span>

- <span class="mark">Permettre à un serveur de signaler à un client
  qu'il ne supporte pas la version demandée (plutôt que de lui répondre
  avec une erreur) ;</span>

- <span class="mark">Permettre à un client de gérer les réponses d'un
  serveur d'une version antérieure.</span>

<span class="mark">Le principe de gestion de version est simple : il
s'appuie sur les identifiants de version proposés par SIRI dans les
en-têtes de toutes les requêtes de service (ce champ est disponible pour
chacune des ***xxxxRequestStructure*** sous la forme d'un attribut nommé
***Version***) ainsi que de chacune des réponses correspondantes (ce
champs est disponible pour chacune des ***xxxxDeliveryStructure,*** là
aussi sous la forme d'un attribut nommé ***Version***).</span>

<span class="mark"><u>Note</u> : il s'agit bien ici de l'attribut
**Version** au niveau des services et non de l'attribut que l'on trouve
sur la racine **Siri** du schéma, cette dernière n'étant pas accessible
dans le cadre des échanges SOAP.</span>

La codification de version proposée par SIRI est de la forme x.y :

- x constitue le numéro de version majeure, soit en l'occurrence la
  version de la norme (spécification technique (TS) précédemment),

- y constitue le numéro de version mineure: <span class="mark">il est
  potentiellement suivi d'une lettre (facultative) qui précise
  éventuellement la version de l'XSD utilisée, on aura par exemple une
  version ***2.1n*** pour indiquer la version ***2.1*** de SIRI et la
  version ***n*** de l'XSD correspondant.</span>

Par exemple pour SIRI 1, les versions 1.0, 1.2, 1.3 et 1.4, et pour SIRI
2, la version 2.1 est actuellement disponible.

<span class="mark">La codification de la version de profil se fait de la
façon suivante : ***x.y:FR-a.b-c-d*** (par exemple
"*2.1:FR-1.0*").</span>

- <span class="mark">***x.y*** étant la version de SIRI (obligatoire):
  le **x** est un entier et les **y** est un entier potentiellement
  suivi d'une lettre.</span>

- <span class="mark">***:*** est un délimiteur obligatoire.</span>

- <span class="mark">***FR*** le digramme de la France (ISO 3166-1
  [alpha-2](http://fr.wikipedia.org/wiki/ISO_3166-1_alpha-2))
  (obligatoire).</span>

- <span class="mark">***-*** est un délimiteur obligatoire</span>

- <span class="mark">***a.b*** est la version du profil (obligatoire).
  ***a*** et ***b*** sont des chiffres entiers.</span>

- <span class="mark">***-*** est un délimiteur facultatif (doit être
  omis si ni **c** ni **d** ne sont présents, obligatoire sinon).</span>

- <span class="mark">**c** est le numéro de version du service concerné
  (facultatif). Il est constitué d'un ou deux caractères numériques. Il
  permettra d'identifier des possibles ajustements futurs spécifiques à
  ce service.</span>

- <span class="mark">***-*** est un délimiteur facultatif (doit être
  omis si **d** n'est pas présent, mais est impératif si **d** est
  présent).</span>

- <span class="mark">**d** est le numéro de version le l'implémentation
  locale (numéro de version logicielle du serveur SNCF, Transdev, RATP,
  Keolis, du relais, etc.). **d** est constitué de chiffres et de "."
  uniquement.</span>

<span class="mark">Les exemples ci-dessous sont valides au titre de
cette codification :</span>

- <span class="mark">2.1:FR-1.0,</span>

- <span class="mark">2.0:FR-1.0-1.</span>

## Cas des passages échus, à venir

<span class="mark">L'utilisation des « OnwardCall » et « PreviousCall »,
« recordedCall » mérite d'être précisée car elle est légèrement
différente suivant qu'on les utilise dans le service StopMonitoring ou
le service VehicleMonitoring.</span>

<div class="no_h">

| R180 | <span class="mark">Le « PreviousCall » n'a pas été retenu par le profil France et ne doit donc pas être utilisé.</span>                                                                                                                                                                         |
|------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| R185 | <span class="mark">Le « MonitoredCall» correspond à l'arrêt pour lequel on a fait l'interrogation (et n'est donc en aucun cas lié à la position du véhicule). Les « OnwardCall » correspondent alors à tous les arrêts suivant ce « MonitoredCall» dans le cadre des courses concernées.</span> |

</div>

<span class="mark">Dans le cas du service VehicleMonitoring le
« MonitoredCall» correspond au dernier arrêt marqué ou à l'arrêt où se
trouve le véhicule s'il est à l'arrêt. Les « OnwardCall » correspondent
alors à tous les arrêts suivants pour ce véhicule dans le cadre de sa
course.</span>

# Eléments techniques des messages

## En-têtes des requêtes

### Structure générale des requêtes

| ***<span class="mark">ServiceRequest</span>*** | *+Structure* | Structure générale des requêtes |
|------------------------------------------------|--------------|--------------------------------|

|                       |                                                               |                                   |                                   |                                                                                                            |
|-----------------------|---------------------------------------------------------------|-----------------------------------|-----------------------------------|------------------------------------------------------------------------------------------------------------|
| *log*                 | ***<span class="mark">Request­Timestamp</span>***              | 1:1                               | *xsd:dateTime*                    | Date d’émission de la requête.                                                                             |
| *Endpoint Properties* | ***<span class="mark">Address</span>***                       | 0:1                               | *Endpoint­Address*                 | Adresse réseau de destination de la réponse (ici une URL dans le cadre d’une implémentation SOAP).         |
|                       | ***<span class="mark">Requestor­Ref</span>***                  | 1:1                               | *Participant­Code*                 | Identifiant du demandeur (reprendre la structure \[*fournisseur*\] des identifiants).                      |
|                       | ***<span class="mark">Message­Identifier</span>***             | **<span class="mark">1:1</span>** | *Message­Qualifier*                | Identifiant unique de ce message.                                                                          |
| *Payload*             | ***<span class="mark">Concrete service subscription</span>*** | <span class="mark">-1:1</span>    | *<span class="mark">choix</span>* | <span class="mark">Si la suite contient plusieurs réponses, elles doivent toutes être du même type.</span> |
|                       | ***a) Production­Timetable­Request***                           | 0:1                               | *+Structure*                      | Voir SIRI Partie 3 – Production Timetable.                                                                 |
|                       | ***b) Estimated­Timetable­Request***                            | 0:1                               | *+Structure*                      | Voir SIRI Partie 3 – Estimated Timetable.                                                                  |
|                       | ***d) StopMonitoring­Request***                                | 0:1                               | *+Structure*                      | Voir SIRI Partie 3 – Stop Monitoring.                                                                      |
|                       | ***f) Vehicle­Monitoring­Request***                             | 0:1                               | *+Structure*                      | Voir SIRI Part 3 – Vehicle Monitoring.                                                                     |
|                       | ***h) Connection­Monitoring­Request***                          | 0:1                               | *+Structure*                      | Voir SIRI Partie 3 – Connection Monitoring.                                                                |
|                       | ***i) General­Message­Request***                                | 0:1                               | *+Structure*                      | Voir SIRI Partie 3 – General Message.                                                                      |
|                       | ***j) FacilityMonitoring­Request***                            | 0:1                               | *+Structure*                      | Voir SIRI Partie 4 – Facility Monitoring. SIRI .                                                           |
|                       | ***k) SituationExchange­Request***                             | 0:1                               | *+Structure*                      | Voir SIRI Partie 5 – Situation Exchange. SIRI .                                                            |

### Contexte générique des requêtes

**La structure ci-dessous n’est pas échangée**, mais son contenu doit
être connu des différents protagonistes (définition par le profil et
dans le cadre du protocole d’accord). Cette structure propose une
séparation très fine des différentes notions, mais sera généralement
utilisée de façon très simplifiée.

| ***<span class="mark">ServiceRequestContext</span>*** | *+Structure* | Propriétés générales des requêtes. |
|-------------------------------------------------------|--------------|------------------------------------|

<table>
<colgroup>
<col style="width: 11%" />
<col style="width: 24%" />
<col style="width: 5%" />
<col style="width: 15%" />
<col style="width: 42%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>Server Endpoint Address</em></td>
<td><em><strong>Check­Status­Address</strong></em></td>
<td>0:1</td>
<td><em>Endpoint­Address</em></td>
<td>Adresse (URL) de destination du
<em><strong>CheckStatus.</strong></em></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Subscribe­Address</strong></em></td>
<td>0:1</td>
<td><em>Endpoint­Address</em></td>
<td>Adresse (URL) de destination des demandes d’abonnement.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Manage­Subscription­Address</strong></em></td>
<td>0:1</td>
<td><em>Endpoint­Address</em></td>
<td>Adresse (URL) de destination pour la gestion des abonnements déjà
établis (interruption, …).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Get­Data­Address</strong></em></td>
<td>0:1</td>
<td><em>Endpoint­Address</em></td>
<td>Adresse (URL) de destination des réponses aux requêtes.</td>
</tr>
<tr class="odd">
<td><em>Client End­point Address</em></td>
<td><em><strong>Status­Response­Address</strong></em></td>
<td>0:1</td>
<td><em>Endpoint­Address</em></td>
<td>Adresse (URL) de destination des réponses aux
<em><strong>CheckStatus.</strong></em></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Subscriber­Address</strong></em></td>
<td>0:1</td>
<td><em>Endpoint­Address</em></td>
<td>Adresse (URL) de destination des réponses aux demandes de
notification.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Notify­Address</strong></em></td>
<td>0:1</td>
<td><em>Endpoint­Address</em></td>
<td>Adresse (URL) de destination des notifications.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Consumer­Address</strong></em></td>
<td>0:1</td>
<td><em>Endpoint­Address</em></td>
<td>Adresse (URL) de destination des données.</td>
</tr>
<tr class="odd">
<td><em>Location</em></td>
<td><em><mark>choix</mark></em></td>
<td>-1:1</td>
<td></td>
<td>Format des coordonnées géographiques</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>a) Wgs­Decimal­Degrees</strong></em></td>
<td>0:1</td>
<td><em>EmptyType</em></td>
<td>Les coordonnées Géospatiales sont données en latitude et longitude
WGS84, en degré décimal de l’arc.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>b) Gml­Coordinate­Format</strong></em></td>
<td>0:1</td>
<td><em>srsName­Type</em></td>
<td><p>Nom du format de coordonnées GML utilisé dans la réponse pour les
points géospatiaux.</p>
<p><mark>Les deux formats sont autorisés en France
(<em><u>note</u></em> : il existe de nombreux outils libres permettant
de convertir les coordonnées d’un référentiel à
l’autre).</mark></p></td>
</tr>
<tr class="even">
<td><em>Temporal Span</em></td>
<td><em><strong><mark>Data­Horizon</mark></strong></em></td>
<td>0:1</td>
<td><em>Positive­Duration­Type</em></td>
<td><mark>Durée maximale de l’horizon de données des
requêtes.</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Request­Timeout</mark></strong></em></td>
<td>0:1</td>
<td><em>Positive­Duration­Type</em></td>
<td><mark>Délai à partir duquel on peut considérer qu’une requête ne
sera plus traitée (par défaut 1 minute).</mark></td>
</tr>
<tr class="even">
<td><em>Delivery Method</em></td>
<td><em><strong><mark>Delivery­Method</mark></strong></em></td>
<td>0:1</td>
<td><em>fetch | direct</em></td>
<td><mark>Abonnement à une phase (voir en début de document) uniquement
: donc <em>direct.</em></mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Multipart­Despatch</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><mark>Autorisation de segmentation des messages :
<strong>Non</strong> dans le profil France.</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Confirm­Receipt</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><mark>Confirmation des réceptions: <strong>Non</strong> dans le
profil France.</mark></td>
</tr>
<tr class="odd">
<td><em>Resource Use</em></td>
<td><em><strong><mark>Maximum­Number­Of­Subscriptions</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:positive­Integer</em></td>
<td><mark>Nombre maximal d’abonnements pour un unique abonné (par défaut
non limité).</mark></td>
</tr>
<tr class="even">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td>0:1</td>
<td><em>any</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>

## En-têtes des réponses

### Structure générique des réponses

<u>Note</u> : Cette structure n'est pas utilisée dans le cadre des
échanges SOAP (point de départ avec ***xxxDelivery***).

| ***<span class="mark">ServiceDelivery</span>*** | *+Structure* | Structure générique de réponse aux requêtes. |
|-------------------------------------------------|--------------|---------------------------------------|

|                                                 |     |              |                      |                                       |
|-------------------------------------------------|-----|--------------|----------------------|---------------------------------------|
| *Attrib­utes* | ***<span class="mark">srsName</span>*** | 0:1 | *xsd:string* | Identifiant du système de projection (pour la localisation spatiale) : probablement Lambert 2 étendu (soit EPSG:27582 -NTF(Paris)/Lambert II étendu). |
| *Log* | ***<span class="mark">Response­Timestamp</span>*** | 1:1 | *xsd:dateTime* | Heure de production de la réponse. |
| *End­­poi­nt proper­ties* | ***<span class="mark">ProducerRef</span>*** | 0:1 | *Participant­Code* | Identifiant du producteur de la réponse (reprendre le code \[*fournisseur*\] des identifiants du profil FR) |
|        | ***<span class="mark">Response­Message­Identifier</span>*** | **<span class="mark">1:1</span>** | *Message­Qualifier* | Identifiant unique du message de réponse. |
|        | ***<span class="mark">Request­Message­Ref</span>*** | **<span class="mark">1:1</span>** | *Message­Qualifier* | Identifiant de la requête à laquelle on répond. |
| *Status* | ***<span class="mark">Status</span>*** | **<span class="mark">1:1</span>** | *xsd:boolean* | Indique si la requête a pu être traitée avec succès ou non. |
|        | ***<span class="mark">Error­Condition</span>*** | 0:1 | *See below* | Signalement d’erreur (voir le paragraphe sur la gestion des erreurs). |
|        | **➞ <span class="mark">choix</span>** | -1:1 | | |
|        | ***<span class="mark">a) Capability­Not­Supported­Error</span>*** | 0:1 | *+Error* | Requête non supportée. |
|        | ***<span class="mark">b) OtherError</span>*** | 0:1 |*+Error* | Autre erreur. |
|        | **➞ *<span class="mark">Description</span>*** | 0:1 | *ErrorDescription* | Description de l’erreur . |
| *Payload* | **➞ *choix*** | -1:1 | | <span class="mark">Plusieurs des structures suivantes peuvent se succéder, mais elles doivent être toutes du même type.</span> |
|                       | ***<span class="mark">a) Production­Timetable­Delivery</span>*** | 0:\* | *+Structure* | Voir SIRI Partie 3 – Production Timetable. |
|                       | ***<span class="mark">b) Estimated­Timetable­Delivery</span>*** | 0:\* | *+Structure* | Voir SIRI Partie 3 – Estimated Timetable. |
|                       | ***<span class="mark">d) Stop­Monitoring­Delivery</span>*** | 0:\* | *+Structure* | Voir SIRI Partie 3 – Stop Monitoring. |
|                       | ***<span class="mark">e) Vehicle­Monitoring­Delivery</span>*** | 0:\* | *+Structure* | Voir SIRI Partie 3 – Vehicle Monitoring. |
|                       | ***<span class="mark">g) Connection­Monitoring­Feeder­Delivery</span>*** | 0:\* | *+Structure* | Voir SIRI Partie 3 – Connection Monitoring. |
|                       | ***<span class="mark">h) Connection­Monitoring­Distributor­Delivery</span>*** | 0:\* | *+Structure* | Voir SIRI Partie 3 – Connection Monitoring. |
|                       | ***<span class="mark">i) General­Message­Delivery</span>*** | 0:\* | *+Structure* | Voir SIRI Partie 3 – General Message. |
|                       | ***<span class="mark">j) FacilityMonitoring­Delivery</span>*** | 0:\* | *+Structure* | Voir SIRI Partie 4 – Facility Monitoring. |
|                       | ***<span class="mark">k) SituationExchange­ Delivery</span>*** | 0:\* | *+Structure* | Voir SIRI Partie 5 – Situation Exchange. |

### Structure des réponses aux services

| ***<span class="mark">xxxDelivery</span>*** | *+Structure* | Structure générique des réponses aux services |
|---------------------------------------------|--------------|---------------------------------------|

|                                                 |     |              |                      |                                       |
|-------------------------------------------------|-----|--------------|----------------------|---------------------------------------|
| *Log* | ***<span class="mark">Response­Timestamp</span>*** | 1:1 | *xsd:dateTime* | Date et heure de production de la réponse. |
| *Endpoint properties* | ***<span class="mark">Request­Message­Ref</span>*** | **<span class="mark">1:1</span>** | *Message­Qualifier* | Référence de la requête. |
|   | ***<span class="mark">SubscriberRef</span>*** | 0:1 | *Participant­Code* | Identification du souscripteur. <span class="mark">Obligatoire en cas d’abonnement.</span> |
|   | ***<span class="mark">Subscription­Ref</span>*** | 1:1 | *Subscription­Qualifier* | Identification de la souscription. <span class="mark">Obligatoire en cas d’abonnement.</span> |
| *Status* | ***<span class="mark">	Status</span>*** | **<span class="mark">1:1</span>** | *xsd:boolean* | Indique si la requête a pu être traitée avec succès ou non. |
|   | ***<span class="mark">ErrorCondition</span>*** | 1:1 | *xsd:dateTime* | Date et heure de production de la réponse. |
|   | **➞ *<span class="mark">choix</span>*** | -1:1 |   | Choix parmi les codes d’erreur. |
|   | ***<span class="mark">a) ServiceNotAvailableError</span>*** | 0:1 |   | Le service fonctionnel n’est pas disponible (mais il est toujours capable de donner une réponse). |
|   | ***<span class="mark">b) Capability­Not­Supported­Error</span>*** | 0:1 | *+Error* | Fonction non supportée. |
|   | ***<span class="mark">c) Access­Not­Allowed­Error</span>*** | 0:1 | *+Error* | Accès refusé. |
|   | ***<span class="mark">d) InvalidDataReferencesError</span>*** | 0:1 | *+Error* | La requête contient des références à des identifiants qui ne sont pas connus. |
|   | ***<span class="mark">e) BeyondDataHorizon</span>*** | 0:1 | *+Error* | La période ou la souscription est en dehors de la période couvert par le service. |
|   | ***<span class="mark">f) No­Info­For­Topic­Error</span>*** | 0:1 | *+Error* | Pas d’information pour cette requête. |
|   | ***<span class="mark">g) ParametersIgnoredError</span>*** | 0:1 | *+Error* | La requête contient des paramètres qui ne sont pas supportés par le producteur. Une réponse a été fournie mais certains paramètres ont été ignorés. |
|   | ***<span class="mark">h) UnknownExtensionsError</span>*** | 0:1 | *+Error* | La requête contient des extensions qui ne sont pas supportés par le producteur. Une réponse a été fournie mais certains paramètres ont été ignorés. |
|   | ***<span class="mark">i) Allowed­Resource­Usage­Exceeded­Error</span>*** | 0:1 | *+Error* | Réponse trop volumineuse. |
|   | ***<span class="mark">j) OtherError</span>*** | 0:1 | *+Error* | Autre erreur. |
|   | **➞ *<span class="mark">Description</span>*** | 0:1 | *Error­Description* | Description de l’erreur. |
|   | ***<span class="mark">ValidUntil</span>*** | 0:1 | *xsd:dateTime* | Date de validité maximale de la réponse. |
|   | ***<span class="mark">Shortest­Possible­Cycle</span>*** | 0:1 | *Positive­Duration­Type* | Intervalle minimal de mise à jour de la donnée. |
| *any* | ***Extensions*** | 0:1 | *any* | <span class="mark">Emplacement pour extension utilisateur (cf 5.4.2.2)</span> |

## Abonnement

### Structure générale des abonnements

| ***<span class="mark">SubscriptionRequest</span>*** | *+Structure* | <span class="mark">Structure générale de requêtes d’abonnement</span> |
|-----------------------------------------------------|--------------|---------------------------------------|

|                       |                                                                            |                                   |                    |                                                                                                                                                                                        |
|-----------------------|----------------------------------------------------------------------------|-----------------------------------|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Log*                 | ***<span class="mark">Request­Timestamp</span>***                           | 1:1                               | *xsd:dateTime*     | <span class="mark">Date de la requête d’abonnement.</span>                                                                                                                             |
| *End­point properties* | ***<span class="mark">Address</span>***                                    | 0:1                               | *Endpoint­Address*  | <span class="mark">Adresse de destination de la réponse à la demande d’abonnement (accepté ou non).</span>                                                                             |
|                       | ***<span class="mark">RequestorRef</span>***                               | 1:1                               | *Participant­Code*  | <span class="mark">Identifiant du demandeur de la réponse (reprendre le code \[*fournisseur*\] des identifiants du profil FR</span>).                                                  |
|                       | ***<span class="mark">Message­Identifier</span>***                          | **<span class="mark">1:1</span>** | *Message­Qualifier* | <span class="mark">Identifiant unique de la requête de souscription (utilisé dans la réponse).</span>                                                                                  |
|                       | ***<span class="mark">Consumer­Address</span>***                            | 0:1                               | *Endpoint­Address*  | <span class="mark">Adresse (URL) de destination des notifications.</span>                                                                                                              |
|                       | ***<span class="mark">Subscription­Filter­Identifier</span>***               | 0:1                               | *xsd:NMTOKEN*      | <span class="mark">Identification d’un canal d’abonnement qui permettra de grouper plusieurs requêtes d’abonnement (canal par défaut, non nommé si le champ n’est pas présent).</span> |
| *Pay­load*             | ***Concrete service subscription:***                                       | -1:1                              | *choix*            | Plusieurs des structures suivantes peuvent se succéder, mais elles doivent être toutes du même type.                                                                                   |
|                       | ***<span class="mark">a) Production­Timetable­Subscription­Request</span>***  | 0:\*                              | *+Structure*       | Voir SIRI Partie 3 - Production Timetable.                                                                                                                                             |
|                       | ***<span class="mark">b) Estimated­Timetable­Subscription­Request</span>***   | 0:\*                              | *+Structure*       | Voir SIRI Partie 3- Estimated Timetable.                                                                                                                                               |
|                       | ***<span class="mark">d) Stop­Monitoring­Subscription­Request</span>***       | 0:\*                              | *+Structure*       | Voir SIRI Partie 3 - Stop Monitoring.                                                                                                                                                  |
|                       | ***<span class="mark">e) Vehicle­Monitoring­Subscription­Request</span>***    | 0:\*                              | *+Structure*       | Voir SIRI Partie 3 - Vehicle Monitoring.                                                                                                                                               |
|                       | ***<span class="mark">g) Connection­Monitoring­Subscription­Request</span>*** | 0:\*                              | *+Structure*       | Voir SIRI Part 3 - Connection Monitoring.                                                                                                                                              |
|                       | ***<span class="mark">h) General­Message­Subscription­Request</span>***       | 0:\*                              | *+Structure*       | Voir SIRI Partie 3 – General Message.                                                                                                                                                  |
|                       | ***<span class="mark">i) FacilityMonitoring­ Subscription­­Request</span>***  | 0:\*                              | *+Structure*       | Voir SIRI Partie 4 - Facility Monitoring.                                                                                                                                              |
|                       | ***<span class="mark">j) SituationExchange­ Subscription­­Request</span>***   | 0:\*                              | *+Structure*       | Voir SIRI Partie 5 – Situation Exchange.                                                                                                                                               |

## Réponse aux requêtes d’abonnement

| ***SubscriptionResponse*** | *+Structure* | Réponse à une demande d’abonnement. |
|----------------------------|--------------|-------------------------------------|

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Log</em></td>
<td><em><strong><mark>Response­Timestamp</mark></strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTime</em></td>
<td>Date et heure de production de la réponse.</td>
</tr>
<tr class="even">
<td><em>End­point prop­erties</em></td>
<td><em><strong><mark>Address</mark></strong></em></td>
<td>0:1</td>
<td><em>Endpoint­Address</em></td>
<td>Adresse pour la gestion ultérieure de l’abonnement.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Responder­Ref</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>Participant­Code</em></td>
<td>Identifiant du système répondant (reprendre le code
[<em>fournisseur</em>] des identifiants du profil FR).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Request­Message­Ref</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>Message­Qualifier</em></td>
<td>Identifiant unique du message (de cette réponse).</td>
</tr>
<tr class="odd">
<td><em>Pay­load</em></td>
<td><em><strong><mark>Response­Status</mark></strong></em></td>
<td>1:*</td>
<td><em>+Structure</em></td>
<td>Statut de la réponse (en erreur et donc refusée, ou Ok).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>SubscriptionManagerAddress</mark></strong></em></td>
<td>0:1</td>
<td><em>Endpoint­Address</em></td>
<td>Adresse du gestionnaire d’abonnement si différent de celle du
producteur ou de celle connue par défaut.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark class="m_hub">Service­Started­Time</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td><p>Heure à laquelle le service fournissant l’abonnement a été
démarré pour la dernière fois. Ce champ peut être utilisé pour détecter
un redémarrage. S’il est absent, l’adresse est inconnue.</p>
<p><mark>Dans le cas du profil France, le responsable des abonnements
devra les mémoriser et les réactiver automatiquement au redémarrage, ce
champ n’est donc pas utile dans le cas classique.</mark></p>
<p><mark class="m_hub">Ce champ sera utilisé dans le cas des échanges avec les
concentrateurs pour superviser les connexions
d'abonnement.</mark></p></td>
</tr>
<tr class="even">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td>0:1</td>
<td><em>any</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2)</td>
</tr>
</tbody>
</table>

### Qualificateur (état) de réponse

| ***<span class="mark">Response­Status</span>*** | *+Structure* | Qualificateur des réponses. |
|------------------------------------------------|--------------|-----------------------------|

<table>
<colgroup>
<col style="width: 11%" />
<col style="width: 22%" />
<col style="width: 8%" />
<col style="width: 15%" />
<col style="width: 42%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>Log</em></td>
<td><em><strong><mark>Response­Timestamp</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Date de création de ce statut de réponse.</td>
</tr>
<tr class="even">
<td><em>End­point</em></td>
<td><em><strong><mark>Request­Message­Ref</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>Message­Qualifier</em></td>
<td>Référence de la requête.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Subscriber­Ref</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>Participant­Code</em></td>
<td>Identification du souscripteur.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Subscription FilterRef</mark></strong></em></td>
<td>0:1</td>
<td><em>SubscriptionFilterRef</em></td>
<td><p>Référence au filtre utilisé dans l'abonnement et auquel la
réponse correspond.</p>
<p>Peut être omis si un seul filtre est associé à l'abonnement.</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Subscription­Ref</mark></strong></em></td>
<td>1:1</td>
<td><em>Subscription­Qualifier</em></td>
<td>Identification de la souscription.</td>
</tr>
<tr class="even">
<td><em>Pay­load</em></td>
<td><em><strong><mark>Status</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>xsd:boolean</em></td>
<td>Indique si la requête a été traitée normalement ou pas.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Error­Condition</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Signalement d’erreur (voir le paragraphe sur la gestion des
erreurs).</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞</strong> <em>choix</em></td>
<td>–1:1</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><ol type="a">
<li><p><em><strong><mark>Capability­Not­Supported­Error</mark></strong></em></p></li>
</ol></td>
<td>0:1</td>
<td><em>+Error</em></td>
<td>Fonction non supportée.</td>
</tr>
<tr class="even">
<td></td>
<td><ol start="2" type="a">
<li><p><em><strong><mark>AccessNot­AllowedError</mark></strong></em></p></li>
</ol></td>
<td>0:1</td>
<td><em>+Error</em></td>
<td>Accès refusé.</td>
</tr>
<tr class="odd">
<td></td>
<td><ol start="3" type="a">
<li><p><em><strong><mark>No­Info­For­TopicError</mark></strong></em></p></li>
</ol></td>
<td>0:1</td>
<td><em>+Error</em></td>
<td>Pas d’information pour cette requête.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>d)
Allowed­Resource­Usage­Exceeded­Error</mark></strong></em></td>
<td>0:1</td>
<td><em>+Error</em></td>
<td>Réponse trop volumineuse.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>e) OtherError</mark></strong></em></td>
<td>0:1</td>
<td><em>+Error</em></td>
<td>Autre erreur.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>Description</mark></em></strong></td>
<td>0:1</td>
<td><em>Error­Description</em></td>
<td>Description de l’erreur.</td>
</tr>
<tr class="odd">
<td><em>Info</em></td>
<td><em><strong><mark>ValidUntil</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Date de validité maximale de la réponse.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Shortest­Possible­Cycle</mark></strong></em></td>
<td>0:1</td>
<td><em>Positive­Duration­Type</em></td>
<td>Intervalle minimal de mise à jour de la donnée.</td>
</tr>
</tbody>
</table>

### Requête de cloture d’abonnement

| ***<span class="mark">TerminateSubscriptionRequest</span>*** | *+Structure* | Demande de fin d’abonnement. |
|--------------------------------------------------------------|--------------|------------------------------|

<table>
<colgroup>
<col style="width: 13%" />
<col style="width: 20%" />
<col style="width: 7%" />
<col style="width: 18%" />
<col style="width: 40%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>Endpoint properties</em></td>
<td><em><strong><mark>Request­Timestamp</mark></strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTime</em></td>
<td>Date de la demande.</td>
</tr>
<tr class="even">
<td><em>End­point prop­erties</em></td>
<td><em><strong><mark>Address</mark></strong></em></td>
<td>0:1</td>
<td><em>EndpointAddress</em></td>
<td>Adresse du souscripteur.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Requestor­Ref</mark></strong></em></td>
<td>1:1</td>
<td><em>Participant­Code</em></td>
<td>Identifiant du souscripteur de la réponse (reprendre le code
[fournisseur] des identifiants du profil FR).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>MessageIdentifier</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>Message­Qualifier</em></td>
<td>Identifiant unique du message.</td>
</tr>
<tr class="odd">
<td><em>Topic</em></td>
<td><em>choix</em></td>
<td>–1:1</td>
<td></td>
<td>Au choix:</td>
</tr>
<tr class="even">
<td></td>
<td><ol type="a">
<li><p><em><strong><mark>All</mark></strong></em></p></li>
</ol></td>
<td>0:1</td>
<td><em>EmptyType</em></td>
<td>Demande de clôture de tous les abonnements.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>b) Subscription­Ref</mark></strong></em></td>
<td>0 :1</td>
<td><em>Subscription­Qualifier</em></td>
<td>Identifiant de l’abonnement à clôturer.</td>
</tr>
<tr class="even">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td>0:1</td>
<td><em>any</em></td>
<td><mark>Emplacement pour extension utilisateur (cf
5.4.2.2)</mark>.</td>
</tr>
</tbody>
</table>

### Réponse aux demandes de clôture de souscription

| ***<span class="mark">TerminateSubscriptionResponse</span>*** | *+Structure* | <span class="mark">Réponse aux demandes de fin de souscription.</span> |
|---------------------------------------------------------------|--------------|---------------------------------------|

|                       |                                                                |                                   |                         |                                                                            |
|-----------------------|----------------------------------------------------------------|-----------------------------------|-------------------------|----------------------------------------------------------------------------|
| *Endpoint properties* | ***<span class="mark">Response­Timestamp</span>***              | 1:1                               | *xsd:dateTime*          | <span class="mark">Datation de la réponse.</span>                          |
|                       | ***<span class="mark">Responder­Ref</span>***                   | **<span class="mark">1:1</span>** | *Participant­Code*       | <span class="mark">Identification du système répondant.</span>             |
|                       | ***<span class="mark">Request­Message­Ref</span>***              | **<span class="mark">1:1</span>** | *Message­Qualifier*      | <span class="mark">Identification de la requête.</span>                    |
| *Payload*             | ***<span class="mark">Termination­Response­Status</span>***      | 1:\*                              | *+Structure*            | <span class="mark">Statut de la demande de clôture d’abonnement.</span>    |
|                       | **➞ *<span class="mark">Response­Timestamp</span>***            | 0:1                               | *xsd:dateTime*          | <span class="mark">Heure de réponse (pour l’abonnement ci-dessous).</span> |
|                       | **➞ *<span class="mark">Subscriber­Ref</span>***                | 0:1                               | *Participant­Code*       | <span class="mark">Identifiant du souscripteur.</span>                     |
|                       | **➞ *<span class="mark">Subscription­Ref</span>***              | 1:1                               | *Subscription­Qualifier* | <span class="mark">Identifiant de la souscription.</span>                  |
|                       | **➞ *<span class="mark">Status</span>***                       | **<span class="mark">1:1</span>** | *xsd:boolean*           | <span class="mark">Indique si la souscription a bien pu être close</span>  |
|                       | **➞ *<span class="mark">Error­Condition</span>***               | 0:1                               | *+Structure*            | <span class="mark">Signale une éventuelle erreur.</span>                   |
|                       | ⇉ *choix*                                                      | -1 :1                             |                         | <span class="mark">Au choix :</span>                                       |
|                       | ***<span class="mark">a) Capability­Not­Supported­Error</span>*** | 0:1                               | *+Error*                | <span class="mark">Fonction non supportée.</span>                          |
|                       | ***<span class="mark">b) Unknown­Subscriber­Error</span>***      | 0:1                               | *+Error*                | <span class="mark">Souscripteur inconnu.</span>                            |
|                       | ***<span class="mark">c) Unknown­Subscription­Error</span>***    | 0:1                               | *+Error*                | <span class="mark">Souscription inconnue.</span>                           |
|                       | ***<span class="mark">d) OtherError</span>***                  | 0:1                               | *+Error*                | <span class="mark">Autre erreur.</span>                                    |
|                       | ⇉ ***<span class="mark">Description</span>***                  | 0:1                               | *Error­Description*      | <span class="mark">Description de l’erreur.</span>                         |
| *any*                 | ***Extensions***                                               | 0:1                               | *any*                   | Emplacement pour extension utilisateur (cf 5.4.2.2).                       |

### Notification de clôture de souscription

<div class="no_h">

| ***<span class="mark">SubscriptionTerminatedNotification</span>*** | *+Structure* | Notification permettant au producteur de données de signaller l'interruption d'un ou plusieurs abonnement en cours |
|--------------------------------------------------------------------|--------------|--------------------------------------------------------------------------------------------------------------------|

</div>

<table class="no_h">
<thead>
<tr class="header">
<th><em>Log</em></th>
<th><em><strong><mark>Response­Timestamp</mark></strong></em></th>
<th>1:1</th>
<th><em>xsd:dateTime</em></th>
<th>Date et Heure de production de la réponse.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>End­point</em></td>
<td><em><strong><mark>ProducerRef</mark></strong></em></td>
<td>0:1</td>
<td><em>Participant­Code</em></td>
<td><mark>Identifiant du producteur de la réponse (reprendre le code
[<em>fournisseur</em>] des identifiants du profil).</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Response­Message­Identifier</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>Message­Qualifier</em></td>
<td>Identifiant unique du message de réponse.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Request­Message­Ref</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>Message­Qualifier</em></td>
<td>Identifiant de la requête à laquelle on répond.</td>
</tr>
<tr class="even">
<td><em>Sub­scription</em></td>
<td><em><strong><mark>Subscriber­Ref</mark></strong></em></td>
<td>0:1</td>
<td><em>Participant­Code</em></td>
<td>Identification du souscripteur.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>SubscriptionFilterRef</mark></strong></em></td>
<td>0:1</td>
<td><em>SubscriptionFilterRef</em></td>
<td><p>Référence au filtre utilisé dans l'abonnement et auquel la
réponse correspond.</p>
<p>Peut être omis si un seul filtre est associé à l'abonnement.</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Subscription­Ref</mark></strong></em></td>
<td>1:1</td>
<td><em>Subscription­Qualifier</em></td>
<td>Identification de la souscription.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Error­Condition</mark></strong></em></td>
<td>0:1</td>
<td><em>See below</em></td>
<td>Signalement d’erreur (voir le paragraphe sur la gestion des
erreurs).</td>
</tr>
<tr class="even">
<td></td>
<td><em>Choix</em></td>
<td>-1:1</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>a) OtherError</mark></strong></em></td>
<td>0:1</td>
<td><em>+Error</em></td>
<td>Autre erreur.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>b) Description</mark></strong></em></td>
<td>0:1</td>
<td><em>Error­Description</em></td>
<td>Description de l’erreur.</td>
</tr>
<tr class="odd">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td>0:1</td>
<td><em>xsd:any</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2)</td>
</tr>
</tbody>
</table>

## Vérification de l’état des partenaires (service Check Status)

### Requête de vérification d'état

| ***<span class="mark">CheckStatusRequest</span>*** | *+Structure* | <span class="mark">Requête de vérification d’état</span> |
|----------------------------------------------------|--------------|---------------------------------------|

|            |                                                   |                                   |                    |                                                                       |
|------------|---------------------------------------------------|-----------------------------------|--------------------|-----------------------------------------------------------------------|
| *Log*      | ***<span class="mark">Request­Timestamp</span>***  | 1:1                               | *xsd:dateTime*     | <span class="mark">Date et heure de la requête.</span>                |
| *Endpoint* | ***<span class="mark">Address</span>***           | 0:1                               | *Endpoint­Address*  | <span class="mark">Adresse (URL) de destination de la requête.</span> |
|            | ***<span class="mark">RequestorRef</span>***      | 1:1                               | *Participant­Code.* | <span class="mark">Identifiant du demandeur.</span>                   |
| *Identity* | ***<span class="mark">MessageIdentifier</span>*** | **<span class="mark">1:1</span>** | *Message­Qualifier* | <span class="mark">Identifiant de la requête.</span>                  |
| *any*      | ***Extensions***                                  | 0:1                               | *any*              | Emplacement pour extension utilisateur (cf 5.4.2.2)                   |

### Réponse aux requêtes de vérification d'état

| ***<span class="mark">CheckStatusResponse</span>*** | *+Structure* | Réponses aux requêtes de vérification d’état. |
|-----------------------------------------------------|--------------|---------------------------------------|

|            |                                                             |                                   |                    |                                                        |
|------------|-------------------------------------------------------------|-----------------------------------|--------------------|--------------------------------------------------------|
| *Log*      | ***<span class="mark">Response­Timestamp</span>***           | 1:1                               | *xsd:dateTime:*    | <span class="mark">Datation de la réponse.</span>      |
| *End­point* | ***<span class="mark">ProducerRef</span>***                 | **<span class="mark">1:1</span>** | *Participant­Code*  | <span class="mark">Identification du répondant.</span> |
|            | ***<span class="mark">Response­Message­Identifier</span>***   | **<span class="mark">1:1</span>** | *Message­Qualifier* | Identifiant unique du message de réponse.              |
|            | ***<span class="mark">Request­Message­Ref</span>***           | **<span class="mark">1:1</span>** | *MessageQualifier* | Identifiant de la requête à laquelle on répond.        |
| *Payload*  | ***<span class="mark">Status</span>***                      | <span class="mark">1:1</span>     | *xsd boolean*      | Signale si le système est bien disponible.             |
|            | ***<span class="mark">Error­Condition</span>***              | 0:1                               | *+Structure*       | Signalement d’erreur.                                  |
|            | **➞** *Choix*                                               | –1:1                              |                    | Au choix :                                             |
|            | ***<span class="mark">a) Service­Not­Available­Error</span>*** | 0:1                               | *+Error*           | Service indisponible.                                  |
|            | ***<span class="mark">c) OtherError</span>***               | 0:1                               | *+Error*           | Autre erreur.                                          |
|            | **➞ *<span class="mark">Description</span>***               | 0:1                               | *Error­Description* | Description de l’erreur.                               |
|            | ***<span class="mark">ServiceStarted­Time</span>***          | 0:1                               | *xsd:date­Time:*    | Dernière date et heure de mise en marche du système.   |
| *any*      | ***Extensions***                                            | 0:1                               | *any*              | Emplacement pour extension utilisateur (cf 5.4.2.2)    |
