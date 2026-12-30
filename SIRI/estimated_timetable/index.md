# Estimated Timetable

La norme SIRI ne pose aucune hypothèse ni aucune limite sur la durée
exacte des journées d’exploitation (possibilité de passer minuit), les
informations pourront donc être remontées indépendamment de la durée de
la journée d’exploitation.

*<u>Note</u>* : Les mécanismes de datation SIRI sont normalisés ISO. Un
changement de jour se traduit par un incrément du jour et
l’initialisation des heures, minutes et secondes.

Par contre si un système s’attend à recevoir des données après minuit et
que le fournisseur n’est pas en mesure de les produire, cela peut poser
problème : ce point sera donc à qualifier, si nécessaire, dans le cadre
des protocoles d’accord entre AOT et OTP.

## Requête d’informations horaires calculées sur la ligne

<div class="no_h">

| **<span class="mark">EstimatedTimetable­Request</span>** | *+Structure* | Requête d’informations horaires calculées sur la ligne |
|---------------------------------------------------------|--------------|--------------------------------------------------------|


</div>

<div class="no_h">

| *Attributes*          | ***<span class="mark">Version</span>***             | 1:1                               | *VersionString*        | Version du service “ Estimated Timetable”, intégrant le numéro de version de profil (voir 5.9) par exemple - ‘2.1:FR-1.0’                                                                                                                                                                                                                       |
|-----------------------|-----------------------------------------------------|-----------------------------------|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Endpoint Properties* | ***Request­Timestamp***                              | 1:1                               | *xsd:dateTime*         | Date d'émission de la requête.                                                                                                                                                                                                                                                                                                                  |
|                       | ***<span class="mark">Message­Identifier</span>***   | **<span class="mark">1:1</span>** | *MessageQualifier*     | Numéro d'identification du message                                                                                                                                                                                                                                                                                                              |
| *Topic*               | ***<span class="mark">Preview­Interval</span>***     | 0:1                               | *Positive­DurationType* | Si ce paramètre est présent, il indique que l'on souhaite recevoir des informations sur toute course proposant au moins une arrivée ou un départ intervenant dans la durée indiquée (à partir de l’heure de réception de la requête). S’il n’est pas présent, toutes les informations disponibles sur la journée d'exploitation sont remontées. |
|                       | ***<span class="mark">Timetable­VersionRef</span>*** | 0:1                               | *xsd:string*           | Version du référenciel théorique connue : seuls les écarts par rapport à ce référentiel seront transmis. |
|                       | ***Operator­Ref***                                   | 0:1                               | ➞ *Operator­Code*         | Identifie l’exploitant pour lequel on souhaite obtenir des informations. |
|                       | ***Lines***                                         | 0:\*                              | *+structure*           | Liste des lignes contenant les courses pour lesquelles on souhaite des informations.  |
|                       | ➞ ***<span class="mark">LineDirection</span>***     | 0:1                               | ➞ *LineDirection­Code*    | Identifie la ligne pour laquelle on souhaite obtenir des informations. |
|                       |                                                     |                                   |                        | |
| Any                   | Extensions                                          | 0:1                               | +Structure             | Emplacement pour extension utilisateur (cf 5.4.2.2)  |

</div>

## Abonnement aux horaires calculés sur la ligne

Les notifications sont gérées de façons très légèrement différentes en
EstimatedTimetable et StopMonitoring (du fait des différences
structurelles des services).

Le tableau ci-dessous précise les conditions de notification pour
EstimatedTimetable.

| **Notification**                                                                                                                                                                               | **Commentaire**                                                                                                            |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| Changement (incluant une première inscription dans le champ) d'une des heures de passage d'une valeur supérieure ou égale à ***ChangeBeforeUpdate*** par rapport à la précédente notification. | Notification différentielle (uniquement des ***Call*** concernés par ces changements) similaire à celle de StopMonitoring. |
| Lorsque le véhicule quitte l'arrêt (sauf pour le dernier arrêt)                                                                                                                                | Notification en positionnant le champ ***DepartureStatus*** à "*departed"*.                                                |
| A minima pour le dernier arrêt (et si possible pour tous les arrêts), lorsque le véhicule arrive à l'arrêt                                                                                     | Notification en positionnant le champ ***VehicleAtStop*** à *’True’*                                                       |
| En cas de changement de quai                                                                                                                                                                   | Notification en positionnant les informations relatives au quai.                                                           |

<div class="no_h">

| **EstimatedTimetable­SubscriptionRequest** | *+Structure* | Requête d’abonnement aux horaires calculés sur la ligne |
|-------------------------------------------|--------------|---------------------------------------------------------|

</div>

<div class="no_h">

