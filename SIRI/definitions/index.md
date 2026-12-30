# Termes et définitions

## Cas général

Dans le cadre de ce document, les termes et definitions applicables sont
ceux définis dans le document CEN/EN 15531-1:2021 \[R5\].

## Définition d’un point d’arrêt

La notion de point d’arrêt utilisée dans le cadre du présent profil fait
référence aux concepts Transmodel \[R1\] suivants :

- Point d’arrêt logique,

- Point d’arrêt planifié (SCHEDULE STOP POINT),

- Point d’arrêt physique,

- Zone d’embarquement (QUAY),

- Lieu d’arrêt monomodal (STOP PLACE),

- Pole Monomodal (STOP PLACE).

<div class="no_h">

| DEF.1 | Chacun de ces points d’arrêt doit disposer d’un identifiant spécifique indépendamment de son type. |
|-------|----------------------------------------------------------------------------------------------------|

</div>

Le point d’arrêt physique peut être ou non rattaché à un point d’arrêt
logique, selon les implémentations, par l’intermédiaire d’une
affectation (STOP ASSIGNMENT). La figure ci-après illustre ces relations
(Profil NeTEx France \[R11.4\]).

![image](media/image1.png)

## Définitions de « Départ » et « Arrivée »

D’un point de vue fonctionnel les notions d’arrivée et de départ sont
définies ci-dessous. Ces notions osnt utilisés par plusieurs services
SIRI (ET, SM) pour échanger des heures d’arrivée et de départ, estimées
ou échues.

Arrivée

Une arrivée correspond à un événement permettant au premier passager
d’être en mesure de débarquer à un endroit particulier (par rapport au
trajet et à l'arrêt donnés). En règle générale, il s'agit du moment où
les portes du véhicule sont (ou pourraient être) ouvertes pour la
première fois après leur deverrouillage. Peu importe que les passagers
montent ou descendent effectivement à l'arrêt ou que les portes aient
été ouvertes en premier lieu.

Départ

Un départ correspond à un événement permettant au dernier passager
d’être en mesure d'embarquer à un endroit particulier (par rapport au
trajet et à l'arrêt donnés). En règle générale, il s'agit du moment où
les portes du véhicule sont (ou pourraient être) fermées pour la
dernière fois avant l'enclenchement de la serrure.

Dans certains cas, la condition d'ouverture ou de fermeture d'une porte
n'est pas satisfaite et donc un événement tel que défini ci-dessus ne
peut pas être enregistré avec précision :

• Un véhicule passe par un arrêt sans réellement s'arrêter ou ne
s'arrête que brièvement sans ouvrir ses portes, par exemple, dans le cas
où l'arrêt était facultatif et que personne ne l'a demandé. Dans un tel
cas, l'événement d'arrivée et de départ sont tous deux enregistrés en
même temps lorsque le véhicule passe la position d'arrêt.

• Un événement d'arrivée à un arrêt où il est interdit de descendre est
enregistré soit au moment où la serrure est déverrouillée pour la
première fois, lorsque le véhicule s'arrête (si la serrure n'a jamais
été déverrouillée) ou lorsque le véhicule passe la position d'arrêt (si
le véhicule ne s'arrête pas réellement).

• Un événement de départ à un arrêt où l'embarquement est interdit est
soit enregistré au moment où la serrure est enclenchée pour la dernière
fois, lorsque le véhicule commence à rouler (si la serrure n'a jamais
été déverrouillée) ou lorsque le véhicule franchit l'arrêt position (si
le véhicule ne s'arrête pas réellement).

## Définition de la structure LEADER

La description des services SIRI fait référence à une structure LEADER.

<div class="no_h">

| LEADER | <span class="mark">:::</span> | 1:1 | xxx­Delivery | voir xxx**Delivery**. |
|--------|-------------------------------|-----|-------------|-----------------------|

</div>

Le Leader est (indirectement) défini dans la spécification SIRI \[R6\]
par les attributs suivants :

<div class="no_h">

| xxxDelivery |     | +Structure | Réponse pour le service xxx. |
|-------------|-----|------------|------------------------------|

</div>

<div class="no_h">

