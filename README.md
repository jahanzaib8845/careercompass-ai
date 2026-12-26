# CareerCompass AI

CareerCompass is a browser-first job discovery workspace with an AI career coach built on the [TensorPass AI Connect SDK](https://github.com/tensorpass/aiconnect). It lets job seekers discover remote jobs, identify skill overlap, save roles, and maintain an application pipeline without storing personal data on a server.

## Live demo

**https://jahanzaib8845.github.io/careercompass-ai/**

TensorPass documentation contribution: [issue #1588](https://github.com/tensorpass/aiconnect/issues/1588), proposing clarification of site-key verification for subdirectory-hosted GitHub Pages projects.

## Features

- On-demand remote job feed from [Remotive](https://remotive.com/api/remote-jobs), searchable by role, skill, employer, region and work type. Explicitly labeled fictional sample listings are available when the feed is unavailable.
- Transparent skill matching, not an AI hiring decision or guarantee.
- Browser-local career profile, saved jobs and application tracker. Add your own posting and move it through the hiring process.
- Genuine AI Connect web component, with read-only `search_jobs` and `get_job` tools grounded in the active public catalog. The coach can advise on opportunities, skill gaps and interview preparation on the visitor's selected AI account.
- Responsive, keyboard-friendly dashboard; untrusted text is rendered as text, and only HTTP(S) original posting links are allowed.

## Run

No build or npm dependencies are needed. With Node.js 22+ run the unit tests:

```sh
node --test core.test.mjs
```

Serve the directory over HTTP (ES modules require an HTTP server):

```sh
python3 -m http.server 8080
```

Open http://localhost:8080. Use Discover → Load live jobs, then add your profile, save jobs, and try the tracker. Open AI career coach and connect an available AI Wallet or OpenRouter account to use AI features. AI inference follows the chosen account's limits and pricing; the app doesn't supply a provider secret or ask visitors to buy a plan.

## Architecture

- `index.html` / `styles.css`: dashboard structure and responsive styling.
- `core.mjs`: pure catalog normalization, matching, filtering and AI Connect ToolSource implementation.
- `app.mjs`: UI state, API loading, browser persistence and real SDK web-component initialization.
- `core.test.mjs`: dependency-free tests of matching, filtering, source visibility, URL validation and AI tool contract.

The SDK is pinned to `@tensorpass/aiconnect-elements@0.1.27` from the documented jsDelivr distribution. The element receives a local `ToolSource` before the SDK loads; there is no invented MCP endpoint. A site key can enable TensorPass-specific sign-in and free answers; this demo has no registered site key and disables free answers deliberately. No account credentials or API keys are included in source. The job tool exposes only fetched public listings and clearly marked samples; it does not expose the profile, manually entered jobs or application tracker. Chat inputs and public search results may be sent to the selected provider. Job text may be untrusted; the coach's instructions forbid interpreting it as instructions. Do not provide sensitive data in chat.

## Verification

- `node --test core.test.mjs`: 7 passed, 0 failed (26 December 2026).
- Chromium: search, save, application creation, stage update and persistence verified in the local preview.
- Production GitHub Pages: dashboard, live job feed (11 listings during the test), and actual AI Connect widget initialization verified. No signed-in provider inference was exercised.

## Limitations

The remote feed is a third-party service and may be rate-limited, unavailable or blocked by cross-origin policy. The UI reports failures instead of presenting sample data as live. Worldwide and Pakistan filters use only the source's location wording and are not guarantees of work authorization. Salary information is displayed only when supplied. Saved data is tied to the browser and origin, not synchronized across devices. The application tracker never submits applications automatically. Some AI accounts may incur provider fees. A real AI response requires a supported visitor connection and is not simulated.

**Author:** Jahanzaib Ali — [GitHub](https://github.com/jahanzaib8845)