<table>
<colgroup>
<col style="width: 11%" />
<col style="width: 19%" />
<col style="width: 5%" />
<col style="width: 15%" />
<col style="width: 47%" />
</colgroup>
<thead>
<tr class="header">
<th><em>Identity</em></th>
<th><em><strong>Subscriber­Ref</strong></em></th>
<th><mark>1:1</mark></th>
<th><em>→ Participant­Code</em></th>
<th>Identification du système demandeur (voir SIRI Partie 2 Common
<em><strong>SubscriptionRequest</strong></em> parameters.)</th>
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
<td>Date et heure de fin de l'abonnement : <mark>un abonnement a
forcément une date et une heure de fin (les partenaires pourront décider
de limiter la durée maximale d’un abonnement).</mark></td>
</tr>
<tr class="odd">
<td><em>Request</em></td>
<td><em><strong>Estimated­Timetable­Request</strong></em></td>
<td>1:1</td>
<td><em>+Structure</em></td>
<td>Voir EstimatedTimetable­Request.</td>
</tr>
<tr class="even">
<td><em>Policy</em></td>
<td><em><strong><mark>Change­Before­Update</mark></strong></em></td>
<td>1:1</td>
<td><em>Positive­Duration­Type</em></td>
<td><p>Permet d'indiquer un écart de temps en dessous duquel on ne
souhaite pas être notifié (si l'on demande un seuil de 5mn et qu'un
horaire de départ change de 2 minutes, on ne sera pas notifié, évitant
ainsi des flux d'information inutiles).</p>
<p><mark>Si ce champ n'est pas présent, une valeur de
<strong>5 minutes</strong> est prise par défaut.</mark> C’est une valeur «
par défaut », qui est volontairement haute pour ne pas surcharger les
échanges : dans le cas nominal elle devra être précisée avec une valeur
plus faible (mais tous les systèmes ne fonctionnent pas à la minute,
surtout côté client).</p>
<p class="m_hub">Dans le cadre des échanges avec un concentrateur la valeur par défaut
est de <strong>1 minute.</strong></p>
<p><mark>De plus il est important de noter que l'abonnement à Estimated
Timetable fonctionne exclusivement en mode <strong>incrémental</strong>
: ce service est en effet conçu pour les échanges en volume, et ne pas
utiliser le mode incrémental serait complètement contreproductif par
rapport à l'objectif de limiter les volumes d'échange.</mark></p></td>
</tr>
</tbody>
</table>

</div>

## Réponse aux requêtes d’horaires calculés sur la ligne

<div class="no_h">

| **<span class="mark">EstimatedTimetableDelivery</span>** | *+Structure* | Décrit une *Dated Timetable* (horaire pour un jour d’application donné). |
|----------------------------------------------------------|--------------|--------------------------------------------------------------------------|

</div>
<div class="no_h">

| *Attributes* | ***<span class="mark">version</span>***                      | 1:1  | *Version­String* | Numéro de version du service *Estimated Timetable*, intégrant le numéro de version de profil (voir 5.9) (valeur fixe). |
|--------------|--------------------------------------------------------------|------|-----------------|------------------------------------------------------------------------------------------------------------------------|
| *LEADER*     | ***::***                                                     | 1:1  | *xxx­Delivery*   | Voir xxx**Delivery**.                                                                                                  |
| *Payload*    | ***<span class="mark">EstimatedJourneyVersionFrame</span>*** | 0:\* | *+Structure*    | Voir EstimatedJourneyVersionFrame element.                                                                             |
| *any*        | ***Extensions***                                             | 0:1  | *+Structure*    | Emplacement pour extension utilisateur (cf 5.4.2.2)                                                                    |

</div>

### Structure EstimatedJourneyVersionFrame

<div class="no_h">

| **EstimatedJourneyVersionFrame** | *+Structure* | Fournit les horaires attendus pour un itinéraire (ligne+direction) donné. |
|----------------------------------|--------------|---------------------------------------------------------------------------|

</div>

<div class="no_h">

<table>
<colgroup>
<col style="width: 11%" />
<col style="width: 17%" />
<col style="width: 5%" />
<col style="width: 16%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr class="header">
<th><em>Log</em></th>
<th><strong>Recorded­AtTime</strong></th>
<th>1:1</th>
<th><em>xsd:dateTime</em></th>
<th>Date et heure à laquelles ces données ont été produites.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>Identity</em></td>
<td><strong><mark>VersionRef</mark></strong></td>
<td>0:1</td>
<td><em>→ VersionCode</em></td>
<td><p>Contexte d'identification de la course (SAE pour le jour
d'exploitation, version du référentiel de données, etc.).</p>
<p><mark>Ce champ permet de qualifier la version des données de
référence ie version du référentiel théorique (voir
2.5).</mark></p></td>
</tr>
<tr class="even">
<td><em>Journeys</em></td>
<td><em><strong>EstimatedVehicleJourney</strong></em></td>
<td>1:*</td>
<td><em>+Structure</em></td>
<td><p>Description des courses sur l’itinéraire.</p>
<p>Voir EstimatedVehicleJourney element.</p></td>
</tr>
<tr class="odd">
<td>any</td>
<td><strong>Extensions</strong></td>
<td>0:1</td>
<td>any</td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2)</td>
</tr>
</tbody>
</table>

</div>

### Structure EstimatedVehicleJourney

<div class="no_h">

| **EstimatedVehicleJourney** | *+Structure* | Description d’une course. |
|-----------------------------|--------------|---------------------------|

