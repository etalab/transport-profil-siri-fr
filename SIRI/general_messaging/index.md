# General Message

Les lignes qui suivent présentent l’implémentation du service SIRI
*General Message* dans le cadre du profil France.

Ce service est particulier, car la norme SIRI ne détaille pas la
structure du message lui-même : ce qui est précisé par la norme SIRI
sont les modalités de requête et de réponse pour accéder aux messages,
ainsi que quelques informations de base comme les canaux de message
(Info Channel).

Le message lui-même, présenté ci-dessous sous forme de schéma XSD, est
donc complètement spécifique au profil France : il est en effet
indispensable de le définir précisément pour assurer la compatibilité
des différents systèmes.

Les messages peuvent être rattachés à n’importe quel objet du réseau
(ligne, mission, itinéraire, section de ligne et bien sur arrêt). SIRI
ne prévoit toutefois pas la possibilité de rattacher un tel message au
service *Stop Monitoring* (pour avoir les deux informations en une seule
requête), ce qui se justifie facilement par le fait que, comme cela
vient d’être indiqué, le message n’est pas forcément rattaché à un
arrêt.

Enfin, il faut rappeler que ce service n’est pas le service de gestion
de perturbation : il était conçu pour pouvoir diffuser les informations
non structurées de perturbation, dans un premier temps, en attendant la
définition finale du service SIRI *Situation Exchange* et surtout en
attendant que les alimentants soient en mesure de diffuser des
informations structurées et non simplement textuelles.

Dans un second temps, l’usage du service *General Message* se restreint
donc aux messages généraux de type communication (i.e.: Pensez à acheter
votre coupon mensuel, modification de politique tarifaire ; etc.) ou
information ne concernant pas les réseaux (i.e.: match, concert, etc.).

## Matrice de capacité

<span class="mark">Cette matrice n'est pas échangée dans le cadre du
profil France: elle présente les principales fonctions retenues pour le
service (les explications ne sont pas traduites dans ce tableau, mais on
retrouve les traductions dans les tableaux qui suivent).</span>

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Topic</em></td>
<td><em><strong>TopicFiltering</strong></em></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><strong>➞ <em>DefaultPreview­Interval</em></strong></td>
<td>Non.</td>
</tr>
<tr class="odd">
<td></td>
<td><strong>➞ <em>FilterByInfo­Channel</em></strong></td>
<td>Oui.</td>
</tr>
<tr class="even">
<td rowspan="2"><em>Request Policy</em></td>
<td><em><strong>RequestPolicy</strong></em></td>
<td></td>
</tr>
<tr class="odd">
<td><strong>➞ <em><mark>Language</mark></em></strong></td>
<td><p>Non.</p>
<p>(si le message est disponible en plusieurs langues, toutes les
langues sont systèmatiquement diffusées)</p></td>
</tr>
<tr class="even">
<td rowspan="3"><em>Access Control</em></td>
<td><em><strong>AccessControl</strong></em></td>
<td></td>
</tr>
<tr class="odd">
<td><strong>➞ <em>Request­Checking</em></strong></td>
<td>Non.</td>
</tr>
<tr class="even">
<td><strong>➞ <em>CheckInfo­Channel</em></strong></td>
<td>Oui.</td>
</tr>
<tr class="odd">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td>Non.</td>
</tr>
</tbody>
</table>

## Requête au service « General Message »


