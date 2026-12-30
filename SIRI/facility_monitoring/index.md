# Facility Monitoring

Dans le cadre du profil SIRI France le terme ‘Facility’ ne sera pas
traduit en français. Aucun terme équivalent pertinent n’ayant été
trouvé. Une facility désigne à la fois :

- Un équipement
- Des services (Banquaires, Commerces, …)
- Un véhicule
- Un emplacement de parking
- Une zone
- …

A chaque « Facility » peut être associé un mécanisme de comptage et une
localisation.

Ce service permet d’échanger :

- La définition d’une « Facility » (vs un identifiant), y compris sa
  localisation. **Dans le cadre du profil France** **l’utilisation de
  l’identifiant sera privilégiée**. La définition de la « Facility »
  étant connu au travers d’échanges NetEx (cf Profil NetEx France)
- L’état d’une ou plusieurs « facilities » (disponibilité) et des
  actions possibles pour traiter une indisponibilité.
- Et/ou des informations de comptage (le type, l’unité et la valuer).
- Et/ou des informations de localisation (identifiants de point d’arrêt,
  lieu d’arrêt, vehicule, course, exploitant, …)
- Des impacts des états de la « facility » sur l’accessibilité

## Requête d’information sur l’état des équipements « Facility » pour lequel les informations seront retournées

| ***<span class="mark">FacilityMonitoringRequest</span>*** | *+Structure* | Requête pour obtenir des informations temps reel sur un ‘Service’ |
|-----------------------------------------------------------|--------------|---------------------------------------|

<span class="mark"></span>

<table class="no_h">
<tbody>
<tr class="odd">
<td>Attrib­utes</td>
<td colspan="2"><em><strong><mark>Version</mark></strong></em></td>
<td>1:1</td>
<td>
<p><em>Version­String</em></p>
</td>
<td>
<p>Version du service ‘Facility Monitoring’ integrant le numéro de
<mark>version du profil France ‘2.1:FR-1.0’</mark></p>
</td>
</tr>
<tr class="even">
<td>End­pointProperties</td>
<td colspan="2">
<p><em><strong>Request­Timestamp</strong></em></p>
</td>
<td>1:1</td>
<td>
<p><em>xsd:dateTime</em></p>
</td>
<td>Date d’émission de la requête</td>
</tr>
<tr class="odd">
<td></td>
<td colspan="2">
<p><em><strong>Message­Identifier</strong></em></p>
</td>
<td><strong><mark>1:1</mark></strong></td>
<td>
<p><em>Message­Qualifier</em></p>
</td>
<td>Numéro d’identification du message</td>
</tr>
<tr class="even">
<td colspan="2">
<p><em>Topic</em></p>
</td>
<td>
<p><em><strong><mark>FacilityRef</mark></strong></em></p>
</td>
<td>0:1</td>
<td>
<p><em>FacilityCode</em></p>
</td>
<td>
<p><mark>Il convient d’utiliser ici un identifiant d’objet de type
‘Facility’ pour lequel les informations seront retournées</mark></p>
</td>
</tr>
<tr class="odd">
<td colspan="2"></td>
<td>
<p><em><strong>LineRef</strong></em></p>
</td>
<td>0:1</td>
<td><em>LineCode</em></td>
<td>
<p>Filtre permettant d’obtenir les informations temps reel de tous les
« facilities » d’une ligne.</p>
</td>
</tr>
<tr class="even">
<td colspan="2"></td>
<td><em><strong>StopPoint­Ref</strong></em></td>
<td>0:1</td>
<td><em>StopPoint­Code</em></td>
<td>
<p>Filtre permettant d’obtenir les informations temps reel de tous les
« Facilities » d’un point d’arrêt.</p>
</td>
</tr>
<tr class="odd">
<td colspan="2"></td>
<td><em><strong>VehicleRef</strong></em></td>
<td>0:1</td>
<td><em>Vehicle­Code</em></td>
<td>Filtre permettant d’obtenir les informations temps réel de tous les
services d’un véhicule.</td>
</tr>
<tr class="even">
<td colspan="2"></td>
<td><em><strong>StopPlaceRef</strong></em></td>
<td>0:1</td>
<td><em>StopPlace­Code</em></td>
<td>Filtre permettant d’obtenir les informations temps réel de tous les
services d’un lieu d’arrêt.</td>
</tr>
<tr class="odd">
<td colspan="2"></td>
<td>
<p><em><strong>StopPlaceComponentRef</strong></em></p>
</td>
<td>0:1</td>
<td><em>StopPlaceComponent­Code</em></td>
<td>Filtre permettant d’obtenir les informations temps réel de tous les
services d’un composant de lieu d’arrêt.</td>
</tr>
<tr class="even">
<td colspan="2"></td>
<td>
<p><em><strong><mark>SiteRef</mark></strong></em></p>
</td>
<td>0:1</td>
<td><em>Site­Code</em></td>
<td><p>Reference to a Site.</p>
<p><mark>Utilisé pour les nouveaux modes et les
parkings</mark>.</p></td>
</tr>
<tr class="odd">
<td colspan="2">Request Policy</td>
<td>
<p><em><strong><mark>Maximum­FacilityStatus</mark></strong></em></p>
</td>
<td>0:1</td>
<td><em>xsd:positive­Integer</em></td>
<td><mark>Nombre maximum de Facility à prendre en compte dans la
réponse. Si aucune valeur n’est spécifiée, tous les services disponibles
et rentrant dans les filtres spécifiés sont retournés.</mark></td>
</tr>
</tbody>
</table>

