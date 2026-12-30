# Situation Exchange

Ce service permet de définir les perturbations et leurs consequences.
Dans le cadre de cette version du profil il a pour objectif de définir
une perturbation, ses zones de conséquence et les messages associés à
diffuser.

<div class="no_h">

| <span class="mark">SX001</span> | Si ce service est implémenté, le service GM ne doit plus etre utilisé pour la diffusion de message de type perturbation. |
|---------------------------------|--------------------------------------------------------------------------------------------------------------------------|

</div>

Pour la mise à jour des systèmes utilisant le service GM pour le
transfert de message de perturbation les règles de traduction sont
rappelées dans la suite de ce paragraphe.

## Messages Information Voyageur (IV) associés aux évènements

### Cas de la compatibilité avec le service General Message du profil SIRI ‘Ile de France’

<span class="mark">Le service Situation Exchange peut être utilisé en
lieu et place du service General Message tel qu'il a été particularisé
dans le cadre du profil Île-de-France 2.4. Cela permettra d'éviter une
utilisation combinée des deux services, tout en permettant aux acteurs
qui le souhaitent d'utiliser le service en restant sur le périmètre
fonctionnel retenu pour General Message.</span>

<span class="mark">Seule la compatibilité concernant les filtres de
requête n'est pas totale. Ainsi, les filtres **DestinationRef**,
**RouteRef** et **JourneyPatternRef** ne sont pas disponibles au niveau
de Situation Exchange. Mais l'information est disponible dans les
réponses.</span>

<span class="mark">On notera aussi certaines différences de mode de
fonctionnement. Ainsi le service Situation Exchange ne dispose pas
d'**InfoMessageCancellation**, mais effectue cette notification en
positionnant l'attribut **Progress** à **Closed**
(**PtSituationElement**).</span>

<span class="mark">Notons aussi que, par nature, le champ
**SituationRef** de General Message n'a pas de correspondance car il a
pour vocation de permettre de faire le lien avec une Situation de
Situation Exchange, ce qui n'a guère d'intérêt ici….</span>

<span class="mark">On notera enfin que le champ ValidUntil utilisé dans
Situation exchange est celui de l'entête du message
(**AbstractServiceDeliveryStructure**).</span>

<span class="mark">Les messages textuels eux même seront traités de la
façon suivante :</span>

- <span class="mark">**shortMessage** : Message dans Summary (dans
  **PtSituationElement**)</span>

- <span class="mark">**longMessage** : Message dans Description (dans
  **PtSituationElement**)</span>

- <span class="mark">**textOnly** : Type MIME **text/plain** (dans
  Summary ou Description suivant que le message est court ou long) avec
  un champ additionnel " Content-Description: SIRI-FR-IDF no line break
  message".  
  Note: il n'y a pas de type MIME générique excluant les sauts de ligne,
  d’où cet usage du champ MIME Content-Description.</span>

- <span class="mark">**formattedText** : Type MIME **text/plain** (dans
  Summary ou Description suivant que le message est court ou long).  
  Note: les champs **NumberOfLines** et **NumberOfCharPerLine** n'ont
  pas d'équivalent dans Situation Exchange, mais peuvent aisément être
  recalculés à partir du message lui-même.</span>

- <span class="mark">**HTML** : Type MIME **text/html** (dans Summary ou
  Description suivant que le message est court ou long)</span>

- <span class="mark">**RTF** : Type MIME **text/rtf** (dans Summary ou
  Description suivant que le message est court ou long)</span>

- <span class="mark">**codedMessage** : Message dans **ReasonName**
  (dans **PtSituationElement**)</span>

*<span class="mark">Exemple de message :</span>*

```text
MIME-Version: 1.0 
Content-Type: text/plain 
Content-Description: SIRI-FR-IDF no line break message 

Ceci est un Message 
```

### Messages avec Zones de diffusion

Les champs ‘summary’ et ‘description’ tels que définis au paragraphe 6.7.1.1 permettent de définir un message général associé à l’évènement et ses conséquences.

<span class="mark">En complément, le profil SIRI France permet de définir des messages spécifiques à des zones de diffusion (6.7.4.1.7.6.5). La structure PublishingAction permet de definir pour différents canaux de communication un message (prompt) et sa zone de diffusion (Affect).
Dans la structure PublishingAction, le profil SIRI France retient uniquement la sous-structure PublishAtScope. La sous-structure PassengerInformationAction n'est pas retenue.

De ce fait, le profil France fait le choix suivant pour la communication d'un message :
- Les messages d'informations associées à une perturbation sont échangés via le champ "Prompt" de la structure "ActionData". L'accès à ce champ est réalisé en parcourant le chemin suivant : `PtSituationElement/PublishingActions/Publish...Action/ActionData/Prompt.`
- Le chemin `PtSituationElement/PublishingActions/PublishingAction/PassengerInformationAction/ActionData/Prompt` (et plus généralement l'ensemble du PassengerInformationAction) n'est pas utilisé dans le cadre du profil SIRI France.
</span>

Les tableaux de définition du service Situation Exchange, ci-dessous, intègrent les éléments necessaires pour assurer la compatibilité avec l’implémentation du Service GM.

## Requête pour l’obtention d’information relatives à des évènements et leurs conséquences

| ***SituationExchangeRequest*** | *+Structure* | Requête pour obtenir des informations sur une situation |
|--------------------------------|--------------|---------------------------------------|

<table class="no_h>
<tbody>
<tr class="odd">
<td>Attributes</td>
<td><em><strong><mark>Version</mark></strong></em></td>
<td>0:1</td>
<td><em>VersionString</em></td>
<td><mark>Version du service ‘Situation Exchange’ integrant le numéro de
version du profil France ‘2.1:FR-1.0’</mark></td>
</tr>
<tr class="even">
<td>Timestamp</td>
<td><em><strong>RequestTimestamp</strong></em></td>
<td><strong>1:1</strong></td>
<td><em>xsd:dateTime</em></td>
<td>Date d’émission de la requête</td>
</tr>
<tr class="odd">
<td>Contextualised<br />
Request<br />
EndpointGroup</td>
<td><em><strong>MessageIdentifier</strong></em></td>
<td>0:1</td>
<td><em>MessageQualifier</em></td>
<td>Numéro d’identification du message</td>
</tr>
<tr class="even">
<td>TemporalSubscriptionGroup</td>
<td><em><strong><mark>PreviewInterval</mark></strong></em></td>
<td>0:1</td>
<td><em>PositiveDurationType</em></td>
<td>Durée pendant laquelle les SITUATIONS doivent être incluses,
c'est-à-dire que seules les SITUATIONS qui commencent avant la fin de
cette fenêtre seront incluses. Normalement utilisé pour les abonnements
afin de conserver une fenêtre glissante d'intérêt.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>StartTime</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure de début initiale pour PreviewInterval. Si absente, l'heure
actuelle est prise par défaut. Seules les SITUATIONS ou les mises à jour
créées après cette heure seront envoyées. Cela permet un redémarrage
sans tout renvoyer.</td>
</tr>
<tr class="even">
<td>Temporal<br />
Content<br />
FilterGroup</td>
<td><em><strong>ValidityPeriod</strong></em></td>
<td>0:1</td>
<td><em>→structure</em></td>
<td>Plage temporelle pour les incidents à inclure tous les incidents
actuels seront inclus.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>StartTime</mark></em></strong></td>
<td>1:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure de début des incidents. Les incidents avec une heure de début
après cette heure seront inclus.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>EndTime</mark></em></strong></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure de fin des incidents. Les incidents avec une heure de fin
avant cette heure ou sans heure de fin à cette heure seront inclus.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>EndTimePrecision</mark></em></strong></td>
<td>0:1</td>
<td><em>Enum: day | hour| second | millisecond</em></td>
<td>Précision avec laquelle interpréter l'heure de fin. La valeur par
défaut est à la seconde.</td>
</tr>
<tr class="even">
<td><em>AffectedModeGroup</em></td>
<td></td>
<td></td>
<td><em>→Group</em></td>
<td>Les éléments du groupe MODE.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>VehicleMode</strong></em></td>
<td>0:1</td>
<td><em>→VehicleModesOfTransportation Enum</em></td>
<td>Mode du véhicule : voir l’énumération complète dans le XSD SIRI
[R10].</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>AccessMode</mark></strong></em></td>
<td>0:1</td>
<td><em>Enum {foot|bicycle|car|taxi|shuttle}</em></td>
<td><mark>Les catégories d'accès autorisées au lieu d'arrêt pour
lesquelles les situations seront renvoyées. Par défaut
“foot”</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Severity</mark></strong></em></td>
<td>0:1</td>
<td><em>enum</em></td>
<td><p><mark>Valeur du filtre de gravité à appliquer : seules les
SITUATIONS dont la gravité est supérieure ou égale à la valeur spécifiée
seront renvoyées. . Par Defaut « undefined ».</mark></p>
<p><mark>Filtre à appliquer sur la sévérité d’une Situation (cf
§6.7.4.1.4)</mark></p></td>
</tr>
<tr class="even">
<td><em>SituationClassifierFilterGroup</em></td>
<td><em><strong><mark>Keywords</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:NMTOKENS</em></td>
<td>.<mark>Dans le cas de l'utilisation en lieu et place de General
Message, seules les valeurs suivantes seront utilisées et permettent de
gérer la mise en cohérence avec les canaux General Message :
«Perturbation»</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>SituationNetworkFilterGroup</mark></strong></em></td>
<td>0:1</td>
<td><em>Group</em></td>
<td><p>Filtre les résuluats pour n’inclure que les SITUATIONs relatives
aux éléments NETWORK (voir ci-dessous).</p>
<p><mark>Note : Regroupe les filtres operator, Line,
StopPoint</mark></p></td>
</tr>
<tr class="even">
<td><em>Request Policy</em></td>
<td><em><strong><mark>MaximumNumberOfSituationElements</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:positiveInteger</em></td>
<td><mark>Le nombre maximal de <strong>SituationElements</strong> à
inclure dans une diffusion donnée. Les n événements les plus récents
dans la fenêtre d'anticipation sont inclus.</mark></td>
</tr>
</tbody>
</table>

### Situation Network filter

<table>
<colgroup>
<col style="width: 10%" />
<col style="width: 14%" />
<col style="width: 5%" />
<col style="width: 16%" />
<col style="width: 52%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>SituationNetworkFilterGroup</em></td>
<td><em><strong>OperatorRef</strong></em></td>
<td>0:1</td>
<td><p><em>→OperatorCode</em></p>
<p><em>(xsd:NMToken)</em></p></td>
<td>Filtre les résultats pour n'inclure que les SITUATIONS relatives à
l'Opérateur.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>NetworkRef</strong></em></td>
<td>0:1</td>
<td><em>→NetworkCode</em></td>
<td>Filtre les résultats pour n'inclure que les SITUATIONS relatives au
réseau.</td>
</tr>
<tr class="odd">
<td></td>
<td><em>choix</em></td>
<td>-1:1</td>
<td></td>
<td><mark>Filtre les résultats pour n'inclure que les SITUATIONS
relatives aux LIGNES données</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>a) LineRef</strong></em></td>
<td>0:*</td>
<td><p><em>→LineCode</em></p>
<p><em>(xsd:NMToken)</em></p></td>
<td>Filtre les résultats pour n'inclure que les résultats de la LIGNE
donnée. Si aucune LineRef n'est spécifiée comme filtre d'abonnement,
cela implique implicitement la transmission de données pour toutes les
LIGNES dans le SAE.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>b) Lines</strong></em></td>
<td>0:1</td>
<td><em>+structure</em></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em>LineDirection</em></strong></td>
<td>1:*</td>
<td><em>+LineDirectionStructure</em></td>
<td>Filtre les résultats pour n'inclure que les SITUATIONS relatives aux
Lignes/Direction spécifiées.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>StopPointRef</strong></em></td>
<td>0:*</td>
<td><p><em>→StopPointCode</em></p>
<p><em>(xsd:NMToken)</em></p></td>
<td>Filtre les résultats pour n'inclure que les SITUATIONS relatives
points d’arrêt spécifiés</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>FacilityRef</strong></em></td>
<td>0:*</td>
<td><em>→FacilityCode</em></td>
<td>Filtre les résultats pour n'inclure que les SITUATIONS relatives aux
« Facilities »..</td>
</tr>
</tbody>
</table>

