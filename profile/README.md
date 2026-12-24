<p align="center">
  <a href="https://busypeople.app"><img src="https://raw.githubusercontent.com/busypeopleapp/server/main/.github/assets/logo.svg" alt="BusyPeople" width="120"></a>
</p>

<h1 align="center">BusyPeople</h1>

<p align="center">The open source workspace for teams.</p>

<h3 align="center"><a href="https://busypeople.app">Discover BusyPeople and join the beta at busypeople.app →</a></h3>

<p align="center">
  <a href="https://www.npmjs.com/org/busypeople"><img src="https://img.shields.io/npm/v/@busypeople/ui?label=npm%20%40busypeople" alt="npm packages"></a>
  <a href="https://pkg.go.dev/busypeople.tech/server"><img src="https://pkg.go.dev/badge/busypeople.tech/server.svg" alt="Go Reference"></a>
  <a href="https://github.com/busypeopleapp/server/blob/main/LICENSE.md"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License"></a>
</p>

BusyPeople brings a team's work together in one place:

- **Projects and tasks**
- **Documents**
- **Chats**, with end-to-end encrypted messages in direct chats, groups and private channels
- **Calls**
- **Calendars**
- **AI apps** such as Claude or ChatGPT, which each member can connect to their workspace through MCP

**[Start at busypeople.app](https://busypeople.app)**, or host it yourself: the code is free to use and change under the MIT License.

## Repositories

| Repository | What it is |
|---|---|
| [server](https://github.com/busypeopleapp/server) | The API server, in Go: REST API, realtime events, calls and MCP |
| [web](https://github.com/busypeopleapp/web) | The web app, in TypeScript and React, and its npm packages |
| [cli](https://github.com/busypeopleapp/cli) | `bp`, the command line app, in Go: BusyPeople from the terminal, for people, scripts and coding agents |

## Host it yourself

1. [Deploy the server](https://github.com/busypeopleapp/server/blob/main/deployments/compose/README.md) with Docker Compose.
2. [Deploy the web app](https://github.com/busypeopleapp/web/blob/main/apps/web/DEPLOYMENT.md).

## Build on it

- Script any instance with [`bp`](https://github.com/busypeopleapp/cli#use), the command line app, or call any route of the API with `bp api`.
- Write a bot with the [integration SDK](https://github.com/busypeopleapp/server/blob/main/pkg/integration/README.md).
- Reuse the web app's packages, published on npm under [`@busypeople`](https://www.npmjs.com/org/busypeople).

## Contribute

Read the contributing guide of the [server](https://github.com/busypeopleapp/server/blob/main/CONTRIBUTING.md), the [web app](https://github.com/busypeopleapp/web/blob/main/CONTRIBUTING.md) or the [command line app](https://github.com/busypeopleapp/cli/blob/main/CONTRIBUTING.md), then open your pull request to `next`, the branch of the next release.

Found a security issue? Please don't open a public issue. Follow the security policy of the [server](https://github.com/busypeopleapp/server/blob/main/SECURITY.md), the [web app](https://github.com/busypeopleapp/web/blob/main/SECURITY.md) or the [command line app](https://github.com/busypeopleapp/cli/blob/main/SECURITY.md).