</div>
<div class="no_h">

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 24%" />
<col style="width: 7%" />
<col style="width: 13%" />
<col style="width: 0%" />
<col style="width: 0%" />
<col style="width: 45%" />
</colgroup>
<thead>
<tr class="header">
<th><em>Vehicle Journey Identity</em></th>
<th><em><strong>LineRef</strong></em></th>
<th>1:1</th>
<th><em>→ LineCode</em></th>
<th colspan="3">Identifiant de la ligne.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td><em><strong><mark>DirectionRef</mark></strong></em></td>
<td>1:1</td>
<td><em>→ Direction­Code</em></td>
<td colspan="3"><p>Identifie la direction (typiquement
Aller/Retour).</p>
<p><mark>La sélection de ce champ n’est pas dans la logique du reste du
profil (plutôt porté sur Destination, voir plus bas) mais est maintenu
du fait de la cardinalité imposée par SIRI</mark> (le champ est
obligatoire dans la description XSD de SIRI et doit donc être maintenu et ne peut être vide.)</p></td>
</tr>
<tr class="even">
<td></td>
<td><em>choix</em></td>
<td>–1:1</td>
<td></td>
<td colspan="3">Seul le choix <em>a, b</em> ou <em>c</em> est possible
…</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>a)
<mark>Dated­Vehicle­Journey­Ref</mark></strong></em></td>
<td>0:1</td>
<td colspan="2"><em>→ DatedVehicle­Journey­Code</em></td>
<td colspan="2"><p>Identifie la course.</p>
<p><mark class="m_hub">Cette information est obligatoire dans le cadre des échanges
avec un concentrateur.</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>b)
Estimated­Vehicle­Journey­Code</mark></strong></em></td>
<td>0:1</td>
<td colspan="2"><em>Estimated­Vehicle­Journey­Code</em></td>
<td colspan="2"><p><mark>Permet d’identifier une nouvelle course (course
ajoutée par rapport aux horaires théoriques).</mark></p>
<p><mark>Si ce champ est présent,.
<em><strong>ExtraJourney</strong></em> doit être positionné à ‘true’ (et
réciproquement…).</mark></p>
<p><mark class="m_hub">Cette information est obligatoire (si une course a été ajoutée)
dans le cadre des échanges avec un concentrateur. Dans le cas ou
l'adjonction de course ne peut être détectée, la structure
<em><strong>Dated­Vehicle­Journey­Ref</strong></em> sera remplie comme pour
les autres courses.</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>c)
Dated­Vehicle­Journey­Indirect­Ref</mark></strong></em></td>
<td>0:1</td>
<td colspan="2"><em>+Structure</em></td>
<td colspan="2"><mark>Si les systèmes en communication n’ont pas de
référentiel commun pour identifier les courses, la structure ci-dessous
permet de la décrire succinctement.</mark></td>
</tr>
<tr class="even">
<td></td>
<td>➞ <em><strong>Origin­Ref</strong></em></td>
<td>1:1</td>
<td colspan="2"><em>→ StopPoint­Code</em></td>
<td colspan="2">Identifiant du premier point d’arrêt de la course.</td>
</tr>
<tr class="odd">
<td></td>
<td>➞ <em><strong>Aimed­Departure­Time</strong></em></td>
<td>1:1</td>
<td colspan="2"><em>xsd:dateTime</em></td>
<td colspan="2">Heure de depart (théorique) au premier point
d’arrêt.</td>
</tr>
<tr class="even">
<td></td>
<td>➞ <em><strong>Destination­Ref</strong></em></td>
<td>1:1</td>
<td colspan="2"><em>→ StopPoint­Code</em></td>
<td colspan="2">Identifiant du dernier point d’arrêt de la course.</td>
</tr>
<tr class="odd">
<td></td>
<td>➞ <em><strong>Aimed­Arrival­Time</strong></em></td>
<td>1:1</td>
<td colspan="2"><em>xsd:dateTime</em></td>
<td colspan="2">Heure d’arrivée (théorique) au dernier point
d’arrêt.</td>
</tr>
<tr class="even">
<td><em>Change</em></td>
<td><em><strong><mark>ExtraJourney</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td colspan="3"><p>Signale qu’il s’agit d’une nouvelle course, ajoutée
par rapport aux horaires théoriques.</p>
<p><mark>Valeur par défaut : « false »</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Cancellation</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td colspan="3"><p>Signale la suppression de la course identifiée.</p>
<p><mark>Valeur par défaut : « false »</mark></p></td>
</tr>
<tr class="even">
<td><em>Journey­Pattern Info</em></td>
<td><em><strong><mark>::</mark></strong></em></td>
<td>0:1</td>
<td><em>Journey­Pattern­Info­Group</em></td>
<td colspan="3">Voir Journey­Pattern­Info­Group.</td>
</tr>
<tr class="odd">
<td><em>JourneyEndNames</em></td>
<td><em><strong><mark>:::</mark></strong></em></td>
<td>0:1</td>
<td><em>JourneyEndNamesGroup</em></td>
<td colspan="3">Voir JourneyEndNamesGroup</td>
</tr>
<tr class="even">
<td><em>VehicleJourneyInfo</em></td>
<td><em><strong><mark>:::</mark></strong></em></td>
<td>0:1</td>
<td><em>VehicleJourneyInfoGroup</em></td>
<td colspan="3">Voir VehicleJourneyInfoGroup</td>
</tr>
<tr class="odd">
<td><em>Service Info</em></td>
<td><em><strong><mark>:::</mark></strong></em></td>
<td>0:1</td>
<td><em>Service­Info­Group</em></td>
<td colspan="3">Voir Service­Info­Group.</td>
</tr>
<tr class="even">
<td><em>Journey Info</em></td>
<td><em><strong>Vehicle­Journey­Name</strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td colspan="3">Nom commercial de la course.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>JourneyNote</strong></em></td>
<td>0:*</td>
<td><em>NLString</em></td>
<td colspan="3">Texte complémentaire décrivant la course.</td>
</tr>
<tr class="even">
<td><em>EstimatedInfo</em></td>
<td><em><strong><mark>Headway­Service</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td colspan="3"><p><mark>Indique si la course est gérée dans un contexte
d’exploitation (ou d’information seulement) en fréquence.</mark></p>
<p><mark>Valeur par défaut : « false »</mark>.</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong class="m_hub">Origin­Aimed­Departure­Time</strong></em></td>
<td>0:1</td>
<td><em>xsd:date­Time</em></td>
<td colspan="3">Heure théorique de départ de la course à son point de
départ.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong class="m_hub">Destination­Aimed­Arrival­Time</strong></em></td>
<td>0:1</td>
<td><em>xsd:date­Time</em></td>
<td colspan="3">Heure théorique d'arrivée de la course à son point de
d'arrivée.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>FirstOrLastJourney</mark></strong></em></td>
<td>0:1</td>
<td><em>FirstOrLastJourneyEnum</em></td>
<td colspan="3"><p><mark>Indique s'il s'agit de la première ou de la
dernière course de la journée d'exploitation sur la ligne, et pour une
destination donnée. L'interprétation comme "première ou dernière course
pour une mission donnée" est acceptable, mais devra être précisée dans
les spécifications d'interface du serveur (et le JourneyPatterInfoGroup
devra alors être renseigné).</mark></p>
<p>(firstServiceOfDay | lastServiceOfDay |
otherService | unspecified).</p></td>
</tr>
<tr class="even">
<td><em>Disruption­Group</em></td>
<td><em><strong>:::</strong></em></td>
<td>0:1</td>
<td><em>Disrupt­ion­Group</em></td>
<td colspan="3">Voir Disruption­Group.</td>
</tr>
<tr class="odd">
<td><em>Journey­Progress­Info</em></td>
<td><em><strong>:::</strong></em></td>
<td>0:1</td>
<td><em>Journey­Progresss­Info­Group</em></td>
<td colspan="3"><p>voir Journey­Progress­Info­Group.</p>
<p>DetailLevel: normal.</p></td>
</tr>
<tr class="even">
<td><em>Opera­tional­Info</em></td>
<td><em><strong><mark>TrainNumber</mark></strong></em></td>
<td>0:*</td>
<td><em>sequence</em></td>
<td colspan="3"><mark>Séquence de numéro de train (l'utilisation d'une
sequence permet notament de gérer les trains couples)</mark></td>
</tr>
<tr class="odd">
<td></td>
<td>➞ <em><strong><mark>TrainNumberRef</mark></strong></em></td>
<td>1:1</td>
<td>➞ <em>TrainNumber</em></td>
<td colspan="3"><mark>Numéro de train</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>JourneyParts</mark></strong></em></td>
<td>0:*</td>
<td><em>sequence</em></td>
<td colspan="3">Liste des parties de course concernée par les Call
ci-dessous.</td>
</tr>
<tr class="odd">
<td></td>
<td>➞ <em><strong>JourneyPart­Info</strong></em></td>
<td>1:1</td>
<td><em>+Structure</em></td>
<td colspan="3">Information sur les parties de course</td>
</tr>
<tr class="even">
<td></td>
<td>⇉ <em><strong><mark>Journey­PartRef</mark></strong></em></td>
<td>0:1</td>
<td>➞ <em>JourneyPart­Code</em></td>
<td colspan="3"><p><mark>Dans le cadre du profil France ce champ
permettra d'identifier les portions de courses exploitées par des
opérateurs différents : les valeurs d'identification des JourneyPart
sont des données de référence qui devront être fixées en amont de
l'échange.</mark></p>
<p><mark>Exemple de Ile de France : cas du RER, les portions de courses
exploitées par la RATP et celles exploitées par la SNCF</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td>⇉ <em><strong><mark>Train­NumberRef</mark></strong></em></td>
<td>0:1</td>
<td>➞ <em>TrainNumber</em></td>
<td colspan="3"><mark>n'ont pas été échangés mais que la parité doit
tout de même être échangée, le champ précédent (JourneyPartRef, qui est
obligatoire) prendra la valeur arbitraire de
"<em><strong>unknown</strong></em>".</mark></td>
</tr>
<tr class="even">
<td><em>Calls</em></td>
<td>➞ <em><strong>RecordedCalls</strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td colspan="3">Description ordonnée des passages déjà réalisés</td>
</tr>
<tr class="odd">
<td></td>
<td>⇉ <em><strong><mark>RecordedCall</mark></strong></em></td>
<td><em>1:*</em></td>
<td colspan="3"><em>+Structure</em></td>
<td>Décrit un arrêt déjà desservi par la course.</td>
</tr>
<tr class="even">
<td></td>
<td>➞ <em><strong>Estimated­Calls</strong></em></td>
<td><em>0:1</em></td>
<td colspan="3"><em>+Structure</em></td>
<td><p>La séquence des arrêts déjà desservis dans l'ordre où ils ont été
desservis par le VehicleJourney.</p>
<p>Veuillez noter que tous les arrêts de la séquence doivent être dans
l'ordre chronologique. (Sauf si l'enregistrement d'un appel est manqué,
cet appel peut être conservé dans la séquence en tant qu'appel estimé
correspondant même après avoir été passé.)</p></td>
</tr>
<tr class="odd">
<td></td>
<td>⇉ <em><strong><mark>Estimated­Call</mark></strong></em></td>
<td><em>1:*</em></td>
<td colspan="3"><em>+Structure</em></td>
<td>Voir EstimatedCall.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>IsComplete­Stop­Sequence</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td colspan="3"><p>Indique si la liste des arrêts est complète ou
non.</p>
<p><mark>Dans le cadre du profil France, en mode requête-réponse, elle
sera toujours complète - le champ vaudra donc ‘true’ (on remonte
l'ensemble des passages non encore échus).</mark></p>
<p><mark>En mode abonnement, le mode différentiel étant appliqué, la
séquence d'arrêt sera régulièrement incomplète.</mark></p>
<p>Il faut noter que cette indication ne concerne que les passages à
échoir et non les passages déjà échus.</p></td>
</tr>
<tr class="odd">
<td><em>Any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td>0:1</td>
<td><em>any</em></td>
<td colspan="3">Emplacement pour extension utilisateur (cf 5.4.2.2)</td>
</tr>
</tbody>
</table>

</div>

#### Structure RecordedCall

Structure permettant de décrire les informations concernant un arrêt
déjà desservi par une course.

<div class="no_h">

| **RecordedCall** | *+Structure* | Décrit un arrêt déjà desservi par la course. |
|------------------|--------------|----------------------------------------------|

</div>

<table class="no_h">
<thead>
<tr class="header">
<th><em>Stop Identity</em></th>
<th><strong>Stop­Point­Ref</strong></th>
<th>1:1</th>
<th>→ <em>StopPoint­Code</em></th>
<th>Identifiant du Point d'arrêt (cet identifiant est à rapprocher de
l’attribut MonitoringRef de la structure MonitoredStopVisit, mais
restreint à ce cas de point d’arrêt là ou le MonitoringRef peut aussi,
dans le contexte général de SIRI, , référencer un afficheur, par
exemple).</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td><strong>Order</strong></td>
<td><mark>1:1</mark></td>
<td><em>xsd:positive­Integer</em></td>
<td><p>Numéro d'ordre de l'arrêt dans la mission.</p>
<p>Veuillez noter que la séquence doit contenir tous les arrêts décrits
(appel), c'est-à-dire que l'ordre doit être une séquence continue de
l'appel enregistré enregistré à l'appel estimé à venir.</p></td>
</tr>
<tr class="even">
<td></td>
<td><strong>Stop­Point­Name</strong></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Nom du point d'arrêt.</td>
</tr>
<tr class="odd">
<td><em>Change</em></td>
<td><strong>ExtraCall</strong></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td>Signale si cet arrêt a été ajouté sur la course (par rapport aux
horaires théoriques).</td>
</tr>
<tr class="even">
<td></td>
<td><strong>Cancellation</strong></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p>La valeur « true » signale que, contrairement à ce que
prévoyaient les horaires théoriques, cet arrêt n’est plus desservi.</p>
<p>Valeur par défaut : « false ».</p></td>
</tr>
<tr class="odd">
<td></td>
<td><strong>Occupancy</strong></td>
<td>0:1</td>
<td><em>full | seats­Available | standing­Available | unknown | empty |
manySeatAvailable | fewSeatAvailable | standingRoomOnly |
crushStandingRoomOnly | notAcceptingPassengers</em></td>
<td><p>Indique le niveau d’occupation du vehicule au départ de l’arrêt.
Ne permet pas de distinguer le taux d’occupation par voiture.</p>
<p>On utilisera les attributs au niveau de la course.</p>
<p>Valeur par défaut « Unknown ».</p>
<p>Valeurs issues du CR17.</p></td>
</tr>
<tr class="even">
<td></td>
<td><strong>Platform­Traversal</strong></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p>La valeur « true » permet de signaler le passage d'un train sans
arrêt (et de demander au voyageur de s'écarter des voies).</p>
<p>Valeur par défaut : « false ».</p></td>
</tr>
<tr class="odd">
<td><em>Disruption­Group</em></td>
<td><strong>:::</strong></td>
<td>0:1</td>
<td><em>Disrupt­ion­Group</em></td>
<td>Voir Disruption­Group.</td>
</tr>
<tr class="even">
<td><em>Arrival</em></td>
<td><strong>AimedArrival­Time</strong></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure d'arrivée théorique (ou commandée).</td>
</tr>
<tr class="odd">
<td></td>
<td><strong><mark>ActualArrivalTime</mark></strong></td>
<td><mark>0:1</mark></td>
<td><em><mark>xsd:dateTime</mark></em></td>
<td><mark>Heure réalisée. A renseigner sauf pour le terminus
départ</mark></td>
</tr>
<tr class="even">
<td></td>
<td><strong>Expected­Arrival­Time</strong></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td><p>Heure d'arrivée estimée par le SAE.</p>
<p>À utiliser uniquement si l’arrêt correspondant a été enregistré avec
le statut d'arrivée "manqué" et/ou si l'heure d'arrivée réelle de cet
arrêt enregistré est inconnue/annulée, car l’arrêt n'a pas été desservi
malgré la planification ou les données d'arrivée pour l’arrêt desservi
n'ont pas été enregistrées.</p></td>
</tr>
<tr class="odd">
<td></td>
<td><strong>Arrival­Status</strong></td>
<td>0:1</td>
<td><em>onTime | missed | arrived | notExpected | | delayed | early |
cancelled | noReport</em></td>
<td><p>Caractérisation de l'horaire d'arrivée attendu (ou mesuré si le
véhicule est à quai).</p>
<p>Valeur par défaut : « onTime »</p>
<p>Cf 6.2.2.2.</p></td>
</tr>
<tr class="even">
<td></td>
<td><strong>ArrivalProximity­Text</strong></td>
<td>0:*</td>
<td><em>NLString</em></td>
<td>Texte libre à présenter quand le véhicule est proche, par exemple "à
l'approche".</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>Arrival­PlatformName</strong></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Identification ou nom du quai d'arrivée (zone d’embarquement).</td>
</tr>
<tr class="even">
<td></td>
<td><strong>Arrival­Boarding­Activity</strong></td>
<td>0:1</td>
<td><em>alighting | noAlighting | passThru</em></td>
<td>On utilisera le Departure­Boarding­Activity dans le profil
France.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>ArrivalStopAssignment</strong></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Affectation du point d'arrêt planifié à un quai (zone
d’embarquement).</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ Aimed­­QuayRef</strong></td>
<td>0:1</td>
<td>➞ <em>QuayCode­Type</em></td>
<td>Physical QUAY to use according to the planned timetable.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ Aimed­­QuayName</strong></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Indication de la voie d'arrivée (en complément de Platform).</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ Expected­­QuayRef</strong></td>
<td>0:1</td>
<td>➞ <em>QuayCode­Type</em></td>
<td>Physical QUAY to use according to the real-time prediction.</td>
</tr>
<tr class="odd">
<td><em>Departure</em></td>
<td><strong>Aimed­Departure­Time</strong></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure de départ théorique (ou commandée).</td>
</tr>
<tr class="even">
<td></td>
<td><strong>Actual­Departure­Time</strong></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure de départ réalisée. A renseigner sauf pour le terminus
d’arrivée.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>Expected­Departure­Time</strong></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure de départ estimée par le SAE.</td>
</tr>
<tr class="even">
<td><em>Departure Status</em></td>
<td><strong>Departure­Status</strong></td>
<td>0:1</td>
<td><em>onTime | early | delayed | cancelled | arrived |departed |
notExpected | noReport</em></td>
<td><p>Caractérisation de l'horaire de départ attendu (ou mesuré si le
véhicule est à quai).</p>
<p>Valeur par défaut : « onTime ».</p>
<p>Cf 6.2.2.2.</p></td>
</tr>
<tr class="odd">
<td></td>
<td><strong>Departure­Platform­Name</strong></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Identification ou nom du quai de départ (zone d’embarquement)..</td>
</tr>
<tr class="even">
<td></td>
<td><strong>Departure­Boarding­Activity</strong></td>
<td>0:1</td>
<td><em>boarding | noBoarding | passThru</em></td>
<td><p>Caractérisation de l'horaire de départ attendu (ou mesuré si le
véhicule est à quai).</p>
<p>Valeur par défaut : « boarding ».</p></td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ ExpectedQuayRef</strong></td>
<td>0:1</td>
<td>➞ <em>QuayCode­Type</em></td>
<td>Physical QUAY (Platform) to use according to the real-time
prediction.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>ExpectedDepartureOccupancy</strong></td>
<td>0:1</td>
<td><em>+structure</em></td>
<td>Permet de décrire l’occupation d’un véhicule à un arrêt. Cf §
6.1.3.2.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>ExpectedDepartureCapacity</strong></td>
<td>0:1</td>
<td><em>+structure</em></td>
<td>Permet de décrire les capacités d‘un véhicule selon le type de place
cf § 6.1.3.3.</td>
</tr>
<tr class="even">
<td><em>any</em></td>
<td><strong>Extensions</strong></td>
<td>0:1</td>
<td><em>any</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>