## Abonnement pour l’obtention et la mise à jour d’évènements et leurs conséquences

| ***Situation ExchangeSubscriptionRequest*** | *+Structure* | Demande d'abonnement au Service d'échange de situation. |
|---------------------------------------------|--------------|---------------------------------------|

<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 16%" />
<col style="width: 5%" />
<col style="width: 15%" />
<col style="width: 49%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>SubscriptionIdentityGroup</em></td>
<td><em><strong>SubscriberRef</strong></em></td>
<td>0:1</td>
<td><em>→ParticipantCode</em></td>
<td>Voir SIRI Partie 2 “Common
<em><strong>SubscriptionRequest</strong></em> parameters.”</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>SubscriptionIdentifier</strong></em></td>
<td>1:1</td>
<td><em>SubscriptionQualifierStructure</em></td>
<td>Voir SIRI Partie 2 “Common
<em><strong>SubscriptionRequest</strong></em> parameters.”</td>
</tr>
<tr class="odd">
<td><em>Lease</em></td>
<td><em><strong>InitialTerminationTime</strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTime</em></td>
<td>Voir SIRI Partie 2 “Common
<em><strong>SubscriptionRequest</strong></em> parameters.”</td>
</tr>
<tr class="even">
<td><em>Request</em></td>
<td><em><strong>SituationExchangeRequest</strong></em></td>
<td>1:1</td>
<td><em>+Structure</em></td>
<td></td>
</tr>
<tr class="odd">
<td><em>Situation ExchangeSubscriptionPolicy</em></td>
<td><em><strong><mark>IncrementalUpdates</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:Boolean</em></td>
<td><p>Indique s’il faut notifier uniquement les changements
d'information ou s’il faut systématiquement renvoyer toutes les
informations si l'une d'elles change.</p>
<p><mark>Valeur par défaut : « true » (mise à jour
incrémentale).</mark></p></td>
</tr>
</tbody>
</table>

## Réponses aux demandes d’événements

La fourniture du service ‘Situation Exchange’ permet de distribuer des
informations relatives à la définition et la mise à jour d’un ou
plusieurs événements.

Ce service distingue la définition de la perturbation
(PTSituationElement) des messages d’information Voyageur associée
(Description + Publishing Actions).

Ces messages ne pas distribués par le service GM si le Service SX est
implémenté dans un échange.

| ***SituationExchangeDelivery*** | *+Structure* | Définition et mise à jour des informations de perturbation et messages IV associés. |
|---------------------------------|--------------|---------------------------------------|

|                                 |                                                      |                                   |                      |                                                                                              |
|---------------------------------|------------------------------------------------------|-----------------------------------|----------------------|----------------------------------------------------------------------------------------------|
| *Attributes*                    | ***<span class="mark">version</span>***              | **<span class="mark">1</span>:1** | *VersionString*      | Version Identifier d’une perturbation,, par exemple ‘1.1a’.                                  |
| HEADER                          | ***:::***                                            | **1:1**                           | xxx*ServiceDelivery* | Voir SIRI Partie 2 xxx***ServiceDelivery***.                                                 |
| *SituationExchangePayloadGroup* | ***PtSituationContext***                             | 0:1                               | *+Structure*         | Décrit les valeurs communes à toutes les SITUATIONS de la diffusion.                         |
|                                 | ***Situations***                                     | 0:1                               | *+Structure*         |                                                                                              |
|                                 | **➞ *<span class="mark">PtSituationElement</span>*** | 0:\*                              | *+Structure*         | <span class="mark">Définition des pertrubations et messages IV associés (cf 6.7.4.1)</span>. |

### PtSituationElement

