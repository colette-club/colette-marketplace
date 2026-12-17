# Documentation — the Flutter mapping (#93)

A page takes its shape from `engineering-review:docs-pages`; this file maps the app's pieces onto it. Rule numbers (`#16`) refer to `SKILL.md`.

`<context>` is the feature's folder under `lib/presentation/screens/`, and `<feature>` its name on the map in kebab case: the Threads screens in `lib/presentation/screens/forum/` are documented in `docs/forum/threads.md`. Two screens folders of one feature (`activity/`, `activities/`) share one context, the plural. A feature with no screens of its own, such as push notifications (`lib/logic/cubit/push_notification_cubit.dart`), is its own context: `docs/push-notifications/push-notifications.md`.

| Piece | On the page | On the map |
|---|---|---|
| the path from a screen through its Cubit and repo to the API | How it works' `sequenceDiagram` | — |
| the screen flow: routes, sheets, pops | a `flowchart` under How it works; when it opens another feature's screen, an Interactions row, out, holding the edge's label | `route: <AppRoutes.x>`, when it opens another feature's screen |
| a Cubit's states | a `stateDiagram-v2` under Data, one state per `loadingId` value (`""` included) and per toast, each labelled with the value the code sets | — |
| a GraphQL repo operation (#16) | an Entry points line, such as `` `createThread` mutation — `lib/logic/repos/forum_repo.dart` ``; an Interactions row, out, holding the edge's label | `GraphQL: <operations>`, one edge per feature to the API, its operations named as the schema names them, comma-separated |
| a Cubit read from another feature through `MainCubit` (#1) | an Interactions row holding the edge's label: out on the reading feature's page, in on the Cubit's | `cubit: <Cubit>` |
| a typed error the Cubit handles (#7) | an Errors row | — |
| a route (`AppRoutes` value, #67) | an Entry points line, such as `` `AppRoutes.threadDetail` — `lib/presentation/screens/forum/thread_detail_screen.dart` `` | — |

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
  posting --> posted: thread created
  posting --> idle: failed
  posted --> idle: updateShowToast(false)
```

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
