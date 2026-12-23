# keycloak-theme

Halooid's Keycloak login theme (`halooid-theme`), built with Keycloakify v11 and React. The
`Dockerfile` builds Keycloak 26.6.1 with the theme, the Email OTP authenticator and the script
authenticators in `scripts/authenticator/` installed. Canopy's local stack builds its Keycloak
image from this repo at a pinned commit (`canopy/stack/compose.yaml`).

## Commands

- `npm ci`: install (use npm; `package-lock.json` is the lockfile CI uses)
- `npm run storybook`: work on pages in isolation
- `npm run build-keycloak-theme`: build the theme jars into `dist_keycloak/` (needs Maven)
- `docker build -t keycloak-theme .`: build the Keycloak image

## Git workflow

This repo follows the Canopy git workflow (`canopy/docs/git-workflow.md`): branch from
`develop` with a typed prefix (`feature/`, `fix/`, `chore/`, …), open a PR with a Conventional
Commit title, and squash-merge it. Never commit directly to `develop`. release-please opens a
release PR on `develop`; merging it tags `vX.Y.Z` and attaches the theme jars to the release.

After a change merges, bump the pinned commit in `canopy/stack/compose.yaml` to use it locally.