| ***PtSituationElement*** | *+Structure* | Description d’une perturbation |
|--------------------------|--------------|--------------------------------|

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 17%" />
<col style="width: 5%" />
<col style="width: 14%" />
<col style="width: 54%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>Log</em></td>
<td><em><strong><mark>CreationTime</mark></strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure de creation de SITUATION</td>
</tr>
<tr class="even">
<td><em>SituationSharedIdentityGroup</em></td>
<td><em>SituationBasedIdentityGroup</em></td>
<td></td>
<td><em>→Group</em></td>
<td>Éléments Référence à une SITUATION ou mise à jour d'une SITUATION.
ParticipantRef est facultatif et peut être fourni à partir du
contexte.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>CountryRef</strong></em></td>
<td>0:1</td>
<td><em>→CountryCode</em></td>
<td>Code Pays du participant</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>ParticipantRef</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>→ParticipantCode</em></td>
<td>Identifiant du système participant qui crée la SITUATION. Voir la
partie 2.. Identifiant Unique par pays.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>SituationNumber</mark></strong></em></td>
<td><strong>1:1</strong></td>
<td><em>→SituationNumber</em></td>
<td><p>Identifiant unique d’une SITUATION pour un Participant.</p>
<p><mark>Dans le cas de l'utilisation en lieu et place de General
Message, correspond au
<em><strong>InfoMessageIdentifier.</strong></em></mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em>SituationUpdateIdentityGroup</em></td>
<td></td>
<td><em>→Group</em></td>
<td>Type de référence pour une mise à jour d’une SITUATION.
ParticipantRef est facultatif et peut être fourni à partir du
contexte.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Version</mark></strong></em></td>
<td>0:1</td>
<td><em>→Situation Version</em></td>
<td><p>Version d’une mise à jour d’un élément de SITUATION.</p>
<p><mark>Dans le cas de l'utilisation en lieu et place de General
Message, correspond au
<em><strong>InfoMessageVersion.</strong></em></mark></p></td>
</tr>
<tr class="even">
<td><em>SituationInfoGroup</em></td>
<td><em><strong><mark>Source</mark></strong></em></td>
<td>0:1</td>
<td><em>+SituationSourceStructure</em></td>
<td>Source d’une SITUATION</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>SourceType</mark></em></strong></td>
<td>1:1</td>
<td><em>Enum</em></td>
<td><p><mark>Dans le cas de l'utilisation en lieu et place de General
Message, seul le champ <strong>SourceType</strong> de la structure sera
utilisé, et positionné à <strong>directReport.</strong></mark></p>
<p>Voir définition Enum : <mark></mark>6.7.4.1.1.1</p></td>
</tr>
<tr class="even">
<td>Log</td>
<td><em><strong>VersionedAtTime</strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td></td>
</tr>
<tr class="odd">
<td><em>PtSituationBodyGroup\StatusGroup</em></td>
<td><em><strong><mark>Verification</mark></strong></em></td>
<td>0:1</td>
<td><em>Enum {unknown|unverified|verified}</em></td>
<td><p>Indique si la SITUATION a été vérifiée. Il s’agit d’un
enuméré.</p>
<p>Valeur par défaut : « unknown ».</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Progress</mark></strong></em></td>
<td>0:1</td>
<td><em>Enum</em></td>
<td><p>Etat de SITUATION. Il s’agit d’un enuméré.</p>
<p><mark>Dans le cas de l'utilisation en lieu et place de General
Message, seuls les codes <em><strong>Open</strong></em> et
<em><strong>Closed</strong></em> sont utilisés. Le
<em><strong>Closed</strong></em> équivaut alors à un
<strong>InfoMessageCancellation</strong></mark></p>
<p>Définition Enum : 6.7.4.1.2</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>QualityIndex</mark></strong></em></td>
<td>0:1</td>
<td><em>Enum
{certain|veryReliable|reliable|unreliable|unconfirmed}</em></td>
<td><p>Évaluation de l'exactitude probable des données. Valeurs
d'énumération</p>
<p>Valeur par défaut : unconfirmed</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Publication</strong></em></td>
<td>0:*</td>
<td><em>PublicationStatus</em></td>
<td><p>Cet attribut est déprécié dans SIRI en faveur de Progress (voir plus haut).</p><p>Statut de publication. Un ensemble spécifié de sous-états auxquels une SITUATION peut être attribuée.</p></td>
</tr>
<tr class="odd">
<td><em>PtSituationBodyGroup\TemporalGroup</em></td>
<td><em><strong><mark>ValidityPeriod</mark></strong></em></td>
<td><strong>1:*</strong></td>
<td><em>range</em></td>
<td>Une ou plusieurs Période d'application globale inclusive de la
SITUATION</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>StartTime</mark></em></strong></td>
<td><strong>1:1</strong></td>
<td><em>xsd:dateTime</em></td>
<td>L'horodatage de début (inclusif)</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>EndTime</mark></em></strong></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td><mark>L'horodatage de fin (inclusif). Si elle est omise, la fin de
la plage est ouverte, c'est-à-dire qu'elle doit être interprétée comme
"pour toujours".</mark></td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>EndTimeStatus</mark></em></strong></td>
<td>0:1</td>
<td><em>Enum: {undefined | longTerm | shortTerm}</em></td>
<td><mark>Si l'heure de fin n'est pas fournie, s'il faut l'interpréter
comme une SITUATION à long terme, à court terme ou d'une durée inconnue.
La valeur par défaut est indéfinie</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Repetitions</mark></strong></em></td>
<td>0:1</td>
<td><em>DayType</em></td>
<td><mark>La situation s'applique uniquement aux types de jours répétés
au cours de la ou des périodes de validité globales. Par exemple
“dimanche”.</mark></td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>DayType</mark></em></strong></td>
<td>1:*</td>
<td><em>enum</em></td>
<td>Jour Type.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>PublicationWindow</mark></strong></em></td>
<td>0:*</td>
<td><em>range</em></td>
<td>Fenêtre de publication pour SITUATION si différente de la période de
validité. La période pendant laquelle le public est informé de SITUATION
peut commencer avant ou après SITUATION.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>StartTime</mark></em></strong></td>
<td><strong>1:1</strong></td>
<td><em>xsd:dateTime</em></td>
<td>L'horodatage de début (inclusif).</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>EndTime</mark></em></strong></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td><mark>L'horodatage de fin (inclusif). Si elle est omise, la fin de
la plage est ouverte, c'est-à-dire qu'elle doit être interprétée comme
"pour toujours".</mark></td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>EndTimeStatus</mark></em></strong></td>
<td>0:1</td>
<td><em>Enum: {undefined | longTerm | shortTerm}</em></td>
<td><p><mark>Si l'heure de fin n'est pas fournie, s'il faut
l'interpréter comme une SITUATION à long terme, à court terme ou d'une
durée inconnue.</mark></p>
<p><mark>La valeur par défaut est « undefined ».</mark></p></td>
</tr>
<tr class="odd">
<td><em>ClassifierGroup</em></td>
<td><em><strong>ReasonGroup</strong></em></td>
<td><strong>1:1</strong></td>
<td><em>enum</em></td>
<td><mark>Dans le profil France, nous retenons uniquement l'énumération portée par AlertCause au sein du TpegReasonGroup, les autres énumérations étant marquées comme dépréciées depuis SIRI v2.1</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>ReasonName</strong></em></td>
<td>0:1</td>
<td><em>string</em></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Severity</mark></strong></em></td>
<td>0:1</td>
<td><em>enum</em></td>
<td><p>Sévérité de SITUATION</p>
<p>Valeur par Defaut : « normal ».</p>
<p>Définition de l’énuméré : voir 6.7.4.1.4).</p>
<p><mark>Dans le cas de l'utilisation en lieu et place de General
Message, ce champ sera utilisé pour les messages de type
<em><strong>codedMessage</strong></em> (le champ porte alors valeur du
<strong>MessageText</strong> pour les messages de type
<em><strong>codedMessage).</strong></em></mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Priority</mark></strong></em></td>
<td>0:1</td>
<td><em>nonNegativeInteger</em></td>
<td><p><mark>Classement arbitraire de la priorité du message si
différent de la gravité 1-Élevée.</mark></p>
<p><mark>A noter que cela peut être utilisé pour les niveaux d'urgence
Datex2.</mark></p>
<p><mark>1 = extremelyUrgent.</mark></p>
<p><mark>2 = urgent.</mark></p>
<p><mark>3 = normal.</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Sensitivity</mark></strong></em></td>
<td>0:1</td>
<td><em>Enum {high|medium|low}</em></td>
<td><p>Confidentialité de SITUATION.</p>
<p>Valeurpar défaut : medium</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Audience</mark></strong></em></td>
<td>0:1</td>
<td><em>Enum
{public|emergencyService|authorities|transportOperators}</em></td>
<td>Audience de SITUATION.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>ScopeType</mark></strong></em></td>
<td>0:1</td>
<td><em>enum</em></td>
<td><p>Type de périmètre de SITUATION.</p>
<p>Définition de l’énuméré : voir 6.7.4.1.5.</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Planned</mark></strong></em></td>
<td>0:1</td>
<td><em>boolean</em></td>
<td><p>Si la SITUATION était planifiée (par exemple, travaux
d'ingénierie) ou non planifiée (par exemple, modification du
service).</p>
<p>La valeur par défaut est « false », c'est-à-dire non
planifiée.</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Keywords</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:NMTOKENS</em></td>
<td><p><mark>Dans le cas de l'utilisation en lieu et place de General
Message, seules les valeurs suivantes seront utilisées et permettent de
gérer la mise en cohérence avec les canaux General Message :</mark></p>
<ul>
<li><p><mark>«<strong>Perturbation</strong>»</mark></p></li>
<li><p><mark>“Information”</mark></p></li>
<li><p><mark>“Commercial”</mark></p></li>
</ul></td>
</tr>
<tr class="even">
<td><em>DescriptionGroup</em></td>
<td><em><strong><mark>Summary</mark></strong></em></td>
<td>0:*</td>
<td><em>DefaultedText</em></td>
<td><p>Résumé de la SITUATION. S'il est absent, il doit être généré à
partir des éléments de structure et/ou en condensant la Description.</p>
<p><mark>Dans le cas de l'utilisation en lieu et place de General
Message, cf 6.7.1</mark>.</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Description</mark></strong></em></td>
<td>0:*</td>
<td><em>DefaultedText</em></td>
<td><p>Description de la SITUATION. Ne doit répéter aucune LIGNE incluse
dans le résumé..</p>
<p><mark>Dans le cas de l'utilisation en lieu et place de General
Message,</mark> cf <mark>6.7.1</mark>.</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Detail</strong></em></td>
<td>0:*</td>
<td><em>DefaultedText</em></td>
<td>Détails descriptifs supplémentaires sur la SITUATION. Pour
l'utilisation du texte par défaut.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Advice</strong></em></td>
<td>0:*</td>
<td><em>DefaultedText</em></td>
<td>Autres conseils aux passagers. Pour l'utilisation du texte par
défaut.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Internal</strong></em></td>
<td>0:1</td>
<td><em>DefaultedText</em></td>
<td>Description de la SITUATION à usage (interne) de l'entreprise. Pour
l'utilisation du texte par défaut.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Images</strong></em></td>
<td>0:1</td>
<td><em>Image</em></td>
<td>Ajout d’une ou plusieurs Images.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em>Image</em></strong></td>
<td><strong>1:*</strong></td>
<td><em>+Structure</em></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>InfoLinks</strong></em></td>
<td>0:1</td>
<td><em>InfoLink</em></td>
<td>Un ou plusieurs InfoLinks pour description.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>InfoLink</mark></em></strong></td>
<td><strong>1:*</strong></td>
<td><em>+Structure</em></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Affects</mark></strong></em></td>
<td><mark>1:1</mark></td>
<td><em>+Structure</em></td>
<td><p>Liste des objets directement concernés par la SITUATION.</p>
<p>Voir 6.7.4.1.7.6.</p></td>
</tr>
<tr class="even">
<td><em>PtBodyGroup</em></td>
<td><em><strong><mark>Consequences</mark></strong></em></td>
<td>0:1</td>
<td><em>many</em></td>
<td><p>One or more consequences.</p>
<p><mark>Description des consequences de l’évènement</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>Consequence</mark></em></strong></td>
<td><strong>1:*</strong></td>
<td><em>+Structure</em></td>
<td>Voir 6.7.4.1.6</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>PublishingActions</mark></strong></em></td>
<td>0:1</td>
<td><em>→ActionsStructure</em></td>
<td><p>Conséquence d’une SITUATION.</p>
<p><mark>Description d’une consequence de l’évènement cf
§6.7.4.1.6</mark></p></td>
</tr>
</tbody>
</table>

