# Documentation — the Flutter mapping (#93)

A page takes its shape from `engineering-review:docs-pages`; this file maps the app's pieces onto it. Rule numbers (`#16`) refer to `SKILL.md`.

`<context>` is the feature's folder under `lib/presentation/screens/`: the screens in `lib/presentation/screens/forum/` are documented in `docs/forum/<feature>.md`. A feature with no screens, such as a service or the `navigation` core cubit, takes its folder name under `lib/logic/`. Two screens folders of one feature (`activity/`, `activities/`) share one context, the plural.

| Piece | On the page | On the map |
|---|---|---|
| the path from a screen through its Cubit and repo to the API | How it works' `sequenceDiagram` | — |
| the screen flow: routes, sheets, pops | a `flowchart` under How it works | `route: <AppRoutes.x>`, when it opens another feature's screen |
| a Cubit's states | a `stateDiagram-v2` under Data, one state per `loadingId` value (`""` included) and per toast, each labelled with the value the code sets | — |
| a GraphQL repo operation (#16) | an Entry points line and an Interactions row | `GraphQL: <operations>`, one edge per feature to the API, its operations comma-separated |
| a Cubit read from another feature through `MainCubit` (#1) | an Interactions row | `cubit: <Cubit>` |
| a typed error the Cubit handles (#7) | an Errors row | — |
| a route (`AppRoutes` value, #67) | an Entry points line, with its screen's path | — |

Data holds the Cubit's states: the data model is the API's schema (#91), documented with the API. A state's label is the value the code sets, so the diagram reads without a caption:

```mermaid
stateDiagram-v2
  state "loadingId empty" as idle
  state "loadingId pagination" as pagination
  state "loadingId post" as posting
  state "showToast, ToastType.threadPosted" as posted
  [*] --> idle
  idle --> pagination: loadMoreThreads
  pagination --> idle: page appended, or failed
  idle --> posting: postThread
  posting --> posted: posted
  posting --> idle: failed
  posted --> idle: updateShowToast(false)
```

An edge's label names how it crosses: `route:` opens another feature's screen, `cubit:` reads another feature's Cubit state, `GraphQL:` calls the API.

## The map (`docs/README.md`, excerpt)

````markdown
# Club

> Members meet around shared wishes, talk in the forum and keep a public profile.

## Forum

- [Threads](forum/threads.md) — read, start and reply to forum threads.

## Profile

- [Profile](profile/profile.md) — a member's public profile, and the signed-in member.

## How they connect

```mermaid
flowchart LR
  Threads -->|"route: AppRoutes.profile"| Profile
  Threads -->|"cubit: ProfileCubit"| Profile
  Threads -->|"GraphQL: threads, createThread, reply"| API[(GraphQL API)]
  Profile -->|"GraphQL: user, updateUser"| API
```
````
