# Description du profil d’échange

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