#### Description de la structure ‘Source’

| ***SituationSource*** | *+Structure* | Information relative à la source des données de la SITUATION |
|-----------------------|--------------|---------------------------------------|

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 17%" />
<col style="width: 5%" />
<col style="width: 14%" />
<col style="width: 54%" />
</colgroup>
<tbody>
<tr class="odd">
<td> </td>
<td><em><strong><mark>Country</mark></strong></em></td>
<td>0:1</td>
<td><em>→CountryCode</em></td>
<td>Pays d’origine de la Source. Code IANA.</td>
</tr>
<tr class="even">
<td> </td>
<td><em><strong><mark>SourceType</mark></strong></em></td>
<td><strong>1:1</strong></td>
<td><em>enum</em></td>
<td><p>Nature de la source ayant initialisée l’évènement</p>
<p><mark>Dans le cas de l'utilisation en lieu et place de General
Message, seul le champ SourceType de la structure sera utilisé, et
positionné à <strong>directReport</strong>.</mark></p>
<p>Définition de l’énuméré : voir 6.7.4.1.1.1.</p></td>
</tr>
<tr class="odd">
<td><em>SituationSourceDetailsGroup</em></td>
<td><em><strong>Email</strong></em></td>
<td>0:1</td>
<td><em>string</em></td>
<td>Email du fournisseur</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Phone</strong></em></td>
<td>0:1</td>
<td><em>phoneNumber</em></td>
<td>Numéro téléphone fournisseur.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Web</strong></em></td>
<td>0:1</td>
<td><em>anyURL</em></td>
<td>URL du fournisseur.</td>
</tr>
</tbody>
</table>

##### Description de l’enum SourceType

Les valeurs retenues par le profil SIRI France sont les suivantes :

| ***SIRI-SX***  | Description                               |
|----------------|-------------------------------------------|
| *directReport* | Rapport remis en direct                   |
| *email*        | Rapport reçu via email                    |
| *phone*        | Rapport reçu via téléphone                |
| *post*         | Rapport reçu via courrier postal          |
| *feed*         | Rapport reçu via alimentation automatique |
| *radio*        | Rapport reçu via radio                    |
| *tv*           | Rapport reçu via TV                       |
| *web*          | Rapport reçu via website                  |
| *text*         | Rapport reçu via message                  |
| *other*        | Rapport reçu via autres moyens            |

#### Decription de l’enum ‘Progress’

Les valeurs retenues par le profil SIRI France sont les suivantes :

<div class="no_h">

| ***SIRI SX*** | **Description**               |
|---------------|-------------------------------|
| *open*        | Situation en cours            |
| *published*   | Situation en cours et publiée |
| *closed*      | Situation terminée            |

| <span class="mark">SX-2</span> | Une situation ‘open’ n’est pas communiquée à l’extérieur du système. Dès lors que la situation est échangée avec l’extérieur le status doit passer à ‘published’. |
|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|

</div>

#### Description de l’enum ‘AlertCause’
 
 Les valeurs retenues par le profil SIRI France au sein de l'élément ‘AlertCause’ sont les suivantes :

| **Groupe**                  | ***SIRI-SX***            | **Description** |
|-----------------------------|--------------------------|-----------------|
| | *unknown* | Inconnu |
|sécurité (*safety relevant*) | *securityAlert* | Alerte sécurité |
|sécurité (*safety relevant*) | *emergencyServicesCall* | Appel des services d'urgence |
|sécurité (*safety relevant*) | *policeActivity* | Activité policière |
|sécurité (*safety relevant*) | *policeOrder* | Ordre de la police |
|sécurité (*safety relevant*) | *fire* | Incendie |
|sécurité (*safety relevant*) | *cableFire* | Incendie sur un câble |
|sécurité (*safety relevant*) | *smokeDetectedOnVehicle* | Fumée détectée dans un véhicule |
|sécurité (*safety relevant*) | *fireAtStation* | Incendie en station          |
|sécurité (*safety relevant*) | *fireRun* | Appel incendie |
|sécurité (*safety relevant*) | *fireBrigadeOrder* | Ordre des pompiers |
|sécurité (*safety relevant*) | *explosion* | Explosion |
|sécurité (*safety relevant*) | *explosionHazard* | Risque d'explosion |
|sécurité (*safety relevant*) | *bombDisposal* | Déminage |
|sécurité (*safety relevant*) | *emergencyMedicalServices* | Urgence médicale |
|sécurité (*safety relevant*) | *emergencyBrake* | Freinage d'urgence |
|sécurité (*safety relevant*) | *vandalism* | Vandalisme |
|sécurité (*safety relevant*) | *cableTheft* | Vol de câble |
|sécurité (*safety relevant*) | *signalPassedAtDanger* | Signal d'avertissement |
|sécurité (*safety relevant*) | *stationOverrun* | Dépassement de station |
|sécurité (*safety relevant*) | *passengersBlockingDoors* | Passager bloquant les portes |
|sécurité (*safety relevant*) | *defectiveSecuritySystem* | Système de sécurité défectueux |
|sécurité (*safety relevant*) | *overcrowded* | Surcharge passagère |
|sécurité (*safety relevant*) | *borderControl* | Police aux frontières |
|sécurité (*safety relevant*) | *unattendedBag* | Bagage oublié |
|sécurité (*safety relevant*) | *telephonedThreat* | Menace téléphonique |
|sécurité (*safety relevant*) | *suspectVehicle* | Véhicule suspect |
|sécurité (*safety relevant*) | *evacuation* | Évacuation |
|sécurité (*safety relevant*) | *terroristIncident* | Incident terroriste |
|sécurité (*safety relevant*) | *publicDisturbance* | Trouble de l'ordre public |
|problèmes techniques (*technical problem*) | *technicalProblem* | Problème technique |
|problèmes techniques (*technical problem*) | *vehicleFailure* | Panne du véhicule |
|problèmes techniques (*technical problem*) | *serviceDisruption* | Interruption de service |
|problèmes techniques (*technical problem*) | *doorFailure* | Panne d'une porte |
|problèmes techniques (*technical problem*) | *lightingFailure* | Panne d'éclairage  |
|problèmes techniques (*technical problem*) | *pointsProblem* | Problème mécanique  |
|problèmes techniques (*technical problem*) | *pointsFailure* | Panne mécanique |
|problèmes techniques (*technical problem*) | *signalProblem* | Problème de signalisation |
|problèmes techniques (*technical problem*) | *signalFailure* | Panne de signalisation |
|problèmes techniques (*technical problem*) | *overheadWireFailure* | Panne de câble aérien |
|problèmes techniques (*technical problem*) | *levelCrossingFailure* | Panne d'un passage à niveau |
|problèmes techniques (*technical problem*) | *trafficManagementSystemFailure* | Panne du système de gestion du trafic |
|problèmes techniques (*technical problem*) | *engineFailure* | Panne moteur |
|problèmes techniques (*technical problem*) | *breakdown* | Incident |
|problèmes techniques (*technical problem*) | *repairWork* | Travaux de réparation |
|problèmes techniques (*technical problem*) | *constructionWork* | Travaux de construction |
|problèmes techniques (*technical problem*) | *maintenanceWork* | Travaux de maintenance |
|problèmes techniques (*technical problem*) | *powerProblem* | Problème d'alimentation |
|problèmes techniques (*technical problem*) | *trackCircuitProblem* | Problème de circuit |
|problèmes techniques (*technical problem*) | *swingBridgeFailure* | Panne d'un pont tournant  |
|problèmes techniques (*technical problem*) | *escalatorFailure* | Panne d'escalator |
|problèmes techniques (*technical problem*) | *liftFailure* | Panne d'ascenseur |
|problèmes techniques (*technical problem*) | *gangwayProblem* | Problème de passerelle |
|problèmes techniques (*technical problem*) | *defectiveVehicle* | Véhicule défectueux |
|problèmes techniques (*technical problem*) | *brokenRail* | Rail défectueux |
|problèmes techniques (*technical problem*) | *poorRailConditions* | Rail en mauvaise condition |
|problèmes techniques (*technical problem*) | *deicingWork* | Travaux de dégivrage |
|problèmes techniques (*technical problem*) | *wheelProblem* | Problème de roue |
|trafic (*traffic*) | *routeBlockage* | Route bloquée |
|trafic (*traffic*) | *congestion* | Embouteillage |
|trafic (*traffic*) | *heavyTraffic* | Trafic dense |
|trafic (*traffic*) | *routeDiversion* | Route détournée |
|trafic (*traffic*) | *roadworks* | Travaux |
|trafic (*traffic*) | *unscheduledConstructionWork* | Travaux non planifiés |
|trafic (*traffic*) | *levelCrossingBlocked* | Passage à niveau bloqué |
|trafic (*traffic*) | *sewerageMaintenance* | Maintenance des canalisations |
|trafic (*traffic*) | *roadClosed* | Route fermée |
|trafic (*traffic*) | *roadwayDamage* | Route endommagée |
|trafic (*traffic*) | *bridgeDamage* | Pont endommagé |
|trafic (*traffic*) | *personOnTheLine* | Personne sur la voie |
|trafic (*traffic*) | *objectOnTheLine* | Objet sur la voie |
|trafic (*traffic*) | *vehicleOnTheLine* | Véhicule sur la voie |
|trafic (*traffic*) | *animalOnTheLine* | Animal sur la voie |
|trafic (*traffic*) | *fallenTreeOnTheLine* | Arbre tombé sur la voie |
|trafic (*traffic*) | *speedRestrictions* | Limitation de vitesse |
|trafic (*traffic*) | *precedingVehicle* | Véhicule précédent |
|accident (*accident*) | *accident* | Accidents |
|accident (*accident*) | *nearMiss* | Quasi-collision |
|accident (*accident*) | *personHitByVehicle* | Collision avec une personne |
|accident (*accident*) | *vehicleStruckObject* | Collision avec un objet |
|accident (*accident*) | *vehicleStruckAnimal* | Collision avec un animal |
|accident (*accident*) | *derailment* | Déraillement |
|accident (*accident*) | *collision* | Collision |
|accident (*accident*) | *levelCrossingAccident* | Incident à un passage à niveau |
|environnement (*environmental*) | *poorWeather* | Mauvais temps  |
|environnement (*environmental*) | *fog* | Brouillard |
|environnement (*environmental*) | *heavySnowfall* | Fortes chutes de neige |
|environnement (*environmental*) | *heavyRain* | Fortes pluies |
|environnement (*environmental*) | *strongWinds* | Vents violents |
|environnement (*environmental*) | *ice* | Glace |
|environnement (*environmental*) | *hail* | Grêle |
|environnement (*environmental*) | *highTemperatures* | Températures élevées |
|environnement (*environmental*) | *flooding* | Inondation |
|environnement (*environmental*) | *lowWaterLevel* | Niveau d'eau bas |
|environnement (*environmental*) | *riskOfFlooding* | Risque d'inondation |
|environnement (*environmental*) | *highWaterLevel* | Niveau d'eau élevé |
|environnement (*environmental*) | *fallenLeaves* | Chute de feuilles |
|environnement (*environmental*) | *fallenTree* | Chute d'arbre |
|environnement (*environmental*) | *landslide* | Glissement de terrain |
|environnement (*environmental*) | *riskOfLandslide* | Risque de glissement de terrain |
|environnement (*environmental*) | *driftingSnow* | Neige & Vents |
|environnement (*environmental*) | *blizzardConditions* | Blizzard |
|environnement (*environmental*) | *stormDamage* | Dommages causés par une tempête |
|environnement (*environmental*) | *lightningStrike* | Éclairs |
|environnement (*environmental*) | *roughSea* | Mer agitée |
|environnement (*environmental*) | *highTide* | Marée haute |
|environnement (*environmental*) | *lowTide* | Marée basse |
|environnement (*environmental*) | *iceDrift* | Glace & Vents |
|environnement (*environmental*) | *avalanches* | Avalanches |
|environnement (*environmental*) | *riskOfAvalanches* | Risque d'avalanche |
|environnement (*environmental*) | *flashFloods* | Inondation éclair |
|environnement (*environmental*) | *mudslide* | Glissement de boue |
|environnement (*environmental*) | *rockfalls* | Chutes de pierres |
|environnement (*environmental*) | *subsidence* | Affaissement |
|environnement (*environmental*) | *earthquakeDamage* | Dommages causés par un séisme |
|environnement (*environmental*) | *grassFire* | Incendie de prairie |
|environnement (*environmental*) | *wildlandFire* | Incendie de forêt |
|environnement (*environmental*) | *iceOnRailway* | Glace sur les rails |
|environnement (*environmental*) | *iceOnCarriages* | Glace sur les voitures |
|évènements spéciaux (*special events*) | *specialEvent* | Évènements spéciaux |
|évènements spéciaux (*special events*) | *procession* | Marche |
|évènements spéciaux (*special events*) | *demonstration* | Manifestation |
|personnel (*personnel*) | *industrialAction* | Grève industrielle |
|personnel (*personnel*) | *staffSickness* | Personnel malade |
|personnel (*personnel*) | *staffAbsence* | Personnel absent |
|personnel (*personnel*) | *operatorCeasedTrading* | Droit de retrait |
|divers (*miscellaneous*) | *previousDisturbances* | Perturbations précédentes |
|divers (*miscellaneous*) | *vehicleBlockingTrack* | Véhicule bloquant les voies |
|divers (*miscellaneous*) | *foreignDisturbances* | Perturbations étrangères |
|divers (*miscellaneous*) | *waitingForTransferPassengers* | Attente de passagers en transit |
|divers (*miscellaneous*) | *changeInCarriages* | Changement de véhicules |
|divers (*miscellaneous*) | *trainCoupling* | Attelage de trains |
|divers (*miscellaneous*) | *boardingDelay* | Retard à l'embarquement |
|divers (*miscellaneous*) | *awaitingOncomingVehicle* | Attente de l'arrivée d'un véhicule |
|divers (*miscellaneous*) | *overtaking* | Dépassement |
|divers (*miscellaneous*) | *provisionDelay* | Retard dans la mise à disposition |
|divers (*miscellaneous*) | *miscellaneous* | Divers |
| | *undefinedAlertCause* | Cause d'alerte non-définie |