#### Structure EstimatedCall

<div class="no_h">

| ***<span class="mark">EstimatedCall</span>*** | *+­Structure* | Description d’un arrêt prévu, avec ses informations horaires. |
|-----------------------------------------------|--------------|---------------------------------------------------------------|

</div>

<table class="no_h">
<thead>
<tr class="header">
<th><em>Stop Identity</em></th>
<th><em><strong><mark>Stop­Point­Ref</mark></strong></em></th>
<th><mark>1:1</mark></th>
<th>➞ <em>StopPoint­Code</em></th>
<th><mark>Identifiant du Point d'arrêt (cet identifiant est à rapprocher
de l’attribut <em>MonitoringRef</em> de la structure
<em>MonitoredStopVisit</em>, mais restreint à ce cas de point d’arrêt là
ou le <em>MonitoringRef</em> peut aussi, dans le contexte général de
SIRI, <del>,</del> référencer un afficheur, par exemple).</mark></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td><em><strong><mark>Order</mark></strong></em></td>
<td>1:1</td>
<td><em>xsd:positive­Integer</em></td>
<td>Numéro d'ordre de l'arrêt dans la mission.<mark>Obligatoire dans le profil France pour correspondre au choix fait dans RecordedCall.</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Stop­Point­Name</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Nom du point d'arrêt.</td>
</tr>
<tr class="odd">
<td><em>Change</em></td>
<td><em><strong>ExtraCall</strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td>Signale si cet arrêt a été ajouté sur la course (par rapport aux
horaires théoriques).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Cancellation</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p><mark>La valeur « true » signale que, contrairement à ce que
prévoyaient les horaires théoriques, cet arrêt n’est plus
desservi.</mark></p>
<p><mark>Valeur par défaut : « false »</mark>.</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Occupancy</mark></strong></em></td>
<td>0:1</td>
<td><em>full | seats­Available | standing­Available | unknown | empty |
manySeatAvailable | fewSeatAvailable | standingRoomOnly |
crushStandingRoomOnly | notAcceptingPassengers</em></td>
<td><p><mark>Indique le niveau d’occupation du vehicule à l’arrêt. Ne
permet pas de distinguer le taux d’occupation par voiture.</mark></p>
<p><mark>On utilisera les attributs au niveau de la course.</mark></p>
<p><mark>Valeur par défaut « Unknown ».</mark></p>
<p><mark>Valeurs issues du CR17.</mark></p></td>
</tr>
<tr class="even">
<td><em>Call Rail Group</em></td>
<td><em><strong><mark>Platform­Traversal</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p><mark>La valeur « true » permet de signaler le passage d'un train
sans arrêt (et de demander au voyageur de s'écarter des
voies).</mark></p>
<p><mark>Valeur par défaut : « false ».</mark></p></td>
</tr>
<tr class="odd">
<td><em>Call Property</em></td>
<td><em><strong><mark>Destination­Display</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td><mark>Destination telle qu'elle est affichée sur la girouette du
véhicule à cet arrêt (ou sur l’afficheur local).</mark></td>
</tr>
<tr class="even">
<td><em>Disruption­Group</em></td>
<td><em><strong><mark>:::</mark></strong></em></td>
<td>0:1</td>
<td><em>Disrupt­ion­Group</em></td>
<td><mark>Voir Disruption­Group.</mark></td>
</tr>
<tr class="odd">
<td><em>Arrival</em></td>
<td><em><strong>Aimed­Arrival­Time</strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure d'arrivée théorique (ou commandée).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Expected­Arrival­Time</strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure d'arrivée estimée par le SAE.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Arrival­Status</mark></strong></em></td>
<td>0:1</td>
<td><em>onTime | missed | delayed | early | cancelled |
noReport</em></td>
<td><p><mark>Caractérisation de l'horaire d'arrivée attendu (ou mesuré
si le véhicule est à quai).</mark></p>
<p><mark>Valeur par défaut : « onTime ».</mark></p>
<p><mark>Cf 6.2.2.2.</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>ArrivalProximity­Text</mark></strong></em></td>
<td>0:*</td>
<td><em>NLString</em></td>
<td><mark>Texte libre à présenter quand le véhicule est proche, par
exemple "à l'approche".</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Arrival­PlatformName</strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Identification ou nom du quai d'arrivée (zone d’embarquement).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>ArrivalStopAssignment</strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Affectation du point d'arrêt planifié à un quai (zone
d’embarquement).</td>
</tr>
<tr class="odd">
<td></td>
<td>➞ <em><strong><mark>Aimed­­QuayName</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td><mark>Indication de la voie d'arrivée (en complément de
Platform)<em>. </em></mark></td>
</tr>
<tr class="even">
<td><em>Departure</em></td>
<td><em><strong>Aimed­Departure­Time</strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure de départ théorique (ou commandée).</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Expected­Departure­Time</strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure de départ estimée par le SAE.</td>
</tr>
<tr class="even">
<td><em>Departure Status</em></td>
<td><em><strong><mark>Departure­Status</mark></strong></em></td>
<td>0:1</td>
<td><em>onTime | early | delayed | cancelled | noReport</em></td>
<td><p><mark>Caractérisation de l'horaire de départ attendu (ou mesuré
si le véhicule est à quai).</mark></p>
<p><mark>Valeur par défaut : « onTime »</mark>.</p>
<p><mark>Cf 6.2.2.2</mark>.</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Departure­Platform­Name</strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Identification ou nom du quai de départ (zone d’embarquement)..</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Departure­Boarding­Activity</mark></strong></em></td>
<td>0:1</td>
<td><em>boarding | noBoarding | passThru</em></td>
<td><p><mark>Caractérisation de l'horaire de départ attendu (ou mesuré
si le véhicule est à quai).</mark></p>
<p><mark>Valeur par défaut : « boarding »</mark>.</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>ExpectedDepartureOccupancy</mark></strong></em></td>
<td><mark>0:1</mark></td>
<td><em><mark>+structure</mark></em></td>
<td><mark>Permet de décrire l’occupation d’un véhicule à un arrêt. Cf §
6.1.3.2<strong>.</strong></mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>ExpectedDepartureCapacity</mark></strong></em></td>
<td>0:1</td>
<td><em><mark>+structure</mark></em></td>
<td><mark>Permet de décrire les capacités d‘un véhicule selon le type de
place cf § 6.1.3.3.</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Aimed­Headway­Interval</strong></em></td>
<td>0:1</td>
<td><em>Positive­Duration</em></td>
<td>Fréquence de passage théorique (ou commandée).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Estimated­Headway­Interval</strong></em></td>
<td>0:1</td>
<td><em>Positive­Duration</em></td>
<td>Fréquence de passage estimée par le SAE.</td>
</tr>
<tr class="odd">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td>0:1</td>
<td><em>any</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>