<table>
<thead>
<tr class="header">
<th>Log</th>
<th>Response­Timestamp</th>
<th>1:1</th>
<th>xsd:dateTime</th>
<th>Heure de creation de la response.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>End­point prop­erties</td>
<td>RequestMessageRef</td>
<td>0:1</td>
<td>➞ Message­Qualifier</td>
<td>Pour les requêtes directes, identifiant de la requête
origine de la réponse.</td>
</tr>
<tr class="even">
<td></td>
<td>SubscriberRef</td>
<td>0:1</td>
<td>➞ Participant­Code</td>
<td>Obligatoire si la réponse concerne un Abonnement,
Identfiant de l’abonné.</td>
</tr>
<tr class="odd">
<td></td>
<td>Subscription­FilterRef</td>
<td>0:1</td>
<td>➞ SubcriptionFilterCode</td>
<td>Identifiant unique du filtre d'abonnement auquel cet
abonnement est affecté. S'il n'y a qu'un seul filtre, alors ce champ
peut être omis.</td>
</tr>
<tr class="even">
<td></td>
<td>Subscription­Ref</td>
<td>1:1</td>
<td>➞ Subscript­ion­Qualifier</td>
<td><p>Obligatoire si la réponse concerne un Abonnement.</p>
<p>Identifiant de l'Abonnement émis par le Demandeur.</p></td>
</tr>
<tr class="odd">
<td>Status</td>
<td>Status</td>
<td>0:1</td>
<td>xsd:boolean</td>
<td><p>Indique si la demande complète a pu être traitée avec
succès ou non. La valeur par défaut est true.</p>
<p>Si l'une des demandes individuelles de la diffusion a échoué, doit
être à "false".</p></td>
</tr>
<tr class="even">
<td></td>
<td>ErrorCondition</td>
<td>0:1</td>
<td>+Structure</td>
<td>Description de toute condition d'erreur ou de warning
qui s'applique à la demande ou à la réponse.</td>
</tr>
<tr class="odd">
<td></td>
<td>➞ <em>choix</em></td>
<td>-1:1</td>
<td></td>
<td>Un des codes erreurs suivants.</td>
</tr>
<tr class="even">
<td></td>
<td>a) Capability­Not­Supported­Error</td>
<td>0:1</td>
<td>+ Error</td>
<td>Erreur : fonctionnalité non prise en charge.</td>
</tr>
<tr class="odd">
<td></td>
<td>b) AccessNot­Allowed­Error</td>
<td>0:1</td>
<td>+Error</td>
<td>Erreur : le demandeur n'est pas autorisé à accéder au service ou aux
données demandés.</td>
</tr>
<tr class="even">
<td></td>
<td>c) NoInfoFor­TopicError</td>
<td>0:1</td>
<td>+Error</td>
<td>Erreur : une demande valide a été effectuée, mais le service ne
contient aucune donnée pour l'expression de rubrique demandée.</td>
</tr>
<tr class="odd">
<td></td>
<td>d) Allowed­Resource­Usage­Exceeded­Error</td>
<td>0:1</td>
<td>+Error</td>
<td>Erreur : une demande valide a été effectuée, mais la demande
dépasserait l'utilisation autorisée des ressources du client.</td>
</tr>
<tr class="even">
<td></td>
<td>e) OtherError</td>
<td>0:1</td>
<td>+Error</td>
<td>Erreur autre</td>
</tr>
<tr class="odd">
<td></td>
<td>➞ Description</td>
<td>0:1</td>
<td>➞ ErrorDescription</td>
<td>Description de l’erreur.</td>
</tr>
<tr class="even">
<td></td>
<td>ValidUntil</td>
<td>0:1</td>
<td>xsd:dateTime</td>
<td>Limite de validité des données.</td>
</tr>
<tr class="odd">
<td></td>
<td>Shortest­Possible­Cycle</td>
<td>0:1</td>
<td>Positive­Duration­Type</td>
<td>Intervalle minimum auquel les mises à jour peuvent être
envoyées.</td>
</tr>
<tr class="even">
<td></td>
<td>DefaultLanguage</td>
<td>0:1</td>
<td>Xsd:language</td>
<td>Langue par défaut des éléments de texte.</td>
</tr>
</tbody>
</table>

</div>

## Référentiel théorique

Le référentiel théorique est l’objet d’un accord entre les parties.

Il repose sur des échanges :

- non définis par le présent profil (NeTEx par exemple),

- ou à base de service Discovery (cf. partie dédiée).