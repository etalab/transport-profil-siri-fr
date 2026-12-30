# Connection Monitoring

## Requête d’information sur les correspondances

<div class="no_h">

| **Connection­Monitoring­Request** | *+Structure* | Requête d’information sur les correspondances |
|---------------------------------|--------------|-----------------------------------------------|

</div>

<table class="no_h">
<thead>
<tr class="header">
<th><em>Attributes</em></th>
<th><em><strong><mark>version</mark></strong></em></th>
<th>1:1</th>
<th><em>VersionString</em></th>
<th>Version du service “ Connection Monitoring”, intégrant le numéro de
version de profil par exemple. ‘2.1:FR-FR-1.0’.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>End­point Properties</em></td>
<td><em><strong>Request­Timestamp</strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTime</em></td>
<td>Date d'émission de la requête.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Message­Identifier</strong></em></td>
<td>0:1</td>
<td><em>Message­Qualifier</em></td>
<td></td>
</tr>
<tr class="odd">
<td><em>Topic</em></td>
<td><em><strong><mark>PreviewInterval</mark></strong></em></td>
<td>0:1</td>
<td><em>Positive­Duration­Type</em></td>
<td><mark>Si ce paramètre est présent, il indique que l'on souhaite
recevoir des informations sur toute arrivée et tout départ intervenant
dans la durée indiquée.</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>ConnectionLink­Ref</mark></strong></em></td>
<td>1:1</td>
<td><mark>→</mark> <em>Connec­tion­Link­Code</em></td>
<td><p><mark>Identifiant de la correspondance interrogée (à déterminer
entre les participants).</mark></p>
<p><mark>Pour mémoire, le « ConnectionLink » référence le cheminement
physique, alors que l’objet « Interchange » référence une correspondance
entre deux courses identifiées (généralement, un «Interchange » se
réalise donc en empruntant un « ConnectionLink »). </mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em>choix</em></td>
<td>–1:1</td>
<td></td>
<td>Seul l’un des filtres peut être utilisé.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>a) Connecting­Time­Filter</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Filtre temporel, indépendant des courses.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em>LineRef</em></strong></td>
<td>1:1</td>
<td>→ <em>Line­Code</em></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em>Direction Ref</em></strong></td>
<td>1:1</td>
<td>→ <em>Direction­Code</em></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>b)
Connecting­Journey­Filter</mark></strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td>Filtre basé sur les courses.</td>
</tr>
<tr class="even">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td><em>0:1</em></td>
<td><em>+Structure</em></td>
<td><mark>Emplacement pour extension utilisateur (cf
5.4.2.2)</mark>.</td>
</tr>
</tbody>
</table>

### Structure ConnectingTimeFilter

<div class="no_h">

| *Filter* | ***<span class="mark">Connecting­TimeFilter</span>*** |     | *+Structure*    | Filtre temporel pour les requêtes.                                           |
|----------|------------------------------------------------------|-----|-----------------|------------------------------------------------------------------------------|
|          | **➞ *LineRef***                                      | 1:1 | → *LineCode*      | Identifiant de la ligne amenante.                                            |
|          | **➞ *DirectionRef***                                 | 1:1 | → *Direction­Code* | Indication de direction (aller/retour).                                      |
|          | **➞ *Earliest­ArrivalTime***                          | 1:1 | *xsd:dateTime*  | Début de la fenêtre temporelle d’interrogation (basé sur l’heure d’arrivée). |
|          | **➞ *Latest­ArrivalTime***                            | 1:1 | *xsd:dateTime*  | Fin de la fenêtre temporelle d’interrogation (basé sur l’heure d’arrivée).   |

</div>

### Structure ConnectingJourneyFilter

<div class="no_h">

| *Filter* | ***Connecting­JourneyFilter*** |     | *+Structure*              | Filtre sur les courses.                                                     |
|----------|-------------------------------|-----|---------------------------|-----------------------------------------------------------------------------|
|          | **➞*Dated­Vehicle­JourneyRef*** | 1:1 | →  *Dated­Vehicle­Journey­Code* | Identifiant de la course.                                                   |
|          | **➞ *Aimed­Arrival­Time***      | 0:1 | *xsd:dateTime*            | Date et heure d’arrivée prévue au point d’arrêt (départ de correspondance). |

