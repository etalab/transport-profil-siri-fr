# Vehicle Monitoring

*<u>Note</u>*: l'utilisation des MonitoredCall, OnwardCall et
PreviousCall est précisée en 5.7.

## Requête d’information sur les véhicules

<div class="no_h">

| ***VehicleMonitoringRequest*** | *+Structure* | Requête d’information sur les véhicules |
|--------------------------------|--------------|-----------------------------------------|

</div>

<div class="no_h">

| *Attrib­utes*          | ***<span class="mark">version</span>***    | 1:1   | *VersionString*    | <span class="mark">Version du service “Vehicle Monitoring”, intégrant le numéro de version de profil par exemple. ‘2.1:FR-1.0’.</span> |
|-----------------------|--------------------------------------------|-------|--------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| *End­point Properties* | ***Request­Timestamp***                     | 1:1   | *xsd:dateTime*     | Date d'émission de la requête.                                                                                                         |
|                       | ***Message­Identifier***                    | 0:1   | *Message­Qualifier* | Numéro d'identification du message.                                                                                                    |
| *Topic*               | *choix*                                    | -1:1  |                    |                                                                                                                                        |
|                       | ***a) Vehicle­Ref***                        | 0:1   | → *VehicleCode*      | Identifiant du véhicule.                                                                                                               |
|                       | ***b) <span class="mark">LineRef</span>*** | 0:1   | → *LineCode*         | Identifiant de la ligne <span class="mark">(tous les véhicules de la ligne seront remontés).</span>                                    |
| *any*                 | ***Extensions***                           | *0:1* | *+Structure*       | Emplacement pour extension utilisateur (cf 5.4.2.2)                                                                                    |

</div>

## Abonnement aux informations sur les véhicules

<div class="no_h">

| ***<span class="mark">VehicleMonitoring­SubscriptionRequest</span>*** | *+Structure* | Abonnement aux informations sur les véhicules. |
|----------------------------------------------------------------------|--------------|------------------------------------------------|

</div>

