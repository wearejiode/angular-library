# 🧩 Angular Component Library

**Public showcase:** [library.jiode.one](https://library.jiode.one/)  
**Original source:** [wearejiode/angular-library](https://github.com/wearejiode/angular-library)  
**Project study:** [Angular Component Library App](https://blog.jiode.one/angular-library/)

An Angular component sandbox for experimenting with reusable controls, cards, visual effects, and page-level interactions.

## Original local application and public showcase

This repository contains the original **local Angular + Express + PostgreSQL application**. Its Angular client is in `portfolio/`; its Node backend is in `myapp-backend/`. The client expects a local API at `http://localhost:3000/components`.

The public site at [library.jiode.one](https://library.jiode.one/) is a separate, read-only restoration using four surviving implementations: **Flex Search**, **Zero V1 Flexcard**, **Loading Spinner Circle**, and **Grid Background**. Its small catalog describes those source components; it is not a recovered copy of the original database. The public restoration does not require visitors to run the local backend.

## Search architecture

One of my favorite parts is separating the search field from what it searches:

1. A reactive-form component collects the query.
2. Angular injects a shared, root-provided `FlexSearchService`.
3. The service publishes the search object through an RxJS observable.
4. The consuming page applies its own filtering rules.

The original catalog searches component names, descriptions, and information. This keeps catalog-specific matching out of the reusable input control. The restoration retains that architecture while improving input cleanup and literal matching.

## Repository structure

```text
portfolio/       Angular frontend and component source
myapp-backend/   Express API using pg and Sequelize
Assets/         Project assets
```

## Run the original application locally

Prepare a local PostgreSQL database and the connection/schema expected by the backend before starting it. This is a local development project, not a JSON mock-data server.

In one terminal:

```bash
cd myapp-backend
npm ci
node server.js
```

The backend package does not define an `npm start` command; `server.js` is its checked-in entry point.

In a second terminal:

```bash
cd portfolio
npm ci
npm start
```

To build the Angular frontend, run `npm run build` from `portfolio/`. Its package also includes the original Jasmine/Karma test setup. These instructions describe the checked-in local application, rather than the separately hosted showcase restoration.

## Scope

The repository contains Angular 19, TypeScript, RxJS, component-scoped CSS, reactive forms, routing, and an Express/PostgreSQL backend. Design-system documentation, theming, favorites, and other expansion ideas should be treated as future work unless demonstrated by an individual implementation.

## Related work and contact

[Jiode projects](https://jiode.one/projects/) · [Art App](https://art.jiode.one/) · [Jiode Journal](https://blog.jiode.one/)  
[LinkedIn](https://www.linkedin.com/in/fahrnbach/) · [love@jiode.one](mailto:love@jiode.one)

> “Code is craft. Design is empathy. My goal is to bridge the two.”
