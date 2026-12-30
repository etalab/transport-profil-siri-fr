# Service SIRI Discovery

SIRI propose des services qui permettent d’effectuer l’échange de données référentielles (Discovery Services). Dans le cadre du profil France de SIRI, il est tout à fait possible de les utiliser pour : 
- La conduite de tests sur les flux SIRI en open data,
- La maintien de la capacité de SIRI d'être auto-porteur dans les échanges de données pour l'information voyageur, sans avoir recours à d'autres interfaces d'échange.

Note : Que ce soit dans les échanges pour l'open data ou entre systèmes, ces services n'ont pas pour vocation de remplacer l'utilisation des flux NeTEx qui sont beaucoup plus complets pour la description de l'offre planifiée de transport public (topologie du réseau, des arrêts, des lignes, de l'accessibilité, des équipements, etc.). Les 

Le tableau ci-dessous présente les services disponibles et ceux qui sont retenus pour le profil France de SIRI :

<table>
<colgroup>
<col style="width: 30%" />
<col style="width: 69%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Requête d'identification du référentiel</strong></th>
<th><strong>Commentaire</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><mark>StopPointsRequest</mark></td>
<td><p><mark>Requête retenue pour le profil France. L'utilisation de ce
service devra donc reposer sur des informations cohérentes d’identifiant
des arrêts.</mark></p>
<p><mark>Cette requête permet d'obtenir la liste de tous les points
d'arrêts connus du système (voir la structure retournée,
ci-dessous).</mark></p></td>
</tr>
<tr class="even">
<td><mark>LinesRequest</mark></td>
<td><p><mark>Requête retenue pour le profil France.</mark></p>
<p><mark>Cette requête permet d'obtenir la liste de toutes les lignes
connues du système (voir la structure retournée,
ci-dessous).</mark></p></td>
</tr>
<tr class="odd">
<td><mark>InfoChannelRequest</mark></td>
<td><p><mark>Requête retenue pour le profil France.</mark></p>
<p><mark>Cette requête permet d'obtenir la liste de tous les canaux de
messagerie proposés (voir la structure retournée,
ci-dessous).</mark></p>
<p><mark>Dans le cadre du profil France, seules les valeurs suivantes
seront utilisées pour identifier les canaux:</mark></p>
<p><mark>1. « Perturbation »,</mark></p>
<p><mark>2. « Information »,</mark></p>
<p><mark>3. « Commercial ».</mark></p>
<p><mark>NB : même il ne s'agit pas ici d'une donnée du référentiel
cette information est traitée ici, car elle fait partie du « Discovery
Service » proposé par SIRI.</mark></p></td>
</tr>
<tr class="even">
<td><mark>FacilityRequest</mark></td>
<td><p><mark>Requête retenue pour le profil France.</mark></p>
<p><mark>Cette requête permet d'obtenir la liste de tous les équipements
et services connus du système (voir la structure retournée,
ci-dessous).</mark></p>
</td>
</tr>
</tbody>
</table>

<span class="mark">Les services retenus sont donc : *StopPointsRequest*,
*LinesRequest*, *InfoChannelRequest* et *FacilityRequest*. Les
identifiants ainsi obtenus pourront être utilisés avec tous les Services
SIRI disponibles sur le système les ayant fournis. On utilisera, par
exemple, un même identifiant d’arrêt pour consulter les horaires à
l’arrêt (avec le service « Stop Monitoring »), ou les informations de
perturbation (service « Situation Exchange » et/ou « General
Message »).</span>

<span class="mark">Les informations qu'ils procurent sont présentées
ci-dessous :</span>

<span class="mark">Note : les services de découvertes SIRI permettent de
connaître les noms des arrêts et lignes et l'appartenance des arrêts aux
lignes mais en aucun cas la structure (itinéraire-Route, mission-Journey
pattern et à fortiori course-vehicle Journey). Il conviendra donc de se
tourner vers les données de référence de l'offre et un référentiel
d'arrêt pour obtenir une information proprement structurée.</span>

### <span class="mark">Discovery StopPoint</span>