| ***<span class="mark">GeneralMessageRequest</span>*** | *+Structure* | Requête d'accès aux messages. |
|-------------------------------------------------------|--------------|-------------------------------|

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>Attributes</em></td>
<td><em><strong>version</strong></em></td>
<td>1:1</td>
<td><em>VersionString</em></td>
<td>Version du service « General Message », intégrant le numéro de
version de profil (voir 4.2.9) (valeur fixe).</td>
</tr>
<tr class="even">
<td><em>Endpoint Properties</em></td>
<td><em><strong>Request­Timestamp</strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTime</em></td>
<td>Date d'émission de la requête (voir SIRI Partie 2 Common properties
of SIRI Functional Service Requests).</td>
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
<td><em><strong><mark>Info­Channel­Ref</mark></strong></em></td>
<td>0:*</td>
<td><em>InfoChannel­Code</em></td>
<td><p>Identifie le canal pour lequel on souhaite obtenir les messages.
Si ce champ n'est pas présent, la requête concerne tous les canaux.</p>
<p><mark>Dans le cadre du profil FR, seules les valeurs suivantes seront
utilisées pour identifier les canaux:</mark></p>
<ul>
<li>
<p><mark>«Perturbation»,</mark></p>
</li>
<li>
<p><mark>«Information»,</mark></p>
</li>
<li>
<p><mark>«Commercial».</mark></p>
</li>
</ul>
<p><mark><u>Note</u>: ce sont bien ces libellés texte précis, qui sont
utilisés pour instancier l'attribut <strong>InfoChannelRef</strong> (et
non une codification équivalente).</mark></p>
<p><mark>Les travaux prévus et non prévus sont transmis en messages de
type « Perturbation ». Si le service SX est présent, seuls les canaux
« Information » et « Commencial »sont valides. Les messages de type
« perturbation » sont véhiculés par le service SX (cf §
6.7.1).</mark></p></td>
</tr>
<tr class="odd">
<td><em>Request Policy</em></td>
<td><em><strong><mark>Language</mark></strong></em></td>
<td>0:1</td>
<td><em>xml:lang</em></td>
<td><p><mark>Langue dans laquelle le message est demandé.</mark></p>
<p><mark>Dans le cadre du profil FR, seul le français est obligatoire,
mais un système pourra optionnellement proposer d'autres
langues.</mark></p></td>
</tr>
<tr class="even">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td>0:1</td>
<td><em>+Structure</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>

## Requête d'abonnement au service « General Message »

<div class="no_h">

| ***GeneralMessage­SubscriptionRequest*** | *+Structure* | Requête d’abonnement au service SIRI *GeneralMessage*. |
|-----------------------------------------|--------------|--------------------------------------------------------|

</div>