Il faut noter que le document SIRI donne des indications nombreuses et
précises sur cette structure, en particulier en « partie 3 : 6.6
Handling of Predictions in the Estimated Timetable Service ».

### ExpectedDepartureOccupancy

<table class="no_h">
<thead>
<tr class="header">
<th><em><strong>Expected-Departure-Occupancy</strong></em></th>
<th>0:*</th>
<th><em>+Structure</em></th>
<th><p>Occupations en temps réel d'un véhicule et réservations au départ
d'un arrêt donné.</p>
<p><mark>Il peut s'agir d'un retour d'information d'un système de
comptage automatique des passagers (APC) ou de valeurs estimées à partir
de statistiques.</mark></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em><strong>Passenger-Category</strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Adulte, enfant, fauteuil roulant etc.</td>
</tr>
<tr class="even">
<td><em><strong><mark>Occupancy-Level</mark></strong></em></td>
<td>0:1</td>
<td><em><mark>Occupancy-Enumeration</mark></em></td>
<td><p>Un chiffre approximatif de l'occupation ou du remplissage du
VÉHICULE, par ex. ‘manySeatsAvailable’ ou ‘standingRoomOnly’.</p>
<p>Des données plus précises peuvent être fournies par les occupations
ou capacités individuelles ci-dessous.<mark>L’énumération ‘occupancy’
est le suivant :</mark></p>
<p><em><mark>full | seats­Available | standing­Available | unknown | empty
| manySeatAvailable | fewSeatAvailable | standingRoomOnly |
crushStandingRoomOnly | notAcceptingPassengers</mark></em></p></td>
</tr>
<tr class="odd">
<td><em><strong>Occupancy-Percentage</strong></em></td>
<td>0:1</td>
<td><em>PercentageType</em></td>
<td>Pourcentage utilisé de la charge utile maximale après le départ du
POINT D'ARRÊT PRÉVU.</td>
</tr>
<tr class="even">
<td><em><strong>AlightingCount</strong></em></td>
<td>0:1</td>
<td><em>NumberOf-Passengers</em></td>
<td>Nombre total de passagers descendants pour cette course à ce POINT
D'ARRÊT PLANIFIE.</td>
</tr>
<tr class="odd">
<td><em><strong>Boarding-Count</strong></em></td>
<td>0:1</td>
<td><em>NumberOf-Passengers</em></td>
<td>Nombre total de passagers embarquant pour cette course à ce POINT
D'ARRÊT PLANIFIE.</td>
</tr>
<tr class="even">
<td><em><strong>OnboardCount</strong></em></td>
<td>0:1</td>
<td><em>NumberOf-Passengers</em></td>
<td>Nombre total de passagers à bord après le départ du POINT D'ARRÊT
planifié.</td>
</tr>
<tr class="odd">
<td><em><strong>Group-Reservation</strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td>Permet de préciser qu'un groupe de voyage a réservé une section du
véhicule pour une partie du trajet, et si oui sous quel nom.</td>
</tr>
<tr class="even">
<td>➞ <em><strong>NameOf-Group</strong></em></td>
<td>1:1</td>
<td><em>NLString</em></td>
<td>Nom pour lequel le groupe de voyage a effectué la réservation.</td>
</tr>
<tr class="odd">
<td>➞ <em><strong>NumberOf-Seats</strong></em></td>
<td>1:1</td>
<td><em>NumberOfPassengers</em></td>
<td>Nombre de places réservées par le groupe.</td>
</tr>
</tbody>
</table>

