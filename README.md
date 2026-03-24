# OpenG7 Clinical Workforce Exchange

![OpenG7 Clinical Workforce Exchange](assets/openg7-clinical-workforce-exchange.png)

Open-source platform for coordinating specialized clinical workforce capacity across regions, facilities, and urgent operational needs.

## Investor Pitch

OpenG7 Clinical Workforce Exchange turns fragmented workforce visibility into a usable coordination layer. Instead of relying on siloed staffing requests, spreadsheets, and improvised escalation, teams get a shared product surface for identifying shortages, surfacing available expertise, and planning interregional reinforcement.

Funding this repository helps deliver:
- Decision-grade visibility across shortages, skills, coverage risks, and reinforcement opportunities
- A vendor-neutral stack built on Angular, shared API contracts, and open workforce models
- Faster staffing coordination through structured requests, matching, and alerting workflows
- A stronger bridge between operations teams, regional planners, and partner institutions

Near-term funding unlocks:
- Better skill and specialization mapping
- Stronger shortage and coverage risk indicators
- More resilient coordination workflows, filters, and search
- Hardening of tooling for real-world workforce exchange and support requests

How to support:
- GitHub Sponsors
- Pilot partnerships
- Public-sector collaboration
- Workforce and institutional partnerships
- In-kind infrastructure or expert review

---