#### Description de l’enum ‘Severity’

Les valeurs retenues par le profil SIRI France sont les suivantes :

| ***SIRI-SX*** | **Description** |
|---------------|-----------------|
| *unknown*     | Inconnu         |
| *verySlight*  | Très léger      |
| *slight*      | Léger           |
| *normal*      | Normal          |
| *severe*      | Sévère          |
| *verySevere*  | Très sévère     |
| *noImpact*    | Pas d’impact    |
| *undefined*   | Non défini      |

#### Description de l’enum ‘ScopeType’

Les valeurs retenues par le profil SIRI France sont les suivantes :

| **SIRI-SX**                                | **Description**                                               |
|--------------------------------------------|---------------------------------------------------------------|
| *general*        | La perturbation a un impact global.                           |
| *operator*       | La perturbation a un impact sur un opérateur spécifique.      |
| *network*        | La perturbation a un impact sur tout le réseau.               |
| *route*          | La perturbation a un impact sur un itinéraire particulier.    |
| *line*           | La perturbation a un impact sur une ligne particulière.       |
| *place*          | La perturbation a un impact sur un lieu particulier.          |
| *StopPlace*      | La perturbation a un impact sur un lieu d’arrêt particulier.  |
| *stopPoint*      | La perturbation a un impact sur un point d’arrêt particulier. |
| *vehicleJourney* | La perturbation a un impact sur une course spécifique.        |

#### Description de la structure ‘Consequences’

| ***PtConsequence*** | *+Structure* | Effet d’une SITUATION sur le service |
|---------------------|--------------|---------------------------------------|

<table>
<colgroup>
<col style="width: 6%" />
<col style="width: 28%" />
<col style="width: 7%" />
<col style="width: 9%" />
<col style="width: 47%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>Classifiers</em></td>
<td><em><strong><mark>Condition</mark></strong></em></td>
<td>0:*</td>
<td><em>enum</em></td>
<td><p>Classification de l'effet sur le service.</p>
<p>Il peut être remplacé par JourneyCondition dans
AffectedVehicleJourney</p>
<p><em><mark>Qualification de l’événement sur l’offre de transport (cf
§6.7.4.1.6.1)</mark></em></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Severity</mark></strong></em></td>
<td>1:1</td>
<td><em>enum</em></td>
<td>Gravité de la SITUATION. La valeur par défaut est normale (<mark>cf
6.7.4.1.4).</mark></td>
</tr>
<tr>
<td>Affects</td>
<td><em><strong><mark>Affects</mark></strong></em></td>
<td>0:1</td>
<td><em>AffectsScope</em></td>
<td>Liste exhaustive des objets directements concernés par la CONSEQUENCE. Si cette balise n'est pas présente, seuls les objets PtSituationElement\Affects sont considérés pour cette CONSEQUENCE. Voir 6.7.4.1.7.6.</td>  
</tr>
<tr class="odd">
<td><em>Advice</em></td>
<td><em><strong><mark>Advice</mark></strong></em></td>
<td>0:1</td>
<td><em>+PtAdviceStructure</em></td>
<td>Conseils aux passangers (cf ci-dessous)</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>AdviceRef</mark></em></strong></td>
<td>0:1</td>
<td><em>id</em></td>
<td><p>Identifiant de la norme.</p>
<p>Message d'information complémentaire aux passagers</p></td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>Details</mark></em></strong></td>
<td>0:*</td>
<td><em>nlString</em></td>
<td>Conseils textuels supplémentaires aux passagers.</td>
</tr>
<tr class="even">
<td><em>Blocking</em></td>
<td><em><strong><mark>Blocking</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Comment la perturbation doit être gérée dans les systèmes
d'information. Cf ci-après</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>JourneyPlanner</mark></em></strong></td>
<td>0:1</td>
<td><em>boolean</em></td>
<td><p>La valeur par défaut est false ; ne pas supprimer.</p>
<p><mark>Indique si les données de l’évènement doivent être ou non
prises en compte par un calculateur d’itinéraire</mark></p></td>
</tr>
<tr class="even">
<td><em>Activity</em></td>
<td><em><strong><mark>Boarding</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Public visé par SITUATION. Voir les lignes suivantes.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞
<em><mark>ArrivalBoardingActivity</mark></em></strong></td>
<td>0:1</td>
<td><em>enum</em></td>
<td>Type d'embarquement et de débarquement autorisé à l'arrêt à
l’arrivée. La valeur par défaut est Embarquement.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞
<em><mark>DepartureBoardingActivity</mark></em></strong></td>
<td>0:1</td>
<td><em>enum</em></td>
<td>Type d'embarquement et de débarquement autorisé à l'arrêt au départ.
La valeur par défaut est Embarquement.</td>
</tr>
<tr class="odd">
<td><em>Delay</em></td>
<td><em><strong><mark>Delays</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Retards prévus .</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>Delay</mark></em></strong></td>
<td>0:1</td>
<td><em>dPositiveDuration</em></td>
<td>Temps de trajet supplémentaire nécessaire pour surmonter les
perturbations.</td>
</tr>
</tbody>
</table>