|            |                                               |                                   |                         |                                                                                              |
|------------|-----------------------------------------------|-----------------------------------|-------------------------|----------------------------------------------------------------------------------------------|
| *Identity* | ***<span class="mark">SubscriberRef</span>*** | **<span class="mark">1:1</span>** | *Participant­Code*       | Identifiant du système demandeur (voir SIRI Partie 2 Common *SubscriptionRequest* parameter. |
|            | ***Subscription­Identifier***                  | 1:1                               | *Subscription­Qualifier* | Identifiant (externe) du canal d'abonnement.                                                 |
| *Lease*    | ***Initial­Termination­Time***                  | 1:1                               | *xsd:dateTIme*          | Date et heure prévues pour la fin de l'abonnement.                                           |
| *Request*  | ***General­Message­Request***                   | 1:1                               | *+Structure*            | Voir GeneralMessageRequest.                                                                  |

## Réponse du service « General Message » (structure générale)

| ***ServiceDelivery*** | *+Structure* | See SIRI Part 2-7.2.1 ***ServiceDelivery.*** |
|-----------------------|--------------|----------------------------------------------|

|           |                              |      |                       |                                 |
|-----------|------------------------------|------|-----------------------|---------------------------------|
| HEADER    | ***::***                     | 1:1  | *See ServiceDelivery* | En-tête générique des réponses. |
| *Payload* | ***General­Message­Delivery*** | 1:\* | *+Structure*          | Voir GeneralMessageDelivery.    |

## Réponse du service « General Message » (structure détaillée)

| ***GeneralMessageDelivery*** | *+Structure* | Contenu et modification des messages. |
|------------------------------|--------------|---------------------------------------|

|              |                                         |          |                 |                                                                                                                  |
|--------------|-----------------------------------------|----------|-----------------|------------------------------------------------------------------------------------------------------------------|
| *Attributes* | ***<span class="mark">version</span>*** | *1:1*    | *Version­String* | <span class="mark">Version du service, intégrant le numéro de version de profil (voir 5.9) (valeur fixe)</span>. |
| LEADER       | ***:::***                               | 1:1      | *xxx­Delivery*   | En-tête (voir paragraphe 2.2*.).*                                                                                |
| *Payload*    | ***Info­Message***                       | **0:\*** | *+Structure*    | Le message lui-même (voir ***InfoMessage** ci dessous)*.                                                         |
|              | ***Info­Message­Cancellation***           | **0:\*** | *+Structure*    | Structure d'annulation d'un message précédent (voir ci dessous).                                                 |

<span class="mark">Note: GeneralMessageDelivery doit contenir au moins
un InfoMessage ou un InfoMessage­Cancellation (il peut bien sur en
contenir plusieurs de chaque)</span>.

### Description du « General Message »

| ***<span class="mark">InfoMessage</span>*** | *+Structure* | Message d'information. |
|---------------------------------------------|--------------|------------------------|

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>attribute</em></td>
<td><em><strong><mark>format­Ref</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>FormatCode</em></td>
<td><p><mark>Identifie le format du contenu (ouvert pour ce
service).</mark></p>
<p><mark>Dans le cadre du profil FR, ce champ sera toujours présent et
aura une valeur fixe « <strong>France </strong>» et correspond au
transport de la structure spécifique de message décrite plus
bas.</mark></p></td>
</tr>
<tr class="even">
<td><em>log</em></td>
<td><em><strong>RecordedAtTime</strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure d'enregistrement du message.</td>
</tr>
<tr class="odd">
<td><em>Identity</em></td>
<td><em><strong><mark>ItemIdentifier</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>ItemIdentifier</em></td>
<td><p><mark>Identifiant unique du message SIRI, fourni par son émetteur
(deux réceptions différentes ne peuvent avoir le même
identifiant).</mark></p>
<p><mark>Il doit être unique et pérenne et bien identifier le
message.</mark></p></td>
</tr>
<tr class="even">
<td><em>Identity</em></td>
<td><em><strong><mark>InfoMessage­Identifier</mark></strong></em></td>
<td>1:1</td>
<td><em>Identifier</em></td>
<td><mark>Identifiant <em><strong>InfoMessage</strong></em> (sera
utilisé pour les mises à jour et les abandons de message: toutes les
mises à jour du message porteront le même
<em><strong>InfoMessage­Identifier</strong></em>).</mark></td>
</tr>
<tr class="odd">
<td></td>
<td><em><strong><mark>InfoMessage­Version</mark></strong></em></td>
<td>0:1</td>
<td><em>xsd:positive­Integer</em></td>
<td>Version du <em><strong>InfoMessage</strong></em><mark>.(considéré
comme valant 1 si le champ n'est pas présent)</mark>.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>InfoChannelRef</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>InfoChannel</em></td>
<td><p>Canal auquel appartient le message.</p>
<p><mark>Dans le cadre du profil FR, seules les valeurs suivantes seront
utilisées pour identifier les canaux :</mark></p>
<ul>
<li><p><mark>« Perturbation »</mark><a href="#fn1" class="footnote-ref"
id="fnref1" role="doc-noteref"><sup>1</sup></a><mark>,</mark></p></li>
<li><p><mark>« Information »,</mark></p></li>
<li><p><mark>« Commercial ».</mark></p></li>
</ul>
<p><mark><u>Note</u>: ce sont bien ces libellés texte précis, qui sont
utilisés pour instancier l'attribut <strong>InfoChannelRef</strong> (et
non une codification équivalente).</mark></p>
<p><mark>Les travaux prévus et non prévus sont transmis en messages de
type « Perturbation ».</mark></p></td>
</tr>
<tr class="odd">
<td><em>Currency</em></td>
<td><em><strong><mark>ValidUntilTime</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>xsd:dateTime</em></td>
<td><p>Date et heure jusqu'à laquelle le message est valide.</p>
<p><mark>Si toutefois l'heure de fin d'incident n'est pas connue, cette
heure sera fixée en fin de journée d'exploitation (ou une heure fixe de
fin de journée).</mark></p>
<p><mark>Cette heure pourra naturellement être modifiée par une mise à
jour ultérieure (pour le même
<em><strong>Info­Message­Identifier</strong></em>).</mark></p>
<p><mark>L'annulation du message est implicite lorsque que l'on atteint
cette heure, mais peut aussi être anticipée en utilisant une
<em><strong>InfoMessageCancellation</strong></em> (recommandé en mode
abonnement)<em><strong>.</strong></em></mark></p></td>
</tr>
<tr class="even">
<td><em>Situation</em></td>
<td><em><strong>Situation­Ref</strong></em></td>
<td>0:*</td>
<td><em>SituationCode</em></td>
<td>Référence à un événement externe auquel est rattaché le
message.</td>
</tr>
<tr class="odd">
<td><em>Message</em></td>
<td><em><strong><mark>Content</mark></strong></em></td>
<td>1:1</td>
<td><em>anyType</em></td>
<td><p>Le message lui-même (voir ci-dessous)</p>
<p><em><u>Note</u></em>: il convient de bien noter que le type utilisé
ici par SIRI est "<em>anyType</em>" (et non "<em>any</em>"). Ceci a pour
conséquence l'obligation d'encoder (en attribut) le type de la structure
utilisé dans pour décrire le message, <mark>en l'occurrence sous la
forme :</mark></p>
<p><mark>&lt;Content xsi:type="siri:
FRGeneralMessageStructure"&gt;</mark></p>
<p><mark>dans le cadre du profil France.</mark></p></td>
</tr>
<tr class="even">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td>0:1</td>
<td><em>Any</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>
<aside id="footnotes" class="footnotes footnotes-end-of-document"
role="doc-endnotes">
<hr />
<ol>
<li id="fn1"><p>Cette valeur ne doit être utilisée qu’en l’absence du
service SIRI SX (cf 6.7).<a href="#fnref1" class="footnote-back"
role="doc-backlink">↩︎</a></p></li>
</ol>
</aside>