## Requête d’abonnement sur l’état des Services

| ***VehicleMonitoring­SubscriptionRequest*** | *+Structure* | <span class="mark">Requête d’abonnement pour obtenir les informations temps réels sur l’état des services.</span> |
|--------------------------------------------|--------------|---------------------------------------|

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 16%" />
<col style="width: 5%" />
<col style="width: 14%" />
<col style="width: 55%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>Identity</em></td>
<td><em><strong>SubscriberRef</strong></em></td>
<td>0:1</td>
<td><em>Participant­Code</em></td>
<td><mark>Identification du système demandeur (See SIRI Part 2 Common
SubscriptionRequest parameters).</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Subscription­Identifier</strong></em></td>
<td><strong>1:1</strong></td>
<td><em>Subscription­Qualifier</em></td>
<td><mark>Identifiant de l’abonnement pour le système
demandeur.</mark></td>
</tr>
<tr class="odd">
<td><em>Lease</em></td>
<td><em><strong><mark>Initial­Termination­Time</mark></strong></em></td>
<td><strong>1:1</strong></td>
<td><em>xsd:dateTIme</em></td>
<td><mark>Date et heure de fin de l'abonnement : un abonnement a
forcément une date et heure de fin (les partenaires pourront décider de
limiter la durée maximale d’un abonnement).</mark></td>
</tr>
<tr class="even">
<td><em>Request</em></td>
<td><em><strong>Facility­Monitoring­Request</strong></em></td>
<td><strong>1:1</strong></td>
<td><em>+Structure</em></td>
<td><mark>Cf 6.6.1</mark>.</td>
</tr>
<tr class="odd">
<td><em>Policy</em></td>
<td><em><strong><mark>Incremental­Updates</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p>Indique s’il faut notifier uniquement les changements
d'information ou s’il faut systématiquement renvoyer toutes les
informations si l'une d'elles change.</p>
<p><mark>Valeur par défaut : « true » (mise à jour
incrémentale)</mark><em>.</em></p></td>
</tr>
</tbody>
</table>

## Structure FacilityMonitoringDelivery

La réponse à la requête contient les informations d’état d’un ou
plusieurs équipements/services

| ***FacilityMonitoringDelivery*** | *+Structure* | Description de l’état des services. |
|----------------------------------|--------------|---------------------------------------|

