# Exigences minimales

La loi n° 2019-1428 du 24 décembre 2019 d'orientation des mobilités
(LOM :
<https://www.legifrance.gouv.fr/dossierlegislatif/JORFDOLE000037646678>)
et, au niveau Européen, le Règlement Délégué (UE) 2017/1926 de La
Commission du 31 mai 2017 (complétant la directive 2010/40/UE du
Parlement européen et du Conseil en ce qui concerne la mise à
disposition, dans l'ensemble de l'Union, de services d'informations sur
les déplacements multimodaux) rendent obligatoire la mise à disposition,
quand elles existent, de certains types de données.

Le tableau ci-dessous résulte de l’analyse de la LOM et du règlement
délégué et fournit la liste des concepts concernés dans le présent
profil. Il sera donc nécessaire de fournir ces données pour être
conforme à la législation (il s’agit bien de mettre à disposition toutes
les données existantes dans les SI transport, et non de créer des
données qui n’existeraient pas encore sous forme informatique).

Les concepts présents dans les tableaux sont ceux directement référencés
à l’annexe du règlement européen Délégué (UE) 2017/1926 de La Commission
du 31 mai 2017
(<https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32017R1926&from=FR>)
qui impliquent d’autres concepts (soit par héritage soit par relation,
au sens UML des termes). Ces éléments d’héritage et de relations sont
présentés dans les profils, mais pas dans ce tableau.

De plus, les noms des catégories (colonnes Catégorie et Détail) ont été
conservés dans la langue originale du document (l’anglais) pour éviter
tout risque de confusion. Pour la même raison, les noms des concepts
concernés sont ceux de la version originale de Transmodel.

Pour certaines catégories de données, il peut arriver que les concepts
correspondants soient multiples, mais aussi qu’ils soient différents
suivant le niveau de précision porté par la donnée. La colonne
« Services à minima » correspond alors au minimum à fournir pour
répondre à la catégorie en question et les colonnes « Autres services »
décrivent des informations complémentaires qui, si elles sont utiles, ne
sont pas indispensables pour répondre à cette catégorie.

Il faut toutefois garder à l’esprit que toute information existante est
supposée être mise à disposition (que cela relève de la première ou de
la seconde colonne).

La première colonne reprend la notion de *niveau* tel qu’il est décrit
et utilisé par le règlement européen et a notamment une incidence sur le
calendrier de mise à disposition de la donnée (voir le règlement pour
plus de détails).

Les différents concepts présentés ne sont bien sûr pas détaillés dans ce
tableau mais dans le profil lui-même. C’est aussi dans la description du
profil que l’on trouvera les détails concernant les attributs
(obligatoire/facultatif, règles de remplissage, codification, etc.).
Pour ce qui est des attributs facultatifs, la règle reste que, pour les
objets ci-dessous, toute information disponible est supposée être
fournie (mais on ne crée pas d’information si elle n’est pas
disponible).

**Table 1 – Concepts relatifs à la LOM et à la Règlementation Européenne**

<table>
<thead>
<tr class="header">
<th><strong>Niveau</strong></th>
<th><strong>Catégorie</strong></th>
<th><strong>Détail</strong></th>
<th><strong>Service à minima</strong></th>
<th><p><strong>Autres</strong></p>
<p><strong>services</strong></p></th>
<th><strong>Commentaire</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>1</td>
<td><em><strong>Passing times, trip plans and auxiliary
information</strong></em></td>
<td>Disruptions (all modes)</td>
<td>General Message</td>
<td>Situation Exchange</td>
<td>Note : tout ce qui peut être échangé avec General Message peut aussi
l’être avec Situation Exchange: pour anticiper les évolutions à venir il
peut donc être préférable de tout de suite porter son choix sur
Situation Exchange.</td>
</tr>
<tr class="even">
<td><strong>1</strong></td>
<td><em><strong>Passing times, trip plans and auxiliary
information</strong></em></td>
<td>Real-time status information — delays, cancellations, guaranteed
connections monitoring (all modes)</td>
<td>General Message</td>
<td>Situation Exchange</td>
<td>Note : tout ce qui peut être échangé avec General Message peut aussi
l’être avec Situation Exchange: pour anticiper les évolutions à venir il
peut donc être préférable de tout de suite porter son choix sur
Situation Exchange.</td>
</tr>
<tr class="odd">
<td>1</td>
<td><em><strong>Passing times, trip plans and auxiliary
information</strong></em></td>
<td>Status of access node features (including dynamic platform
information, operational lifts/escalators, closed entrances and exit
locations — all scheduled modes)</td>
<td>General Message</td>
<td>Situation Exchange<br />
Facility Monitoring</td>
<td>Note : tout ce qui peut être échangé avec General Message peut aussi
l’être avec Situation Exchange: pour anticiper les évolutions à venir il
peut donc être préférable de tout de suite porter son choix sur
Situation Exchange.</td>
</tr>
<tr class="even">
<td><strong>2</strong></td>
<td><em><strong>Passing times, trip plans and auxiliary information (all
modes)</strong></em></td>
<td>Estimated departure and arrival times of services</td>
<td>Estimated Timetable</td>
<td></td>
<td><p>Stop Monitoring pour heure de départ ou de passage mais ne permet
pas de savoir l’heure d’arrivée.</p>
<p>Estimated Timetable pour une vue complète départ/arrivée.<br />
ATTENTION: la notion d'heure de départ/arrivée peut donner lieu à
débat</p></td>
</tr>
<tr class="odd">
<td><strong>2</strong></td>
<td><em><strong>Information service</strong></em></td>
<td>Availability of publicly accessible charging stations for electric
vehicles and refuelling points for CNG/LNG, hydrogen, petrol- and
diesel-powered vehicles</td>
<td>Facility Monitoring</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>2</td>
<td><em><strong>Availability check</strong></em></td>
<td>Car-sharing availability, bike sharing availability</td>
<td>Facility Monitoring</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>2</td>
<td><em><strong>Availability check</strong></em></td>
<td>Car parking spaces available (on and off-street), parking tariffs,
road toll tariffs</td>
<td>Facility Monitoring</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

### Services SIRI applicables

<table>
<colgroup>
<col style="width: 17%" />
<col style="width: 9%" />
<col style="width: 9%" />
<col style="width: 10%" />
<col style="width: 9%" />
<col style="width: 11%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 10%" />
</colgroup>
<thead>
<tr class="header">
<th>Service</th>
<th>Diffusion Inter Systèmes</th>
<th>Diffusion Terminaux Legers</th>
<th>Centrale de Mobilité</th>
<th>Diffusion dans les vehicules</th>
<th>Gestion des perturbations</th>
<th>Information PMR</th>
<th>Concentrateur</th>
<th>Directive EU</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Horaires planifiés</p>
<p>Production Timetable</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Horaires calculés</p>
<p>Estimated Timetable</p></td>
<td>Indispensable</td>
<td></td>
<td>Indispensable</td>
<td></td>
<td></td>
<td></td>
<td>Indispensable</td>
<td>Indispensable</td>
</tr>
<tr class="odd">
<td><p>Horaires planifiés à l’arrêt</p>
<p>Stop Timetable</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>Discovery Line</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Facultatif<a href="#fn1" class="footnote-ref" id="fnref1"
role="doc-noteref"><sup>1</sup></a></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Horaires calculés à l’arrêt</p>
<p>Stop Monitoring</p></td>
<td></td>
<td>Indispensable</td>
<td></td>
<td>Facultatif</td>
<td></td>
<td></td>
<td>Facultatif</td>
<td>Facultatif</td>
</tr>
<tr class="even">
<td>Discovery Stop</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Facultatif<a href="#fn2" class="footnote-ref" id="fnref2"
role="doc-noteref"><sup>2</sup></a></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Supervision des véhicules</p>
<p>Vehicle Monitoring</p></td>
<td></td>
<td></td>
<td></td>
<td>Indispensable</td>
<td></td>
<td></td>
<td>Facultatif</td>
<td></td>
</tr>
<tr class="even">
<td><p>Correspondances planifiées</p>
<p>Connection Timetable</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Correspondances calculées</p>
<p>Connection Monitoring</p></td>
<td></td>
<td></td>
<td></td>
<td>Facultatif</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Messagerie</p>
<p>General Messaging</p></td>
<td>Facultatif</td>
<td>Facultatif</td>
<td>Facultatif</td>
<td>Indispensable</td>
<td>Facultatif</td>
<td>Facultatif</td>
<td>Indispensable</td>
<td>Indispensable (uniquement si SX n’est par retenu)</td>
</tr>
<tr class="odd">
<td><p>Gestion des événements</p>
<p>Situation Exchange</p></td>
<td></td>
<td></td>
<td>Indispensable</td>
<td>Facultatif</td>
<td>Indispensable</td>
<td>Indispensable</td>
<td>Facultatif</td>
<td>Facultatif</td>
</tr>
<tr class="even">
<td><p>Etat des équipements</p>
<p>Facility Monitoring</p></td>
<td></td>
<td></td>
<td>Facultatif</td>
<td></td>
<td></td>
<td>Indispensable</td>
<td></td>
<td>Indispensable</td>
</tr>
</tbody>
</table>
<aside id="footnotes" class="footnotes footnotes-end-of-document"
role="doc-endnotes">
<hr />
<ol>
<li id="fn1"><p>En complément du Service ET<a href="#fnref1"
class="footnote-back" role="doc-backlink">↩︎</a></p></li>
<li id="fn2"><p>En complement du Service SM<a href="#fnref2"
class="footnote-back" role="doc-backlink">↩︎</a></p></li>
</ol>
</aside>

**Règles de gestion**

<table class="no_h">
<colgroup>
<col style="width: 4%" />
<col style="width: 95%" />
</colgroup>
<thead>
<tr class="header">
<th>CU-1</th>
<th>Si le service SX est disponible, toute information diffusée via GM
doit aussi l’être en SX</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>CU-2</td>
<td><p>Si le service SIRI SX est implémenté, GM ne devient qu'un service
pour compatibilité avec les systèmes ne sachant pas recevoir du SX.</p>
<p>SX devient la référence pour les informations circonstancielles et
doit donc contenir toutes les informations.</p></td>
</tr>
</tbody>
</table>