### Annulation d'un « General Message »

| **<span class="mark">InfoMessageCancellation</span>** | *+Structure* | Annulation d'un message émis précédemment. |
|-------------------------------------------------------|--------------|---------------------------------------|

<table class="no_h">
<tbody>
<tr class="odd">
<td><em>log</em></td>
<td><em><strong>Recorded­At­Time</strong></em></td>
<td>1:1</td>
<td><em>xsd:dateTime</em></td>
<td>Heure à laquelle le message a été annulé.</td>
</tr>
<tr class="even">
<td><em>Identity</em></td>
<td><em><strong><mark>ItemRef</mark></strong></em></td>
<td><strong><mark>1:1</mark></strong></td>
<td><em>ItemIdentifier</em></td>
<td><mark>Identifiant unique du message SIRI (deux réceptions
différentes ne peuvent avoir le même identifiant). Sa valeur doit
naturellement être unique et pérenne pour un message.</mark></td>
</tr>
<tr class="odd">
<td><em>Identity</em></td>
<td><em><strong>Info­Message­Identifier</strong></em></td>
<td>1:1</td>
<td><em>Identifier</em></td>
<td>Référence <em><strong>InfoMessage</strong></em> du message à
annuler.</td>
</tr>
<tr class="even">
<td></td>
<td><em><strong><mark>Info­Channel­Ref</mark></strong></em></td>
<td>0:1</td>
<td><em>Info­ChannelCode</em></td>
<td><p>Canal auquel appartient le message.</p>
<p><mark>Dans le cadre du profil IDF, seules les valeurs suivantes
seront utilisées pour identifier les canaux:</mark></p>
<ul>
<li><p><mark>« Perturbation »,</mark></p></li>
<li><p><mark>« Information »,</mark></p></li>
<li><p><mark>« Commercial ».</mark></p></li>
</ul>
<p><mark><u>Note</u>: ce sont bien ces libellés texte précis qui sont
utilisés pour instancier l'attribut <strong>InfoChannelRef</strong> (et
non une codification équivalente).</mark></p>
<p><mark>Les travaux prévus et non prévus sont transmis en messages de
type « Perturbation ».</mark></p></td>
</tr>
<tr class="odd">
<td><em>any</em></td>
<td><em><strong>Extensions</strong></em></td>
<td>0:1</td>
<td><em>Any</em></td>
<td>Emplacement pour extension utilisateur (cf 5.4.2.2).</td>
</tr>
</tbody>
</table>