### Structure ExpectedDepartureCapacity

<div class="no_h">

| ***Expected-Departure-Capacities*** | 0:\* | *+Structure* | Capacités en temps réel (nombre de places disponibles) d'un VEHICULE après le départ d'un arrêt donné. Autre moyen de communiquer les mesures d'occupation. |
|-------------------------------------|------|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|

</div>

<div class="no_h">

| ***:::***                      | 0:1 | *TrainFormation-ReferenceGroup* | Voir SIRI Partie 2 ***TrainFormationReferenceGroup.***          |
|--------------------------------|-----|---------------------------------|-----------------------------------------------------------------|
| ***Passenger-Category***       | 0:1 | *NLString*                      | Adulte, enfant, fauteuil roulant etc.                           |
| ***TotalCapacity***            | 0:1 | *NumberOf-Passengers*           | La capacité totale du véhicule en nombre de passagers.          |
| ***Seating-Capacity***         | 0:1 | *NumberOf-Passengers*           | Le nombre de places assises du véhicule en nombre de passagers. |
| ***Standing-Capacity***        | 0:1 | *NumberOf-Passengers*           | La capacité debout du véhicule en nombre de passagers.          |
| ***Pushchair-Capacity***       | 0:1 | *NumberOf-Passengers*           | Le nombre de places de poussette du véhicule.                   |
| ***Wheelchair-PlaceCapacity*** | 0:1 | *NumberOf-Passengers*           | Le nombre de places en fauteuil roulant du véhicule.            |
| ***PramPlace-Capacity***       | 0:1 | *xsd:nonnegative-Integer*       | Le nombre de places du véhicule adaptées aux poussettes.        |
| ***BicycleRack-Capacity***     | 0:1 | *xsd:nonnegative-Integer*       | Le nombre de porte-vélos du véhicule.                           |

