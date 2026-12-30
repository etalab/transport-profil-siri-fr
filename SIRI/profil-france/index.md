# Partie III. Description détaillée des messages




# Annexe B (informative) Production TimeTable

##  Requête d’information sur les horaires commandés/théoriques

| ***<span class="mark">ProductionTimetable­Request</span>*** |  *+Structure* | Requête d’information sur les horaires commandés/théoriques |
|------------------------------------------------------------|---------------|-------------------------------------------------------------|

| *Attributes*          | ***<span class="mark">Version</span>***             | 1:1                               | *VersionString*            | Version du service “ ***ProductionTimetable*** ”, intégrant le numéro de version de profil (voir 5.9)                                                                                                                   |
|-----------------------|-----------------------------------------------------|-----------------------------------|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Endpoint Properties* | ***<span class="mark">Request­Timestamp</span>***    | 1:1                               | *xsd:dateTime*             | Date d'émission de la requête.                                                                                                                                                                                          |
|                       | ***<span class="mark">Message­Identifier</span>***   | **<span class="mark">1:1</span>** | *Message­Qualifier*         | Numéro d'identification du message.                                                                                                                                                                                     |
| *Line Topic*          | ***<span class="mark">Validity­Period</span>***      | **<span class="mark">1:1</span>** | *ClosedDate­Range­Structure* | Période pour laquelle on souhaite avoir des informations horaires.                                                                                                                                                      |
|                       | **➞ *<span class="mark">Start</span>***             | 1:1                               | *xsd:dateTime*             | Date et heure de début de période.                                                                                                                                                                                      |
|                       | **➞ *<span class="mark">End</span>***               | 1:1                               | *xsd:dateTime*             | Date et heure de fin de période.                                                                                                                                                                                        |
|                       | ***<span class="mark">Timetable­Version­Ref</span>*** | 0:1                               | *xsd:string*               | Version du référentiel théorique connue : seuls les écarts par rapport à ce référentiel seront <span class="mark">transmis (ce champ ne sera utilisable qu’à partir de la mise en œuvre du référentiel régional)</span> |
|                       | ***<span class="mark">Operator­Ref</span>***         | 0:\*                              | → *Operator­Code*             | Identifie le ou les exploitants pour lesquel on souhaite obtenir des informations*.*                                                                                                                                    |
|                       | ***<span class="mark">Lines</span>***               |                                   |                            |                                                                                                                                                                                                                         |
|                       | **➞ *<span class="mark">LineDirection</span>***     |                                   |                            |                                                                                                                                                                                                                         |
|                       | ⮆ ***<span class="mark">LineRef</span>***           | 0:1                               | → *LineCode*                 | Identifie la ligne pour laquelle on souhaite obtenir des informations.                                                                                                                                                  |
| *Policy*              | ***<span class="mark">Incremental­Updates</span>***  | 0:1                               | *xsd:boolean*              | Indique si l’on souhaite ne disposer que des écarts par rapport aux données théoriques, ou de l’ensemble des informations sur la période.                                                                               |
|                       |                                                     |                                   |                            | <span class="mark">Emplacement pour extension utilisateur (cf 5.4.2.2)</span>.                                                                                                                                          |

<u>Note</u> : En fournissant des dates de début et de fin de période, on
pourra obtenir en réponse des modifications horaires sur toute la
période ; en retour SIRI fournira des « DatedVehicleJourney »,
c'est-à-dire des descriptions de courses valables pour un jour
d’application donné (on n’a pas, dans ce cas, de description d’une part
des courses et d’autre part des jours d’application). En d’autres
termes, si la période demandée couvre deux jours, et qu’une course est
active sur ces deux jours, la réponse comportera ces deux courses. La
différence s’établit au niveau des heures de départ et d’arrivée
indiquées par les éléments « Call » : ces heures sont en effet de type
« DateTime » et comportent donc à la fois le jour et l’heure.

## Abonnement aux informations sur les horaires commandés/théoriques

<div class="no_h">

| ***ProductionTimetable­SubscriptionRequest*** | *+Structure* | Requête pour un abonnement au service SIRI *Production Timetable Service*. |
|----------------------------------------------|--------------|----------------------------------------------------------------------------|

</div>

<div class="no_h">

| *Identity* | ***SubscriberRef***              | 0:1 | → *Participant­Code*       | Identification du système demandeur (voir SIRI Part 2 Common ***SubscriptionRequest*** parameters.)                                                                        |
|------------|----------------------------------|-----|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|            | ***Subscription­Identifier***     | 1:1 | *Subscription­Qualifier* | Identifiant de l'abonnement pour le système demandeur.                                                                                                                     |
| *Lease*    | ***Initial­Termination­Time***     | 1:1 | *xsd:dateTIme*          | Date et heure de fin de l'abonnement : un abonnement a forcément une date et heure de fin (les partenaires pourront décider de limiter la durée maximale d’un abonnement). |
| *Request*  | ***Production­Timetable­Request*** | 1:1 | *+Structure*            | Voir ProductionTimetable­Request.                                                                                                                                           |