<div class="no_h">

| SX-3 | Les délais sont exprimés uniquement sous la forme d’une durée |
|------|---------------------------------------------------------------|

</div>

##### Description de l’enum ‘Conditions’

Les valeurs retenues par le profil SIRI France sont les suivantes :

| **SIRI-SX**                                             | **Description**                |
|---------------------------------------------------------|--------------------------------|
| *unknown*                     | inconnu                        |
| *altered*                     | dégradé                        |
| *cancelled*                   | annulé                         |
| *delayed*                     | retardé                        |
| *diverted*                    | Dévié                          |
| *noService*                   | pas de service                 |
| *disrupted*                   | perturbé                       |
| *additionalService*           | service supplémentaire         |
| *specialService*              | service spécial                |
| *onTime*                      | à l’heure                      |
| *normalService*               | service normal                 |
| *intermittentService*         | service intermittant           |
| *extendedService*             | service étendu                 |
| *splittingTrain*              | train fractionné               |
| *replacementTransport*        | transport de remplacement      |
| *arrivesEarly*                | en avance                      |
| *shuttleService*              | service navette                |
| *replacementService*          | service de remplacement        |
| *undefinedServiceInformation* | service d’information inconnu. |

#### Description de la structure ‘Publishing Actions’

| **PublishingActions** | *+Structure* | Indication par type de canal de communication d’actions à réaliser. Permet la diffusion des messages IV complémentaires sur des localisations particulières. |
|-----------------------|--------------|---------------------------------------|

|                |                                                        |      |              |                                                                          |
|----------------|--------------------------------------------------------|------|--------------|--------------------------------------------------------------------------|
| *ActionsGroup* | ***<span class="mark">PublishToWebAction</span>***     | 0:\* | *+Structure* | Publication sur le web. <span class="mark">Cf 6.7.4.1.7.1</span>         |
|                | ***<span class="mark">PublishToMobileAction</span>***  | 0:\* | *+Structure* | Publication sur outils mobiles. <span class="mark">Cf 6.7.4.1.7.2</span> |
|                | ***<span class="mark">PublishToDisplayAction</span>*** | 0:\* | *+Structure* | <span class="mark">Diffusion sur des afficheurs Embarqués / Sol</span>   |
|                | ***<span class="mark">NotifyByEmailAction</span>***    | 0:\* | *+Structure* | Publication via email. <span class="mark">Cf 6.7.4.1.7.3</span>          |
|                | ***<span class="mark">NotifyBySmsAction</span>***      | 0:\* | *+Structure* | Publication via SMS.<span class="mark">Cf 6.7.4.1.7.5</span>             |

##### Description de la structure “*PublishToWebAction”*

| ***PublishToWebAction*** | *+Structure* | Paramètres de publication sur le canal Web. |
|--------------------------|--------------|---------------------------------------|

|                |                           |      |              |                                           |
|----------------|---------------------------|------|--------------|-------------------------------------------|
| *ParameterisedAction* | ***<span class="mark">ParameterisedAction</span>***     | 0:1 | *+Structure* | <p>Hérité de <em><strong>ParameterisedAction</strong></em>.</p><p><span class="mark"><em><strong>ParameterisedAction</strong></em> : utilisé pour permettre de définir un message à publier sur le web cf.6.7.4.1.7.6</span></p>         |
|                | ***<span class="mark">Incidents</span>***  | 0:1 | *boolean* | À inclure dans les listes de SITUATION sur le site Web. La valeur par défaut est 'vrai'. |
|                | ***<span class="mark">HomePage</span>*** | 0:1 | *boolean* | À inclure sur la page d'accueil du site Web. La valeur par défaut est 'faux'.   |
|                | ***<span class="mark">Ticker</span>***    | 0:1 | *boolean* | À inclure dans la bande de défilement mobile. La valeur par défaut est 'faux'          |
|                | ***<span class="mark">SocialNetwork</span>***      | 0:\* | *string* | À inclure dans le RÉSEAU social indiqué par ce nom. La valeur possible pourrait être "facebook.com", "linkedin.com", "x.com" et ainsi de suite.            |

##### Description de la structure “*PublishToMobileAction”*

| ***PublishToMobileAction*** | *+Structure* | Paramètres de publication sur le canal Téléphone Mobile. |
|-----------------------------|--------------|---------------------------------------|

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 18%" />
<col style="width: 5%" />
<col style="width: 12%" />
<col style="width: 54%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>ParameterisedAction</em></td>
<td><em><strong><mark>ParameterisedAction</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td><p>Hérité de <em><strong>ParameterisedAction</strong></em>.</p>
<p><mark><em><strong>ParameterisedAction</strong></em> : utilisé pour
permettre de définir un message à publier sur telephone portable cf
6.7.4.1.7.6</mark></p></td>
</tr>
<tr class="even">
<td> </td>
<td><em><strong>Incidents</strong></em></td>
<td>0:1</td>
<td><em>boolean</em></td>
<td>Inclure dans les listes de SITUATION sur le site Web mobile. La
valeur par défaut est ’true’.</td>
</tr>
<tr class="odd">
<td> </td>
<td><em><strong>HomePage</strong></em></td>
<td>0:1</td>
<td><em>boolean</em></td>
<td>Inclure sur la page d'accueil du site Web mobile. La valeur par
défaut est ’false’.</td>
</tr>
</tbody>
</table>

##### Description de la structure “PublishToDisplayAction”

| ***PublishToDisplayAction*** | *+Structure* | <span class="mark">Paramètres pour diffuser sur un afficheur</span> |
|------------------------------|--------------|---------------------------------------|

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 18%" />
<col style="width: 5%" />
<col style="width: 14%" />
<col style="width: 52%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>ParameterisedAction</em></td>
<td><em><strong><mark>ParameterisedAction</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td><p>Hérité de <em><strong>ParameterisedAction</strong></em>.</p>
<p><em><strong>ParameterisedAction</strong></em> : <mark>Utilisé pour
permettre de définir un message à publier sur telephone portable cf
6.7.4.1.7.6</mark></p></td>
</tr>
<tr class="even">
<td> </td>
<td><em><strong><mark>OnPlace</mark></strong></em></td>
<td>0:1</td>
<td><em>boolean</em></td>
<td><mark>Indique si il s’agit d’un afficheur Sol</mark> : Par Défaut
'true'.</td>
</tr>
<tr class="odd">
<td> </td>
<td><em><strong><mark>Onboard</mark></strong></em></td>
<td>0:1</td>
<td><em>boolean</em></td>
<td><mark>Indique si il s’agit d’un afficheur Embarqué</mark> :. Par
Défaut 'false'.</td>
</tr>
</tbody>
</table>

##### Description de la structure « *NotifyByEmailAction”*

| ***NotifyByEmailAction*** | *+Structure* | <span class="mark">Paramètres pour diffuser sur</span> le canal Email |
|---------------------------|--------------|---------------------------------------|

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 19%" />
<col style="width: 5%" />
<col style="width: 18%" />
<col style="width: 48%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>ParameterisedAction</em></td>
<td><em><strong><mark>ParameterisedAction</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td><p>Hérité de <em><strong>ParameterisedAction</strong></em>.</p>
<p><mark><em><strong>ParameterisedAction</strong></em> : Utilisé pour
permettre de définir un message à publier via email cf
6.7.4.1.7.6</mark>.</p></td>
</tr>
<tr class="even">
<td><em>PushedActionStructure</em></td>
<td><em><strong><mark>BeforeNotices</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Indique si un rappel doit être envoyé, cf lignes ci-dessous.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>Interval</mark></em></strong></td>
<td>0:*</td>
<td><em>→DurationType</em></td>
<td>Interval avant la date de début auquel envoyer le rappel.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>ClearNotice</mark></strong></em></td>
<td>0:1</td>
<td><em>Boolean</em></td>
<td>Indique si un avertissement de fin doit être envoyé.</td>
</tr>
<tr class="odd">
<td> </td>
<td><em><strong><mark>email</mark></strong></em></td>
<td>0:1</td>
<td><em>→EmailAddressType</em></td>
<td>Adresse email à laquelle le rappel doit être envoyé.</td>
</tr>
</tbody>
</table>

##### Description de la structure “*NotifyBySmsAction”*

| ***NotifyBySmsAction*** | *+Structure* | Paramètres de publication sur le canal SMS |
|-------------------------|--------------|---------------------------------------|