#### Requête StopPointsRequest

<u>Note</u>: Voir 3.2 pour les explications détaillées de lecture des
tableaux qui suivent (codes couleurs, etc.).

| ***<span class="mark">StopPointsDiscoveryRequest</span>*** | *+Structure* | Requête d'accès à la liste des arrêts |
|------------------------------------------------------------|--------------|---------------------------------------|

|                       |                                                  |     |                     |                 |
|-----------------------|--------------------------------------------------|-----|---------------------|-----------------|
| *Log*                 | ***<span class="mark">Request­Timestamp</span>*** | 1:1 | *xsd:dateTime*      | Date d’émission de la requête.                                                                        |
| *Endpoint Properties* | ***<span class="mark">Address</span>***          | 0:1 | *Endpoint­Address*   | Adresse réseau de destination de la réponse (ici une URL étant donné le choix d’implémentation SOAP). |
|                       | ***<span class="mark">RequestorRef</span>***     | 1:1 | *Participant­Code*   | Identifiant du demandeur (reprendre la structure \[*fournisseur*\] des identifiants).                 |
|                       | ***Message­Identifier***                          | 0:1 | *Message­Qualifier*  | Identifiant unique de ce message.                                                                     |
| *Topic*               | ***<span class="mark">BoundingBox</span>***      | 0:1 |                     | Filtre permettant de n'obtenir que les arrêts situés à l'intérieur d'un rectangle englobant.          |
|                       | ***➞ UpperLeft***                                | 0:1 | *LocationStructure* | Coin supérieur gauche du rectangle englobant.                                                         |
|                       | ➞ ***LowerRight***                               | 0:1 | *LocationStructure* | Coin inférieur droit du rectangle englobant.                                                          |
|                       | ***OperatorRef***                                | 0:1 | *Operator­Code*      | Filtre permettant de n'obtenir que les arrêts utilisés par un opérateur donné.                        |
|                       | ***LineRef***                                    | 0:1 | *LineCode*          | Filtre permettant de n'obtenir que les arrêts utilisés par une ligne donnée.                          |

#### Réponses aux StopPointsRequest

La structure ci-dessous présente la description d'un arrêt tel que
retourné par le service (mais sans les entêtes génériques de réponse
SIRI).

| ***<span class="mark">AnnotatedStopPointStructure</span>*** | *<span class="mark">+Structure</span>* | <span class="mark">Description simplifiée d'un arrêt</span>. |
|------------------------------------------------------------|--------------|---------------------------------------|

<table>
<colgroup>
<col style="width: 11%" />
<col style="width: 16%" />
<col style="width: 5%" />
<col style="width: 17%" />
<col style="width: 48%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>Stop Identity</em></td>
<td><em><strong><mark>Stop­Point­Ref</mark></strong></em></td>
<td><em>1:1</em></td>
<td><em>StopPoint­Code</em></td>
<td><p>Identifiant du Point d'arrêt. Cf 5.4.</p>
<p>Il convient d'utiliser ici un identifiant d'objet de
référence.</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>StopName</mark></strong></em></td>
<td><em><strong><mark>1:1</mark></strong></em></td>
<td><em>NaturalLanguageStringStructure</em></td>
<td><mark>le champ«StopName» sera toujours présent et renseigné
conformément au paragraphe 5.4.</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Lines</mark></strong></em></td>
<td><em>0:*</em></td>
<td></td>
<td>Liste des lignes passant à l'arrêt.</td>
</tr>
<tr class="even">
<td></td>
<td>➞ <mark><em><strong>LineRef</strong></em></mark></td>
<td><em>0:1</em></td>
<td><em>LineCode</em></td>
<td>Identifiant d'une ligne (issu du référentiel des lignes).</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Location</mark></strong></em></td>
<td><em>0:1</em></td>
<td><em>LocationStructure</em></td>
<td>Localisation géographique de l'arrêt.</td>
</tr>
</tbody>
</table>

### <span class="mark">Discovery Line</span>

#### <span class="mark">Requête LinesDiscoveryRequest</span>