</div>

## Abonnement aux informations sur les correspondances

<div class="no_h">

| ***Connection­Monitoring­Subscription­Request*** | *+Structure* | Abonnement aux informations sur les correspondances. |
|-----------------------------------------------|--------------|------------------------------------------------------|

</div>

<table class="no_h">
<thead>
<tr class="header">
<th><em>Identity</em></th>
<th><em><strong>Subscriber­Ref</strong></em></th>
<th><em><strong>1:1</strong></em></th>
<th>→ <em>Participant­Code</em></th>
<th>Identification du système demandeur ( voir SIRI Partie 2 Common
<em><strong>SubscriptionRequest</strong></em> parameters).</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td><em><strong>Subscription­Identifier</strong></em></td>
<td>1:1</td>
<td><em>Subscription­Qualifier</em></td>
<td>Identifiant de l'abonnement pour le système demandeur.</td>
</tr>
<tr class="even">
<td><em>Lease</em></td>
<td><em><strong><mark>Initial­Termination­Time</mark></strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTIme</em></td>
<td><mark>Date et heure de fin de l'abonnement : un abonnement a
forcément une date et heure de fin (les partenaires pourront décider de
limiter la durée maximale d’un abonnement).</mark></td>
</tr>
<tr class="odd">
<td><em>Request</em></td>
<td><em><strong>Connection­Monitoring­Request</strong></em></td>
<td>1:1</td>
<td><em>+Structure</em></td>
<td>Voir ConnectionMonitoringRequest.</td>
</tr>
<tr class="even">
<td><em>Policy</em></td>
<td><em><strong><mark>Change­Before­Updates</mark></strong></em></td>
<td>0:1</td>
<td><em>Positive­DurationType</em></td>
<td><p><mark>Permet d'indiquer un écart de temps en dessous duquel on ne
souhaite pas être notifié (si l'on demande un seuil de 5mn et qu'un
horaire de départ change de 2 minutes, il n’y aura pas de notification,
évitant ainsi des flux d'information inutiles).</mark></p>
<p><mark>Si ce champ n'est pas présent, une valeur de <strong>5
minutesn</strong> est prise par défaut.</mark></p>
<p><mark>C’est une valeur « par défaut », qui est volontairement haute
pour ne pas surcharger les échanges : dans le cas nominal, elle devra
être précisée avec une valeur plus faible (mais tous les systèmes ne
fonctionnent pas à la minute, surtout côté client).</mark></p></td>
</tr>
<tr class="odd">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td><em>0:1</em></td>
<td><em>+Structure</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>

## Réponse aux requêts d’information sur les correspondances

<div class="no_h">

| ***ServiceDelivery*** | *+Structure* | Réponse aux requêtes d’information sur les correspondances. |
|-----------------------|--------------|-------------------------------------------------------------|

</div>

<div class="no_h">

| HEADER    | :::                                           | 1:1  | *See ServiceDelivery* |                                               |
|-----------|-----------------------------------------------|------|-----------------------|-----------------------------------------------|
| *Payload* | ***ConnectionMonitoring­FeederDelivery***      | 1:\* | *+Structure*          | voir ConnectionMonitoring­Feeder­Delivery.      |
|           | ***ConnectionMonitoring­DistributorDelivery*** | 1:\* | *+Structure*          | voir ConnectionMonitoringDistributor­Delivery. |

</div>

### Connection MonitoringFeeder Delivery

<div class="no_h">

| ***Connection­MonitoringFeeder­Delivery*** | *+Structure* | Réponse aux requêtes d’information sur les correspondances : description des alimentants. |
|------------------------------------------|--------------|-------------------------------------------------------------------------------------------|

</div>

<table class="no_h">
<thead>
<tr class="header">
<th><em>Attributes</em></th>
<th><em><strong>version</strong></em></th>
<th>1:1</th>
<th><em>VersionString</em></th>
<th>Numéro de version du service <em>Connection Monitoring</em>,
intégrant le numéro de version de profil (voir 5.9) (valeur fixe).</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>LEADER</td>
<td><em><strong>:::</strong></em></td>
<td>1:1</td>
<td><em>xxx­Delivery</em></td>
<td>voir xxx<strong>Delivery</strong>.</td>
</tr>
<tr class="even">
<td><em>Payload</em></td>
<td><em><strong>Monitored­Feeder­Arrival</strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td><p>Changement d’heure d’arrivée à la correspondance.</p>
<p>Voir MonitoredFeederArrival.</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Monitored­Feeder­Arrival­Cancellation</strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td><p>Annulation de passage à la correspondance.</p>
<p>Voir MonitoredFeederArrival.</p></td>
</tr>
<tr class="even">
<td><em>Any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>

#### Structure MonitoredFeederArrival

<div class="no_h">

| ***<span class="mark">MonitoredFeederArrival</span>*** | *+Structure* | Information sur l’amenant. |
|--------------------------------------------------------|--------------|----------------------------|

</div>

<table class="no_h">
<thead>
<tr class="header">
<th><em>Log</em></th>
<th><em><strong>Recorded­AtTime</strong></em></th>
<th>1:1</th>
<th><em>xsd:dateTime</em></th>
<th>Date et heure à laquelles ces données ont été produites.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>Identity</em></td>
<td><em><strong>Item­Identifier</strong></em></td>
<td>0:1</td>
<td><em>ItemIdentifier</em></td>
<td>Référence le message d’information.</td>
</tr>
<tr class="even">
<td><em>Feeder Inter­change Identity</em></td>
<td><em><strong><mark>Interchange­Ref</mark></strong></em></td>
<td>0:1</td>
<td>→ <em>Interchange­Code</em></td>
<td><p>Identifiant de la correspondance entre course.</p>
<p><mark>Dans le cadre du profil France, si ce paramètre est présent, il
sera constitué de la concaténation de l’identifiant de la course
arrivant et de celui de la course au départ (séparés par le caractère
‘<strong>:</strong>’).</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Connection­Link­Ref</strong></em></td>
<td>1:1</td>
<td>→ <em>Connection­Link­Code</em></td>
<td>Identifiant de la correspondance physique.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Stop­Point­Ref</mark></strong></em></td>
<td>0:1</td>
<td>→ <em>StopPoint­Code</em></td>
<td><p>Identifiant du point d’arrêt de l’amenant (généralement porté par
le ConnectionLink)..</p>
<p><mark>Il convient d'utiliser ici un identifiant d'objet de
référence : zone d'embarquement ou lieu d’arrêt multi ou monomal :
granularité la plus fine possible dans tous les cas.</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Order</strong></em></td>
<td>0:1</td>
<td><em>xsd:positive­Integer</em></td>
<td>Numéro d'ordre de l'arrêt dans la mission.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Stop­Point­Name</strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Nom du point d'arrêt.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Clear­Down­Ref</strong></em></td>
<td>0:1</td>
<td>→ <em>Cleardown­Code</em></td>
<td><em>Cleardown</em> : indicateur « véhicule à l’arrêt » ou « à
l’approche ».</td>
</tr>
<tr class="even">
<td><em>Journey Info</em></td>
<td><em><strong>Feeder­Journey</strong></em></td>
<td>1:1</td>
<td><em>Connecting­Journey­Structure</em></td>
<td>Description de la course de l’amenant.</td>
</tr>
<tr class="odd">
<td><em>Real-time call</em></td>
<td><em><strong><mark>VehicleAt­Stop</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p>Indicateur “Véhicule à l’arrêt”.</p>
<p><mark>Valeur par défaut : « false»</mark></p></td>
</tr>
<tr class="even">
<td><em>Call time</em></td>
<td><em><strong>AimedArrivalTime</strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure d'arrivée planifiée.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Expected­Arrival­Time</strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure d’arrivée prévue à l’arrêt.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>ArrivalPlatformName</strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Nom du quai d'arrivée.</td>
</tr>
<tr class="odd">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td><em>0:1</em></td>
<td><em>any</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>

#### Structure FeederJourney

<div class="no_h">

| ***<span class="mark">FeederJourney</span>*** | *+Structure* | Description de la course de l’amenant. |
|-----------------------------------------------|--------------|----------------------------------------|

</div>

<div class="no_h">

| *VehicleJourney­Identity* | ***LineRef***                             | 1:1   | → *LineCode*                | Identifiant de la ligne.                                                                       |
|--------------------------|-------------------------------------------|-------|---------------------------|------------------------------------------------------------------------------------------------|
|                          | ***DirectionRef***                        | 1:1   | → *Direction­Code*           | Indication de direction (aller/retour).                                                        |
|                          | ***Framed­Vehicle­JourneyRef***             | 0:1   | *+Structure*              | Identification de la course.                                                                   |
| *JourneyPattern­Info*     | ***:::***                                 | 0:1   | *Journey­Pattern­Info­Group* | Voir Journey­Pattern­Info­Group.                                                                  |
| *VehicleJourney­Info*     | ***:::***                                 | 0:1   | *Vehicle­JourneyInfo­Group* | Voir Vehicle­JourneyInfo­Group.                                                                  |
| *DisruptionGroup*        | ***:::***                                 | 0:1   | *Disruption­Group*         | Voir DisruptionInfo­Group.                                                                      |
| *Progress*               | ***<span class="mark">Monitored</span>*** | 0:1   | *xsd:boolean*             | Signale si l’information temps réel est disponible <span class="mark">(oui par défaut).</span> |
| *Call Times*             | ***Aimed­Arrival­Time***                    | 0:1   | *xsd:dateTime*            | Heure d’arrivée prévue à l’arrêt.                                                              |
| *any*                    | ***Extensions***                          | *0:1* | *any*                     | Emplacement pour extension utilisateur (cf 5.4.2.2).                                           |

</div>

#### Structure MonitoredFeederArrivalCancellation

<div class="no_h">

| ***<span class="mark">MonitoredFeederArrival­Cancellation</span>*** | *+Structure* | Information d’annulation de course. |
|--------------------------------------------------------------------|--------------|-------------------------------------|

</div>

<table class="no_h">
<thead>
<tr class="header">
<th><em>Log</em></th>
<th><em><strong>Recorded­AtTime</strong></em></th>
<th>1:1</th>
<th><em>xsd:dateTime</em></th>
<th>Date et heure auxquelles ces données ont été
produites/enregistrées.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>Identity</em></td>
<td><em><strong><mark>ItemRef</mark></strong></em></td>
<td>0:1</td>
<td><em>ItemIdentifier</em></td>
<td>Identifie l’objet qui est annulé (<mark>voir le
<em><strong>ItemRef</strong></em> correspondant dans les précédentes
notifications d’information de correspondance).</mark></td>
</tr>
<tr class="even">
<td><em>Feeder<br />
Inter­change<br />
Identity</em></td>
<td><em><strong><mark>Interchange­Ref</mark></strong></em></td>
<td>0:1</td>
<td>→ <em>Interchange<strong>­</strong>Code</em></td>
<td><p>Identifiant de la correspondance entre courses.</p>
<p><mark>Dans le cadre du profil France, si ce paramètre est présent, il
sera constitué de la concaténation de l’identifiant de la course
arrivant et de celui de la course au départ (séparés par le caractère
‘<strong>:</strong>’).</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>ConnectionLink­Ref</strong></em></td>
<td>1:1</td>
<td>→ <em>Connection­Link­Code</em></td>
<td>Identifiant de la correspondance physique.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>StopPoint­Ref</mark></strong></em></td>
<td>0:1</td>
<td>→ <em>StopPoint­Code</em></td>
<td><p>Identifiant du point d’arrêt de l’amenant (généralement porté par
le <em>ConnectionLink</em>).</p>
<p><mark>Il convient d'utiliser ici un identifiant d'objet de
référence :zone d'embarquement ou lieu d’arrêt multi ou monomal:
granularité la plus fine possible dans tous les cas.</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Order</strong></em></td>
<td>0:1</td>
<td><em>xsd:positive­Integer</em></td>
<td>Numéro d'ordre de l'arrêt dans la mission.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Stop­Point~Name</strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Nom du point d'arrêt.</td>
</tr>
<tr class="odd">
<td><em>Journey Info</em></td>
<td><em><strong>LineRef</strong></em></td>
<td>1:1</td>
<td>→ <em>LineCode</em></td>
<td>Identifiant de la ligne.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>DirectionRef</strong></em></td>
<td>1:1</td>
<td>→ <em>Destination­Code</em></td>
<td>Identifiant de la direction (aller/retour).</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Vehicle­JourneyRef</strong></em></td>
<td>1:1</td>
<td><em>+Framed­Vehicle­JourneyRef­Structure</em></td>
<td>Identification de la course.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>JourneyPatternRef</strong></em></td>
<td>0:1</td>
<td>→ <em>Journey­PatternCode</em></td>
<td>Identifiant de la mission.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>JourneyPatternName</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Nom ou numero de course présenté au public.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>VehicleMode</mark></strong></em></td>
<td>0:1</td>
<td><em>air | bus | coach | ferry | metro | rail | tram |
underground</em></td>
<td><p><mark>Mode de transport pour cette mission (il s’agit ici d’un
mode « générique », tous les avions par exemple seront air, et c’est le
<em>ProductCategory</em>, dans <em>ServiceInfoGroup</em>, qui donnera
plus de précisions, comme : <em>internationalFlight,
intercontinentalFlight, domesticScheduledFlight, shuttleFlight
…</em></mark></p>
<p><mark>Valeur par défaut : « bus »</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>RouteRef</strong></em></td>
<td>0:1</td>
<td>→ <em>RouteCode</em></td>
<td>Identifiant de l'itinéraire suivi.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Published­LineName</strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Nom commercial de la ligne.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>GroupOfLinesRef</mark></strong></em></td>
<td>0:1</td>
<td>→ <em>GroupOfLinesCode</em></td>
<td><mark>Identifiant du Goupe de Lignes (réseau ou tout autre groupe de
ligne auquel la course est rattachée<del>).</del></mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>DirectionName</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td><p><mark>Nom de la destination.</mark></p>
<p><mark>Ce nom peut par exemple contenir des informations comme "A" ou
"R" (Aller ou Retour) pour les lignes qui utilisent ces
informations.</mark></p></td>
</tr>
<tr class="odd">
<td><em>Info</em></td>
<td><em><strong>Reason</strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Cause de l’annulation.</td>
</tr>
<tr class="even">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td><em>0:1</em></td>
<td><em>any</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>

### Structure ConnectionMonitoringDistributorDelivery

<div class="no_h">

| ***<span class="mark">ConnectionMonitoringDistributor­Delivery</span>*** | *+Structure* | Information concernant le “partant”. |
|-------------------------------------------------------------------------|--------------|--------------------------------------|

</div>

<div class="no_h">

| *Attributes* | ***version***                          | 1:1   | *VersionString* | Version du service intégrant le numéro de version de profil (voir 5.9) par exemple. ‘2.1:FR-IDF-2.4’. |
|--------------|----------------------------------------|-------|-----------------|-------------------------------------------------------------------------------------------------------|
| LEADER       | ***:::***                              | 1:1   | *xxx­Delivery*   | Voir SIRI Partie 2-7.2.1.1 xxx***Delivery**.*                                                         |
| *Payload*    | ***WaitProlonged­Departure***           | 0:\*  | *+Structure*    | Description d’une prolongation d’attente*.*                                                           |
|              | ***Stopping­Position­Changed­Departure*** | 0:\*  | *+Structure*    | Déplacement du point de départ (et donc du trajet de correspondance).                                 |
|              | ***Distributor­Departure­Cancellation*** | 0:\*  | *+Structure*    | Annulation de départ.                                                                                 |
| *any*        | ***Extensions***                       | *0:1* | *+Structure*    | Emplacement pour extension utilisateur (cf 5.4.2.2).                                                  |

</div>

#### Structure WaitProlongedDeparture

<div class="no_h">

| ***<span class="mark">WaitProlongedDeparture</span>*** | *+Structure* | Description d’une prologation d’arrêt pour attente de l’amenant |
|--------------------------------------------------------|--------------|-----------------------------------------------------------------|

</div>

<div class="no_h">

| *Log*             | ***Recorded­AtTime***        | 1:1   | *xsd:dateTime*         | Date et heure auxquelles ces données ont été produites. |
|-------------------|-----------------------------|-------|------------------------|---------------------------------------------------------|
| *DistributorInfo* | ***:::***                   | 1:1   | *Distributor­Info­Group* | Voir DistributorInfoGroup (6.3.3.2.4).                  |
| *Change*          | ***Expected­Departure­Time*** | 1:1   | *xsd:dateTime*         | Nouvelle heure de départ prévue.                        |
| *any*             | ***Extensions***            | *0:1* | *any*                  | Emplacement pour extension utilisateur (cf 5.4.2.2).    |

</div>

#### Structure StoppingPositionChangedDeparture

<div class="no_h">

| ***<span class="mark">StoppingPosition­ChangedDeparture</span>*** | *+Structure* | Description d’un déplacement (temporaire) de point d’arrêt. |
|------------------------------------------------------------------|--------------|-------------------------------------------------------------|

</div>

<div class="no_h">

| *Log*             | ***Recorded­AtTime*** | 1:1 | *xsd:dateTime*         | Date et heure auxquelles ces données ont été produites. |
|-------------------|----------------------|-----|------------------------|---------------------------------------------------------|
| *Distributor­Info* | ***:::***            | 1:1 | *Distributor­Info­Group* | Voir DistributorInfoGroup (6.3.3.2.4)**.**              |
| *Change*          | ***ChangeNote***     | 1:1 | *NLString*             | Description de la nouvelle position (textuelle).        |
|                   | ***NewLocation***    | 0:1 | → *Location*             | Nouvelle position de l’arrêt.                           |

</div>

#### Structure Location

<div class="no_h">

| ***<span class="mark">LocationStructure</span>*** | 0:1 | *+Structure* | Geospatial Location. |
|---------------------------------------------------|-----|--------------|----------------------|

</div>

<table class="no_h">
<thead>
<tr class="header">
<th rowspan="2"><em>Attributes</em></th>
<th><em><strong><mark>id</mark></strong></em></th>
<th>0:1</th>
<th><em>xsd:NMTOKEN</em></th>
<th>Identifiant du point <mark>(pour un éventuel lien avec une base
Géospatiale ou un SIG)</mark>.</th>
</tr>
<tr class="odd">
<th><em><strong><mark>srsName</mark></strong></em></th>
<th>0:1</th>
<th><em>xsd:string</em></th>
<th><mark>Idenfitiant du référentiel de projection (conforme EPSG,
définit par l’OGC, et tel qu’utilisé par GML).</mark></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>Coordinates</em></td>
<td><em>choix</em></td>
<td>–1:1</td>
<td></td>
<td><p>La localisation peut être fournie soit en WGS 84 soit dans un
référentiel projeté (Lambert 2 étendu, par exemple).</p>
<p><mark>Ces deux possibilités sont conservées dans le profil SIRI
France.</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em>a) Lat/long</em></td>
<td>0:1</td>
<td></td>
<td>Si choix Lat/long permet de renseigner les données.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>i) Longitude</strong></em></td>
<td>0:1</td>
<td><em>Longitude­Type</em></td>
<td>Longitude à partir du meridien de Greenwich : de.180° (Est) à +180°
(Ouest). Degrés décimaux.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>ii) Latitude</strong></em></td>
<td>0:1</td>
<td><em>Latitude­Type</em></td>
<td>Latitude à partir de l’équateur. de -90° (Sud) à +90° (Nord) en
degrés décimaux.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>b) Coordi­nates</strong></em></td>
<td>0:1</td>
<td><em>xsd:string</em></td>
<td>Coordonnées au format GML en cohérence avec l’attribut
<em><strong>srsName</strong></em>.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Precision</strong></em></td>
<td>0:1</td>
<td><em>Distance</em></td>
<td>Précision du positionnement (en mètres).</td>
</tr>
</tbody>
</table>