## Structure spécifique des requêtes « General Message » pour le profil FR

Cette structure spécifique constitue le mécanisme de filtrage du service
« General Message » et s'insère au sein de l'élément **extension** de la
requête.

![image](media/image4.png)

<table class="no_h">
<thead>
<tr class="header">
<th><mark>GM-1</mark></th>
<th><p><mark>Les champs de la structure sont les suivants:</mark></p>
<ul>
<li><p><mark>Le champ «LineRef» permet de n'obtenir que les messages
relatifs à la ligne indiquée ;</mark></p></li>
<li><p><mark>Le champ «StopPointRef» permet de n'obtenir que les
messages relatifs à l'arrêt indiqué (Il convient d'utiliser ici un
identifiant d'objet de référence de zone d'embarquement ou lieu d’arrêt
multimodal/monomodal: granularité la plus fine possible dans tous les
cas) ;</mark></p></li>
<li><p><mark>Le champ «JourneyPatternRef» permet de n'obtenir que les
messages relatifs à la mission commerciale indiquée ;</mark></p></li>
<li><p><mark>Le champ «DestinationRef» permet de n'obtenir que les
messages relatifs à la destination indiquée ;</mark></p></li>
<li><p><mark>Le champ «RouteRef» permet de n'obtenir que les messages
relatifs à l'itinéraire indiqué ;</mark></p></li>
<li><p><mark>Le champ «GroupOfLinesRef» permet de n'obtenir que les
messages relatifs au groupe de lignes indiqué (réseau ou tout groupe de
lignes dont le code a été préalablement échangé comme donnée de
référence : Noctilien, lignes attachées à un dépôt,
etc.)</mark></p></li>
</ul></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><mark>GM-2</mark></td>
<td><mark>Les champs de filtres sont insérés au sein d'une structure
"choice" et ne peuvent donc être utilisés simultanément.</mark></td>
</tr>
</tbody>
</table>

## Structure spécifique des messages pour le profil FR

![image](media/image5.png)

<span class="mark">Cette structure correspond au champ *Content* de la
structure *Infomessage*.</span>

<span class="mark">Cette structure est définie de façon spécifique pour
le profil FR car la norme SIRI n'impose pas de structure de message (et
n'en propose pas non plus) : il revient donc à chaque profil de décrire
ces messages.</span>