**Languages:** [English](#english) | [Français](#francais)

<a id="english"></a>

## English

### What it is

OpenG7 Clinical Workforce Exchange is an open-source repository for a specialized workforce coordination platform. It helps reveal where expertise is available, where shortages are emerging, and how support can be mobilized across regions and facilities.

The repository is intended to support:
- an Angular front-end for shortage monitoring, staffing requests, exchange views, and dashboards
- shared contracts for roles, skills, shortages, assignments, and availability windows
- operator-facing workflows for support requests, matching, and reinforcement planning
- documentation for governance, staffing signals, and policy boundaries

This project is not a payroll system and not a credentialing authority. It is a coordination and visibility layer.

### Why it exists

Health workforce strain is often made worse by fragmented visibility: unclear availability, uneven shortage reporting, reactive escalation, and weak shared awareness of specialized skills across the network.

OpenG7 Clinical Workforce Exchange exists to provide:
- a unified surface for viewing workforce capacity and shortage signals
- structured matching between urgent needs and available expertise
- reusable contracts, selectors, and orchestration patterns
- a documented foundation that can evolve across professions and jurisdictions

### What it enables

- Specialized role and skill inventories
- Regional shortage views
- Reinforcement request workflows
- Availability and deployment matching
- Coverage risk monitoring
- Exchange and support corridor visibility

### Repository Structure

- `src/app/core/`: app bootstrap, providers, config, routing, guards
- `src/app/shared/`: UI primitives, helpers, reusable models
- `src/app/features/clinical-workforce-exchange/`: workforce exchange domain
- `src/app/features/clinical-workforce-exchange/pages/`: page-level shells
- `src/app/features/clinical-workforce-exchange/components/`: dashboards, shortage lists, requests, matching views
- `src/app/features/clinical-workforce-exchange/data-access/`: API clients, adapters, workforce DTOs
- `src/app/features/clinical-workforce-exchange/store/`: global state integration when needed
- `src/app/features/clinical-workforce-exchange/signals/`: local signal-first orchestration
- `docs/`: onboarding, architecture, staffing models, roadmap
- `packages/contracts/`: shared contracts and validation schemas
- `infra/`: deployment and infrastructure manifests

### Suggested Front-End Surfaces

- `src/app/features/clinical-workforce-exchange/pages/clinical-workforce-page.component.ts`
- `src/app/features/clinical-workforce-exchange/components/shortage-board/shortage-board.component.ts`
- `src/app/features/clinical-workforce-exchange/components/workforce-map/workforce-map.component.ts`
- `src/app/features/clinical-workforce-exchange/components/reinforcement-request-form/reinforcement-request-form.component.ts`
- `src/app/features/clinical-workforce-exchange/components/match-results/match-results.component.ts`
- `src/app/features/clinical-workforce-exchange/components/coverage-risk-panel/coverage-risk-panel.component.ts`

### Getting Started

1. Enable Corepack and verify Yarn:
   ```bash
   corepack enable
   yarn --version
   ```
2. Install dependencies:
   ```bash
   yarn install
   ```
3. Create a local environment file if needed:
   ```bash
   cp .env.example .env.local
   ```
4. Start the web application:
   ```bash
   yarn dev
   ```
5. Run tests:
   ```bash
   yarn test
   ```

Useful repo-level scripts:
- `yarn dev`
- `yarn test`
- `yarn test:e2e`
- `yarn lint`
- `yarn typecheck`
- `yarn build`

Detailed guides live in `docs/`:
- `docs/getting-started.md`
- `docs/architecture.md`
- `docs/workforce-model.md`
- `docs/operations.md`
- `docs/roadmap.md`

### Workforce Coordination Surfaces

The platform is expected to support operator surfaces for staffing and reinforcement planning.

Examples:
- shortage heatmaps
- skill and specialization directories
- reinforcement request flows
- coverage risk dashboards
- deployment and support tracking

### Where does code live?

- Use `src/app/features/clinical-workforce-exchange/` for domain UI and orchestration
- Keep local state signal-first in components and feature signals
- Use `src/app/features/clinical-workforce-exchange/store/` only for global needs
- Put shared staffing contracts in `packages/contracts/`
- Keep governance and non-goals documented in `docs/`

### Contributing

Read `CONTRIBUTING.md` for workflow, checks, and security expectations.
The code of conduct in `CODE_OF_CONDUCT.md` applies to all community spaces.
Support and governance details live in `SUPPORT.md`.

Community first steps:
- Use issue and PR templates
- Add screenshots for visible UI changes
- Document any workforce, privacy, or governance impact
- Prefer measurable and testable workflow increments

### License & Security

- License: MIT (`LICENSE`)
- Responsible disclosure: see `SECURITY.md`

---

<a id="francais"></a>

## Français

### Ce que c'est

OpenG7 Clinical Workforce Exchange est un dépôt open source pour une plateforme de coordination de la main-d’œuvre clinique spécialisée. Il aide à rendre visibles les expertises disponibles, les pénuries émergentes et les possibilités de soutien entre régions et établissements.

Le dépôt a pour but de soutenir :
- un front Angular pour le suivi des pénuries, les demandes de renfort, les vues d’échange et les tableaux de bord
- des contrats partagés pour les rôles, compétences, pénuries, affectations et fenêtres de disponibilité
- des parcours opérateurs pour les demandes de soutien, l’appariement et la planification de renfort
- une documentation sur la gouvernance, les signaux de dotation et les frontières de politique

Ce projet n’est ni un système de paie ni une autorité de credentialing. C’est une couche de coordination et de visibilité.

### Pourquoi ce projet existe

La pression sur la main-d’œuvre en santé est souvent aggravée par une visibilité fragmentée : disponibilités floues, signalement inégal des pénuries, escalade réactive et faible conscience partagée des compétences spécialisées dans le réseau.

OpenG7 Clinical Workforce Exchange sert à fournir :
- une surface unifiée pour voir la capacité de main-d’œuvre et les signaux de pénurie
- un appariement structuré entre besoins urgents et expertises disponibles
- des contrats, sélecteurs et patterns d’orchestration réutilisables
- une base documentée qui peut évoluer à travers les professions et juridictions

### Ce que ça permet

- Inventaires de rôles et compétences spécialisées
- Vues de pénurie par région
- Workflows de demande de renfort
- Appariement selon disponibilité et déploiement
- Suivi du risque de couverture
- Visibilité sur les corridors d’échange et de soutien

### Structure du dépôt

- `src/app/core/` : bootstrap applicatif, providers, configuration, routing, guards
- `src/app/shared/` : primitives UI, helpers, modèles réutilisables
- `src/app/features/clinical-workforce-exchange/` : domaine de l’échange de main-d’œuvre clinique
- `src/app/features/clinical-workforce-exchange/pages/` : shells de pages
- `src/app/features/clinical-workforce-exchange/components/` : tableaux de bord, listes de pénuries, demandes, vues d’appariement
- `src/app/features/clinical-workforce-exchange/data-access/` : clients API, adaptateurs, DTOs main-d’œuvre
- `src/app/features/clinical-workforce-exchange/store/` : intégration d’état global au besoin
- `src/app/features/clinical-workforce-exchange/signals/` : orchestration locale signal-first
- `docs/` : onboarding, architecture, modèles de dotation, roadmap
- `packages/contracts/` : contrats partagés et schémas de validation
- `infra/` : manifests de déploiement et infrastructure

### Surfaces front-end suggérées

- `src/app/features/clinical-workforce-exchange/pages/clinical-workforce-page.component.ts`
- `src/app/features/clinical-workforce-exchange/components/shortage-board/shortage-board.component.ts`
- `src/app/features/clinical-workforce-exchange/components/workforce-map/workforce-map.component.ts`
- `src/app/features/clinical-workforce-exchange/components/reinforcement-request-form/reinforcement-request-form.component.ts`
- `src/app/features/clinical-workforce-exchange/components/match-results/match-results.component.ts`
- `src/app/features/clinical-workforce-exchange/components/coverage-risk-panel/coverage-risk-panel.component.ts`

### Pour commencer

1. Activez Corepack et vérifiez Yarn :
   ```bash
   corepack enable
   yarn --version
   ```
2. Installez les dépendances :
   ```bash
   yarn install
   ```
3. Créez un fichier d’environnement local au besoin :
   ```bash
   cp .env.example .env.local
   ```
4. Lancez l’application web :
   ```bash
   yarn dev
   ```
5. Lancez les tests :
   ```bash
   yarn test
   ```

Scripts utiles à la racine :
- `yarn dev`
- `yarn test`
- `yarn test:e2e`
- `yarn lint`
- `yarn typecheck`
- `yarn build`

Guides détaillés dans `docs/` :
- `docs/getting-started.md`
- `docs/architecture.md`
- `docs/workforce-model.md`
- `docs/operations.md`
- `docs/roadmap.md`

### Surfaces de coordination de main-d’œuvre

La plateforme vise à supporter des surfaces opérateurs pour la planification de dotation et de renfort.

Exemples :
- heatmaps de pénuries
- répertoires de compétences et spécialisations
- parcours de demande de renfort
- tableaux de bord de risque de couverture
- suivi de déploiement et de soutien

### Où vit le code ?

- Utilisez `src/app/features/clinical-workforce-exchange/` pour l’UI métier et l’orchestration
- Gardez l’état local en signal-first dans les composants et signaux métier
- Utilisez `src/app/features/clinical-workforce-exchange/store/` seulement pour les besoins réellement globaux
- Placez les contrats de dotation partagés dans `packages/contracts/`
- Conservez la gouvernance et les non-objectifs dans `docs/`

### Contribuer

Lisez `CONTRIBUTING.md` pour le workflow, les vérifications et les attentes de sécurité.
Le code de conduite dans `CODE_OF_CONDUCT.md` s’applique à tous les espaces communautaires.
Les détails de support et de gouvernance sont dans `SUPPORT.md`.

Premiers pas communautaires :
- utilisez les templates d’issues et de PR
- ajoutez des captures pour les changements UI visibles
- documentez tout impact main-d’œuvre, confidentialité ou gouvernance
- privilégiez des incréments mesurables et testables

### Licence & sécurité

- Licence : MIT (`LICENSE`)
- Divulgation responsable : voir `SECURITY.md`