#### Structure DistributorDepartureCancellation

<div class="no_h">

| ***DistributorDeparture­­Cancellation*** |                      |       | *+Structure*           | Indication d’annulation de depart.                      |
|----------------------------------------|----------------------|-------|------------------------|---------------------------------------------------------|
| *Log*                                  | ***Recorded­AtTime*** | 1:1   | *xsd:dateTime*         | Date et heure auxquelles ces données ont été produites. |
| *DistributorInfo*                      | ***:::***            | 1:1   | *Distributor­Info­Group* | Voir DistributorInfoGroup(6.3.3.2.4).                   |
| *Call time*                            | ***Reason***         | 1:1   | *NLString*             | Raison de l’annulation.                                 |
| *any*                                  | ***Extension***      | *0:1* | *any*                  | Emplacement pour extension utilisateur (cf 5.4.2.2).    |

</div>

#### Structure DistributorInfoGroup

<table class="no_h">
<thead>
<tr class="header">
<th><em>Distributor Inter­change_ Identity</em></th>
<th><em><strong><mark>Interchange­Ref</mark></strong></em></th>
<th>0:1</th>
<th>→ <em>InterchangeCode</em></th>
<th><p>Identifiant de la correspondance entre courses.</p>
<p><mark>Dans le cadre du profil France, si ce paramètre est présent, il
sera constitué de la concaténation de l’identifiant de la course
arrivant et de celui de la course au départ (séparés par le caractère
‘<strong>:</strong>’).</mark></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td><em><strong>Connection­Link­Ref</strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td>→ <em>Connection­Link­Code</em></td>
<td>Identifiant de la correspondance physique.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>StopPoint­Ref</mark></strong></em></td>
<td>0:1</td>
<td>→ <em>StopPoint­Code</em></td>
<td><p>Identifiant du point d’arrêt du partant (généralement porté par
le <em>ConnectionLink</em>).</p>
<p><mark>Il convient d'utiliser ici un identifiant d'objet de référence
zone d'embarquement ou lieu d’arrêt multi ou monomal: granularité la
plus fine possible dans tous les cas.</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Distributor­Order</strong></em></td>
<td>0:1</td>
<td><em>xsd:positive­Integer</em></td>
<td>Numéro d'ordre de l'arrêt dans la mission.</td>
</tr>
<tr class="even">
<td><em>Journey Info</em></td>
<td><em><strong>Distributor­Journey</strong></em></td>
<td>1:1</td>
<td><em>Connecting­Journey­Structure</em></td>
<td>Description de la course du véhicule au départ.</td>
</tr>
<tr class="odd">
<td><em>Feeder Info</em></td>
<td><em><strong>Feeder­Vehicle­JourneyRef</strong></em></td>
<td>0:*</td>
<td><em>Framed­Vehicle­Journey­Ref­Structure</em></td>
<td>Information sur la course de l’amenant (identifiant de la ou des
courses).</td>
</tr>
</tbody>
</table>

