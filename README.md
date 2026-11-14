# Documentation Starter

A Mintlify starter documentation site retained as a learning/template repository. It contains example guides, navigation, MDX components and a sample OpenAPI plant-store reference. The API examples do not implement a running backend.

## Run locally

1. Install Node.js LTS and Git.
2. Clone `https://github.com/mohsinkhawaja/docs.git` (or download/extract the ZIP).
3. Open a terminal in the folder containing `docs.json`.

```sh
npm install -g mint
mint dev
```

Open the URL printed by the CLI (normally http://localhost:3000). The local preview does not require deploying a paid service. See [Mintlify's documentation](https://mintlify.com/docs/installation) for current CLI prerequisites.

## Edit the content

- `docs.json`: name, navigation, colors, logos and site settings.
- `index.mdx`, `quickstart.mdx`, `development.mdx`: introductory pages.
- `essentials/`: reusable MDX/component examples.
- `api-reference/openapi.json`: sample API specification, not a live API implementation.
- `images/`, `logo/`, `snippets/`: shared media and content.

Keep navigation page names matched to real `.mdx` files. Replace example branding, provider links and API endpoints before presenting this as product documentation. Publishing needs your own hosting account/configuration and is separate from running the local preview.

## Attribution

Based on the Mintlify starter kit. Original template/provider links are retained in the source; this is not a claim that Mohsin authored the Mintlify documentation platform or sample API service.
