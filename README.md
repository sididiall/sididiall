<p align="center">
  <a href="https://neotechlab.tech"><img src="https://neotechlab.tech/brand/neotech-logo-horiz.png" alt="Neotech Lab" width="360"></a>
</p>

# Sidi Diall · Neotech Lab

> **Votre logiciel sur mesure, livré à la vitesse de l'IA.**

[![Portfolio](https://img.shields.io/badge/Portfolio-sididiall.neotechlab.tech-0A66C2?style=flat-square)](https://sididiall.neotechlab.tech)
[![Neotech Lab](https://img.shields.io/badge/Studio-neotechlab.tech-111111?style=flat-square)](https://neotechlab.tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sidi%20Diall-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sidi-diall-31658b58)
[![LinkedIn Neotech Lab](https://img.shields.io/badge/LinkedIn-Neotech%20Lab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/146294925)
[![Facebook](https://img.shields.io/badge/Facebook-Neotech%20Lab-1877F2?style=flat-square&logo=facebook&logoColor=white)](https://www.facebook.com/1391596734034342)
[![Instagram](https://img.shields.io/badge/Instagram-neotechlab.tech-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/neotechlab.tech)
[![TikTok](https://img.shields.io/badge/TikTok-neotechlab.tech-000000?style=flat-square&logo=tiktok&logoColor=white)](https://www.tiktok.com/@neotechlab.tech)
[![Upwork](https://img.shields.io/badge/Upwork-Freelance-14A800?style=flat-square&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~01ddb3522b45a6f50e)
[![CV](https://img.shields.io/badge/CV-PDF-555555?style=flat-square)](https://sididiall.neotechlab.tech/cv/out/cv-sidi-diall.pdf)

Bonjour, je suis **Sidi Diall**, développeur full stack freelance, architecte SI et fondateur de **[Neotech Lab](https://neotechlab.tech)**.
Depuis **10 ans**, je mets des applications en production, d'abord en agence à Bordeaux, puis en indépendant depuis Bamako, au Mali, pour des clients en Afrique et en Europe, sur place ou à distance.

Mon métier consiste à transformer un problème métier concret en un outil qui tourne en production. Une saisie manuelle qui coûte des heures chaque semaine, une boîte mail qui déborde, des données éparpillées dans trois logiciels qui ne se parlent pas : c'est là que je commence. J'écoute d'abord comment l'équipe travaille, je cadre, puis je livre par petites étapes que l'on peut voir et tester.

_Full stack freelance developer and IT architect, founder of Neotech Lab. 10 years shipping production software, first in a Bordeaux agency, then independently from Bamako, Mali. Custom business apps, AI agents and automation, servers and DevOps._

| 10 ans | 20+ | 100 % |
| :---: | :---: | :---: |
| d'expérience en agence et en freelance | projets livrés | du code source remis au client |

---

## Réalisations

Une sélection de projets livrés. Le code des clients reste privé, les sites sont en ligne.

| Projet | Client | Ce que j'ai construit | Lien |
| --- | --- | --- | --- |
| **IP Sciences Mali** | Organisme de formation | Plateforme Laravel 12 : comptes avec récupération, catalogue de cours et modules, rôles apprenant, formateur et admin, suivi de progression, notifications | [ipsciences-mali.net](https://ipsciences-mali.net) |
| **Neotech Lab** | Mon studio | Site vitrine et portail client authentifié (suivi des projets, devis, échanges), formulaires avec notifications, base PostgreSQL sauvegardée, déploiement et supervision sur VPS | [neotechlab.tech](https://neotechlab.tech) |
| **SITCO** | Transport et logistique, Bamako | Site vitrine, pages de services, back-office des demandes avec suivi de statut, formulaires de devis reliés au back-office | [sitco.global](https://sitco.global) |
| **Vega Distrib** | Distribution de produits | Catalogue par famille et référence, parcours de demande de devis, SEO par catégorie, images optimisées pour le mobile | [vegadistrib.com](https://vegadistrib.com) |
| **Magic Garden** | Crèche et école maternelle, Bamako | Site vitrine, pages par tranche d'âge, galerie photo, formulaire de préinscription, SEO local, domaine et certificat | [magicgardenbko.com](https://magicgardenbko.com) |
| **OthentiC** | Location de décor événementiel | Catalogue produits avec recherche, parcours de demande de location avec dates et récapitulatif, formulaires de devis, SEO | [othentic.fr](https://othentic.fr) |
| **GRB Bénin** | Cabinet de conseil RH | Site vitrine, références et méthodologie, parcours candidat avec dépôt de CV, prise de rendez-vous | [détails](https://sididiall.neotechlab.tech/missions.html#grb-benin) |
| **GRM RH** | Cabinet RH | Responsable technique : serveur, déploiement, délivrabilité des e-mails (DNS, SPF, DKIM), cloud Microsoft (comptes, partage, sauvegardes), sécurité des accès, formation des équipes | – |

Toutes les missions sont détaillées sur **[sididiall.neotechlab.tech/missions](https://sididiall.neotechlab.tech/missions.html)**.

---

## Mon système de travail

Je ne fais pas que livrer des outils à mes clients : je travaille moi-même avec un système d'agents IA que j'ai construit et que je fais évoluer chaque semaine. Le code reste privé, voici ce qu'il fait.

### AI Ecosystem : un écosystème d'agents
- **Agent RAG** : recherche sémantique dans une base PostgreSQL avec pgvector, ingestion de documents en ligne de commande
- **Agent cognitif** orchestré avec **LangGraph** : planifier, récupérer, coder, tester, critiquer, puis revue humaine
- **Routeur LLM** avec bascule automatique entre plusieurs fournisseurs de modèles, et alertes quand un modèle tombe
- **Sandbox Docker** pour exécuter en isolement les tests que l'agent génère
- **API REST Fastify** pour interroger l'agent, ingérer des documents et suivre les tâches

### Une équipe d'agents spécialisés
Sur OpenCode, chaque agent a un rôle précis : **architecte, backend, frontend, DevOps, QA, relecteur, documentation**, plus une équipe d'assistants (code, ops, recherche, support). Ils partagent des skills maison (identité de marque, design system, bannières) et des serveurs MCP (Figma, Chrome DevTools).

### Le poste de pilotage
**[agentic-os-replica](https://github.com/sididiall/agentic-os-replica)** affiche ce que font mes agents et ce qu'ils coûtent : consommation par agent, par session et par modèle, kanban des tâches, API en lecture seule, 75 tests.

### Automatisations et infrastructure
- Workflows **n8n** : veille, récapitulatifs quotidiens par projet, tri et notification des e-mails
- Serveur **Linux VPS** en conteneurs Docker, reverse proxy nginx, certificats Let's Encrypt
- Gestion d'entreprise auto-hébergée avec **Dolibarr**, analytics auto-hébergé avec **Umami**
- Messagerie professionnelle sur domaine propre, authentifiée (SPF, DKIM, DMARC)

---

## Ce que je propose

- **Applications métier sur mesure :** back-offices avec comptes, rôles, données et exports, plateformes SaaS et MVP livrés en sprints
- **Automatisation et agents IA :** extraction de documents, devis et factures, tri des e-mails, qualification de tickets. L'humain valide avant tout envoi, chaque action est tracée
- **Intégration API, CRM et ERP :** connexion des outils entre eux, fin des ressaisies
- **Infrastructure et serveurs :** VPS Linux, conteneurs, pipelines, TLS, DNS, e-mail authentifié
- **Sites vitrines et e-commerce :** WordPress, PrestaShop ou sur mesure, SEO technique, maintenance sur plusieurs années
- **Audit technique, design UI/UX, identité de marque et formation des équipes**

---

## Stack

| Domaine | Outils |
| --- | --- |
| Langages | TypeScript, JavaScript, PHP, Python, SQL |
| Front-end | React, Next.js (rendu serveur) |
| Back-end | Node.js, Fastify, Laravel 12, Drizzle ORM |
| Données | PostgreSQL, pgvector, Supabase, SQLite |
| IA et automatisation | LangGraph, RAG, routage multi-modèles, MCP, OpenCode, n8n |
| Infrastructure | Docker, Linux VPS, nginx, Let's Encrypt, Vercel |
| CMS et e-commerce | WordPress, PrestaShop |
| Qualité | tests unitaires et d'intégration, revue de code, documentation technique |

---

## Parcours

- **Neotech Lab**, fondateur, Bamako et à distance : studio de développement sur mesure, automatisation et agents IA
- **Freelance**, Bamako : SITCO, Vega Distrib, IP Sciences Mali, Magic Garden, GRB Bénin, GRM RH
- **FAMIB**, développeur web, Bamako, 2020 à 2021 : socle technique des applications internes, modélisation des données, conventions de code et de revue, documentation
- **YABAWT**, agence de stratégie digitale, Bordeaux, 2016 à 2019 : sites clients sous WordPress, intégration, SEO, tests, audit de sécurité transverse avec plan de corrections
- **Master Architecte Informatique et Systèmes d'Information**, INGESUP Bordeaux Ynov Campus, 2018

Le dossier complet est en ligne : [CV](https://sididiall.neotechlab.tech/cv/out/cv-sidi-diall.pdf) · [dossier de présentation](https://sididiall.neotechlab.tech/dossier/out/dossier-sidi-diall.pdf).

---

## Comment je travaille

1. **Cadrage en 48 h** : ateliers pour comprendre le métier, spécifications fonctionnelles et techniques.
2. **Sprints de 2 semaines** : une démonstration à chaque fin de sprint, vous voyez le produit avancer.
3. **Tests et livraison** : recette avec vos équipes, documentation, mise en production accompagnée.
4. **Production suivie** : TLS, sauvegardes, supervision, correctifs et mises à jour de sécurité.
5. **Code remis à 100 %** : vous êtes propriétaire de votre code et de vos données, sans enfermement chez un prestataire.

---

## Open source

- **[agentic-os-replica](https://github.com/sididiall/agentic-os-replica)** : poste de pilotage d'agents sur OpenCode, lecture seule, 75 tests
- **[prompt-reformulateur](https://github.com/sididiall/prompt-reformulateur)** : extension OpenChamber qui transforme une demande brute en prompt structuré, 158 tests

---

## Travaillons ensemble

Vous avez un processus qui vous fait perdre du temps, un outil à construire ou un système à fiabiliser ?
Décrivez-moi votre besoin, je vous réponds rapidement.

- Portfolio : [sididiall.neotechlab.tech](https://sididiall.neotechlab.tech)
- Studio : [neotechlab.tech](https://neotechlab.tech) · [études de cas](https://neotechlab.tech/cas) · [méthodologie](https://neotechlab.tech/methodologie) · [contact](https://neotechlab.tech/contact)
- LinkedIn : [Sidi Diall](https://www.linkedin.com/in/sidi-diall-31658b58)
- Upwork : [profil freelance](https://www.upwork.com/freelancers/~01ddb3522b45a6f50e)
- Réseaux Neotech Lab : [LinkedIn](https://www.linkedin.com/company/146294925) · [Facebook](https://www.facebook.com/1391596734034342) · [Instagram](https://www.instagram.com/neotechlab.tech) · [TikTok](https://www.tiktok.com/@neotechlab.tech)
- E-mail : contact@neotechlab.tech