#### Structure ConnectingJourney

<table class="no_h">
<thead>
<tr class="header">
<th colspan="3"><em><strong>ConnectingJourney</strong></em></th>
<th><em>Connecting­JourneyStructure</em></th>
<th>Correspondance planifiée : description des courses impliquées :
alimentant (“feeder”) ou partant (« distributor”) suivant les cas.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>Vehicle­Journey­Identity</em></td>
<td><em><strong>LineRef</strong></em></td>
<td>0:1</td>
<td>→ <em>LineCode</em></td>
<td>Identifiant de la ligne.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Framed­Vehicle­JourneyRef</strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Identifiant de la course.</td>
</tr>
<tr class="odd">
<td><em>Journey­PatternInfo</em></td>
<td><em><strong>:::</strong></em></td>
<td>0:1</td>
<td><em>JourneyPattern­InfoGroup</em></td>
<td>Voir Journey­Pattern­Info­Group.</td>
</tr>
<tr class="even">
<td><em>Vehicle­Journey­Info</em></td>
<td><em><strong>:::</strong></em></td>
<td>0:1</td>
<td><em>VehicleJourney­InfoGroup</em></td>
<td>Voir Vehicle­JourneyInfo­Group.</td>
</tr>
<tr class="odd">
<td><em>Disruption­Group</em></td>
<td><em><strong>:::</strong></em></td>
<td>0:1</td>
<td><em>DisruptionGroup</em></td>
<td>Voir Disruption­Group.</td>
</tr>
<tr class="even">
<td><em>Progress</em></td>
<td><em><strong><mark>Monitored</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p><mark>Signale si les données temps réel sont disponibles pour
cette course (« false » permet de signaler une
délocalisation).</mark></p>
<p><mark>Valeur par défaut : « true».</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Aimed­Arrival­Time</strong></em></td>
<td>0:1</td>
<td>xsd:dateTime</td>
<td>Heure d’arrivée prévue à la correspondance.</td>
</tr>
<tr class="even">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td><em>0:1</em></td>
<td><em>any</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>