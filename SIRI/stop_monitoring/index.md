# Stop Monitoring

<div class="no_h">

| SM005 | <span class="mark">La notion de «niveau de détail » (Detail Level) proposée pour ce service par SIRI n'est pas retenue pour le profil SIRI France.</span> |
|-------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|

</div>

## Matrice de capacité

<div class="no_h">

| SM010 | <span class="mark">Cette matrice n'est pas échangée dans le cadre du profil France :</span> |
|-------|---------------------------------------------------------------------------------------------|

</div>

<span class="mark">Cette,matrice est présentée ici pour indiquer les
principales fonctions retenues pour le service (les explications ne sont
pas traduites dans ce tableau, mais on retrouve les traductions dans les
tableaux qui suivent).</span>

|                      |                                                        |                               |
|----------------------|--------------------------------------------------------|-------------------------------|
| ***TopicFiltering*** |                                                        |                               |
|                      | ***<span class="mark">DefaultPreview­Interval</span>*** | <span class="mark">Oui</span> |
|                      | ***<span class="mark">FilterByMonitoring­Ref</span>***  | <span class="mark">Oui</span> |
|                      | ***<span class="mark">FilterByLineRef</span>***        | <span class="mark">Oui</span> |
|                      | ***<span class="mark">FilterByDestination</span>***    | <span class="mark">Oui</span> |

|                          |                                                             |                               |
|--------------------------|-------------------------------------------------------------|-------------------------------|
| ***RequestPolicy***      |                                                             |                               |
|                          | ***<span class="mark">GmlCoordinateFormat</span>***         | <span class="mark">Oui</span> |
|                          | ***<span class="mark">UseReferences</span>***               | <span class="mark">Oui</span> |
|                          | ***<span class="mark">UseNames</span>***                    | <span class="mark">Oui</span> |
|                          | ***<span class="mark">HasMinimum­StopVisits­PerLine</span>*** | <span class="mark">Oui</span> |
|                          | ***<span class="mark">HasNumberOf­OnwardsCalls</span>***     | <span class="mark">Oui</span> |
| ***SubscriptionPolicy*** | ***<span class="mark">HasIncremental­Updates</span>***       | <span class="mark">Oui</span> |
|                          | ***<span class="mark">HasChangeSensitivity</span>***        | <span class="mark">Oui</span> |

## Requête d'information temps réel au point d'arrêt

### Granularité des points d’arrêt

*<u>Note importante</u>* : Il est possible d’effectuer une requête sur
un ensemble de points d’arrêt. On constatera, ci-dessous, que le champ
« MonitoringRef », qui caractérise le point d’arrêt, a une cardinalité
1:1, cela vient du fait que c’est l’ensemble du bloc
« StopMonitoringRequest » qui doit être répété au sein de la structure
« ServiceRequest ». Cela se justifie par le fait que, dans un certain
nombre de cas, la désignation du simple « MonitoringRef » peut s’avérer
insuffisante (s‘il s’agit d’un ‘Lieu d’arrêt (multimodal), on pourra,
par exemple, être amené à préciser la ligne et la destination en plus du
« MonitoringRef »…).

Note concernant la granularité des objets interrogés :

<span class="mark">Le « MonitoringRef » peut aussi bien référencer
:</span>

- <span class="mark">Un lieu d’arrêt multimodal,</span>

- <span class="mark">Un pôle monomodal,</span>

- <span class="mark">Un lieu d’arrêt monomodal,</span>

- <span class="mark">une Zone d'Embarquement.</span>

