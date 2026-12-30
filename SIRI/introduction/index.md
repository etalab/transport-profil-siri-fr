---
title: "SIRI - Profil France v2.0"
date: 2027-03-12T00:00:00+00:00
draft: false
tags: ["SIRI"]
autonumbering: true
---

# Avant-propos et introduction

## Avant-propos

L’harmonisation des pratiques dans l’échange des données temps-réel relatives aux
offres de mobilité est essentielle :

- pour l’usager, aux fins d'organisation de leurs trajets en fonction 
  de l'état en temps réel des offres de transport proposées par 
  les autorités organisatrices et opérateurs de transports ;

- pour les autorités organisatrices, de manière à fédérer des informations 
  homogènes venant de chacun des opérateurs de transport qui travaillent pour elles.
  L’harmonisation des échanges, et en particulier le présent profil,
  pourra le cas échéant être imposée par voie contractuelle. Cette
  homogénéité des formats d’information permet d’envisager la mise en
  place de systèmes d’information multimodaux, produisant une information
  globale de l’offre de transports sur un secteur donné, et garantir le
  fonctionnement des services d’information, en particulier des
  calculateurs d’itinéraires, et la cohérence des résultats, que ces
  services soient directement intégrés dans ces systèmes d’information
  multimodaux ou qu’ils puisent leurs informations sur des bases de
  données réparties ;

- pour les opérateurs, qui pourront utiliser ce profil comme format d’échange pour
  leurs systèmes d’aide à l’exploitation, leurs systèmes d’information voyageur 
  (information planifiée et information temps réel), et leurs systèmes 
  d'analyse de performance de leur offres de transport ;

- pour les industriels et développeurs pour pérenniser et fiabiliser leurs
  investissements sur les formats d’échanges implémentés par les systèmes
  qu’ils réalisent, tout en limitant fortement l’effort de spécification
  lié aux formats d’échange.

Ce profil est le fruit de la collaboration entre les différents
partenaires des autorités organisatrices de transports, opérateurs,
industriels, développeurs de solutions et de systèmes informatiques, et
associations d'usagers ayant pour objet l’aide à l’exploitation du
transport public et l’information des voyageurs. 

Il a pour objet de présenter le profil d’échange français de SIRI : "format de
référence pour l'échange de données temps-réel des réseaux de transport public" 
(issu des travaux *SIRI* et *Transmodel* côté CEN) qui aujourd’hui fait consensus 
dans les groupes de normalisation suivants :
- CN03, Commission Nationale de normalisation pour le transport public ;
- GT7, Groupe de travail dédié à l'information voyageur et à l'exploitation des services de mobilité.

Ce document a été validé et publié comme suit :
- travaux de révision : 2025-2027
- date de validation en CN03 : 12 mars 2027
- date de publication : 12 mars 2027

## Introduction

La norme SIRI (Service Interface for Real time Information) définit le
protocole d’échange de l’information temps-réel pour les transports
publics (au format XML). SIRI se base sur le modèle de données de
référence du transport public : Transmodel (EN 12896 series). 

SIRI a pour référence NF EN 15531 parties 1 à 3 et CEN/TS parties 4 à 6. 
SIRI se décompose en six parties : 

- Partie 1 : Context and framework

- Partie 2 : Communications infrastructure

- Partie 3 : Functional service interfaces

- Partie 4 : Functional service interfaces - Facility Management

- Partie 5 : Functional service interfaces - Situation Exchange

- Partie 6 : Functional service interfaces - Control Action


Le groupe de travail français, CN03/GT7 (miroir des groupes européen CEN
TC278 WG3 SG7 et SG9), a adopté le format d’échanges NeTEX (CEN/TS 16614 series)v 
comme base pour les échanges de données théoriques de transport en commun. 
Le standard NeTEx aborde essentiellement les aspects planifiés des services de 
transport public et de leurs aménagements.

Afin de fournir aux transporteurs et aux industriels un cadre normalisé
pour l’échange de données concernant l’information temps-réel, le CEN
TC278 WG3 SG7 a décidé de lancer le projet SIRI (Service Interface
for Realtime Information) dès 2004.

Aujourd’hui, la norme SIRI version 2.3 peut servir de base à toute
implémentation des échanges de données temps-réel, elle assure une
compatibilité ascendante avec la version 2.2 qu'elle précise et lui
ajoute quelques fonctions et attributs issus des retours d'expérience de
mise en œuvre de la version 2.2.

Ce document est le profil France de SIRI (également appelé « local agreement 
SIRI France »), soit la déclinaison de la norme européenne SIRI aux besoins 
métiers français. Il contient tous les éléments nécessaires à sa compréhension, 
mais ne propose ni une réécriture ni une traduction de l'ensemble des documents 
normatifs SIRI.

Le lecteur devra donc se référer à la norme quand cela sera 
nécessaire, en particulier au niveau technique avant d'envisager 
toute implémentation de SIRI.

D'autre part, l'ensemble de la terminologie utilisée dans ce document
est celle de SIRI version 2.3, et par voie de conséquence de Transmodel version 6.2.

Le lecteur est donc invité à se référer au document Transmodel pour de 
plus amples précisions sur la terminologie, les concepts ou modèles de 
données sous-jacents.

Dans le document, les règles propres au profil sont présentées sur
<span class="mark">fond gris</span>. Les autres règles ont plus un rôle
d'explication, d'accompagnement ou de recommandation.

Ce document est structuré comme suit :

- Domaine d’application
- Références normatives
- Exigences minimales
- Termes & Définitions
- Abréviations
- Cas d'usages
- Modalités d'échanges
- Liens avec NeTEx
- Service SIRI : Discovery
- Service SIRI : Estimated Timetable (ET)
- Service SIRI : Stop Monitoring (SM)
- Service SIRI : Connection Monitoring (CM)
- Service SIRI : Vehicle Monitoring (VM)
- Service SIRI : General Message (GM)
- Service SIRI : Facility Monitoring (FM)
- Service SIRI : Situation Exchange (SX)
- Service SIRI : Control Actions (CA)
- Annexe informative : Service SIRI : Production Timetable (PT)

**NOTE IMPORTANTE** : Le profil France est un sous-ensemble de la norme SIRI 
et ne possède pas de schéma XML (XSD) dédié. Pour toute validation de fichiers, 
se référer à la XSD de SIRI dans sa version v2.3 disponible sur [GitHub](https://github.com/TransmodelEcosystem/SIRI/releases/tag/v2.3).

*<u>À noter</u>* : les extraits de normes figurant dans cet ouvrage sont
reproduits avec l’accord de l’AFNOR. Seul le texte original et complet
de la norme telle que diffusée par l'AFNOR – accessible via le site
internet www.afnor. org – possède une valeur normative.

<style type="text/css" rel="stylesheet">
/* moved down a bit to ensure top-level preview does not show this */
/* ultimately this will have to move to main.css in transport-normes-site */
mark, .mark { background-color: #d7d7d7; }
.m_hub { background-color: #00FF00; }
.m_excl { background-color: #55FFFF; }
.m_red { color: #FF0000; }
.no_h th { font-weight: normal;}
</style>