<table class="no_h">
<thead>
<tr class="header">
<th><em>Identity</em></th>
<th><em><strong>SubscriberRef</strong></em></th>
<th>0:1</th>
<th>→ <em>Participant­Code</em></th>
<th>Identification du système demandeur ( voir SIRI Part 2 Common
<em><strong>SubscriptionRequest</strong></em> parameters.).</th>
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
<td><em><strong>Vehicle­Monitoring­Request</strong></em></td>
<td>1:1</td>
<td><em>+Structure</em></td>
<td>Voir VehicleMonitoringRequest.</td>
</tr>
<tr class="even">
<td><em>Policy</em></td>
<td><em><strong><mark>Incremental­Updates</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p><mark>Indique s’il faut notifier uniquement les changements
d'information, ou s’il faut systématiquement renvoyer toutes les
informations si l'une d'elles change.</mark></p>
<p><mark>Voir la documentation SIRI:
<em>IncrementalUpdates.</em></mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em>choix</em></td>
<td>-1:1</td>
<td></td>
<td>Choix</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>a) Change­Before­Updates</mark></strong></em></td>
<td>0:1</td>
<td><em>Positive­DurationType</em></td>
<td><mark>Permet d'indiquer un écart de temps en dessous duquel on ne
souhaite pas être notifié (si l'on demande un seuil de 5 minutes et
qu'un horaire de départ change de 2 minutes, on ne sera pas notifié,
évitant ainsi des flux d'information inutiles).</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>b) Update­Interval</mark></strong></em></td>
<td>0:1</td>
<td><em>Positive­DurationType</em></td>
<td><mark>Permet d’obtenir les positions (ou mise à jour des positions)
à intervalle régulier et prédéterminé<em>.</em></mark></td>
</tr>
</tbody>
</table>

## Réponse aux requêtes d’information sur les véhicules

<div class="no_h">

| ***<span class="mark">VehicleMonitoringDelivery</span>*** | *+Structure* | Réponse aux requêtes d’information sur les véhicules. |
|-----------------------------------------------------------|--------------|-------------------------------------------------------|

</div>

<div class="no_h">

| *Attributes* | ***version***                     | 1:1   | *VersionString* | Numéro de version du service *Vehicle Monitoring*, intégrant le numéro de version de profil (voir 5.9) (valeur fixe). |
|--------------|-----------------------------------|-------|-----------------|-----------------------------------------------------------------------------------------------------------------------|
| *LEADER*     | ***:::***                         | 1:1   | *xxx­Delivery*   | Voir xxx***Delivery**.*                                                                                               |
| *Payload*    | ***VehicleActivity***             | 0:\*  | *+Structure*    | Fournit les informations concernant le véhicule.                                                                      |
|              | ***VehicleActivity­Cancellation*** | 0:\*  | *+Structure*    | Signale l’annulation du service du véhicule.                                                                          |
| *any*        | ***Extensions***                  | *0:1* | *+Structure*    | Emplacement pour extension utilisateur (cf 5.4.2.2).                                                                  |

</div>

### Structure VehicleActivity

<div class="no_h">

| ***VehicleActivity*** | *+Structure* | Informations sur le véhicule. |
|-----------------------|--------------|-------------------------------|

</div>

<table class="no_h">
<thead>
<tr class="header">
<th><em>Log</em></th>
<th><em><strong>Recorded­At­Time</strong></em></th>
<th>1:1</th>
<th><em>xsd:dateTime</em></th>
<th>Heure à laquelle la position du véhicule a été mise à jour.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>Currency</em></td>
<td><em><strong><mark>Valid­Until­Time</mark></strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTime</em></td>
<td><p>Heure jusqu'à laquelle l'information est réputée valide.</p>
<p><mark>Cette information obligatoire dans l'XSD SIRI n'est pas
considerée indispensable par le profil. Par convention on la remplira
avec la même valeur que
<em><strong>Recorded­At</strong>­<strong>Time</strong></em> pour signifier
que l'information n'est pas à prendre en compte (on ne peut en efffet
pas laisser le champ vide).</mark></p></td>
</tr>
<tr class="even">
<td><em>Identity</em></td>
<td><em><strong><mark>Item­Identifier</mark></strong></em></td>
<td>0:1</td>
<td><em>ItemIdentifier</em></td>
<td><mark>Identifiant, qui permettra par la suite une annulation (par
exemple, particulièrement utile si l’on ne dispose pas d’identifant de
véhicule).</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Vehicle­Monitoring­Ref</strong></em></td>
<td>0:1</td>
<td><em>Vehicle­Monitoring­Identifier</em></td>
<td>Identifiant du véhicule.</td>
</tr>
<tr class="even">
<td><em>StopProgressInfo</em></td>
<td><em><strong>Progress­Between­Stops</strong></em></td>
<td>0:1</td>
<td><em>Location­Structure</em></td>
<td>Position du véhicule entre l’arrêt précédent et l’arrêt
suivant.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em>Link­Distance</em></strong></td>
<td>0:1</td>
<td><em>xsd:decimal</em></td>
<td><mark>Distance totale entre les deux arrêts (distance réelle sur le
réseau routier).</mark></td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em>Percentage</em></strong></td>
<td>0.1</td>
<td><em>xsd:decimal</em></td>
<td><mark>Pourcentage de cette distance déjà couverte par le
véhicule.</mark></td>
</tr>
<tr class="odd">
<td><em>Journey­Info</em></td>
<td><em><strong><mark>Monitored­Vehicle­Journey</mark></strong></em></td>
<td>1:1</td>
<td><em>Monitored­Vehicle­Journey Structure</em></td>
<td><p><mark>Décrit la course effectuée par le véhicule
6.2.5.1.1.1.</mark></p>
<p><mark>C’est au sein de cette structure que l’on trouvera la position
du véhicule (vehicleLocation).Voir paragraphe
6.2.5.1.1.1.</mark></p></td>
</tr>
<tr class="even">
<td><em>Message</em></td>
<td><em><strong>Vehicle­Activity­Note</strong></em></td>
<td>0:*</td>
<td><em>NLString</em></td>
<td>Information textuelle concernant le véhicule et son état courant
(positionnement, etc.).</td>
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

### Structure VehicleActivityCancellation

<div class="no_h">

| ***<span class="mark">VehicleActivityCancellation</span>*** | *+Structure* | Annulation de l’affectation d’un véhicule à une course. |
|-------------------------------------------------------------|--------------|---------------------------------------------------------|

</div>

<div class="no_h">

| *End­point*           | ***Recorded­AtTime***          | 1:1  | *xsd:dateTime*            | Heure à laquelle l'annulation a été signalée/publiée.         |
|----------------------|-------------------------------|------|---------------------------|---------------------------------------------------------------|
| *Event­Identity*      | ***ItemRef***                 | 0:1  | *ItemIdentifier*          | Identifiant de l’objet annulé (voir ***ItemRef*** plus haut). |
|                      | ***Vehicle­Monitoring­Ref***    | 0:1  | → *Vehicle­Monitoring­Code*   | Identifiant du véhicule.                                      |
|                      | ***Framed­Vehicle­Journey­Ref*** | 0:1  | *+Structure*              | Description de la course annulée.                             |
|                      | ***LineRef***                 | 0:1  | → *LineCode*                | Identifiant de la ligne.                                      |
| *Journey­Pattern­Info* | ***:::***                     | 0:1  | *JourneyPattern­InfoGroup* | Voir SIRI Partie 2 JourneyPatternInfoGroup.                   |
| *Message*            | ***Reason***                  | 0:\* | *NLString*                | Description textuelle de la cause de l’annulation.            |
| *any*                | ***Extensions***              | 0:1  | *Any*                     | Emplacement pour extension utilisateur (cf 5.4.2.2).          |

</div>