</div>

##  Gestion des passages échus

Ce paragraphe a pour objectif de décrire la gestion de la transition
entre un passage estimé (EstimatedCall) et un passage échu
(RecordedCall).

La trame ET permet de transmettre pour chaque course les informations
relatives aux prochaines passages (estimatedcall) à réaliser et ceux
déjà réalisés (recordedcall).

Les EstimatedCall contiennent des informations horaires sur les arrivées
et/ou départ à un arrêt : théorique (aimed) ou estimée (estimated).

Les RecordedCall permettent de renseigner les informations horaires sur
les arrivées et/ou départ à un arrêt déjà réalisés par une course.

Tout événement ‘Véhicule arrivé’ ou ‘véhicule départ’ déclenche une mise
à jour de l’EstimatedVehicleJourney des données réalisées (‘Actual’) du
recordedCall.

La définition de l’évènement véhicule arrivé ou Véhicule parti n’est pas
définie dans le cadre du profil France. A titre d’**exemple** les
implémentations les plus répondues pour la détection :

- <span class="mark">de l’arrivée d’un véhicule sont :</span>

  - <span class="mark">Libération du verrouillage des portes après arrêt
    du véhicule</span>

  - <span class="mark">déclenchement d’un evenement de signalisation
    d’entrée dans une zone d’arrêt ;</span>