|              |                         |         |                      |                                                      |
|--------------|-------------------------|---------|----------------------|------------------------------------------------------|
| *Attributes* | ***version***           | **1:1** | *VersionString*      | Numéro de version du service Facility Monitoring.    |
| LEADER       | ***:::***               | **1:1** | xxx*Service­Delivery* |                                                      |
| *Pay­oad*     | ***FacilityCondition*** | 0:\*    | *+Structure*         | Description de l’état d’un service.                  |
| any          | ***Extensions***        | 0:1     | Any                  | Emplacement pour extension utilisateur (cf 5.4.2.2). |

La structure FacilityCondition porte les informations de définition de
la facility, son état, les éventuelles informations de comptage
associées, les informations de localisation et des informations
complémentaires (lien vers la perturbation ou l’action corrective
identifiée, …)

Le profil SIRI France permet de remonter les informations d’état, de
comptage et de localisation.

### Description de la structure ‘FacilityCondition’

<div class="no_h">

| ***FacilityCondition*** | *+Structure* | Description de l’état d’une “Facility ». |
|-------------------------|--------------|------------------------------------------|

</div>

<table class="no_h">
<tbody>
<tr class="odd">
<td><p><em>Facility</em></p>
<p><em>(choice)</em></p></td>
<td><em><strong><mark>Facility</mark></strong></em></td>
<td>1:1</td>
<td><em>+Structure</em></td>
<td><p>Description Générale d’une facility (cf
<strong>Facility</strong>).</p>
<p><mark>La definition d’une FACILITY sera lorsque possible faite au
travers des échanges NeTEx. L’utilisation du service SIRI à cette fin
sera à limiter au maximum. Voir FM-1</mark>.</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>FacilityRef</mark></strong></em></td>
<td>1:1</td>
<td>→ <em>FacilityCode</em></td>
<td><p>Identifiant d’une Facility.</p>
<p><mark>L’utilisation de references aux facility sera
privilégiée</mark> <mark>Voir FM-1</mark>.</p></td>
</tr>
<tr class="odd">
<td><em>Status</em></td>
<td><em><strong><mark>FacilityStatus</mark></strong></em></td>
<td>1:1</td>
<td><em>+Structure</em></td>
<td><mark>Description de l’état d’un Facility (cf §6.6.3.2).</mark></td>
</tr>
<tr class="even">
<td><em>Counting</em></td>
<td><em><strong>MonitoredCounting</strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Mise à jour du compteur associé à la « Facility » (cf
§6.6.3.3).</td>
</tr>
<tr class="odd">
<td><em>Position</em></td>
<td><em><strong>FacilityUpdatedPosition</strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Mise à jour de la position de la « Facility » (cf §6.6.3.1.1).</td>
</tr>
<tr class="even">
<td><em>Situation</em></td>
<td><em><strong><mark>SituationRef</mark></strong></em></td>
<td>0:1</td>
<td><em>SituationCode</em></td>
<td>Identifiant d’une SITUATION associée à l'état de
l'installation.</td>
</tr>
<tr class="odd">
<td><em>Timing<br />
information</em></td>
<td><em><strong>ValidityPeriod</strong></em></td>
<td>0:*1</td>
<td><em>+Structure</em></td>
<td>Période de validité (début et durée) de la condition des du
jour-type Voir <em><strong>ValidityCondition</strong>.</em></td>
</tr>
<tr class="even">
<td>any</td>
<td><em><strong>Extensions</strong></em></td>
<td>0:1</td>
<td>Any</td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>

<div class="no_h">

| <span class="mark">FM001</span> | La définition de la « Facility » sera récupérée via un flux NeTEx. Le service SIRI FM privilégiera l’utilisation du champ FacilityRef. |
|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|

</div>

#### Description de la structure ‘Facility’

<div class="no_h">

| <span class="mark">FM002</span> | A renseigner uniquement si non inclue dans les exchanges NeTEx |
|---------------------------------|----------------------------------------------------------------|

| ***Facility*** | *+Structure* | Décrit l’état de la « Facility ». |
|----------------|--------------|---------------------------------------|