<table class="no_h">
<thead>
<tr class="header">
<th><mark>GM-3</mark></th>
<th><p><mark>Les champs de la structure sont les suivants :</mark></p>
<ul>
<li>
<p><mark>Le champ «LineRef» identifie la ou les lignes concernées par le
message.</mark></p>
</li>
</ul>
<p><mark>Si une ligne est indiquée, le message porte sur toute la ligne
sans restriction.</mark></p>
<p><mark>Les choix de comportement pour générer la liste des messages
concernant la ligne (messages spécifiques à la ligne, messages
concernant tous les arrêts desservis par la ligne, etc.) restent à
l'appréciation du producteur et seront précisés par les
spécifications.</mark></p>
<ul>
<li>
<p><mark>Le champ «StopPointRef» identifie le ou les points d'arrêt (cf
2.2) concernés par le message.</mark></p>
</li>
</ul>
<p><mark>Il convient d'utiliser ici un identifiant d'objet de
référence . Zone dembarquement, Lieu d’arrêt monomodal, Lieu d’arrêt
multimodal.</mark></p>
<p><mark>Les choix de comportement pour générer la liste des messages
concernant l’arrêt (messages spécifiques à l’arrêt, messages concernant
toutes les lignes de l’opérateur desservant l’arrêt, etc.) restent à
l'appréciation du producteur et seront précisés par les
spécifications.</mark></p>
<ul>
<li>
<p><mark>Le champ «JourneyPatternRef» identifie la ou les missions
concernées par le message.</mark></p>
</li>
</ul>
<p><mark>Si une mission est indiquée, le message porte sur toute la
mission sans restriction.</mark></p>
<ul>
<li>
<p><mark>Le champ «DestinationRef» identifie la ou les destinations
concernées par le message</mark></p>
</li>
</ul>
<p><mark>Si une destination est indiquée, le message porte sur toutes
les courses ayant cette destination sans restriction.</mark></p>
<ul>
<li>
<p><mark>Le champ «RouteRef» identifie le ou les itinéraires concernés
par le message.</mark></p>
</li>
</ul>
<p><mark>Si un itinéraire est indiqué, le message porte sur tout
l'itinéraire sans restriction.</mark></p>
<ul>
<li>
<p><mark>Le champ «GroupOfLinesRef» permet d'indiquer que le message est
relatifs au groupe de lignes indiqué (réseau ou tout groupe de lignes
dont le code a été préalablement échangé comme donnée de référence :
Noctilien, lignes attachées à un dépôt, etc.). Toutes les lignes du
groupe de lignes sont alors concernées par le message.</mark></p>
</li>
<li>
<p><mark>Le champ «LineSection» identifie la ou les sections de lignes
(premier et dernier arrêt ainsi que leur ligne d'appartenance)
concernée(s) par le message.</mark></p>
</li>
</ul>
<p><mark>Si une section de ligne est indiquée, le message porte sur tous
les arrêts de cette section, sans restriction.</mark></p>
<p><mark><u>Note</u>: pour être exact il vaudrait mieux parler de
section d’itinéraires, mais beaucoup de systèmes ne disposant pas de la
notion d’itinéraires, le choix a été de faire porter la section sur la
ligne.</mark></p>
<ul>
<li>
<p><mark>Le champ « Message » contient le message lui-même :</mark></p>
</li>
<li>
<p><mark>« NumberOfLines » est une information facultative de formatage
précisant le nombre de lignes du message ;</mark></p>
</li>
<li>
<p><mark>« NumberOfCharPerLine » est une information facultative de
formatage précisant le nombre maximum de caractères par ligne
d’affichage dans le message ;</mark></p>
</li>
<li>
<p><mark>« MessageType » permet de donner un type au contenu du message.
Les valeurs possibles pour ce type sont :</mark></p>
</li>
<li>
<p><mark><em><strong>shortMessage</strong></em> : message texte court,
par opposition au <em><strong>longMessage</strong></em> ; l'utilisation
de ce code suppose que l'on disposera aussi d'une version longue du même
message.</mark></p>
</li>
<li>
<p><mark><em><strong>longMessage</strong></em> : message texte long, par
opposition au <em><strong>shortMessage</strong></em> ; l'utilisation de
ce code suppose que l'on disposera aussi d'une version courte du même
message.</mark></p>
</li>
<li>
<p><mark><em><strong>textOnly</strong></em> : texte libre sans
restriction ni formatage particulier, mais n'utilisant que des
caractères textes imprimables sans saut de ligne. Le profil établit
depuis sa vesion 2.3 que la fourniture du message sous cette version est
<strong>obligatoire</strong>. Un <em><strong>messageText</strong></em>
est évidemment obligatoire quand <strong>MessageType</strong> est
positionné à <em><strong>textOnly</strong></em>.</mark></p>
</li>
<li>
<p><mark><em><strong>formattedText</strong></em> : texte formaté en
nombre de lignes et de caractères (voir les champs précédents). Dans ce
cas le retour chariot est &lt;LF&gt; seul (code ascii 10 en
décimal) ;</mark></p>
</li>
<li>
<p><mark><em><strong>HTML</strong></em> : format compatible HTML
4 ;</mark></p>
</li>
<li>
<p><mark><em><strong>RTF</strong></em> : Rich Text Format ;</mark></p>
</li>
<li>
<p><mark><em><strong>codedMessage</strong></em> : Ce type permettra par
exemple de définir une bibliothèque de messages de n’en communiquer que
le type (en laissant alors vide le champ texte).</mark></p>
</li>
</ul>
<p><mark>Si une telle bibliothèque est utilisée, elle devra être définie
dans le protocole d’accord établi entre les différents intervenants dans
l’échange..</mark></p>
<ul>
<li><p><mark>« MessageText » est une chaîne de caractères contenant un
libellé de message (la langue du message peut être précisée et plusieurs
« Message » peuvent être diffusés en une seule fois ce qui permet de
diffuser un message en plusieurs langues ou sous plusieurs
formes).</mark></p></li>
</ul>
<p><mark>Chaque producteur fournit une information sans mise en page
(sans retour chariot) : la charge de la mise en page revient aux
diffuseurs en fonction de ses capacités d’affichage.</mark></p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

<span class="mark">*<u>Note</u>*: Un GeneralMessage peut contenir
plusieurs messages (voir la cardinalité sur la figure ci-dessus)
formatés différemment ; charge au diffuseur de prendre le format le plus
adapté à son usage et ses contraintes.</span>

<span class="mark">La fin de validitié d'un message, en particulier
d'une perturbation, est gérée de la façon suivante :</span>

<div class="no_h">

| <span class="mark">GM-4</span> | <span class="mark">En mode requête, le diffuseur doit considérer une information reçue précédemment comme obsolète quand la réponse qu'il reçoit est vide (ou tout du moins quand elle ne retourne plus l'information précédemment reçue) ou quand l’heure de fin d’évènement est expirée (champ Valid­Until­Time) ; le producteur n’envoie en effet que les messages actifs au moment de la requête.</span> |
|--------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <span class="mark">GM-5</span> | <span class="mark">En mode abonnement, le diffuseur doit considérer une information reçue précédemment comme obsolète quand il reçoit une information de type "InfoMessageCancellation" ou quand l’heure de fin d’évènement est expirée (champ Valid­Until­Time).</span>                                                                                                                                     |

