# Documentation — the Elixir mapping (#59)

A page takes its shape from `engineering-review:docs-pages`; this file maps the app's pieces onto it. Rule numbers (`#47`) refer to `SKILL.md`.

| Piece | On the page | On the map |
|---|---|---|
| Ecto schema the feature owns | an entity in Data's `erDiagram` | — |
| lifecycle field (`archived_at`, `status`, #9) | a `stateDiagram-v2` under Data | — |
| `ex_event_bus` event (#47) | an Interactions row: out on the emitter's page, in on the handler's | `event: <Event>` |
| Service across contexts or sub-modules (#4) | a participant in How it works' `sequenceDiagram`; an Interactions row on each page it crosses | `Service: <Service> <what it does>` |
| adapter behind a behaviour (#5) | an Interactions row | `behaviour: <Behaviour>`, to the external service |
| typed error (#38) | an Errors row | — |
| resolver (mutation or query), worker, handler | an Entry points line, with its path | — |

An edge's label names how it crosses: `event:` is asynchronous through `ex_event_bus`, `Service:` is synchronous inside one transaction, `behaviour:` is an external adapter.

## The map (`docs/README.md`, excerpt)

The referrals feature of `reference.md`, with its neighbours:

````markdown
# MyApp

> Members invite friends by email and pay for plans.

## Accounts

- [Users](accounts/users.md) — accounts, invites, lifecycle.
- [Referrals](accounts/referrals.md) — a user invites a friend by email, spending an invite.

## Notifications

- [Referral invitation](notifications/referral_invitation.md) — emails the invitee when a referral is created.

## Payments

- [Subscriptions](payments/subscriptions.md) — paid plans via Stripe.

## How they connect

```mermaid
flowchart LR
  Referrals -->|"Service: CreateReferral spends an invite"| Users
  Referrals -->|"event: ReferralCreated"| ReferralInvitation[Referral invitation]
  Subscriptions -->|"event: SubscriptionActivated"| Users
  ReferralInvitation -->|"behaviour: Mailer"| SES[(Amazon SES)]
  Subscriptions -->|"behaviour: PaymentProvider"| Stripe[(Stripe)]
```
````