</div>

<table>
<colgroup>
<col style="width: 11%" />
<col style="width: 25%" />
<col style="width: 5%" />
<col style="width: 17%" />
<col style="width: 40%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>Identify</em></td>
<td><em><strong><mark>FacilityCode</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>FacilityCode</em></td>
<td>Identifiant de la “Facility”.</td>
</tr>
<tr class="even">
<td><em>Description</em></td>
<td><em><strong>Description</strong></em></td>
<td>0:1</td>
<td><em>nLString</em></td>
<td>Description de la f”acility”.</td>
</tr>
<tr class="odd">
<td><em>Class</em></td>
<td><em><strong><mark>FacilityClass</mark></strong></em></td>
<td>0:1</td>
<td><p><em><mark>fixedEquipment</mark></em></p>
<p><em><mark>mobileEquipment</mark></em></p>
<p><em><mark>siteComponent</mark></em></p>
<p><em><mark>site</mark></em></p>
<p><em><mark>parkingBay</mark></em></p>
<p><em><mark>vehicle</mark></em></p></td>
<td>Définition de la catégorie de la «  Facility ».(cf
6.6.3.1.1.1).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Feature</mark></strong></em></td>
<td>0:*</td>
<td><em>enumeration</em></td>
<td><p><mark>Fonctionalités du service.</mark></p>
<p><mark>Cf profil Accessiblité” NeTEx [R1]</mark>.</p></td>
</tr>
<tr class="odd">
<td>Temporal</td>
<td><em><strong>ValidityCondition</strong></em></td>
<td>0:*1</td>
<td><em>+Structure</em></td>
<td>Période de validité de la « Facility ».</td>
</tr>
<tr class="even">
<td><em>Location</em></td>
<td><em><strong><mark>FacilityLocation</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td><mark>Localisation du service exprimée sous la forme d’un
identifiant d’objet parmi les types identifies ci-dessous.</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em>LineRef</em></strong></td>
<td>0:1</td>
<td><em>LineCode</em></td>
<td>Identifant d’une ligne (au sens Transmodel) sur laquelle le service
est localisé.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em>StopPointRef</em></strong></td>
<td>0:1</td>
<td><em>StopPoint­Code</em></td>
<td>Identifiant d’un point d’arrêt planifié (au sens Transmodel) sur
lequel le service est localisé.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em>VehicleRef</em></strong></td>
<td>0:1</td>
<td><em>Vehicle­Code</em></td>
<td>Identifiant d’un véhicule (au sens Transmodel) sur lequel le service
est localisé.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>StopPlaceRef</mark></em></strong></td>
<td>0:1</td>
<td><em>Stop­Place­Code</em></td>
<td><mark>Identifiant d’un lieu d’arrêt (au sens Transmodel) sur lequel
le service est localisé</mark>.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>StopPlaceComponentId</mark></em></strong></td>
<td>0:1</td>
<td><em>ComponentId</em></td>
<td><mark>Identifiant d’un composant de lieu d’arrêt (au sens
Transmodel) sur lequel le service est localisé</mark>.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>OperatorRef</mark></em></strong></td>
<td>0:1</td>
<td><em>OperatorRef</em></td>
<td><p>OPERATOR of a VEHICLE JOURNEY. Note : L’opérateur peut changer au
cours d'un voyage. Cela permet indiquer l'opérateur au point actuel du
trajet.</p>
<p>Il convient d’utiliser « Journey Parts » pour enregistrer tous les
opérateurs de l'ensemble du trajet.</p></td>
</tr>
<tr class="odd">
<td>Accessibility</td>
<td><em><strong><mark>AccessibilityAssessment</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td><mark>Description des informations d’accessibilité liées à l’état du
service. (cf 6.6.3.1.1.3)</mark>.</td>
</tr>
<tr class="even">
<td>any</td>
<td><em><strong>Extensions</strong></em></td>
<td>0:1</td>
<td>Any</td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>

##### Description de l’enum FacilityClass