</div>

## Précision sur l'encodage de la structure spécifique France et exemple de message

Contrairement aux champs d'extension de SIRI, le type utilisé pour
décrire le contenu du message de General Message est "*anyType*" (et non
"*any*"). Ce choix correspond à une volonté de contraindre à partager,
entre les acteurs impliqués dans l’échange, une structure pour ce
contenu qui correspond au coeur du message, plutôt que de laisser les
acteurs le remplir à leur guise (ce qui est en final une contrainte de
base d'interopérabilité, à laquelle le profil France répond d'ailleurs
bien avec les structures ***FrGeneralMessageStructure***).

En conséquence, il convient donc d'encoder (en attribut) le type de la
structure utilisée pour décrire le message, en l'occurrence sous la
forme :

```xml
<Content xsi:type="siri:FrGeneralMessageStructure">
```

Les lignes ci-dessous proposent un exemple de *Delivery* d'un *General
Message* dans le cadre du profil France.

```xml
<siri:GeneralMessageDelivery version="1.3"> 
    <siri:ResponseTimestamp>2013-12-19T11:26:59.677+01:00</siri:ResponseTimestamp> 
    <siri:RequestMessageRef>SOAP-REQ-12345</siri:RequestMessageRef> 
    <siri:Status>true</siri:Status> 
    <siri:ValidUntil>2013-12-19T11:28:59.677+01:00</siri:ValidUntil> 
    <siri:DefaultLanguage>FR</siri:DefaultLanguage> 
    <siri:GeneralMessage formatRef="France"> 
        <siri:RecordedAtTime>2013-12-19T11:26:59.767+01:00</siri:RecordedAtTime> 
        <siri:ItemIdentifier>ITEM-ID-1234567</siri:ItemIdentifier> 
        <siri:InfoMessageIdentifier>INFMSG-ID-12345678</siri:InfoMessageIdentifier> 
        <siri:InfoChannelRef>Information</siri:InfoChannelRef> 
        <siri:ValidUntilTime>2013-13-19T11:32:59.767+01:00</siri:ValidUntilTime> 
        <siri:Content xsi:type="siri:FrGeneralMessageStructure"> 
            <siri:Message> 
                <siri:MessageType>textOnly</siri:MessageType> 
                <siri:MessageText xml:lang="FR">Trafic normal sur l'ensemble du réseau.</siri:MessageText> 
            </siri:Message> 
        </siri:Content> 
    </siri:GeneralMessage> 
</siri:GeneralMessageDelivery> 
```