| ***<span class="mark">LinesDiscoveryRequest</span>*** | *+Structure* | Requête d'accès à la liste des lignes |
|------------------------------------------------------------|--------------|---------------------------------------|

|                       |                                                   |     |                    |                                                                                                                                 |
|-----------------------|---------------------------------------------------|-----|--------------------|---------------------------------------------------------------------------------------------------------------------------------|
| *Log*                 | ***<span class="mark">Request­Timestamp</span>***  | 1:1 | *xsd:dateTime*     | <span class="mark">Date d’émission de la requête.</span>                                                                        |
| *Endpoint Properties* | ***<span class="mark">Address</span>***           | 0:1 | *Endpoint­Address*  | <span class="mark">Adresse réseau de destination de la réponse (ici une URL étant donné le choix d’implémentation SOAP).</span> |
|                       | ***<span class="mark">Requestor­Ref</span>***      | 1:1 | *Participant­Code*  | <span class="mark">Identifiant du demandeur (reprendre la structure \[*fournisseur*\] des identifiants).</span>                 |
|                       | ***<span class="mark">Message­Identifier</span>*** | 0:1 | *Message­Qualifier* | <span class="mark">Identifiant unique de ce message.</span>                                                                     |
|                       | ***<span class="mark">OperatorRef</span>***       | 0:1 | *Operator­Code*     | <span class="mark">Filtre permettant de n'obtenir que les lignes exploitées par un opérateur donné.</span>                      |

#### <span class="mark">Réponses aux LinesRequest</span>

| ***<span class="mark">AnnotatedLineStructure</span>*** | *+Structure* | <span class="mark">Description simplifiée d'une ligne.</span> |
|------------------------------------------------------------|--------------|---------------------------------------|