<table style="width:100%;">
<colgroup>
<col style="width: 8%" />
<col style="width: 17%" />
<col style="width: 5%" />
<col style="width: 14%" />
<col style="width: 54%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>ParameterisedAction</em></td>
<td><em><strong><mark>ParameterisedAction</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td><p>Hérité de <em><strong>ParameterisedAction</strong></em>.</p>
<p><mark><em><strong>ParameterisedAction</strong></em> : utilisé pour
permettre de définir un message SMS cf 6.7.4.1.7.6</mark>.</p></td>
</tr>
<tr class="even">
<td><em>PushedActionStructure</em></td>
<td><em><strong><mark>BeforeNotices</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Indique si un rappel doit être envoyé, cf lignes ci-dessous.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>Interval</mark></em></strong></td>
<td>0:*</td>
<td><em>→DurationType</em></td>
<td>Interval avant la date de début auquel envoyer le rappel.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>ClearNotice</mark></strong></em></td>
<td>0:1</td>
<td><em>Boolean</em></td>
<td>Indique si un avertissement de fin doit être envoyé.</td>
</tr>
<tr class="odd">
<td> </td>
<td><em><strong><mark>Phone</mark></strong></em></td>
<td>0:1</td>
<td><em>→PhoneType</em></td>
<td>Numéro de téléphone auquel envoyer le rappel.</td>
</tr>
<tr class="even">
<td> </td>
<td><em><strong><mark>Premium</mark></strong></em></td>
<td>0:1</td>
<td><em>boolean</em></td>
<td><p>Indique si le contenu est signalé comme soumis à des frais
supplémentaires.</p>
<p>Par défaut 'false'.</p></td>
</tr>
</tbody>
</table>

##### Description de la structure ‘Affect’

| ***Affects*** | *+Structure* | Périmètre de la SITUATION et de ses consequences. |
|---------------|--------------|---------------------------------------|

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 25%" />
<col style="width: 5%" />
<col style="width: 11%" />
<col style="width: 49%" />
</colgroup>
<tbody>
<tr class="odd">
<td>Level</td>
<td><em><strong><mark>AreaOfInterest</mark></strong></em></td>
<td>0:1</td>
<td><em>enum</em></td>
<td>Périmètre géographique</td>
</tr>
<tr class="even">
<td><em>Operators</em></td>
<td><em><strong><mark>Operators</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Périmètre niveau OPERATOR</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞</strong> <em><mark>choix</mark></em></td>
<td>-1:1</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>a) AllOperators</mark></strong></em></td>
<td>0:1</td>
<td><em>empty</em></td>
<td>Tous les OPERATORs sont concernés</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>b) AffectedOperator</mark></strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td>Annotation pour les opérateurs impactés par la SITUATION (cf
6.7.4.1.7.6.5)</td>
</tr>
<tr class="even">
<td><em>network</em></td>
<td><em><strong><mark>Networks</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td><mark>Identification des réseaux impactés</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>AffectedNetwork</mark></em></strong></td>
<td>1:*</td>
<td><em>+Structure</em></td>
<td><p>Annotation pour les réseaux impactés par la SITUATION.</p>
<p><mark>Liste des réseaux cibles de l’action de publication</mark> (cf
6.7.4.1.7.6.1)</p></td>
</tr>
<tr class="even">
<td><em>Stop</em></td>
<td><em><strong><mark>StopPoints</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td><p>SCHEDULED STOP POINT (Point d’arrêt planifié) impactés par
SITUATION.</p>
<p><mark>Points d’arrêt cible de la publication</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>AffectedStopPoint</mark></em></strong></td>
<td>1:*</td>
<td><em>+Structure</em></td>
<td><p>Périmètre des SCHEDULED STOP POINT (Point d’arrêt planifié)</p>
<p><mark>Liste des points d’arrêt cibles de l’action de
publication</mark></p></td>
</tr>
<tr class="even">
<td><em>StopPlace</em></td>
<td><em><strong><mark>StopPlaces</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>STOP PLACEs impactés par SITUATION. Cf lignes ci-dessous.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>AffectedStopPlace</mark></em></strong></td>
<td>1:*</td>
<td><em>+Structure</em></td>
<td>Annotation pour les STOP PLACE impactés.</td>
</tr>
<tr class="even">
<td><em>Place</em></td>
<td><em><strong><mark>Places</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>PLACEs impactés par SITUATION. Cf lignes ci-dessous.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>AffectedPlace</mark></em></strong></td>
<td>1:*</td>
<td><em>+Structure</em></td>
<td>Annotation pour les PLACE.</td>
</tr>
<tr class="even">
<td><em>Journey</em></td>
<td><em><strong><mark>VehicleJourneys</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td><p>VEHICLE JOURNEYs impactés par une SITUATION. Cf lignes
ci-dessous.</p>
<p><mark>Liste des Courses cibles de la publication</mark>.</p></td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>AffectedVehicleJourney</mark></em></strong></td>
<td>1:*</td>
<td><em>+Structure</em></td>
<td><p>VEHICLE JOURNEY impacté par SITUATION.</p>
<p><mark>Course cible de la publication cf 6.7.4.1.7.6.3</mark></p></td>
</tr>
<tr class="even">
<td><em>Vehicles</em></td>
<td><em><strong><mark>Vehicles</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>VEHICLEs impactés par une SITUATION. Cf lignes ci-dessous.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>AffectedVehicle</mark></em></strong></td>
<td>1:*</td>
<td><em>+Structure</em></td>
<td>Annotation pour les VEHICLE impactés.</td>
</tr>
</tbody>
</table>

**Exemples d'utilisation de la structure 'Affect'**

*Association avec un ou plusieurs zones d'embarquement*
```xml
<siri:Affects>
  <siri:StopPoints>
    <siri:AffectedStopPoint>
      <siri:StopPointRef>FR:78197:Quay:3534:LOC</siri:StopPointRef>
    </siri:AffectedStopPoint>
    <siri:AffectedStopPoint>
      <siri:StopPointRef>FR:78197:Quay:3535:LOC</siri:StopPointRef>
    </siri:AffectedStopPoint>
  </siri:StopPoints>
</siri:Affects>
```

*Association avec un ou plusieurs lieux d'arrêts*
```xml
<siri:Affects>
  <siri:StopPlaces>
    <siri:AffectedStopPlace>
      <siri:StopPlaceRef>FR:78197:StopPlace:3534<:LOC/siri:StopPlaceRef>
    </siri:AffectedStopPlace>
    <siri:AffectedStopPlace>
      <siri:StopPlaceRef>FR:78197:StopPlace:3535:LOC</siri:StopPlaceRef>
    </siri:AffectedStopPlace>
  </siri:StopPoints>
</siri:Affects>
```

*Association avec une zone d'embarquement mais seulement pour une/des ligne(s) donnée(s)*
```xml
<siri:Affects>
  <siri:StopPoints>
    <siri:AffectedStopPoint>
      <siri:StopPointRef>FR:78197:Quay:3534:LOC</siri:StopPointRef>

      <siri:Lines>
        <siri:AffectedLine>
          <siri:LineRef>FR:78197:Line:00673:LOC</siri:LineRef>
        </siri:AffectedLine>
      </siri:Lines>
    </siri:AffectedStopPoint>
  </siri:StopPoints>
</siri:Affects>
```

*Association avec une ou plusieurs lignes*
```xml
</siri:AffectedNetwork>
  <siri:AffectedLine>
    <siri:LineRef>FR:78197:Line:00673:LOC</siri:LineRef>
  </siri:AffectedLine>
  <siri:AffectedLine>
    <siri:LineRef>FR:78197:Line:89121:LOC</siri:LineRef>
  </siri:AffectedLine>
</siri:AffectedNetwork>
```

<h7>Description de la structure AffectedNetwork</h7>

<table>
<colgroup>
<col style="width: 32%" />
<col style="width: 14%" />
<col style="width: 52%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>AffectedNetwork</strong></em></td>
<td><em>+Structure</em></td>
<td><p>Périmètre de la perturbation et ses conséquences sur le
réseau</p>
<p><mark>Identification du/des réseaux sur lesquels publier
l’action</mark>.</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 22%" />
<col style="width: 5%" />
<col style="width: 11%" />
<col style="width: 52%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>Operators</em></td>
<td><em><strong>AffectedOperator</strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td>Annotation à l’ Operator de services impacté par SITUATION.</td>
</tr>
<tr class="even">
<td><em>Network</em></td>
<td><em><strong><mark>NetworkRef</mark></strong></em></td>
<td>0:1</td>
<td><p><em>→OperatorCode</em></p>
<p><em>(xsd:NMToken)</em></p></td>
<td><p>RÉSEAU de la LIGNE concernée. S'il est absent, peut être extrait
du contexte</p>
<p><mark>Identifiant du réseau (au sens transmodel)</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>NetworkName</strong></em></td>
<td>0:*</td>
<td><em>nlString</em></td>
<td>Nom du reseau (NETWORK).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>RoutesAffected</strong></em></td>
<td>0:*</td>
<td><em>nlString</em></td>
<td>Description textuelle de l'ensemble des ROUTE affectées.</td>
</tr>
<tr class="odd">
<td><em>Mode</em></td>
<td><em>AffectedModeGroup</em></td>
<td>0:1</td>
<td><em>→Group</em></td>
<td>Identification des modes impactés</td>
</tr>
<tr class="even">
<td><em>Lines</em></td>
<td><strong>➞</strong> <em>choix</em></td>
<td>-1:1</td>
<td></td>
<td>Périmètre de la LINE</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>a) AllLines</mark></strong></em></td>
<td>0:1</td>
<td><em>emptyType</em></td>
<td>Toutes les LINEs du NETWORK sont impactées.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>b) SelectedRoutes</mark></strong></em></td>
<td>0:1</td>
<td><em>emptyType</em></td>
<td><p>Sélection des ROUTEs affectées, les informations de niveau LIGNE
ne sont pas disponibles.</p>
<p>Cf l'élément RoutesAffected pour la description textuelle.</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>c) AffectedLine</mark></strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td><mark>Lignes du réseau impactées (cf 6.7.4.1.7.6.4)</mark>.</td>
</tr>
</tbody>
</table>