Les valeurs retenues par le profil SIRI France sont les suivantes :

| **SIRI-FM**                                 | **Description**                                   |
|---------------------------------------------|---------------------------------------------------|
| *<span class="mark">fixedEquipment</span>*  | « Facility » est un équipement fixe.              |
| *<span class="mark">mobileEquipment</span>* | « Facility » est un équipement mobile (embarqué). |
| *<span class="mark">site</span>*            | <span class="mark">Facility est un site.</span>   |
| *<span class="mark">parkingBay</span>*      | Facility est un emplacement de parking.           |
| *<span class="mark">vehicle</span>*         | Facility est un véhicule.                         |

##### Description de l’enum ‘Feature’

Se reporter au profil NeTex France Accessibilité \[R1\].

##### Description de la structure ‘AccessibilityAssessment’

Se reporter au profil NeTex France Accessibilité \[R1\].

### Description de l’état d’une "Facility"

| ***FacilityStatus*** | *+Structure* | Décrit l’état d’une « Facility ». |
|----------------------|--------------|---------------------------------------|

|                 |                               |         |                                                                                  |                                                                             |
|-----------------|-------------------------------|---------|----------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| *Status*        | ***Status***                  | **1:1** | *unknown \| available \| notAvailable \| partiallyAvailable \| added \| removed* | Etat d’une “Facility” (cf 6.6.3.2.1).                                       |
| *Description*   | ***Description***             | 0:1     | *nlString*                                                                       | Description associée à l’état d’une « Facility ».                           |
| *Special Needs* | ***Accessibility­Assessment*** | 0:\*    | *+Structure*                                                                     | Décrit l'état de l'accessibilité pour différents types de besoins spéciaux. |

#### Description de l’enum ‘Status’

Les valeurs retenues par le profil SIRI France sont les suivantes :

<table>
<colgroup>
<col style="width: 46%" />
<col style="width: 53%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>SIRI-FM</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em><mark>unknown</mark></em></td>
<td><p>Etat d’une “Facility” inconnu..</p>
<p>Le champ description doit être renseigné si valorisé avec unknowm
(RG)</p></td>
</tr>
<tr class="even">
<td><em><mark>available</mark></em></td>
<td>“Facility” disponible.</td>
</tr>
<tr class="odd">
<td><em><mark>notAvailable</mark></em></td>
<td>“Facility” non disponible.</td>
</tr>
<tr class="even">
<td><em><mark>partiallyAvailable</mark></em></td>
<td>“Facility” partiellement disponible.</td>
</tr>
<tr class="odd">
<td><em><mark>added</mark></em></td>
<td>“Facility” ajoutée définitivement.</td>
</tr>
<tr class="even">
<td><em><mark>removed</mark></em></td>
<td>“Facility” supprimée définitivement.</td>
</tr>
</tbody>
</table>

### Description de comptage associé à une  »Facility »

