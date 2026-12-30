# Liens avec les données théoriques

Dans cette partie, les données théoriques sont toutes les 
données plnafiées (statiques, connues d'avance) des services de 
mobilité et des éléments s'y rattachant. 

Il est recommandé que ces données soient échangées au format NeTEx, 
sans pour autant que ce soit un pré-requis pour des échanges SIRI. 
Il est, par exemple, possible d'utiliser le service Production Timetable 
de SIRI (SIRI-PT) ou encore GTFS.

### Présentation du besoin

La mise en place d'un échange de données implique que les systèmes mis
en relation puissent identifier de façon non ambiguë les objets auxquels
ils font référence.

Cela est particulièrement vrai pour SIRI qui, de par sa vocation à
échanger des informations temps réel, ne re-décrit pas le référentiel
sous-jacent et le suppose donc connu.

Il sera donc indispensable, pour demander les prochains horaires de
passage à un arrêt, de connaître l'identifiant de l'arrêt en question.
Cela concerne tout un ensemble d'objets listés ci-dessous.

Il faut rappeler que l'identification de l'objet est une chose, mais que
le concept sous-jacent en est une autre.

La cohérence doit porter sur ces deux aspects. Les principaux concepts
utiles ont été évoqués au chapitre précédent. Pour les autres,
TRANSMODEL fait référence.

<u>Note</u>: le nom des objets est donné en français et en anglais, de
façon à simplifier une éventuelle recherche complémentaire dans les
documents normatifs.

### Références utilisées dans le cadre du profil SIRI France

<table>
<colgroup>
<col style="width: 29%" />
<col style="width: 70%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Donnée de référence</strong></th>
<th><strong>Référence adoptée pour le profil SIRI France</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Date et Heure</p>
<p>(Date &amp; Time)</p></td>
<td><mark>ISO 8601</mark></td>
</tr>
<tr class="even">
<td><p>Langue</p>
<p>(Language)</p></td>
<td><mark>ISO 639-1</mark></td>
</tr>
<tr class="odd">
<td><p>Localisation géographique</p>
<p>(Location)</p></td>
<td><mark>WGS84 / gml (GML permettra d'échanger les localisations
géographiques dans des référentiels projetés comme Lambert 2
étendu)</mark></td>
</tr>
<tr class="even">
<td><p>Fournisseur d'information</p>
<p>(Information Provider)</p></td>
<td><p>Voir le paragraphe correspondant (<strong>Erreur ! Source du
renvoi introuvable.</strong>)</p>
<p>Notion à mettre en relation avec le groupement ou le transporteur qui
délivre l’information.</p></td>
</tr>
<tr class="odd">
<td><p>Point d'arrêt</p>
<p>(Stop Point)</p></td>
<td><p>Voir le paragraphe correspondant (5.4.1.1)</p>
<p><mark>Dans l'état actuel des choses, il n'existe aucun référentiel
global des points d’arrêt en France.</mark></p></td>
</tr>
<tr class="even">
<td><p>Correspondance</p>
<p>(Connection)</p></td>
<td><p><mark>Dans l'état actuel des choses, il n'existe aucun
référentiel global des correspondances en France.</mark></p>
<p><mark>Dans un premier temps, l'identification des correspondances
devra donc être réalisée au cas par cas, et définie entre les acteurs
avant de débuter un échange. L'identification devra dans ce cas porter
une indication signalant qu'elle est spécifique à un échange
local.</mark></p>
<p><mark>Cela concernera uniquement les cas où l'on souhaite gérer une
correspondance et où l'on souhaitera être informé du fait qu'elle n'est
plus possible (le bus signale qu'il décide de ne pas attendre le train,
par exemple).</mark></p></td>
</tr>
<tr class="odd">
<td><p>Véhicule supervisé</p>
<p>(VehicleActivity)</p></td>
<td><p><mark>Dans le cadre du profil SIRI France, cette donnée ne peut
être utile que pour permettre d'identifier la position d’un
véhicule.</mark></p>
<p><mark>Si l’on souhaite connaître l'état des services dans le véhicule
(état de fonctionnement de la palette par exemple), il sera alors plus
simple de passer par l'identification de la course que par celle du
véhicule.</mark></p></td>
</tr>
<tr class="even">
<td><p>Course</p>
<p>(Vehicle Journey)</p></td>
<td><mark>L'identification des courses devra donc être réalisée au cas
par cas, et définie entre les acteurs avant de débuter un échange.
L'identification devra dans ce cas porter une indication signalant
qu'elle est spécifique à un échange local.</mark></td>
</tr>
<tr class="odd">
<td><p>Numéro de passage à un Point d'arrêt sur une mission</p>
<p>(Stop Visit In Pattern)</p></td>
<td><mark>Parmi les solutions proposées par SIRI, le profil SIRI France
retient celle qui consiste à attribuer un numéro d'ordre dans la mission
à chacun des arrêts.</mark></td>
</tr>
<tr class="even">
<td><p>Ligne</p>
<p>(Line )</p></td>
<td><mark>A date, il n’existe aucun référentiel global des lignes en
France. L'identification des lignes devra donc être réalisée au cas par
cas, et définie entre les acteurs avant de débuter un échange.
L'identification devra dans ce cas porter une indication signalant
qu'elle est spécifique à un échange local.</mark></td>
</tr>
<tr class="odd">
<td><p>Itinéraire</p>
<p>(Route)</p></td>
<td><mark>A date, il n’existe aucun référentiel global des itinéraires
en France. L'identification des itinéraires devra donc être réalisée au
cas par cas, et définie entre les acteurs avant de débuter un échange.
L'identification devra dans ce cas porter une indication signalant
qu'elle est spécifique à un échange local.</mark></td>
</tr>
<tr class="even">
<td><p>Mission</p>
<p>(Journey pattern)</p></td>
<td><mark>A date, il n’existe aucun référentiel global des missions en
France. L'identification des Missions devra donc être réalisée au cas
par cas, et définie entre les acteurs avant de débuter un échange.
L'identification devra dans ce cas porter une indication signalant
qu'elle est spécifique à un échange local.</mark></td>
</tr>
<tr class="odd">
<td><p>Direction</p>
<p>(Direction)</p></td>
<td><mark>Cette notion a été introduite par SIRI pour pallier les cas où
la notion d’itinéraire n'est pas formalisée.</mark></td>
</tr>
<tr class="even">
<td><p>Destination</p>
<p>(Destination)</p></td>
<td><p><mark>Cette notion a été introduite par SIRI pour pallier les cas
ou la notion de mission n'est pas formalisée.</mark></p>
<p><mark>Dans le cadre du profil SIRI France, les destinations seront
systématiquement les extrémités des missions, et donc leur dernier point
d'arrêt (dont on utilisera l'identifiant).</mark></p></td>
</tr>
<tr class="odd">
<td><p>Version des horaires théoriques</p>
<p>(Schedule Version)</p></td>
<td><p><mark>Cette notion permet de référencer la version des données
horaires théoriques sous-jacente.</mark></p>
<p><mark>L'identification de version du référentiel devra donc être
réalisée au cas par cas, et définie entre les acteurs avant de débuter
un échange. L'identification devra dans ce cas porter une indication
signalant qu'elle est spécifique à un échange local.</mark></p>
<p><mark>Pour mémoire, son principal usage est de permettre d'identifier
une éventuelle désynchronisation entre les référentiels (horaires et
réseaux) qui pourrait amener à ce que, par exemple, un point d'arrêt
connu par l'une des parties de l'échange ne le soit pas de
l'autre.</mark></p></td>
</tr>
<tr class="even">
<td><p>Mode et sous-mode de transport</p>
<p>(Product Category)</p></td>
<td><p><mark>L'ensemble des valeurs proposées par SIRI est retenu pour
le profil SIRI France.</mark></p>
<p><mark>Voir 3.3.11.3 dans le document SIRI Partie 1</mark></p>
<p><mark>Cette liste est très détaillée mais permet d'être certain de ne
pas avoir à la compléter à l'avenir.</mark></p></td>
</tr>
<tr class="odd">
<td><p>Identification du véhicule, type de véhicule</p>
<p>(Vehicle Feature)</p></td>
<td><p><mark>L'ensemble des valeurs proposées par SIRI est retenu pour
le profil SIRI France.</mark></p>
<p><mark>Voir 3.3.13 dans le document SIRI Partie 1 et sa mise à jour
pour le service <em>Facility Monitoring</em></mark></p>
<p><mark>Cette liste est très détaillée mais permet d'être certain de ne
pas avoir à la compléter à l'avenir.</mark></p></td>
</tr>
<tr class="even">
<td><p>Type de service</p>
<p>(Service Feature)</p></td>
<td><p><mark>L'ensemble des valeurs proposées par SIRI est retenu pour
le profil SIRI France.</mark></p>
<p><mark>Voir 3.3.13 dans le document « SIRI Partie 1 » et sa mise à
jour pour le service <em>Facility Monitoring</em></mark></p>
<p><mark>Cette liste est très détaillée mais permet d'être certain de ne
pas avoir à la compléter à l'avenir.</mark></p></td>
</tr>
</tbody>
</table>