</div>

## Réponse aux requêtes d’informations sur les horaires commandés/théoriques

<div class="no_h">

| ***<span class="mark">Production­Timetable­Delivery</span>*** | *+Structure* | Description des horaires sur la période |
|-------------------------------------------------------------|--------------|-----------------------------------------|

</div>

<div class="no_h">

| *Attributes* | ***<span class="mark">version</span>*** | 1:1  | *VersionString* | Numéro de version du service *Production Timetable*, intégrant le numéro de version de profil (valeur fixe). |
|--------------|-----------------------------------------|------|-----------------|--------------------------------------------------------------------------------------------------------------|
| *LEADER*     | ***::***                                | 1:1  | *xxx­Delivery*   | Voir paragraphe 2.2.                                                                                         |
| *Payload*    | ***Dated­Timetable­Version­Frame***        | 0:\* | *+Structure*    | Voir DatedTimetableVersionFrame element.                                                                     |
|              |                                         |      |                 |                                                                                                              |

</div>

## Structure DatedTimetableVersionFrame

<div class="no_h">

| ***DatedTimetableVersionFrame*** | *+Structure* | Fournit les courses applicables pour un itinéraire |
|----------------------------------|--------------|----------------------------------------------------|

</div>

<table class="no_h">
<thead>
<tr class="header">
<th><em>Log</em></th>
<th><em><strong><mark>Recorded­AtTime</mark></strong></em></th>
<th>1:1</th>
<th><em>xsd:dateTime</em></th>
<th>Date et heure auxquelles ces données ont été produites.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>Line</em></td>
<td><em><strong><mark>LineRef</mark></strong></em></td>
<td>1:1</td>
<td><em>LineCode</em></td>
<td>Identifiant de la ligne.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>DirectionRef</mark></strong></em></td>
<td>1:1</td>
<td><em>Direction­Code</em></td>
<td><p>Identifie la direction (typiquement Aller/Retour).</p>
<p><mark>La sélection de ce champ n’est pas dans la logique du reste du
profil (plutôt porté par Destination, voir plus bas) mais est maintenue
du fait de la cardinalité imposée par SIRI.</mark></p></td>
</tr>
<tr class="odd">
<td><em>Journ­eys</em></td>
<td><em><strong><mark>Dated­Vehicle­Journey</mark></strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td>Description des horaires de la course.</td>
</tr>
</tbody>
</table>

## Structure DatedVehicleJourney

<div class="no_h">

| ***<span class="mark">DatedVehicleJourney</span>*** | *+Structure* | Description de la course |
|-----------------------------------------------------|--------------|--------------------------|

</div>

<table class="no_h">
<thead>
<tr class="header">
<th><em>Vehicle Journey Identity</em></th>
<th><em><mark>choix</mark></em></th>
<th>-1:1</th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td><em><strong><mark>Dated­Vehicle­Journey­Code</mark></strong></em></td>
<td>0:1</td>
<td>→ <em>Vehicle­Journey­Code</em></td>
<td>Identifie la course datée.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Framed-Vehicle-JourneyRef</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td><p>Identifie la course datée.</p>
<p>Cette version permet de préciser la version de jeu de données associé
et est recommandée à partir de SIRI 2 (et doc du profil 2.4). Le
mécanisme de choix placé ici permet d'assurer la compatibilité
ascendante.</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>ExtraJourney</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p>Signale qu’il s’agit d’une nouvelle course, ajoutée par rapport
aux horaires théoriques.</p>
<p>Valeur par défaut : « false»</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Cancellation</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p>Signale la suppression de la course identifiée.</p>
<p>Valeur par défaut : « false»</p></td>
</tr>
<tr class="odd">
<td><em>Journey Pattern Info</em></td>
<td><em><strong>:::</strong></em></td>
<td>0:1</td>
<td><em>Journey­Pattern­Info­Group</em></td>
<td>Voir Journey­Pattern­Info­Group.</td>
</tr>
<tr class="even">
<td><em>Service Info</em></td>
<td><em><strong>:::</strong></em></td>
<td>0:1</td>
<td><em>Service­Info­Group</em></td>
<td>Voir ServiceInfo­Group.</td>
</tr>
<tr class="odd">
<td><em>Journey Info</em></td>
<td><em><strong><mark>Vehicle­Journey­Name</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Nom commercial de la course.</td>
</tr>
<tr class="even">
<td><em>Notes</em></td>
<td><em><strong><mark>Destination­Display</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Destination telle qu'elle est affichée sur la girouette du véhicule
à cet arrêt (ou sur l’afficheur local).</td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Timetable­info</em></td>
<td><em><strong><mark>Headway­Service</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p>Indique si la course est gérée dans un contexte d’exploitation
(ou d’information seulement) en fréquence.</p>
<p>Valeur par défaut : « false»</p></td>
</tr>
<tr class="odd">
<td><em>Real-time Info</em></td>
<td><em><strong><mark>Monitored</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p>Signale si les données temps réel sont disponibles pour cette
course (« false » permet de signaler une délocalisation).</p>
<p>Valeur par défaut : « true»</p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><em>Children</em></td>
<td><em><strong><mark>Dated­Calls</mark></strong></em></td>
<td>1:1</td>
<td><em>+Structure</em></td>
<td>Description ordonnée des points d’arrêts et heures de passage.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>Dated­Call</mark></em></strong></td>
<td>2:*</td>
<td><em>+Structure</em></td>
<td>Voir DatedCall</td>
</tr>
</tbody>
</table>