Cette structure permet d’associer un compteur à une Facility,
l’utilisation de cette structure est à convenir entre les partenaires de
l’échange. Il pourra s’agir par exemple du nombre de personnes dans un
véhicule, sur un quai, nombre de place de parking, nombre de bornes
libres / occupées pour les aires de staionnement de vehicules partagés,
…

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Counting<br />
Type</em></td>
<td><em><strong>CountingType</strong></em></td>
<td>1:1</td>
<td><em>CountingTypeEnumeration</em></td>
<td>Nature de ce qui est compté (cf 6.6.3.3.1).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>CountedFeatureUnit</strong></em></td>
<td>0:1</td>
<td><em>CountedFeatureUnitEnumeration</em></td>
<td>Unité de comptage (cf 0)</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>TypeOfCountedFeature</mark></strong></em></td>
<td>0:1</td>
<td><em>TypeOfValueStructure</em></td>
<td><p>Type ouvert ou classification affinée de ce qui est compté
(complément aux informations provenant du type de la Facility
lui-même)<mark>Exemples :</mark></p>
<ul>
<li>
<p><mark>Nombre de kilomètres restant pour les vélos en libre
service ;</mark></p>
</li>
<li>
<p><mark>Charge batterie disponible ;</mark></p>
</li>
<li>
<p><mark>A prédéfinir.</mark></p>
</li>
</ul></td>
</tr>
<tr class="even">
<td><em>Count</em></td>
<td><em><mark>Choix</mark></em></td>
<td>-1:1</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>a) Count</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:integer</em></td>
<td>Valeur comptée.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>b) Percentage</mark></strong></em></td>
<td>0:1</td>
<td><em>PercentageType</em></td>
<td>Valeur exprimée en pourcentage (0.0 à 100.0) de la valeur maximale
possible.</td>
</tr>
<tr class="odd">
<td><em>Counting<br />
description</em></td>
<td><em><strong><mark>Trend</mark></strong></em></td>
<td>0:1</td>
<td><em>CountingTrendEnumeration</em></td>
<td><mark>Tendance du comptage (cf 6.6.3.3.3)</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Description</strong></em></td>
<td>0:1</td>
<td><em>NaturalLanguageStringStructure</em></td>
<td>Description de ce qui est compté.</td>
</tr>
</tbody>
</table>

#### Description de l’enum ‘CountingType’

Les valeurs retenues par le profil SIRI France sont les suivantes :

<table>
<thead>
<tr class="header">
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em><mark>availabilityCount</mark></em></td>
<td>Comptage des véhicules disponibles, des appareils, de l'espace,
etc.</td>
</tr>
<tr class="even">
<td><mark><em>reservedCount</em></mark></td>
<td>Comptage du véhicule réservé, des appareils, de l'espace, etc.</td>
</tr>
<tr class="odd">
<td><mark><em>outOfOrderCount</em></mark></td>
<td>Comptage des véhicules, appareils, espaces hors service, etc.</td>
</tr>
<tr class="even">
<td><mark><em>presentCount</em></mark></td>
<td>Comptage des personnes pésentes.</td>
</tr>
<tr class="odd">
<td><mark><em>currentStateCount</em></mark></td>
<td><p>Niveau de ressource ou statut de la mesure (carburant, etc.).</p>
<p>Associé à un TypeofCOuntedFeature.</p></td>
</tr>
</tbody>
</table>

<div class="no_h">

| **FM001** | L’utilisation de la valeur ‘currentStateCount’ nécessite que le champ ‘TypeOfCountedFeature’ soit présent. |
|-----------|------------------------------------------------------------------------------------------------------------|

</div>

#### Description de l’enum ‘CountedFeatureUnit’

Les valeurs retenues par le profil SIRI France sont les suivantes :

| **Value**                            | **Description**                                                   |
|--------------------------------------|-------------------------------------------------------------------|
| *<span class="mark">bays</span>*     | Emplacement pour garer un véhicule.                               |
| <span class="mark">*seats*</span>    | Place assise.                                                     |
| *<span class="mark">devices</span>*  | Les appareils divers (comme les casiers, les guides audio, etc.). |
| <span class="mark">*vehicles*</span> | Tout type de véhicule.                                            |
| *<span class="mark">persons</span>*  | Personne physique.                                                |

#### Description de l’enum ‘Trend'

Les valeurs retenues par le profil SIRI France sont les suivantes :

| **Value**                              | **Description**                                           |
|----------------------------------------|-----------------------------------------------------------|
| *<span class="mark">decreasing</span>* | La valeur est actuellement en baisse.                     |
| <span class="mark">*increasing*</span> | La valeur est actuellement en hausse.                     |
| <span class="mark">*stable*</span>     | La valeur est actuellement stable.                        |
| <span class="mark">*unstable*</span>   | La valeur est actuellement instable sans tendance claire. |
| *<span class="mark">unknown</span>*    | La tendance est inconnue.                                 |

### Remedy

Description des actions à entreprendre pour remédier à la
non-disponibilité d’une ‘facility’.

Non retenu dans le profil SIRI France.