<u>Note</u> : Il faut rappeler que, d’une façon générale, pour des
échanges locaux, il n’est pas indispensable de disposer d’un référentiel
complet pour échanger les données temps réel (notamment mission, course,
…). Le sous-ensemble d’objets ci-dessus peut en effet suffire, tout
dépendra du cas d’utilisation mis en œuvre.

## Gestion des Identifiants

### Structure des identifiants

<span class="mark">L’objectif d’une codification est de s’assurer de
l’unicité (**au niveau national**) et de la pérennité de l’identifiant.
**Toute solution, permettant d’assurer une unicité et une pérennité de
l’identifiant est valable**. En particulier, si un réfentiel de données
(arrêts, lignes, etc.) propose des identifiants uiques et pérennes mais
avec une structure différente de celle proposée par le Profil NeTEx
France \[[R11.1\],](#R111) cela est tout à fait acceptable ;</span>

<span class="mark">**Il est par contre impératif que l’identifiant d’un
objet soit strictement le même quel que soit le flux de données
utilisé** (SIRI, NeTEx, tous profils confondus, et même GTFS ou tout
autre format qui pourrait être utilisé pour l’échange de
données).</span>

<span class="mark">**NOTE IMPORTANTE** : Un mécanisme de codification
des identifiants est proposé par le profil NeTEx France « Eléments
commun » [\[R11.1\].](#R111) Ce mécanisme de construction a pour
vocation d’assurer l’unicité de l’identifiant, mais en aucun cas
l’identifiant ne peut être considéré comme porteur de sémantique. En
conséquence **toute analyse (segmentation, parsing, extraction
d’information, etc.) de l’identifiant est à proscrire** !</span>

#### Identifiants SIRI

Cette liste non exhaustive devra être complétée si nécessaire lors des
développements. Ces identifiants pourront aussi évoluer si nécessaire
(ex : cas de doublon pour deux identifiants). Des précisions sur ces
formats d'identifiant pourront être apportées dans les spécifications
d'interface de chacun des systèmes.

<table>
<colgroup>
<col style="width: 31%" />
<col style="width: 68%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Champ SIRI</strong></th>
<th><strong>Identifiant SIRI</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>DataFrameRef</td>
<td>[CODESPACE]:DataFrame::<em>[identifiantTechnique]</em>:[LOC]</td>
</tr>
<tr class="even">
<td>DatedVehicleJourneyRef</td>
<td><p>[CODESPACE]:VehicleJourney::<em>[identifiantTechnique]</em>:[LOC]</p>
<p>Note: <strong>DatedVehicleJourneyRef</strong> est le champ de la
structure <strong>FramedVehicleJourneyRef</strong> contenant la
référence à la course datée elle-même.</p></td>
</tr>
<tr class="odd">
<td>DestinationRef</td>
<td>Comme un identifiant d'arrêt</td>
</tr>
<tr class="even">
<td>DirectionRef</td>
<td><em><strong>DirectionRef</strong></em> est un code (code ouvert,
limité à "<em>aller</em>" ou "<em>retour</em>" ou vide, sans format
particulier donc). Normalement non retenu par le profil SIRI France,
mais parfois obligatoire dans SIRI</td>
</tr>
<tr class="odd">
<td>FormatRef</td>
<td>Utilisé pour General Message ; le format est spécifique au contexte
France et doit contenir la valeur fixe « <mark>France</mark> » (valeur
sans format particulier)</td>
</tr>
<tr class="even">
<td>FramedVehicleJourneyRef</td>
<td><strong>FramedVehicleJourneyRef</strong> est une structure, la
référence elle-même est portée par la référence à la course datée
elle-même <strong>DatedVehicleJourneyRef</strong> décrit plus haut. La
course étant spécifique d'un SAE, on complétera autant que possible le
code Opérateur de [Fournisseur] par un code permettant d'identifier le
SAE producteur.</td>
</tr>
<tr class="odd">
<td>InfoChannelRef</td>
<td>C'est un code technique seul qui est utilisé pour
l'<em><strong>InfoChannelRef</strong>.</em> Il peut valoir
"<em>Perturbation</em>", "<em>Information</em>" ou "<em>Commercial</em>"
(valeur sans format particulier).</td>
</tr>
<tr class="even">
<td>InfoMessageIdentifier</td>
<td>[CODESPACE]:InfoMessage::<em>[identifiantTechnique]</em>:[LOC]</td>
</tr>
<tr class="odd">
<td>ItemIdentifier</td>
<td><p>[CODESPACE]:Item::[identifiant Unique de l'Information]:[LOC]</p>
<p>La partie [identifiant Unique de l'Information] pourra etre
construite en s'appuyant sur l'identifiant de véhicule pour Vehicle
Monitoring, et sur le InfoMessageIdentifier pour General Message.</p>
<p>Pour les passages à l'arrêt (StopMonitoring en particulier), la forme
est la suivante:</p>
<p>[CODESPACE]:Item::[identifiantTechnique du couple Arrêt –
Course]:[LOC]</p></td>
</tr>
<tr class="even">
<td>ItemRef</td>
<td>[CODESPACE]:Item::<em>[identifiantTechnique]</em>:[LOC]</td>
</tr>
<tr class="odd">
<td>JourneyPatternRef</td>
<td>[CODESPACE]:JourneyPattern::<em>[identifiantTechnique]</em>:[LOC]</td>
</tr>
<tr class="even">
<td>LineRef</td>
<td>[CODESPACE]:Line::[identifiantTechnique]:</td>
</tr>
<tr class="odd">
<td>MessageIdentifier</td>
<td>[CODESPACE]:Message::<em>[identifiantTechnique]</em>:[LOC]</td>
</tr>
<tr class="even">
<td>MonitoringRef</td>
<td>Comme pour les arrêts</td>
</tr>
<tr class="odd">
<td>OperatorRef</td>
<td>[CODESPACE]:Operator::<em>[identifiantTechnique]</em>:</td>
</tr>
<tr class="even">
<td>OriginRef</td>
<td>Comme pour les arrêts</td>
</tr>
<tr class="odd">
<td>PlaceRef</td>
<td><p>Cet identifiant a la particularité de pouvoir identifier un lieu
quelconque, pouvant en particulier être un arrêt (pour mémoire, dans
Transmodel, le STOP PLACE hérite bien de PLACE).</p>
<p>La forme générale de l'identifiant de place est
[CODESPACE]:Place::<em>[identifiantTechnique]</em>:LOC</p>
<p>Mais s'il s'agit d'un arrêt on utilisera la forme spécifique des
identifiant d'arrêt (voir 5.4.1.1)</p>
<p>Note: Si un référentiel national est mis en place, le LOC devrait
être supprimé.</p></td>
</tr>
<tr class="even">
<td>ProducerRef</td>
<td>[CODESPACE]</td>
</tr>
<tr class="odd">
<td>RequestMessageRef</td>
<td>[CODESPACE]:Message::<em>[identifiantTechnique]</em>:[LOC]</td>
</tr>
<tr class="even">
<td>RequestorRef</td>
<td>[CODESPACE]</td>
</tr>
<tr class="odd">
<td>ResponseMessageIdentifier</td>
<td>[CODESPACE]:ResponseMessage::<em>[identifiantTechnique]</em>:[LOC]</td>
</tr>
<tr class="even">
<td>RouteRef</td>
<td>[CODESPACE]:Route::<em>[identifiantTechnique]</em>:[LOC]</td>
</tr>
<tr class="odd">
<td>SituationSimpleRef</td>
<td>[CODESPACE]:Situation::<em>[identifiantTechnique]</em>:[LOC]</td>
</tr>
<tr class="even">
<td>StopPointRef</td>
<td>Comme pour les arrêts</td>
</tr>
<tr class="odd">
<td>SubscriberRef</td>
<td>[CODESPACE]</td>
</tr>
<tr class="even">
<td><p>SubscriptionRef</p>
<p>et</p>
<p>SubscriptionIdentifier </p></td>
<td>[CODESPACE]:Subscription::<em>[identifiantTechnique]</em>:[LOC]</td>
</tr>
</tbody>
</table>

### Ajout d’identifiants alternatifs

Un mécanisme permet optionnellement de typer les identifiants (KeyList).
L’implémentation des KeyList s’appuie sur une nouvelle structure de la
table extensions de SIRI (Part2) présentée ci-dessous.

#### KeyList

Une Keylist est un ensemble de couples clé-valeur utilisé pour décrire
les identifiants secondaires de l'objet (LIGNE, LIEU D'ARRÊT, ZONE
D'EMBARQUEMENT, POINT D’ARRÊT PLANIFIÉ, COURSE, etc.): c’est-à-dire tel
qu'il peut être identifié dans des systèmes tiers: billettique,
information voyageur, etc. La clé permet de nommer l'identifiant (et
donc de faire référence au système tiers), la valeur étant l'identifiant
lui même.

Cette identification servira principalement d'identification croisée,
permettant au fournisseur de retrouver facilement, dans ses systèmes,
l'origine de l'objet.

La liste des identifiants secondaires est spécifique à chaque
fournisseur. Voir aussi PrivateCode du GroupOfEntities pour les
identifiants alternatifs:

<div class="no_h">

| KL-1 | Les KeyList ne sont à utiliser que s'il y a plusieurs identifiants alternatifs, et si elles sont utilisées, le PrivateCode doit impérativement être aussi renseigné.                                              |
|------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| KL-2 | Il est interdit, dans le profil, d’utiliser le système de clé/valeur pour décrire des informations qui pourraient être fournies avec des attributs SIRI existants (même s’ils ne sont pas retenus par le profil). |

</div>

#### Structure Extension

<div class="no_h">

| **Extensions** |      | +Structure | Placeholder for user extensions. |
|----------------|------|------------|----------------------------------|
| ➞ **KeyList**  | 0:1  | +Structure | Set of KEY VALUE pairs.          |
| ➞ **…**        | 0:\* | xsd:any\*  | Any user defined content.        |

</div>

#### Structure KeyList

<table class="no_h">
<colgroup>
<col style="width: 13%" />
<col style="width: 5%" />
<col style="width: 19%" />
<col style="width: 61%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>KeyList</strong></th>
<th></th>
<th>+Structure</th>
<th>Ensemble de couples Clef/Valeur arbitraires. Fournis en mecanisme
d’extension. Chaque paire de clef /valeur doit être unique.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>➞ <strong>KeyValue</strong></td>
<td>1:*</td>
<td>+Structure</td>
<td>Une paire arbitraire de clé-valeur.</td>
</tr>
<tr class="even">
<td>⇉ <strong>TypeOfKey</strong></td>
<td>0:1</td>
<td>xsd:normalizedString</td>
<td><p><strong>Attribut</strong> qui spécifie le type / objectif de la
paire de clé-valeur.</p>
<p><mark>Type de clé.</mark></p>
<p><mark>Seule la valeur "<strong>ALTERNATE_IDENTIFIER"</strong> est
reconnue dans le cadre du profil. Tout autre type de type de clé devra
être ignoré (sans toutefois générer d'erreur</mark>).</p></td>
</tr>
<tr class="odd">
<td>⇉ <strong>Key</strong></td>
<td>1:1</td>
<td>xsd:normalizedString</td>
<td>Clé de KEY VALUE.</td>
</tr>
<tr class="even">
<td>⇉ <strong>Value</strong></td>
<td>1:1</td>
<td>xsd:normalizedString</td>
<td>Valeur de KEY VALUE.</td>
</tr>
</tbody>
</table>