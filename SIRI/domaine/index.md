#  Domaine d’application

Le profil France de SIRI est un sous-ensemble de la norme SIRI 
(NF EN 15531-1 à 3 et CEN/TS 15531-4 à6) pour l'échange de données 
temps-réel (dynamiques) décrivant les services de transport public 
et leurs éléments associés.

Il permet de décrire et de structurer l'information temps-réel pour des
échanges structurés entre systèmes d'information ainsi que pour en 
proposer des présentations aux voyageurs.

Le profil France de SIRI s'applique pour tous les services de transport 
public, quel que soit leur mode d'exploitation. Plus particulièrement, cela 
couvre donc tout service de transport promu et disponible à l'ensemble 
des usagers, avec la possiblité que des restrictions portant sur les 
conditions d'accès ou d'usage desdits services.

Il recouvre donc tous les échanges pour : 
- Les transports réguliers tels que le transport ferroviaire (y compris ferroviaire 
  à grande vitesse, ferroviaire conventionnel et ferroviaire léger), le moyen de 
  transport par câble, les autocars longue distance, le transport maritime y compris les ferries, 
  le transport par voies navigables intérieures, les métros, les tramways, les bus, les trolleybus.

- Transports à la demande tels que le bus navette, le navire routier navette, les services de 
  trajet à la demande, le taxi, les voitures partagées, le covoiturage, la location de voitures, 
  les trajets partagés, les vélos partagés, les vélos en libre service, la location de vélos, 
  les trottinettes électriques.


Les objectifs de ce profil sont rappelés dans la suite de ce paragraphe.

## Pourquoi un profil normatif national

La mise en place d’un profil normatif répond au constat suivant :

- Les normes sont par nature et définition des documents consensuels, en
  particulier pour les documents de normalisations publiés par le CEN,
  définis dans un contexte international. Dans le cas des normes du
  CEN TC 278 WG3, cela signifie que d'une part elles prennent en compte
  de très nombreux besoins car elles ont été établies à un niveau
  européen, et d'autre part elles n'imposent pas une implémentation
  exhaustive immédiate, mais permettent une implémentation progressive
  et qui peut être limitée à un besoin bien identifié.

Ces normes prennent en compte des besoins d’implémentation qui vont
au-delà des besoins nationaux.

- La contrepartie de cette ouverture est que l'on peut facilement
  aboutir à des systèmes SIRI incompatibles alors même qu'ils respectent
  la norme : par exemple, pour peu qu'ils n'implémentent pas les mêmes
  services.

- Les documents normatifs sont bien souvent très détaillés et
  volumineux, rendant leur consultation et lecture difficiles.

- Des éléments proposés par la norme sont optionnels, lors de
  l’implémentation d’une application conforme à la norme il doit être
  décidé s’ils sont ou non utilisés.

- Les spécifications techniques SIRI sont issues de ces processus de
  normalisation internationaux. Ils intègrent donc des mécanismes répondant 
  à des besoins nationaux (allemands ou suisses, par exemple). Y sont aussi 
  intégrés des mécanismes pour faciliter la compatibilité avec des standards
  nationaux préexistants (ex. NEPTUNE en France, TransXChange en Grande-Bretagne, 
  NOPTIS en Suède).

La norme SIRI recommande donc l'établissement d'un « Local Agreement »
ou profil SIRI, qui permettra de contraindre et restreindre son
implémentation dans le cadre d'un échange donné – ici, dans le cas
présent, au niveau national français.

## Qualité et Cohérence des données

Un des objectifs du profil est de simplifier et d’améliorer
l’interopérabilité. L’interopérabilité ne peut être atteinte uniquement
sur la base de la conformité au profil sans s’assurer de la qualité des
données véhiculées : cohérence des données, conforme au format et
decrivant la réalité.

En conséquence le profil doit être accompagné d’un ensemble de règles de
cohérence et de qualité spécifiquement conçues pour la mise en œuvre du
profil SIRI. Le respect des règles ne garantie cependant pas à 100% la
qualité d’un jeu de données mais va permettre de minimiser les problèmes
de cohérence.