|                 |                                              |      |                                  |                                                                                                                                                                                                                                                                  |
|-----------------|----------------------------------------------|------|----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Line Identity* | ***<span class="mark">LineRef</span>***      | 1:1  | *LineCode*                       | <span class="mark">Identifiant de la ligne (issu du référentientiel des lignes).</span>                                                                                                                                                                          |
|                 | ***<span class="mark">LineName</span>***     | 1:1  | *NaturalLanguageStringStructure* | <span class="mark">Nom de la ligne (issu du référentientiel des lignes)..</span>                                                                                                                                                                                 |
|                 | ***<span class="mark">Monitored</span>***    | 0:1  | *xsd:boolean*                    | <span class="mark">Le champ obligatoire « Monitored » sera toujours égal à « true » indiquant ainsi que l’on dispose bien d’information temps réel à ce point (inutile de traiter les arrêts et lignes pour lesquels on n’a pas d'information temps réel)</span> |
|                 | ***<span class="mark">Destinations</span>*** | 0:\* | *AnnotatedDestinationStructure*  | <span class="mark">Le champ facultatif « Destinations » reste facultatif et permettra d’indiquer, en plus des extrémités de la ligne, si elle est composée de plus de deux itinéraires (aller et retour).</span>                                                 |

### <span class="mark">Discovery InfoChannel & Facility</span>

#### <span class="mark">Requêtes</span>

<span class="mark">Les requêtes ont toutes la même forme (l'exemple de
la *StopPointsRequest* est fourni ci-dessous).</span>

<span class="mark">Dans le cadre du profil France :</span>

- <span class="mark">Le champ facultatif «**address**» ne sera jamais
  présent,</span>

- <span class="mark">Le champ facultatif «**MessageIdentifier**» sera
  toujours présent et instancié (utilisé en particulier pour la gestion
  des cas d'erreur).</span>

<span class="mark"><u>Note</u>: l'attribut « version » référence la
version de SIRI utilisée (afin de permettre une gestion « sereine » des
futures versions, voir 5.9).</span>

<span class="mark">La mise à jour des données de référence devra être
réalisée périodiquement de façon à garantir la synchronisation des
référentiels des différents systèmes. On pourra envisager différents
modes de synchronisation :</span>

- <span class="mark">Des synchronisations à heures fixes
  (quotidiennement la nuit ou en milieu de journée pour les réseaux
  nocturnes),</span>

- <span class="mark">Des synchronisations à dates fixes (hebdomadaires,
  mensuelles, etc.),</span>

- <span class="mark">Des synchronisations manuelles.</span>

<span class="mark">Il est difficile d’envisager ici tous les cas et
modes de synchronisation, car l’objectif traité dans ces paragraphes
n’est pas de préconiser « comment faire » mais de s’adapter aux systèmes
existants.</span>

<span class="mark">Il faudra donc envisager des adaptations au cas par
cas, à formaliser dans le cadre de la contractualisation entre les
intervenants. Il est important de rappeler que ces accords particuliers
devront traiter de façon explicite et détaillée les différents cas
d’erreur qui pourront intervenir :</span>

- <span class="mark">Impossibilité de consulter les référentiels à la
  date et/ou l’heure prévue,</span>

- <span class="mark">Identification d’une incohérence de référentiel en
  exploitation, alors que le système est utilisé,</span>

- <span class="mark">Modification tardive du référentiel par
  l’exploitant,</span>

- <span class="mark">Etc.</span>

<span class="mark">Un tel mécanisme peut sembler attrayant, et il peut
être tentant de le pérenniser. Il faut toutefois bien garder à l'esprit
que s'il est pertinent pour deux systèmes en communication, il est
beaucoup plus délicat à mettre en place pour un grand nombre de systèmes
du fait de la problématique de mise à jour et de synchronisation qu'il
implique: on a en effet un nombre d'échanges à prévoir égal à N\*(N-1)
où N est le nombre de systèmes (donc 20 synchronisations quotidiennes
pour cinq systèmes).</span>

<span class="mark">Et, même si l’on a qu’un fournisseur et N clients, il
est clair que la mise en place d’un référentiel spécifique à
l’information temps réel ne permettra pas la mise en place de systèmes
d’information complets permettant à l’utilisateur de passer sans
difficulté de l’information théorique à l’information temps réel.</span>

#### <span class="mark">Réponses aux InfoChannelRequest</span>

<span class="mark">Tous les champs étant obligatoires, il n'y a pas
d'adaptation au cadre du profil France (on définit tout de même les
codes possibles : « Perturbation », « Information » ou « Commercial
»).</span>

<span class="mark">On peut toutefois noter que le champ « **icon** »
pourra souvent rester vide.</span>

<span class="mark">*<u>Note</u>*: voir la description du service de
messagerie pour plus de précisions.</span>

#### <span class="mark">Réponses aux FacilityRequest</span>

<span class="mark">Dans le cadre du profil France :</span>

- <span class="mark">Le champ facultatif « Monitored » sera toujours présent et égal à « true » (inutile de traiter les équipements pour lesquels on n’a pas d'information temps réel ou au moins mis à jour quotidiennement).</span>

- <span class="mark">Le champ facultatif «Facility» sera toujours
  présent :</span>

  - <span class="mark">Le champ facultatif «**FacilityRef**» ne sera
    jamais présent (déjà disponible au niveau supérieur),</span>

  - <span class="mark">Le champ facultatif «**Description**» reste
    facultatif,</span>

  - <span class="mark">Le champ facultatif «**FacilityClass**» reste
    facultatif,</span>

  - <span class="mark">Le champ facultatif «**Feature**» sera toujours
    présent et instancié,</span>

  - <span class="mark">Le champ facultatif «**FacilityLocation**» sera
    toujours présent et instancié,</span>

  - <span class="mark">Le champ «**AccessibilityAssessment**» reste facultatif,</span>

- <span class="mark">Le champ facultatif «**Extension**» ne sera jamais
  présent.</span>

<span class="mark">Les valeurs possibles pour ces différents champs
seront celles proposées par SIRI, mais pourront être réduites aux
valeurs jugées pertinentes dans le contexte France. Se reporter au profil France NeTEx pour l’interprétation des différents champs contenus dans «**AccessibilityAssessment**», notamment dans la partie Accessibilité du profil. </span>