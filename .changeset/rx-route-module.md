---
"filesystem-routing": minor
---

Support ReactiveScript (`.rx`) pages. `fileRoutes({ rx: true })` writes the route table as an `.rx` module, `src/routes.gen.rx`, whose `Routes` component the app renders. A `.rx` file is a page when it has an `export default component`.