## Structure DatedCall

<div class="no_h">

| ***DatedCall*** | *+Structure* | Information et heures de passage à l’arrêt |
|-----------------|--------------|--------------------------------------------|

</div>

<table class="no_h">
<thead>
<tr class="header">
<th><em>Stop Identity</em></th>
<th><em><strong><mark>StopPoint­Ref</mark></strong></em></th>
<th>1:1</th>
<th>→ <em>StopPoint­Code</em></th>
<th><mark>Il convient d'utiliser ici un identifiant d'objet issu du
profil NeTex Fr (Lieu d’arrêt mono ou multimodal, zone d'embarquement):
granularité la plus fine possible dans tous les cas.</mark></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td><em><strong><mark>Order</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:positive­Integer</em></td>
<td>Numéro d'ordre de l'arrêt dans la mission.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>StopPoint­Name</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td><p>Nom du point d'arrêt (cf 2.2).</p>
<p><mark>Si plusieurs noms sont disponibles chez le producteur, le nom
le plus détaillé sera utilisé en priorité.</mark></p></td>
</tr>
<tr class="odd">
<td><em>Service Info</em></td>
<td><em><strong><mark>Destination­Display</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Destination telle qu'elle est affichée sur la girouette du véhicule
à cet arrêt (ou sur l’afficheur local).</td>
</tr>
<tr class="even">
<td><em>Arrival</em></td>
<td><em><strong><mark>Aimed­Arrival­Time</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Date et heure d'arrivée théorique (ou commandée)</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Arrival­Platform­Name</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Identification ou nom du quai d'arrivée.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>Aimed­­QuayName</mark></em></strong></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td><mark>Indication de la voie d'arrivée (en complément de
Platform)<em>. </em></mark></td>
</tr>
<tr class="odd">
<td><em>Departure</em></td>
<td><em><strong><mark>Aimed­Departure­Time</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Date et heure de départ théorique (ou commandée).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Departure­Platform­Name</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Identification ou nom du quai de départ.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Departure­Boarding­Activity</mark></strong></em></td>
<td>0:1</td>
<td><em>boarding | noBoarding| passthru</em></td>
<td>Caractérisation de l'horaire de départ attendu (ou mesuré si le
véhicule est à quai).</td>
</tr>
<tr class="even">
<td><em>Headway</em></td>
<td><em><strong><mark>Aimed­Headway­Interval</mark></strong></em></td>
<td>0:1</td>
<td><em>Positive­DurationType</em></td>
<td>Fréquence de passage théorique (ou commandée).</td>
</tr>
<tr class="odd">
<td><em>Interchange</em></td>
<td><em><strong><mark>Targeted­Interchange</mark></strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td><p>Permet de signaler une correspondance programmée à ce point arrêt
(possibilité d’attendre une course arrivant).</p>
<p>Voir Structure Targeted­Interchange (cf B.7).</p></td>
</tr>
</tbody>
</table>

## Structure TargetedInterchange

<table class="no_h">
<thead>
<tr class="header">
<th><em><strong><br />
<mark>Targeted­Interchange</mark></strong></em></th>
<th><em>+Structure</em></th>
<th>Description d’une correspondance programmée (description de
l’arrivant).</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

