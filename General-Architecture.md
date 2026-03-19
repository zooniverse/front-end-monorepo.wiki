# front-end-monorepo (FEM)

FEM is the frontend to the [Zooniverse website](https://www.zooniverse.org). It is a rebuild of Panoptes-Front-End with additional features.

## Next.js Apps

ADR 2 briefly explains how FEM was initialized. At the Zooniverse Team Meeting April 2018, it was decided that Panoptes-Front-End (PFE) would be broken up into modular libraries and apps inside a monorepo. NextJS was chosen as the SSR framework, and an emphasis on modular code instead of monoliths was mentioned in [CONTRIBUTING.md](http://contributing.md). 

Beyond the mentioned guidelines, there’s not much “big picture” documentation from the initial discussions about FEM’s broader architecture plan. What follows in this wiki is an overview of the evolution of apps and libraries in FEM, its current architecture, and guiding principles for development of its architecture during the continued migration of the Zooniverse routes from PFE to FEM.

### Why two NextJS apps?

The two FEM NextJS apps are described in detail below. app-project is a legacy Pages Router and app-root is a modern App Router. They handle different routes on the Zooniverse website.

Due to the lack of big picture documentation from the initialization of FEM, it’s now up to the current dev team to decide whether to continue with multiple NextJS apps or to consolidate to one.

Scenario 1: Consolidate to app-root

- app-root’s App Router would handle all routes on the Zooniverse website.
- app-root would control all “context providers” such as signed-in user, UI theme, and other user-specific preferences that could eventually be applied to the entire site (like language preference).
- The scenario would require us to convert app-project first to an App Router, and then extract its contents to a library (lib-project), and finally consume lib-project in app-root.
- The advantage to this scenario is that all webpages would eventually use the same context provider strategy and only one app would be deployed by devOps.

Scenario 2: Keep two separate NextJS apps

- The advantage here is less dev time toward refactoring. For instance, the reason we didn’t consolidate to one app at the initialization of app-root is simply because of the amount of work required to modernize app-project’s code to the latest NextJS features, and split out the UI components to their own FEM library.
- Even if we keep two NextJS apps in FEM, ideally app-project will be converted from a Pages Router to an App Router.

Some discussion on this topic is documented in Discussion #5089 from the User Stats & Group effort in ‘23/’24. The outcome was ..

(To edit once officially decided) Read more about the planned NextJS architecture in ADR ?