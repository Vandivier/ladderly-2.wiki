# Ladderly Docs Home

TODO: implement DEV SOP here. Maybe when it gets bigger split into several docs pages.

### Design Norms
1. Monorepo. The developer should be able to clone the repo and access UI code, back-end code, and all development tools.
2. Separation of documentation concerns: The README should not contain ephemeral data like TODOs. Use GitHub Issues or this wiki.
3. Because we want a dynamic theme feature, prefer CSS-in-js over SCSS.

    i. Large chunks of static CSS can still be written in a CSS file and imported into the component, so that we can get CSS dev tooling, linting, etc.

    ii. Prefer style tags within the component. Inline styling may be allowable if there's a comparatively preferred use case but I know of no such case today so let's go ahead and avoid it for now.

    iii. SCSS isn't very workable bc we would need client-side dynamic recompilation of scss on theme change and that's extra

### Understanding the Architecture

1. https://daveceddia.com/what-is-a-thunk/
2. husky and more: https://www.robertcooper.me/using-eslint-and-prettier-in-a-typescript-project