<table class="no_h">
<thead>
<tr class="header">
<th><em>Identity</em></th>
<th><em><strong><mark>Interchange­Code</mark></strong></em></th>
<th>0:1</th>
<th>→ <em>Inter­change­Code</em></th>
<th><p>Identification de la correspondance.</p>
<p><mark>Dans le cadre du profil France, si ce paramètre est présent, il
sera constitué de la concaténation de l’identifiant de la course de
l’arrivant et de celui de la course au départ (séparés par le caractère
‘<strong>:</strong>’)</mark></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td><em><strong><mark>Distributor­Vehicle­Journey­Ref</mark></strong></em></td>
<td>1:1</td>
<td>→ <em>Dated­Vehicle­Journey­Code</em></td>
<td>Identifie la course de l’arrivant</td>
</tr>
<tr class="even">
<td><em>Connection</em></td>
<td><em><strong><mark>Distributor­Connection­Link</mark></strong></em></td>
<td>1:1</td>
<td><em>+Structure</em></td>
<td>Description du cheminement physique de correspondance.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>Connection­Code</mark></em></strong></td>
<td>1:1</td>
<td><em>Connection­Code</em></td>
<td><p>Identifiant du cheminement physique de correspondance.</p>
<p><mark>Ce champ est obligatoire dans le XSD SIRI, et l’est donc aussi
dans le profil France : toutefois s’il n’était pas disponible au niveau
du système alimentant, le champ sera fourni, mais laissé
vide.</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>Stop­Point­Ref</mark></em></strong></td>
<td>0:1</td>
<td>→ <em>StopPoint­Code</em></td>
<td><p>Identifant du point d’arrêt de départ de la correspondance.</p>
<p><mark>Il convient d'utiliser ici un identifiant d'objet de référence
partagé entre les systèmes communiquants (cf 5.4.1.1).</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>Interchange­Duration</mark></em></strong></td>
<td>0:1</td>
<td><em>Positive­Duration­Type</em></td>
<td>Durée de la correspondance (temps « normal » de marche à pied).</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞
<em><mark>Frequent­Traveller­Duration</mark></em></strong></td>
<td>0:1</td>
<td><em>Positive­Duration­Type</em></td>
<td>Durée de la correspondance pour un voyageur habitué.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞
<em><mark>Occasional­Traveller­Duration</mark></em></strong></td>
<td>0:1</td>
<td><em>Positive­Duration­Type</em></td>
<td>Durée de la correspondance pour un voyageur lent ou ne connaissant
pas la correspondance.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>Impaired­Access­Duration</mark></em></strong></td>
<td>0:1</td>
<td><em>Positive­Duration­Type</em></td>
<td>Durée de la correspondance pour une personne à mobilité
réduite.</td>
</tr>
<tr class="odd">
<td><em>Interchange Properties</em></td>
<td><em><strong><mark>StaySeated</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p>« true » signale que la correspondance s’effectue en restant dans
le même véhicule.</p>
<p>Valeur par défaut : « false»</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Guaranteed</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p>« true » signale que la correspondance est garantie ou non.</p>
<p>Valeur par défaut : « false»</p></td>
</tr>
<tr class="odd">
<td><em>Interchange Times</em></td>
<td><em><strong><mark>Maximum­Wait­Time</mark></strong></em></td>
<td>0:1</td>
<td><em>Positive­Duration­Type</em></td>
<td>Temps maximum qu’attendra le véhicule au départ si l’amenant est en
retard.</td>
</tr>
</tbody>
</table>

# Bibliographie

1.  ISO 8601, Data elements and interchange formats – Information
    interchange – Representation of dates and times
2.  ISO 639/IETF 1766, Tags for the Identification of Languages
3.  ISO/IEC 19501-1:2002, Unified Modelling Language (UML) – Part 1:
    Specification
4.  Normes nationales, enparticulier NEPTUNE, TransXChange, BISON and
    VDV 452, et d’autres documents comme NOPTIS
5.  ERA TAP-TSI: Commission Regulation (EU) No 454/2011 of 5 May 2011 on
    the technical specification for interoperability relating to the
    subsystem ‘telematics applications for passenger services’ of the trans-European rail system.
6.  UIC recommendations and leaflets
7.  XML, Extensible Mark-up Language (XML) 1.0 W3C Recommendation 04
    February 2004, available at
    http://www.w3.org/TR/2004/REC-xml-20040204.
8.  Europe on the Move: Commission takes action for clean, competitive and connected mobility <https://ec.europa.eu/transport/modes/road/news/2017-05-31-europe-on-the-move_en>
9.  Commission Delegated Regulation on the provision of EU-wide
    multimodal travel information service <http://ec.europa.eu/info/law/better-regulation/initiatives/c-2017-3574_en>
10. Github SIRI disponible sur le lien <http://github.com/siri-cen/siri>

Accès aux xsd et wsdl SIRI

<span id="_Documents_d’accompagnement"
class="anchor"></span>***Documents d’accompagnement***

\[A1\] Description des Cas d’usage du profil SIRI France

\[A2\] Règles de gestion dynamique

\[A3\] Bonnes Pratiques Implémentation SIRI