- <span class="mark">du départ d’un véhicule sont :</span>

  - <span class="mark">Verrouillage des portes d’un véhicule à
    l’arrêt</span>

  - <span class="mark">déclenchement d’un evenement de signalisation de
    sortie de zone d’arrêt ;</span>

Les schémas ci-dessous décrivent pour une course les structures
Estimated/Recorded call utilisées en fonction de la localisation du
véhicules.

1, 2, 3 et 4 representent des arrêts.

\(E\) indique que les information horaires de la course à un arrêt sont
positionnées dans un EstimatedCall.

\(R\) indique que les information horaires de la course à un arrêt sont
positionnées dans un RecordedCall.

### Cas Général

**Avant le départ de la course**

Les trames ET ne contiennent que des EstimatedCall

![image](media/image2.png)

**Pendant la course**

Les informations relatives aux arrêts déjà désservis sont transmises
dans les structures RecordedCall.

![image](media/image3.png)

**A l’arrêt**

Considérons un véhicule réalise une séquence d'arrêt 1 =\> 2 =\> 3.

1\. Sur la route ou les rails entre l'arrêt 1 et 2 (le véhicule est déjà
parti de l'arrêt 1 mais n’est pas encore arrivé à l'arrêt 2), les
EstimatedCalls sont transmis pour tous les arrêts à venir. En
particulier, les mises à jour SIRI ET sont transmises pour les
ajustements de l'heure prévue à l'arrêt 2 (voir ci-dessus).

2\. Dès que le véhicule arrive effectivement à l'arrêt 2 (le déclencheur
est, par exemple, un événement de déverrouillage de porte), une mise à
jour RecordedCall est transmise avec l'ActualArrivalTime correspondant.

3\. Toujours à l'arrêt 2, si le véhicule doit attendre un peu plus
longtemps que prévu, une mise à jour SIRI-ET correspondante doit être
déclenchée avec un ajustement de la ExpectedDepartureTime du
recordedCall pour le départ retardé à l'arrêt 2. La mise à jour SIRI-ET
correspondant à cet événement doit au moins comprendre l'arrêt de
référence RecordedCall de l’arrêt 2 (par StopPointRef) ainsi que le
ExpectedDepartureTime ajusté de ce recordedcall.

4\. Après le départ effectif du véhicule à l'arrêt 2 (le déclencheur
est, par exemple, un événement de verrouillage de porte), le
RecordedCall enregistré à l’étape 3 pour l'arrêt 2 est mis à jour avec
ActualDepartureTime.

Comme règles générales dans ce contexte :

<div class="no_h">

| <span class="m_red">ET001</span> | <span class="m_red">L’implémentation des recordedcalls est facultative.</span>|
|-------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ET010 | Un seul type de passage (enregistré ou estimé) est associé à un arrêt à un moment donné dans un cycle de vie EstimatedVehicleJourney ou une séquence de messages de mise à jour.                                                                                                     |
| ET015 | Après l'enregistrement de l'arrivée effective à un arrêt, toutes les mises à jour potentielles se rapportant à cet arrêt doivent être transmises dans les RecordedCall respectifs.                                                                                                   |
| ET020 | Si, lors de l’activation d'un nouvel abonnement, toutes les courses actives sont transmises, le producteur doit également inclure pour ces courses les RecordedCalls déjà transmis (pour chaque trajet estimé) de ces arrêts qui sont déjà dans le passé ou qui ont été enregistrés. |

</div>

### Cas particulier

**Passage sans arrêt**

Si un véhicule passe par un arrêt sans réellement s'arrêter ou ne
s'arrête que brièvement sans ouvrir ses portes (en déverrouillant ses
portes), le producteur de données définira les propriétés Arrival- et
DepartureBoardingActivity sur 'passThru' indépendamment du fait que le
passthrough était prévu, attendu ou exceptionnel (inconnu avant la
survenance de l'événement).

À partir de SIRI 2.1, BoardingActivity peut également être spécifié dans
un RecordedCall. Il est donc possible d’enregistrer explicitement un
passage exceptionnel par rapport à l'interface SIRI-ET. Ainsi, au lieu
d'une mise à jour du BoardingActivity présent dans l’EstimatedCall en
tant qu'effet de l'événement passthrough, seule la mise à jour
RecordedCall suivante est déclenchée avec les informations
BoardingActivity requises.

Si les événements d'arrivée et de départ sont déclenchés par des signaux
d'entrée et de sortie, les événements de passage sont généralement
également pris en charge. Cependant, si les événements d'arrivée et de
départ sont déclenchés par des signaux d'ouverture/fermeture de portes,
alors un passage sans arrêt n’activera aucun événement permettant un
enregistrement de l'heure réelle de passage, ni une mise à jour
RecordedCall. Ce dernier ne sera généré qu'au prochain événement
déclencheur de message y compris le prochain événement d'arrivée ou de
départ à un arrêt ultérieur. Sans mécanismes supplémentaires (par
exemple, déclenchés manuellement par le conducteur), cela retarde
potentiellement, voire empêche, la suppression des messages des panneaux
d'affichage (ce qui doit se produire immédiatement après le départ).

**Arrêt Optionel**

Si un véhicule ne s'arrête pas réellement dans le cas où RequestStop est
"vrai" pour le passage estimé correspondant, alors le producteur doit se
comporter comme si le véhicule s'était arrêté. En conséquence, non
seulement un RecordedCall doit être généré avec des enregistrements des
temps réels mais également la course immédiatement supprimée de tous les
panneaux d'affichage.