| SM015 | <span class="mark">Toutefois il n'y a pas d'obligation pour un serveur de supporter tous ces niveaux <span class="m_hub">(sauf pour les concentrateurs pour lesquels le Lieu d’arrêt (multimodal/monomodal est obligatoire)</span>: il conviendra donc de s'assurer que le serveur sollicité reconnait bien le niveau requis</span> |
|-------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

### Statuts de départ & Arrivée

Note concernant les heures de passage :

<span class="mark">SIRI propose plusieurs niveaux d'information sur les
heures de passage:</span>

- <span class="mark">*Aimed(Departure/Arrival)Time* : Heure d'arrivée ou
  de départ théorique. Il s'agit là de l'heure planifiée (figurant dans
  les fichiers horaires). Il peut aussi s'agir de l'horaire replanifié
  du matin s’il est disponible (horaire commandé).</span>

- <span class="mark">*Actual(Departure/Arrival)Time* : Heure d'arrivée
  ou de départ effectivement mesurée (et donc disponible uniquement
  après le départ ou l’arrivée du véhicule).</span>

- <span class="mark">*Expected(Departure/Arrival)Time* : Heure d'arrivée
  ou de départ calculée par le SAE sur la base de la progression du
  véhicule et du commandé (ou modifié en cours d'exploitation).</span>

<div class="no_h">

| SM020 | <span class="mark">Il n'est pas obligatoire de diffuser avant le départ du véhicule l'horaire théorique modifié du jour même ou modifié en cours d'exploitation suite à une régulation. Cette information peut par contre être renseignée dans l' «Expected(Departure/Arrival)Time», le champ étant par la suite mis à jour en fonction de l'avancement du véhicule.</span>                                                                                                                                                                                                                                                            |
|-------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SM025 | <span class="mark">En mode requête classique, les heures de passage à l'arrêt ne sont fournies que tant que le véhicule est en amont de l’arrêt ou à l’arrêt ; dès lors qu’il a quitté l’arrêt, aucune information concernant ce véhicule à cet arrêt n'est plus fournie (dans la limite ci-dessous).</span>                                                                                                                                                                                                                                                                                                                           |
| SM030 | <span class="mark">En mode abonnement, une notification est envoyée lorsque le véhicule a quitté l’arrêt, en utilisant la structure « MonitoredStopVisitCancellation ». Ceci permet de signaler aux diffuseurs que le prochain passage en question doit être retiré des medias de diffusion (on utilisera donc pas le champ "ActualDepartureTime" à cet effet). En complément, une notification est aussi réalisée lors de l'arrivée au dernier arrêt (En effet, il n'y aura pas de notification de départ dans ce cas: on notifiera alors un « MonitoredStopVisitCancellation » au moment de l'arrivée du véhicule à l'arrêt).</span> |
| SM040 | <span class="mark">En situation perturbée il peut arriver qu'une information «Expected(Departure/Arrival)Time» soit antérieure à l’heure courante. Toutefois il est précisé qu'en tout état de cause, un temps d’attente inférieur ou égal à 0, induit par une telle information, doit être diffusé comme un temps d’attente égal à 0 (et probablement accompagné d'une indication de retard).</span>                                                                                                                                                                                                                                  |

</div>

<span class="mark">SIRI propose des statuts de départ et d'arrivée pour
qualifier l'horaire calculé par rapport à l'horaire planifié. Le tableau
ci-dessous précise l'usage des différentes valeurs de statuts.</span>


| ***<span class="mark">Statuts</span>***    | ***<span class="mark">ArrivalStatus</span>*** | ***<span class="mark">DepartureStatus</span>*** |
| -------- | ------- | ------ |
| *<span class="mark">onTime</span>*      | <span class="mark">A l’heure ; la notion peut être précisée à la discrétion du producteur selon un seuil à préciser dans les spécifications d’interface à titre informatif.</span> | <span class="mark">A l’heure ; la notion peut être précisée à la discrétion du producteur selon un seuil à préciser dans les spécifications d’interface à titre informatif.</span>                                   |
| *<span class="mark">Early</span>*       | <span class="mark">En avance par rapport à l’horaire théorique ; la notion peut être précisée à la discrétion du producteur selon un seuil à préciser dans les spécifications d’interface à titre informatif.</span> | <span class="mark">En avance par rapport à l’horaire théorique ; la notion peut être précisée à la discrétion du producteur selon un seuil à préciser dans les spécifications d’interface à titre informatif.</span> |
| *<span class="mark">Delayed</span>*     | <span class="mark">En retard par rapport à l’horaire théorique ; la notion peut être précisée à la discrétion du producteur selon un seuil à préciser dans les spécifications d’interface à titre informatif.</span> | <span class="mark">En retard par rapport à l’horaire théorique ; la notion peut être précisée à la discrétion du producteur selon un seuil à préciser dans les spécifications d’interface à titre informatif.</span> |
| *<span class="mark">Cancelled</span>*   | <span class="mark">Passage annulé</span> | <span class="mark">Passage annulé (note: ce passage annulé reste comptabilisé dans le nombre de passages utilisé dans les filtres de requêtes).</span>                                                               |
| *<span class="mark">noReport</span>*    | <span class="mark">Pas d’information « ExpectedArrivalTime » disponible (par contre le « AimededArrivalTime » peut être fourni)</span>        | <span class="mark">Pas d’information disponible</span> |   

### Derniers arrêts de course

Note concernant les derniers arrêts de course:

<span class="mark">Il existe plusieurs façons d'identifier le dernier
arrêt d'une course :</span>

- <span class="mark">La plus fiable consiste à faire la distinction des
  terminus par constat d'égalité dans le VehicleJourneyInfoGroup entre
  l'arrêt courant et l'arrêt de destination de la course.</span>

- <span class="mark">Toutefois, cela peut aussi être fait en constatant
  que l'on a un ArrivalTime mais pas de DepartureTime</span>

- <span class="mark">ou encore, quand cela est possible, en demandant
  des informations sur les arrêts suivants (onwardCall, en demandant au
  moins un arrêt) et en constatant qu'il n'y en a pas.</span>

Note concernant les cas ou il n'y a pas ou plus d'information:

<div class="no_h">

| SM045 | <span class="mark">S'il n'y a de réponse à une requête « Stop monitoring » car elle intervient après le dernier passage de la journée, le producteur doit dans la mesure du possible fournir une information via le service « General message ». Il est donc recommandé que le client, s'il n'obtient pas de réponse au « Stop monitoring », fasse dans la foulée une requête au « General message ».</span> |
|-------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SM050 | <span class="mark">Dans le cas des déviations : pour les arrêts non desservis, il conviendra aussi de fournir une information via le service « Situation Exchange » (SX) (la réponse à « Stop monitoring n'est toutefois pas forcément vide si la déviation est temporaire ») ou le service « General Message » si le SX n’est pas implémenté.</span>                                                        |

</div>

Note concernant les annulations de passage :

<span class="mark">Concernant les informations permettant d'indiquer
l'annulation d'un passage il est précisé que:</span>

<table class="no_h">
<colgroup>
<col style="width: 9%" />
<col style="width: 90%" />
</colgroup>
<thead>
<tr class="header">
<th>SM055</th>
<th><p>Mode requête</p>
<ul>
<li><p>La réponse positionne à « Cancelled » le champ « ArrivalStatus »
et/ou « DepartureStatus » dans « MonitoredCall » jusqu’à l’heure
d’arrivée théorique</p></li>
<li><p>Puis aucune information n'est plus fournie pour cette
course.</p></li>
</ul></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>SM060</td>
<td><p><mark>Mode abonnement</mark></p>
<ul>
<li><p><mark>Une (unique) notification est faite en positionnant à
« Cancelled » le champ « ArrivalStatus » et/ou « DepartureStatus » dans
« MonitoredCall ».</mark></p></li>
</ul></td>
</tr>
</tbody>
</table>

| ***<span class="mark">StopMonitoringRequest</span>*** | *+Structure* | Requête pour obtenir des informations temps réel sur les heures d'arrivée et de départ à un point d'arrêt. |
|------------------------------------------------------------|--------------|---------------------------------------|

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Attributes</em></td>
<td><em><strong><mark>Version</mark></strong></em></td>
<td>1:1</td>
<td><em>Version­String</em></td>
<td>Version du service “Stop Monitoring”, , intégrant le numéro de
version de profil par exemple. ‘2.1:FR-1.0’.</td>
</tr>
<tr class="even">
<td><em>Endpoint Properties</em></td>
<td><em><strong>Request­Timestamp</strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTime</em></td>
<td>Date d'émission de la requête.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Message­Identifier</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>Message­Qualifier</em></td>
<td>Numéro d'identification du message.</td>
</tr>
<tr class="even">
<td><em>Topic</em></td>
<td><em><strong><mark>Preview­Interval</mark></strong></em></td>
<td>0:1</td>
<td><em>Positive­Duration­Type</em></td>
<td><mark>Si ce paramètre est présent, il indique que l'on souhaite
recevoir des informations sur toute arrivée et tout départ intervenant
dans la durée indiquée (comptée à partir de l'heure indiquée par le
paramètre suivant: <em><strong>StartTime</strong></em> -. si le
paramètre <em><strong>StartTime</strong></em> n'est pas présent, l'heure
courante sera utilisée).</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong class="m_hub">StartTime</strong></em></td>
<td>0:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure à partir de laquelle doit être compté le
<em><strong>Preview­Interval.</strong></em></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Monitoring­Ref</mark></strong></em></td>
<td>1:1</td>
<td><em>Monitoring­Code</em></td>
<td><p>Identifiant du point d'arrêt concerné par la requête.</p>
<p><mark>Il convient d'utiliser ici un identifiant d'objets (arrêt) de
référence (Zone d'Embarquement, Lieu d’arrêt multi ou mono modal
ou Groupe de Lieux), et non d'objet particulier.</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>LineRef</mark></strong></em></td>
<td><p>0:1</p>
<p><mark class="m_hub">0:0</mark></p></td>
<td><em>LineCode</em></td>
<td><p>Filtre permettant de n'obtenir que les départs et arrivées pour
une ligne donnée (dont on fournit l'identifiant).</p>
<p><mark class="m_hub">Filtre non utilisé entre le relai et ses concentrateurs
alimentants (le relai s'informe sur toutes les lignes sans
distinction).</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Destination­Ref</mark></strong></em></td>
<td><p>0:1</p>
<p><mark class="m_hub">0:0</mark></p></td>
<td><em>StopPoint­Code</em></td>
<td><p>Filtre permettant de n'obtenir que les départs et arrivées ayant
une destination donnée (dont on fournit l'identifiant de point
d'arrêt).</p>
<p><mark class="m_hub">Filtre non utilisé entre le relai et ses concentrateurs
alimentant (le relai s'informe sur toutes les directions sans
distinction).</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>OperatorRef</mark></strong></em></td>
<td><p>0:1</p>
<p><mark class="m_hub">0:0</mark></p></td>
<td><em>Operator­Code</em></td>
<td><p>Filtre permettant de n'obtenir que les départs et arrivées pour
un exploitant donné (dont on fournit l'identifiant).</p>
<p>Filtre particulièrement utile pour les pôles d'échange.</p>
<p><mark class="m_hub">Filtre non utilisé entre le relai et ses concentrateurs
alimentants (le concentrateur).</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>StopVisit­Types</mark></strong></em></td>
<td><p>0:1</p>
<p><mark class="m_hub">0:0</mark></p></td>
<td><em>all | departures | arrivals</em></td>
<td><p>Indique si l'on souhaite avoir les départs, les arrivées ou les
deux.</p>
<p><mark>Seule la valeur «<em> <strong>departures</strong> </em>» est
obligatoire (pour tous les arrêts sauf, naturellement, le dernier de la
mission) pour le profil FR, les autres sont optionnelles (à préciser
pour chaque implémentation).</mark></p>
<p><mark>Si le champ n’est pas renseigné, la valeur par défaut est
« <em><strong>all</strong></em> ».</mark></p>
<p><mark>Quelques règles de gestion sont précisées :</mark></p>
<ul>
<li>
<p><mark>dans le cas du <strong>StopVisitTypes</strong> =
<em><strong>all</strong></em> ou <em><strong>departures</strong></em>,
si l’heure de départ n'est pas connue (pour les SAEIV bus notament)
alors l'heure de départ sera renseignée égale à l'heure d’arrivée et les
2 champs sont renseignés.</mark></p>
</li>
<li>
<p><mark>Inversement, dans le cas du <strong>StopVisitTypes</strong> =
<em><strong>all</strong></em> ou <em><strong>arrivals</strong></em>, si
l’heure d’arrivée n'est pas connue alors l'heure d’arrivée prend la
valeur de l'heure de départ et les 2 champs sont renseignés.</mark></p>
</li>
</ul>
<p><mark>Il faut noter que, pour la gestion des correspondances, l’heure
d’arrivée sera particulièrement utile …</mark></p>
<p><mark>Ce champ est facultatif (sauf dans le cas des échanges avec les
concentrateurs: <em>voir ci-dessous</em>), toutefois l'XSD lui définit
une valeur par défaut qui est "<em>all</em>". S'il n'est pas présent il
faut donc le gérer comme s'il était positionné à
"<em>all</em>".</mark></p>
<p><mark class="m_hub">Dans le cas des échanges avec les concentrateurs, ce filtre ne
sera jamais présent et c'est donc avec la valeur par défaut
<em><strong>all</strong></em> qu'il faudra
l'interpréter.</mark></p></td>
</tr>
<tr class="odd">
<td><em>Request Policy</em></td>
<td><em><strong><mark>Maximum­StopVisits</mark></strong></em></td>
<td><p>0:1</p>
<p><mark class="m_hub">0:0</mark></p></td>
<td><em>xsd:nonNegativeInteger</em></td>
<td><p>Nombre maximal d'informations de départ ou d'arrivée que l'on
souhaite recevoir sur l’arrêt requêté. Si aucune valeur n’est fournie,
toutes les informations disponibles seront remontées.</p>
<p>De plus « 0 » est une valeur interdite pour ce champ (erreur).</p>
<p><mark class="m_hub">Filtre non utilisé entre le relai et ses concentrateurs
alimentants : pas de limitation du nombre d'informations
remontées.</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Choix</mark></strong></em></td>
<td>-1:1</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>a)
Minimum­StopVisits­PerLine</mark></strong></em></td>
<td><p>0:1</p>
<p><mark class="m_hub">0:0</mark></p></td>
<td><em>xsd:nonNegativeInteger</em></td>
<td><p>Ce paramètre permet de demander un nombre minimum de réponses par
ligne passant à l'arrêt. Cela permet d'éviter que pour un arrêt où
passent 2 lignes et pour lesquels on a demandé les quatre prochains
passages, on ait bien quatre indications mais sur une seule des deux
lignes (les passages sur la seconde ligne intervenant après).</p>
<p>Dans ce cas, si ce paramètre est fixé à 2 on obtiendra les deux
prochains passages sur chacune des lignes.</p>
<p>Ces passages doivent toutefois rester dans le
<em><strong>Preview­Interval</strong></em></p>
<p><mark>Il est recommandé de ne pas utiliser simultanément
<em><strong>Maximum­StopVisits</strong></em> et
<em><strong>Minimum­StopVisits­PerLine</strong></em> : si toutefois cela
arrivait, le <em><strong>Maximum­StopVisits</strong></em> serait dominé
par le <em><strong>Minimum­StopVisits­PerLine</strong></em> et la liste
des informations disponibles pourrait être plus importante que stipulé
par <em><strong>Maximum­StopVisits</strong></em>.</mark></p>
<p><mark class="m_hub">Filtre non utilisé entre le relai et ses concentrateurs
alimentant</mark>s</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>b)
MinimumStop­Visits­PerLine­Via</mark></strong></em></td>
<td><p><mark>0:1</mark></p>
<p><mark class="m_hub">0:0</mark></p></td>
<td><em><mark>xsd:nonNegative­Integer</mark></em></td>
<td><p>Ce paramètre permet de demander un nombre minimum de réponses (de
passage) par couple Ligne+Via (et donc pour chaque itinéraire
identifiable). <mark>Ce paramètre est très similaire à
MinimumStopVisitsPerLine mais propose une granularité plus fine (au
niveau itinéraire). La notion d'itinéraire n'étant pas toujours
explicitement présente dans les systèmes, on pourra interpréter ce
paramètre comme une demande de nombre minimum de réponses par itinéraire
possible (et par ligne).</mark></p>
<p><mark><u>Note</u>: ce filtre étant à comprendre comme "nombre de
passage pour tous les VIA possibles", les VIA ne sont naturellement pas
à préciser.</mark></p>
<p><mark class="m_hub">Filtre non utilisé entre le relai et ses concentrateurs
alimentants</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Maximum­Number­Of­Calls</mark></strong></em></td>
<td><p>0:1</p>
<p><mark class="m_hub">0:0</mark></p></td>
<td><em>+Structure</em></td>
<td><p>Structure permettant de préciser combien d’arrêts suivants ou
précédents on souhaite obtenir au maximum (sous réserve de leur
disponibilité). Si cette structure facultative n'est pas présente, aucun
arrêt suivant ou précédent ne sera retourné.</p>
<p><mark class="m_hub">Filtre non utilisé entre le relai et ses concentrateurs
alimentants : aucune information de type OnwardCall n'est remontée par
les concentrateurs.</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td>➞ <em><strong><mark>Onwards</mark></strong></em></td>
<td><p>0:1</p>
<p><mark class="m_hub">0:0</mark></p></td>
<td><em>xsd:nonNegativeInteger</em></td>
<td><p>Nombre maximal d'arrêts suivants souhaités (pour une course
donnée).</p>
<p><mark>Si le paramètre est présent et vaut 0, tous les arrêts seront
retournés.</mark></p>
<p>S’il n’est pas fourni et que la balise
<em><strong>&lt;MaximumNumberOfCalls&gt;</strong></em> est présente,
tous les arrêts seront remontés.</p>
<p>S'il n'y a pas de balise
<em><strong>&lt;MaximumNumberOfCalls&gt;</strong></em> aucune
information relative aux OnwardCalls n'est remontée.</p>
<p><mark>Précisions : ces informations ne sont pas comptabilisées pour
le traitement des paramètres <em><strong>Maximum­StopVisits</strong></em>
et <em><strong>Minimum­StopVisits­PerLine qui ne concernent que l'arrêt
requêté.</strong></em></mark></p>
<p><mark class="m_hub">Filtre non utilisé entre le relai et ses concentrateurs
alimentants: pas de limitation du nombre d'informations
remontées.</mark></p></td>
</tr>
<tr class="odd">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td><em>0:1</em></td>
<td><em>+Structure</em></td>
<td><em>Emplacement disponible pour extension utilisateur</em> (cf
5.4.2.2).</td>
</tr>
</tbody>
</table>

## Requête multiple d'information temps réel au point d'arrêt en utilisant SOAP

<div class="no_h">

| SM065 | <span class="mark">Il existe plusieurs façons de réaliser des requêtes d'information temps réel pour plusieurs points d'arrêt. Toutefois seule la solution ***GetSiri*** (voir ci-dessous) est recommandée par le profil FR, les autres solutions ne pouvant être maintenues que pour compatibilité ascendante.</span> |
|-------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

</div>

Le service SOAP ***GetSiri*** *(introduit par SIRI 2)* est celui qui
doit être utilisé pour les requêtes multiples d'information temps réel
au point d'arrêt. Ce point d'accès fonctionnel est générique et permet
de solliciter n'importe quel service SIRI avec une cardinalité de
requête illimitée.

## Abonnement aux informations temps réel au point d'arrêt

| ***StopMonitoringSubscription*** | *+Structure* | Requête d'abonnement pour obtenir des informations temps réel sur les heures d'arrivée et de départ à un point d'arrêt |
|------------------------------------------------------------|--------------|---------------------------------------|

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Identity</em></td>
<td><em><strong><mark>Subscriber­Ref</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>Participant­Code</em></td>
<td>Identification du système demandeur (voir SIRI Part 2 Common
<em><strong>SubscriptionRequest</strong></em> parameters.).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Subscription­Identifier</strong></em></td>
<td>1:1</td>
<td><em>Subscription­Qualifier</em></td>
<td>Identifiant de l'abonnement pour le système demandeur.</td>
</tr>
<tr class="odd">
<td><em>Lease</em></td>
<td><em><strong><mark>Initial­Termination­Time</mark></strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTIme</em></td>
<td><mark>Date et heure de fin de l'abonnement : un abonnement a
forcément une date et heure de fin (les partenaires pourront décider de
limiter la durée maximale d’un abonnement).</mark></td>
</tr>
<tr class="even">
<td><em>Request</em></td>
<td><em><strong>Stop­Monitoring­Request</strong></em></td>
<td>1:1</td>
<td><em>+Structure</em></td>
<td>voir StopMonitoringRequest (ci-dessus).</td>
</tr>
<tr class="odd">
<td><em>Policy</em></td>
<td><em><strong><mark>Incremental­Updates</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p><mark>Indique s’il faut notifier uniquement les changements
d'information ou s’il faut systématiquement renvoyer toutes les
informations si l'une d'elles change.</mark></p>
<p><mark>Valeur par défaut : « true » (mise à jour
incrémentale)</mark>.</p>
<p><mark class="m_hub">Dans le cadre des échanges avec un concentrateur seul le mode
incrémental est supporté.</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Change­Before­Updates</mark></strong></em></td>
<td>0:1</td>
<td><em>Positive­DurationType</em></td>
<td><p><mark>Permet d'indiquer un écart de temps en dessous duquel on ne
souhaite pas être notifié (si l'on demande un seuil de 5mn et qu'un
horaire de départ ou d'arrivée change de 2mn, on ne sera pas notifié,
évitant ainsi des flux d'information inutiles).</mark></p>
<p><mark>Si ce champ n'est pas présent, une valeur de <strong>5
minutes</strong> est prise par défaut.</mark></p>
<p><mark class="m_hub">Dans le cadre des échanges avec un concentrateur la valeur par
défaut est de <strong>1 minute</strong>.</mark></p>
<p><mark>C’est une valeur « par défaut », qui est volontairement haute
pour ne pas surcharger les échanges : dans le cas nominal elle devra
être précisée avec une valeur plus faible (mais tous les systèmes ne
fonctionnent pas à la minute, surtout côté client).</mark></p>
<p><mark>Ce champ est facultatif car son implémentation peut s'avérer
délicate pour certains systèmes : s'il n'est pas disponible, les
spécifications d'interface du serveur SIRI devront préciser les valeurs
et comportements implémentés.</mark></p></td>
</tr>
</tbody>
</table>

Les données sont réputées avoir changé et doivent donc être notifiées
dès que :

- La valeur d'une des heures de passage (planifiée, mesurée ou
  constatée) est modifiée d'une valeur supérieure ou égale au seuil
  demandé (***ChangeBeforeUpdates***) ;

- Le véhicule quitte l'arrêt (ou arrive au dernier arrêt de la course);

- Un changement de quai intervient.

## Résultat de la requête d'information temps réel au point d'arrêt

| ***ServiceDelivery*** |     | *+Structure* | voir SIRI Part 7.2***ServiceDelivery*** |
|-----------------------|-----|--------------|-----------------------------------------|

|                                    |                              |      |                        |                                          |
|------------------------------------|------------------------------|------|------------------------|------------------------------------------|
| *<span class="mark">HEADER</span>* | :::                          | 1:1  | *Voir ServiceDelivery* |                                          |
| *Payload*                          | ***Stop­Monitoring­Delivery*** | 0:\* | *+Structure*           | Voir StopMonitoringDelivery ci- dessous. |

### Attributs temps réel du point d'arrêt

| ***StopMonitoringDelivery*** | *+Structure* | Delivery for Stop Monitoring Service. |
|------------------------------|--------------|---------------------------------------|

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Attributes</em></td>
<td><em><strong><mark>version</mark></strong></em></td>
<td>1:1</td>
<td><em>Version­String</em></td>
<td>Numéro de version du service <em>Stop Monitoring</em>, intégrant le
numéro de version de profil (voir 5.9).</td>
</tr>
<tr class="even">
<td>LEADER</td>
<td><em><strong>:::</strong></em></td>
<td>:::</td>
<td><em>xxx­Delivery</em></td>
<td>Voir paragraphe 2.2.</td>
</tr>
<tr class="odd">
<td><em>Pay­load</em></td>
<td><em><strong>MonitoringRef</strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>Monitoring­Code</em></td>
<td><p>Identifiant du point d'arrêt concerné par la requête.</p>
<p><mark>Il convient d'utiliser ici un identifiant d'objets (arrêt) de
référence (Zone d'Embarquement, Lieu d'arrêt multimodal, monomodal,
Point d’arrêt), et non d'objet particulier.</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Monitored­Stop­Visit</strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td>Description des passages à l'arrêt.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Monitored­Stop­Visit­Cancellation</mark></strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td><mark>Indication qu'un passage précédemment signalé ne doit plus
être affiché (indique généralement que le véhicule a franchi
l'arrêt).</mark></td>
</tr>
<tr class="even">
<td><em>any</em></td>
<td><em>Extensions</em></td>
<td><em>0:1</em></td>
<td><em>+Structure</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>

#### Description d'un arrêt (ou point d'arrêt indiqué) sur une course

| ***<span class="mark">MonitoredStopVisit</span>*** | *+Structure* | Description du passage d'un véhicule à un arrêt (dans le cadre d'une course). |
|----------------------------------------------------|--------------|---------------------------------------|

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Log</em></td>
<td><em><strong>Recorded­At­Time</strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure à laquelle la donnée a été mise à jour.</td>
</tr>
<tr class="even">
<td><em>Identity</em></td>
<td><em><strong><mark>Item­Identifier</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>ItemIdentifier</em></td>
<td><p><mark>Identifie cette information : cela correspond en fait à une
identification du couple arrêt-course, et permettra par la suite une
éventuelle annulation (cas où l’arrêt n’est plus desservi).</mark></p>
<p><mark>Il doit être unique et pérenne et bien identifier le passage à
l'arrêt.</mark></p></td>
</tr>
<tr class="odd">
<td><em>Stop­Visit­Reference</em></td>
<td><em><strong>Monitoring­Ref</strong></em></td>
<td>1:1</td>
<td><em>Monitoring­Code</em></td>
<td>Référence du point d'arrêt.</td>
</tr>
<tr class="even">
<td><em>Journey­Info</em></td>
<td><em><strong>MonitoredVehicleJourney</strong></em></td>
<td>1:1</td>
<td><em>Monitored­Vehicle­Journey­Structure</em></td>
<td>Description de la course.</td>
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

#### Attributs temps réel de la course : Monitored Vehicle Journey

| ***<span class="mark">MonitoredVehicleJourney</span>*** | *+Structure* | Description de la course. |
|------------------- -------------------------------------|--------------|---------------------------------------|

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Vehicle Journey Identity</em></td>
<td><em><strong><mark>LineRef</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>LineCode</em></td>
<td>Identifiant de la ligne.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Framed­Vehicle­JourneyRef</mark></strong></em></td>
<td><p>0:1</p>
<p><strong><mark class="m_hub">1:1</mark></strong></p></td>
<td><em>+Framed­Vehicle­JourneyRef­Structure</em></td>
<td><p>Identification de la course.</p>
<p><mark class="m_hub">Champ obligatoire pour les échanges avec les concentrateurs :
ce champ n'est pas forcément le reflet d'une valeur d'identifiant
planifié et peut être construit localement par l'émetteur, mais il sera
important pour une bonne gestion des abonnements en mode différentiel
(en particulier pour le service Estimated Timetable).</mark></p></td>
</tr>
<tr class="odd">
<td><em>Journey­Pattern­Info</em></td>
<td><em><strong>:::</strong></em></td>
<td>0:1</td>
<td><em>Journey­Pattern­Info­Group</em></td>
<td>Voir Journey­Pattern­Info­Group.</td>
</tr>
<tr class="even">
<td><em>Vehicle­Journey­Info</em></td>
<td><em><strong>:::</strong></em></td>
<td>0:1</td>
<td><em>Vehicle­JourneyInfo­Group</em></td>
<td>Voir Vehicle­JourneyInfo­Group.</td>
</tr>
<tr class="odd">
<td><em>Disruption­Group</em></td>
<td><em><strong>:::</strong></em></td>
<td>0:1</td>
<td><em>Disruption­Group</em></td>
<td>Voir Disruption­Group.</td>
</tr>
<tr class="even">
<td><em>Journey­Progress­Info</em></td>
<td><em><strong>:::</strong></em></td>
<td>0:1</td>
<td><em>Journey­Progresss­Info­Group</em></td>
<td>voir Journey­Progress­Info­Group.</td>
</tr>
<tr class="odd">
<td><em>Opera­tional­Inf</em></td>
<td><em><strong><mark>TrainNumber</mark></strong></em></td>
<td>0:*</td>
<td><em>sequence</em></td>
<td>Séquence de numéro de train (l'utilisation d'une sequence permet
notament de gérer les trains couples).</td>
</tr>
<tr class="even">
<td></td>
<td>➞ <em><strong><mark>TrainNumberRef</mark></strong></em></td>
<td>1:1</td>
<td>➞ <em>TrainNumber</em></td>
<td>Numéro de train.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>JourneyParts</mark></strong></em></td>
<td>0:*</td>
<td><em>sequence</em></td>
<td>Liste des parties de course concernées par les Call ci-dessous.</td>
</tr>
<tr class="even">
<td></td>
<td>➞ <em><strong>JourneyPart­Info</strong></em></td>
<td>1:1</td>
<td><em>+Structure</em></td>
<td>Information sur les parties de course.</td>
</tr>
<tr class="odd">
<td></td>
<td>⇉ <em><strong><mark>Journey­PartRef</mark></strong></em></td>
<td>1:1</td>
<td>➞ <em>JourneyPart­Code</em></td>
<td><mark>Dans le cadre du profil France ce champ permettra
d'identifier, en particulier dans le contexte du RER, les portions de
courses exploitées par la RATP et celles exploitées par la SNCF (les
valeurs d'identification des JourneyPart sont des données de référence
qui devront être fixes en amont de l'échange).</mark></td>
</tr>
<tr class="even">
<td></td>
<td>⇉ <em><strong>Train­NumberRef</strong></em></td>
<td>0:1</td>
<td>➞ <em>TrainNumber</em></td>
<td></td>
</tr>
<tr class="odd">
<td><em>Calling Pattern</em></td>
<td><em><strong>Monitored­Call</strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Informations horaires concernant l'arrêt considéré.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Onward­Calls</strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Informations horaires concernant les arrêts suivants.</td>
</tr>
<tr class="odd">
<td></td>
<td>➞ <em><strong><mark>Onward­Call</mark></strong></em></td>
<td>0:*</td>
<td><em>+Structure</em></td>
<td>Informations horaires pour l'un des arrêts suivants.</td>
</tr>
<tr class="even">
<td>any</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<h7>L'arrêt </h7>

| ***<span class="mark">MonitoredCall</span>*** | *+Structure* | Informations horaires pour l'arrêt. |
|-----------------------------------------------|--------------|---------------------------------------|

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Stop Identity</em></td>
<td><em><strong><mark>Stop­Point­Ref</mark></strong></em></td>
<td><p>0:1</p>
<p><strong><mark class="m_hub">1:1</mark></strong></p></td>
<td><em>StopPoint­Code</em></td>
<td><p>Identifiant du Point d'arrêt (cet identifiant est à rapprocher de
l’attribut <em>MonitoringRef</em> de la structure
<em>MonitoredStopVisit</em>, mais restreint à ce cas de point d’arrêt,
là ou le <em>MonitoringRef</em> peut aussi, dans le contexte général de
SIRI, mais pas celui du profil France, référencer un afficheur, par
exemple).</p>
<p><mark>Il convient d'utiliser ici un identifiant d'objet du
referentiel théorique.</mark></p>
<p><mark>- Si MonitoringRef est un lieu d’arrêt monomodal ou
multimodalStopPointRef est une zone d'embarquement, si l'émetteur est
capable de la fournir.</mark></p>
<p><mark>- Sinon, StopPointRef estun lieu d’arrêt (granularité la plus
fine possible dans tous les cas)</mark>.</p>
<p><mark class="m_hub">Champ obligatoire pour les échanges avec les
concentrateurs</mark>.</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Order</strong></em></td>
<td>0:1</td>
<td><em>xsd:positive­Integer</em></td>
<td>Numéro d'ordre de l'arrêt dans la mission.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Stop­Point­Name</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>NLString</em></td>
<td><p>Nom du point d'arrêt.</p>
<p><mark>Si plusieurs noms sont disponibles chez le producteur, le nom
le plus détaillé sera utilisé en priorité.</mark></p></td>
</tr>
<tr class="even">
<td><em>Call Real-time</em></td>
<td><em><strong><mark>Vehicle­At­Stop</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p><mark>La Valeur «true » indique que le véhicule est à
l'arrêt.</mark></p>
<p><mark>Valeur par défaut : « false »</mark>.</p></td>
</tr>
<tr class="odd">
<td><em>Call Rail</em></td>
<td><em><strong><mark>Platform­Traversal</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p><mark>La valeur « true » permet de signaler le passage d'un train
sans arrêt (et de demander au voyageur de s'écarter des
voies).</mark></p>
<p><mark>Valeur par défaut : « false »</mark>.</p></td>
</tr>
<tr class="even">
<td><em>Call Property</em></td>
<td><em><strong><mark>Destination­Display</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td><mark>Destination telle qu'elle est affichée sur la girouette du
véhicule à cet arrêt (ou sur l’afficheur local).</mark></td>
</tr>
<tr class="odd">
<td><em>Disruption­Group</em></td>
<td><em>:::</em></td>
<td>0:1</td>
<td><em>Disruption­Group</em></td>
<td>Voir Disruption­Group.</td>
</tr>
<tr class="even">
<td><em>Arrival times</em></td>
<td><em>Aimed­Arrival­Time</em></td>
<td>0:1</td>
<td><em>xsd:date­Time</em></td>
<td>Heure d'arrivée théorique (ou commandée).</td>
</tr>
<tr class="odd">
<td></td>
<td><em>Actual­Arrival­Time</em></td>
<td>0:1</td>
<td><em>xsd:date­Time</em></td>
<td>Heure d'arrivée effectivement mesurée.</td>
</tr>
<tr class="even">
<td></td>
<td><em>Expected­Arrival­Time</em></td>
<td>0:1</td>
<td><em>xsd:date­Time</em></td>
<td>Heure d'arrivée estimée par le SAE.</td>
</tr>
<tr class="odd">
<td><em>Arrival Status</em></td>
<td><em><strong><mark>Arrival­Status</mark></strong></em></td>
<td>0:1</td>
<td><p><em>onTime | early | delayed | cancelled |</em></p>
<p><em>missed | arrived | notExpected | noReport</em></p></td>
<td><p><mark>Caractérisation de l'horaire d'arrivée attendu (ou mesuré
si le véhicule est à quai)</mark></p>
<p><mark>Valeur par défaut : « onTime ».</mark></p>
<p><mark>Note: SIRI 2 ajoute les codes:</mark></p>
<ul>
<li><p><mark><em>missed</em> : le vehicule n'a pas marqué l'arrêt alors
qu'il aurait du, mais la course continue.</mark></p></li>
<li><p><mark><em>notExpected</em> : départ ou arrivée non planifié(e)
(cas de TAD non encore déclenché).</mark></p></li>
</ul></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>ArrivalProximity­Text</mark></strong></em></td>
<td>0:*</td>
<td><em>NLString</em></td>
<td><mark>Texte libre à présenter quand le véhicule est proche, par
exemple "à l'approche". Ce texte peut dépendre de règles propres à
l'exploitant ou à l'AO, autant par son contenu que par les règles
d'affichage qui le concernent (distance à partir de laquelle on
l'affiche, etc.). Ces règles peuvent aussi être différentes suivant le
lieu d'affichage de l'information (à quai, sur smartphone, dans un hall
d'attente, etc.). Ces règles sont échangées en amont de façon
contractuelle.</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Arrival­Platform­Name</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td><mark>Identification ou nom du quai d'arrivée.</mark></td>
</tr>
<tr class="even">
<td></td>
<td>➞ <em><strong>Aimed­­QuayName</strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Indication de la voie d'arrivée (en complément de
Platform)<em>.</em></td>
</tr>
<tr class="odd">
<td><em>Departure</em></td>
<td><em>Aimed­Departure­Time</em></td>
<td>0:1</td>
<td><em>xsd:date­Time</em></td>
<td>Heure de départ théorique (ou commandée).</td>
</tr>
<tr class="even">
<td></td>
<td><em>Actual­Departure­Time</em></td>
<td>0:1</td>
<td><em>xsd:date­Time</em></td>
<td>Heure de départ effectivement mesurée.</td>
</tr>
<tr class="odd">
<td></td>
<td><em>Expected­Departure­Time</em></td>
<td>0:1</td>
<td><em>xsd:date­Time</em></td>
<td>Heure de départ estimée par le SAE.</td>
</tr>
<tr class="even">
<td><em>Departure Status</em></td>
<td><em><strong><mark>Departure­Status</mark></strong></em></td>
<td>0:1</td>
<td><em>onTime | early | delayed | cancelled | arrived |departed |
notExpected | noReport</em></td>
<td><p><mark>Caractérisation de l'horaire de départ attendu (ou mesuré
si le véhicule est à quai).</mark></p>
<p><mark>Valeur par défaut : « onTime ».</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Departure­Platform­Name</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Identification ou nom du quai de départ.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Departure­Boarding­Activity</mark></strong></em></td>
<td>0:1</td>
<td><em>boarding | noBoarding | passthru</em></td>
<td><p><mark>Indique si l'on peut monter dans le véhicule ou si c'est un
passage sans arrêt ou avec montée interdite.</mark></p>
<p><mark>Valeur par défaut : « boarding».</mark></p></td>
</tr>
<tr class="odd">
<td><em>Occupancy</em></td>
<td><em><strong><mark>ExpectedDepartureOccupancy</mark></strong></em></td>
<td>0:*</td>
<td><em>+structure</em></td>
<td><mark>Permet de décrire l’occupation d’un véhicule à un arrêt. Cf §
6.1.3.2<strong>.</strong></mark></td>
</tr>
<tr class="even">
<td><em>Capacity</em></td>
<td><em><strong><mark>ExpectedDpeartureCapacity</mark></strong></em></td>
<td>0:*</td>
<td><em>+structure</em></td>
<td><mark>Permet de décrire les capacités d‘un véhicule selon le type de
place cf § 6.1.3.3</mark>.</td>
</tr>
<tr class="odd">
<td><em>Frequency</em></td>
<td><em><strong>Aimed­Headway­Interval</strong></em></td>
<td>0:1</td>
<td><em>Positive­DurationType</em></td>
<td>Fréquence de passage théorique (ou commandée).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Expected­Headway­Interval</strong></em></td>
<td>0:1</td>
<td><em>Positive­DurationType</em></td>
<td>Fréquence de passage estimée par le SAE.</td>
</tr>
<tr class="odd">
<td><em>Stop Proximity Group</em></td>
<td><em><strong><mark>DistanceFrom­Stop</mark></strong></em></td>
<td>0:1</td>
<td><em>DistanceType</em></td>
<td><mark>Distance qui sépare le vehicule de l'arrêt. Une valeur
positive indique que le véhicule est en amont de l'arrêt.</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>NumberOf­StopsAway</mark></strong></em></td>
<td>0:1</td>
<td><em>nonNegative­Integer</em></td>
<td><mark>Indique le nombre d'arrêts à marquer entre la position
courante du vehicule et l'arrêt considéré.</mark></td>
</tr>
<tr class="odd">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td>0:1</td>
<td>+Structure</td>
<td>Emplacement pour extension utilisateur.</td>
</tr>
</tbody>
</table>

<h7>Arrêts suivants</h7>

| ***<span class="mark">OnwardCall</span>*** | *+Structure* | Information sur les arrêts suivants de la course. |
|----------------- --------------------------|--------------|---------------------------------------|

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Stop Identity</em></td>
<td><em><strong><mark>Stop­Point­Ref</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>StopPoint­Code</em></td>
<td><p>Identifiant du point d'arrêt.</p>
<p><mark>Il convient d'utiliser ici un identifiant d'objet de référence
de (zone d'embarquement ou lieu d’arrêt multi/mono modal: granularité la
plus fine possible dans tous les cas).</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Order</strong></em></td>
<td>0:1</td>
<td><em>xsd:positive­Integer</em></td>
<td>Numéro d'ordre de l'arrêt dans la mission.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Stop­Point­Name</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>NLString</em></td>
<td><mark>Nom du point d'arrêt.</mark></td>
</tr>
<tr class="even">
<td><em>Progress</em></td>
<td><em><strong><mark>Vehicle­At­Stop</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p><mark>La Valeur «true » indique que le véhicule est à
l'arrêt.</mark></p>
<p><mark>Valeur par défaut : « false ».</mark></p></td>
</tr>
<tr class="odd">
<td><em>Arrival Times</em></td>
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
<td><em>Arrival Status</em></td>
<td><em><strong><mark>Arrival­Status</mark></strong></em></td>
<td>0:1</td>
<td><em>onTime | early | delayed | cancelled | missed | arrived |
notExpected | noReport</em></td>
<td><p><mark>Caractérisation de l'horaire d'arrivée attendu.</mark></p>
<p><mark>Valeur par défaut : « onTime ».</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>ArrivalProximity­Text</mark></strong></em></td>
<td>0:*</td>
<td><em>NLString</em></td>
<td><mark>Texte libre à présenter quand le véhicule est proche, par
exemple "à l'approche". Ce texte peut dépendre de règles propres à
l'exploitant ou à l'AO, autant par son contenu que par les règles
d'affichage qui le concernent (distance à partir de laquelle on
l'affiche, etc.). Ces règles peuvent aussi être différentes suivant le
lieu d'affichage de l'information (à quai, sur smartphone, dans un hall
d'attente, etc.). Ces règles sont échangées en amont de façon
contractuelle.</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Arrival­Platform­Name</strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Identification du quai d'arrivée.</td>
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
<td><em>onTime | early | delayed | cancelled | arrived |departed |
notExpected | noReport</em></td>
<td><p><mark>Caractérisation de l'horaire de départ attendu.</mark></p>
<p><mark>Valeur par défaut : « onTime ».</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Departure­Platform­Name</strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Identification du quai de départ.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Departure­Boarding­Activity</mark></strong></em></td>
<td>0:1</td>
<td><em>boarding | noBoarding | passthru</em></td>
<td><p><mark>Indique si l'on peut monter dans le véhicule ou si c'est un
passage sans arrêt ou avec montée interdite.</mark></p>
<p><mark>Valeur par défaut : « boarding ».</mark></p></td>
</tr>
<tr class="odd">
<td><em>Pro­gress Status</em></td>
<td><em><strong>Aimed­­Head­Way­Interval</strong></em></td>
<td>0:1</td>
<td><em>Positive­DurationType</em></td>
<td>Fréquence de passage théorique (ou commandée).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Expected­Headway­­Interval</strong></em></td>
<td>0:1</td>
<td><em>Positive­DurationType</em></td>
<td>Fréquence de passage estimée par le SAE.</td>
</tr>
<tr class="odd">
<td><em>Stop Proximity Group</em></td>
<td><em><strong><mark>DistanceFrom­Stop</mark></strong></em></td>
<td>0:1</td>
<td><em>DistanceType</em></td>
<td><mark>Distance qui sépare le vehicule de l'arrêt. Une valeur
positive indique que le véhicule est en amont de l'arrêt.</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>NumberOf­StopsAway</mark></strong></em></td>
<td>0:1</td>
<td><em>nonNegative­Integer</em></td>
<td><mark>Indique le nombre d'arrêts à marquer entre la position
courante du vehicule et l'arrêt considéré.</mark></td>
</tr>
<tr class="odd">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>

#### Annulation d'arrêts

<table class="no_h">
<tbody>
<tr class="odd">
<td><em><strong><mark>MonitoredStopVisit­Cancellation</mark></strong></em></td>
<td><em>+Structure</em></td>
<td><p>Indication qu'un passage précédemment signalé ne doit plus être
affiché (indique généralement que le véhicule a franchi l'arrêt).</p>
<p><u>Note</u>: A ne pas confondre avec une annulation de
course.</p></td>
</tr>
</tbody>
</table>

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Log</em></td>
<td><em><strong><mark>Recorded­At­Time</mark></strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure à laquelle l'annulation de passage a été
signalée/publiée.</td>
</tr>
<tr class="even">
<td><em>Event­Identity</em></td>
<td><em><strong><mark>ItemRef</mark></strong></em></td>
<td><p>0:1</p>
<p><strong><mark class="m_hub">1:1</mark></strong></p></td>
<td><em>ItemIdentifier</em></td>
<td><p>Identifiant de l'arrêt annulé (voir ItemRef plus haut).</p>
<p><mark class="m_hub">Champ obligatoire pour les échanges avec les concentrateurs (il
doit être unique et pérenne, dans le cadre d'une journée d'exploitation,
et bien permettre une annulation de passage à l'arrêt).</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>MonitoringRef</strong></em></td>
<td>1:1</td>
<td><em>Monitoring­Code</em></td>
<td>Identifiant du point d'arrêt.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>LineRef</mark></strong></em></td>
<td>0:1</td>
<td><em>LineCode</em></td>
<td><mark>Identifiant de la ligne (celle de la course pour laquelle le
passage à l'arrêt est annulé, la course elle-même peut être identifiée
par le paramètre <em>FramedVehicleJourneyRef</em> ).</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Vehicle­JourneyRef</mark></strong></em></td>
<td><p>0:1</p>
<p><mark class="m_hub">1:1</mark></p></td>
<td><em>+Structure (FramedVehicleJourneyRefStructure)</em></td>
<td><p>Identification de la course concernée<em>.</em></p>
<p><mark class="m_hub">Champ obligatoire pour les échanges avec les
concentrateurs</mark></p></td>
</tr>
<tr class="even">
<td><em>Journey­Pattern­Info</em></td>
<td><em><strong><mark>:::</mark></strong></em></td>
<td>0:1</td>
<td><em>Journey­Pattern­Info­Group</em></td>
<td>Voir Journey­Pattern­Info­Group.</td>
</tr>
<tr class="odd">
<td><em>Message</em></td>
<td><em><strong><mark>Reason</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Message expliquant la cause de l'annulation.</td>
</tr>
<tr class="even">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td><em>0:1</em></td>
<td><em>+Structure</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>

### FramedVehicleJourneyRef

<table class="no_h">
<tbody>
<tr class="odd">
<td><em><strong><mark>Framed­Vehicle­JourneyRef</mark></strong></em></td>
<td></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Identification d'une course.</td>
</tr>
<tr class="even">
<td></td>
<td>➞ <em><strong><mark>Data­Frame­Ref</mark></strong></em></td>
<td>1:1</td>
<td><em>DataFrame­Qualifier</em></td>
<td><p><mark>Contexte d'identification de la course (SAE pour le jour
d'exploitation, version du référentiel de données, etc.).</mark></p>
<p><mark>Ce champ permet de qualifier la version de donnée de référence,
si cela est applicable</mark></p>
<p><mark>Utiliser la valeur "<em><strong>any</strong></em>" si ce champ
n'est pas applicable.</mark></p></td>
</tr>
<tr class="odd">
<td></td>
<td>➞ <em><strong>DatedVehicleJourneyRef</strong></em></td>
<td>1:1</td>
<td><em>Dated­Vehicle­Journey­Code</em></td>
<td>Identifiant de la course elle-même.</td>
</tr>
</tbody>
</table>

### VehicleJourneyInfoGroup

| ***<span class="mark">VehicleJourneyInfo­Group</span>*** |              |     | Description de la course. |
|---------------------------------------------------------|--------------|-----|---------------------------|

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Service­Info</em></td>
<td><em><strong><mark>:::</mark></strong></em></td>
<td>0:1</td>
<td><em>Service­Info­Group</em></td>
<td>Voir Service­Info­Group.</td>
</tr>
<tr class="even">
<td><em>JourneyEndNames</em></td>
<td><em><strong><mark>:::</mark></strong></em></td>
<td>0:1</td>
<td><em>JourneyEndNamesGroup</em></td>
<td>Voir JourneyEndNamesGroup.</td>
</tr>
<tr class="odd">
<td><em>JourneyInfo</em></td>
<td><em><strong>Vehicle­Journey­Name</strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Nom de la course.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Journey­Note</strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Texte complémentaire décrivant la course.</td>
</tr>
<tr class="odd">
<td><em>End Times</em></td>
<td><em><strong><mark>Headway­Service</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p><mark>La valeur « true » permet de signaler que la course est
gérée en fréquence (interval), et que les informations horaires seront
fournies en conséquence…</mark></p>
<p><mark>Valeur par défaut : « false ».</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Origin­Aimed­Departure­Time</strong></em></td>
<td>0:1</td>
<td><em>xsd:date­Time</em></td>
<td>Heure théorique de départ de la course à son point de départ.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Destination­Aimed­Arrival­Time</strong></em></td>
<td>0:1</td>
<td><em>xsd:date­Time</em></td>
<td>Heure théorique d'arrivée de la course à son point d'arrivée.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>FirstOrLastJourney</mark></strong></em></td>
<td>0:1</td>
<td><em>FirstOrLast­Journey­Enumeration</em></td>
<td><p><mark>Indique s'il s'agit de la première ou de la dernière course
de la journée d'exploitation sur la ligne, et pour une destination
donnée. L'interprétation comme "première ou dernière course pour une
mission donnée" est acceptable, mais devra être précisée dans les
spécifications d'interface du serveur (et le JourneyPatterInfoGroup
devra alors être renseigné).</mark></p>
<p>(firstServiceOfDay | lastServiceOfDay |
otherService | unspecified).</p></td>
</tr>
</tbody>
</table>

### ServiceInfoGroup

<table class="no_h">
<tbody>
<tr class="odd">
<td>Service Info</td>
<td><em><strong>OperatorRef</strong></em></td>
<td>0:1</td>
<td><em>OperatorCode</em></td>
<td>Identifiant de l'exploitant.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Product­Category­Ref</strong></em></td>
<td>0:1</td>
<td><em>Product­Category­Code</em></td>
<td>Mode de transport détaillé (voir l’énumération complète dans le XSD
SIRI [R10]).</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Service­Feature­Ref</strong></em></td>
<td>0:*</td>
<td><em>Service­Feature­Code</em></td>
<td>Classification du type de service (“bus scolaire”, etc.).</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Vehicle­Feature­Ref</mark></strong></em></td>
<td>0:*</td>
<td><em>Vehicle­Feature­Code</em></td>
<td><p>Service spécifique disponible dans le véhicule (plancher bas,
etc.).</p>
<p><mark>Dans le cadre du profil France deux valeurs sont ajoutées par
rapport à la liste recommandée par la norme (<em>voir SIRI 2 Partie 1
paragraphe 3.3.14.1</em>) pour signaler les trains courts et les trains
longs. Les codes retenus sont:</mark></p>
<ul>
<li>
<p><mark><em><strong>shortTrain</strong></em> : Train court</mark></p>
</li>
<li>
<p><mark><em><strong>longTrain</strong></em> : Train long</mark></p>
</li>
</ul></td>
</tr>
</tbody>
</table>

### JourneyEndNamesGroup

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>ServiceEnd Names</em></td>
<td><em><strong>OriginRef</strong></em></td>
<td>0:1</td>
<td><em>Journey­PlaceCode</em></td>
<td>Identifiant de l'arrêt de départ de la course.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Origin­Name</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Nom de l'arrêt de départ <mark>(si l'identifiant OriginRef est
fourni, le nom doit l'être aussi).</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Via</mark></strong></em></td>
<td><strong><mark>0:1</mark></strong></td>
<td><em>+Structure</em></td>
<td><p>Description d'un via sur la course.</p>
<p><mark>La cardinalité est limitée à 1 dans le cadre du profil. Ceci
permet notament de simplifer la gestion de compatibilité avec les
versions antérieures de SIRI</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td>➞ <em><strong>PlaceRef</strong></em></td>
<td>0:1</td>
<td><em>Journey­PlaceCode</em></td>
<td>Identifiant de l'arrêt via (ou d'un lieu via).</td>
</tr>
<tr class="odd">
<td></td>
<td>➞ <em><strong><mark>PlaceName</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Nom du via <mark>(si l'identifiant PlaceRef est fourni, le nom doit
l'être aussi, si c'est un arrêt le nom doit naturellement être celui de
l'arrêt</mark></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>DestinationRef</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>Journey­PlaceCode</em></td>
<td>Identifiant du dernier arrêt de la course.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Destination­Name</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>NLString</em></td>
<td>Nom de l'arrêt de destination <mark>(si l'identifiant DestinationRef
est fourni, le nom doit l'être aussi).</mark></td>
</tr>
</tbody>
</table>

### JourneyPatternInfoGroup


| ***<span class="mark">JourneyPatternInfoGroup</span>*** |     |     | Groupe d'attributs pour la description des missions |
|---------------------------------- ----------------------|-----|-----|---------------------------------------|

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Journey Pattern Info</em></td>
<td><em><strong>Journey­PatternRef</strong></em></td>
<td>0:1</td>
<td><em>Journey­PatternCode</em></td>
<td>Identifiant de la mission.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>JourneyPatternName</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td>Nom ou numéro de course présenté au public.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Vehicle­Mode</mark></strong></em></td>
<td>0:1</td>
<td><em>air | bus | coach | ferry | metro | rail | tram |
under­ground</em></td>
<td><p><mark>Mode de transport pour cette mission (il s’agit ici d’un
mode « générique », tous les avions par exemple seront air, et c’est le
<em>ProductCategory</em>, dans <em>ServiceInfoGroup</em>, qui donnera
plus de précisions, comme : <em>internationalFlight,
intercontinentalFlight, domesticScheduledFlight, shuttleFlight
…</em></mark></p>
<p><mark>Valeur par défaut : « bus ».</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>RouteRef</strong></em></td>
<td>0:1</td>
<td><em>RouteCode</em></td>
<td>Identifiant de l'itinéraire suivi.</td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong>Published­LineName</strong></em></td>
<td><em><strong><mark>1:1</mark></strong></em></td>
<td><em>NLString</em></td>
<td>Nom de la ligne.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Direction­Name</mark></strong></em></td>
<td>0:1</td>
<td><em>NLString</em></td>
<td><p>Nom de la direction de la mission.</p>
<p><mark>Ce nom peut par exemple contenir des informations comme "A" ou
"R" (Aller ou Retour) pour les lignes qui utilisent ces
informations.</mark></p></td>
</tr>
</tbody>
</table>

### DisruptionGroup

<span class="mark">Ce groupe de paramètres fait partie des éléments qui
vont être étendus dans le cadre des services « *Facility Monitoring* »
et « *Situation Exchange* ».</span>

<div class="no_h">

| SM-14 | <span class="mark">Seule la référence à un événement sera retenue, les informations complémentaires pour l'état des équipements et les perturbations seront déterminées dans le cadre du service « *Situation Exchange* ».</span> |
|-------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|


| *Situation* | ***<span class="mark">SituationRef</span>*** | 0:\* | *SituationCode* | Identifiant (externe) de l'événement qui est la cause des modifications horaires indiquées. |
|-------------|----------------------------------------------|------|-----------------|---------------------------------------------------------------------------------------------|

</div>

### JourneyProgressInfoGroup

| ***<span class="mark">JourneyProgressInfoGroup</span>*** | Groupe d'attributs précisant l’avancement sur la mission. |
|----------------------------------------------------------|---------------------------------------|

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Status</em></td>
<td><em><strong><mark>Monitored</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p><mark>Indique si le véhicule est toujours localisé (la valeur
<em>false</em> indique une délocalisation du bus).</mark></p>
<p><mark>Valeur par défaut : « true ».</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Monitoring­Error</mark></strong></em></td>
<td>0:1</td>
<td><em>GPS | GPRS | Radio</em></td>
<td><mark>Si le bus est délocalisé, ce champ précise la cause de cette
délocalisation.</mark></td>
</tr>
<tr class="odd">
<td><em>Progress Data Quality</em></td>
<td><em><strong><mark>In­Congestion</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p><mark>Ce champ vaut « true » si le vehicule est pris dans un
embouteillage (ou plus généralement un incident
d’exploitation).</mark></p>
<p><mark>Valeur par défaut : « false ».</mark></p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>InPanic</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:boolean</em></td>
<td><p><mark>Indique que l'alarme du véhicule est activée.</mark></p>
<p><mark>Valeur par défaut : « false ».</mark></p></td>
</tr>
<tr class="odd">
<td><em>Progress Data</em></td>
<td><em><strong><mark>Vehicle­Location</mark></strong></em></td>
<td>0:1</td>
<td><em>Location­Structure</em></td>
<td><p>Indique la position du véhicule (voir
<em>Location­Structure</em>).</p>
<p><mark>Ce champ est obligatoire quand cette structure fait partie
d’une réponse à une requête de type « vehicle monitoring »</mark> (il
reste facultatif dans les autres cas).</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong>Bearing</strong></em></td>
<td>0:1</td>
<td><em>Absolute­Bearing­Type</em></td>
<td><p>Indique l’orientation (cap) du véhicule en dégré (0-360). Avec le
Nord pour valuer 0 et l’est 90.</p>
<p>&lt;<em><strong>Bearing</strong></em>&gt;180&lt;/<em><strong>Bearing</strong></em>&gt;</p></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>Occupancy</mark></strong></em></td>
<td>0:1</td>
<td><em>full | seatsAvailable | standingAvailable | unknown | empty |
manySeatAvailable | fewSeatAvailable | standingRoomOnly |
crushStandingRoomOnly | notAcceptingPassengers</em></td>
<td><p>Indique le niveau de remplissage du véhicule.</p>
<p><mark>Valeur par défaut : « <em>unknown</em>»</mark>.</p></td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Delay</mark></strong></em></td>
<td>0:1</td>
<td><em>DurationType</em></td>
<td><mark>Indique le niveau de retard du véhicule (une valeur négative
indique une avance).</mark></td>
</tr>
</tbody>
</table>