<h7>Description de la structure AffectedStopPoint</h7>

| ***AffectedStopPoint*** | *+Structure* | Anotation au point d’arrêt topologique impacté par la SITUATION. |
|-------------------------|--------------|---------------------------------------|

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 18%" />
<col style="width: 5%" />
<col style="width: 14%" />
<col style="width: 52%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>Stop</em></td>
<td><em><strong><mark>StopPointRef</mark></strong></em></td>
<td>0:1</td>
<td><p><em>→StopPointCode</em></p>
<p><em>(xsd:NMTOKEN)</em></p></td>
<td><p><mark>Points d’arrêt concernés par la publication</mark>.</p>
<p>Identifiant de SCHEDULED STOP POINT (Point d’arrêt planifié).</p>
<p><mark>Identifiant de Point d’arrêt</mark>.</p></td>
</tr>
<tr class="even">
<td><em>Modes</em></td>
<td><em><strong><mark>AffectedModes</mark></strong></em></td>
<td>0:1</td>
<td></td>
<td>MODE impactés.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞</strong> <em>choix</em></td>
<td>-1:1</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>a) AllModes</mark></strong></em></td>
<td>0:1</td>
<td><em>emptyType</em></td>
<td>Tous les modes du SCHEDULED STOP POINT (Point d’arrêt planifié) sont
impactés.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>b) Mode</mark></strong></em></td>
<td>0:*</td>
<td><em>→AffectedModeGroup</em></td>
<td>Modes impactés par la SITUATION.</td>
</tr>
<tr class="even">
<td><em>Zone</em></td>
<td><em><strong><mark>PlaceRef</mark></strong></em></td>
<td>0:1</td>
<td><p><em>→ZoneRefStructure</em></p>
<p><em>(xsd:NMTOKEN)</em></p></td>
<td>Identifiant du Lieu où se situe le SCHEDULED STOP STOP (Point
d’arrêt planifié)</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>PlaceName</mark></strong></em></td>
<td>0:*</td>
<td><em>nlString</em></td>
<td>Nom du lieu où se situe le SCHEDULED STOP STOP (Point d’arrêt
planifié).</td>
</tr>
<tr class="even">
<td> </td>
<td><em><strong><mark>AccessibilityAssessment</mark></strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>ACCESSIBILITY ACCESSMENT pour le SCHEDULED STOP POINT (Point d’arrêt
planifié).</td>
</tr>
<tr class="odd">
<td> </td>
<td><em><strong><mark>StopCondition</mark></strong></em></td>
<td>0:*</td>
<td><em>RoutePointTypeEnumeration</em></td>
<td><p>Etat du SCHEDULED STOP POINT (Point d’arrêt planifié).</p>
<p>Plusieurs condtions peuvent être valident en même temps.</p></td>
</tr>
<tr class="even">
<td> </td>
<td><em><strong><mark>ConnectionLinks</mark></strong></em></td>
<td>0:1</td>
<td><em>many</em></td>
<td>CONNECTION links du SCHEDULED STOP POINT (Point d’arrêt planifié)
impactés par la SITUATION.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>AffectedConnectionLink</mark></em></strong></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td>Annotation au CONNECTION link impactée par la SITUATION.</td>
</tr>
</tbody>
</table>

<h7>Description de la structure AffectedVehicleJourney</h7>

<table>
<colgroup>
<col style="width: 32%" />
<col style="width: 17%" />
<col style="width: 49%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>AffectedVehicleJourney</strong></em></td>
<td><em>+Structure</em></td>
<td><p>Annotation à la course référencée impactée par la SITUATION.</p>
<p><mark>Courses cibles de l’action de publication.</mark></p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 22%" />
<col style="width: 5%" />
<col style="width: 19%" />
<col style="width: 43%" />
</colgroup>
<tbody>
<tr class="odd">
<td></td>
<td><em>choix</em></td>
<td>-1:1</td>
<td></td>
<td>Identifiant d’une course impactée</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>b) VehicleJourneyRef</mark></strong></em></td>
<td>1:*</td>
<td><em>→VehicleJourneyCode<br />
(xsd:NMTOKEN)</em></td>
<td><mark>Identifiant de course (au sens Transmodel)</mark></td>
</tr>
</tbody>
</table>

<h7>Description de la structure “AffectedLine”</h7>

| ***AffectedLine*** | *+Structure* | Annotation à la LINE impactée par la SITUATION. |
|--------------------|--------------|---------------------------------------|

<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 21%" />
<col style="width: 7%" />
<col style="width: 15%" />
<col style="width: 46%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>Line</em></td>
<td><em><strong><mark>LineRef</mark></strong></em></td>
<td>1:1</td>
<td><p><em>→LineCode</em></p>
<p><em>(xsd:NMTOKEN)</em></p></td>
<td>Identifiant de ligne (LINE).</td>
</tr>
<tr class="even">
<td><em>Destination</em></td>
<td><em><strong><mark>Destinations</mark></strong></em></td>
<td>0:*</td>
<td></td>
<td>DESTINATIONs impactée.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>AffectedStopPoint</mark></em></strong></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Point d’arrêt impacté par SITUATION.</td>
</tr>
<tr class="even">
<td><em>Direction</em></td>
<td><em><strong><mark>Direction</mark></strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td>DIRECTIONs impactées.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em><mark>DirectionRef</mark></em></strong></td>
<td>0:1</td>
<td><p><em>→DirectionCode</em></p>
<p><em>(xsd:NMTOKEN)</em></p></td>
<td>Identifiant de DIRECTION.</td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em><mark>DirectionName</mark></em></strong></td>
<td>0:*</td>
<td><em>nlString</em></td>
<td>Nom de DIRECTION.</td>
</tr>
</tbody>
</table>

<h7>Description de la structure « AffectedOperator”</h7>

<table>
<colgroup>
<col style="width: 32%" />
<col style="width: 14%" />
<col style="width: 52%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>AffectedOperator</strong></em></td>
<td><em>+Structure</em></td>
<td><p>Périmètre de la perturbation et ses conséquences sur le
réseau</p>
<p><mark>Identification du/des opérateurs sur lesquels publier
l’action</mark>.</p></td>
</tr>
</tbody>
</table>

| *Operator* | ***<span class="mark">OperatorRef</span>*** | 0:1 | *→OperatorCode* | <span class="mark">Identifiant de l’operateur (au sens transmodel)</span>. |
|------------|---------------------------------------------|-----|-----------------|---------------|

##### Description de la structure ParameterisedAction

| ***ParameterisedAction*** | *+Structure* |    |
|---------------------------|--------------|----|

|                         |                                                                           |      |               |              |                                                                                    |
|-------------------------|---------------------------------------------------------------------------|------|---------------|--------------|------------------------------------------------------------------------------------|
| *SimpleActionStructure* | ***<span class="mark">ActionStatus</span>***                              | 0:1  | *enum*       | Status de l’Action. cf 6.7.4.1.7.7.1.                                              |
|                         | ***<span class="mark">Description</span>***                               | 0:1  | *nlString*   | Description de l’action.                                                           |
|                         | ***<span class="mark">ActionData</span>***                                | 0:\* | *+Structure* | Information associée à l’action, cf lignes ci-dessous.                             |
|                         | *➞ <span class="mark">Name</span>*                                    | 0:1  | *xsd:NMTOKEN* | Nom de l’action.                                                                   |
|                         | *➞ <span class="mark">Type</span>*                                    | 1:1  | *xsd:NMTOKEN* | Type de données de l’action.                                                                   |
|                         | *➞ <span class="mark">Value</span>*                                    | 0:\*  | *any* | Valeur pour l’action.                                                                   |
|                         | *➞<span class="mark">Prompt</span>*                                   | 0:\* | *nlString*    | <span class="mark">Libéllé du message associé au publishingAction.</span>          |
|                         | **➞*<span class="mark">PublishAtScope</span>*** | 0:1  | *+Structure*  | <span class="mark">Zone de diffusion du message ‘Prompt’.</span>                   |
|                         | ⇉ *<span class="mark">ScopeType</span>*                               | 1:1  | *enum*        | <span class="mark">Type de l’action (cf 6.7.4.1.5).</span>                         |
|                         | ⇉ *<span class="mark">Affects</span>*                                 | 1:1  | *+Structure*  | <span class="mark">Zone de diffusion du message ‘*prompt’*, cf 6.7.4.1.7.6.</span> |
|                         | *PublicationWindow*                                    | 0:\*  | *→ClosedTimestampRangeStructure* | Définit un certain nombre de fenêtres temporelles de publication. Lorsqu'il n'est pas envoyé, les fenêtres temporelles de publication de niveau supérieur sont valides. Peut être remplacé par un niveau inférieur.                                                                   |
|                         | *➞StartTime*                                    | 1:1  | *xsd:dateTime* | Le timestamp du début de publication (inclusif)                                                                   |
|                         | *➞EndTime*                                    | 1:1  | *xsd:dateTime* | Le timestamp de la fin de publication (inclusif)                                                                   |

<h7>Description de l’enum ‘ActionStatus’</h7>

Les valeurs retenues par le profil SIRI France sont les suivantes :

| **Value**                             | **Description**             |
|---------------------------------------|-----------------------------|
| *open*      | Action ouverte non publiée. |
| *published* | Action publiée.             |
| *closed*    | Action close.               |