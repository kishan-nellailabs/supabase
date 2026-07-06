# Supabase — Open Reliability Issues & Affected Files

> **34 open reliability issues** | **39 confirmed files** in git HEAD
> Source: supabase/supabase live fetch | 2026-07-06

---

## Open Reliability Issues (34)

| # | Issue | Area | Title | Filed |
|---|---|---|---|---|
| 1 | #47540 📎 | Studio | Studio: Stale table metadata after saving table editor changes | 2026-07-02 |
| 2 | #46918  | Studio | Intermittent login delays and failures using Email/Password on Supabase Das | 2026-06-14 |
| 3 | #46802  | Branching | [staging branch] GoTrue returns "Database error querying schema" on passwor | 2026-06-10 |
| 4 | #46593 📎 | Frontend | Bug: Navigation race condition in SignInPartner causing unintended redirect | 2026-06-02 |
| 5 | #46525  | Database | Type generation incorrectly treats PostgreSQL ROWS 1 RPC functions as retur | 2026-05-30 |
| 6 | #46429 📎 | Auth | GoTrue Auth silent freeze on Pro project — POST endpoints dead while /healt | 2026-05-27 |
| 7 | #45904 📎 | Frontend | Hosted Data API can keep non-existent public/api schemas in PostgREST db-sc | 2026-05-13 |
| 8 | #45743  | Auth | [Authentication] Receiving email send rate limit on sign up in spite of usi | 2026-05-09 |
| 9 | #45671  | Database | PostgREST URL-keyed cache returns deleted rows; survives DELETE, `NOTIFY pg | 2026-05-07 |
| 10 | #45547 📎 | Studio | Architectural Flaw: Silent Failures on Destructive Mutations in Storage Ana | 2026-05-04 |
| 11 | #45492  | Database | Subject: PostgREST schema cache permanently corrupted after DROP + CREATE F | 2026-05-03 |
| 12 | #45269 📎 | Self-hosted | Self-hosted Studio AI Assistant ignores OPENAI_BASE_URL and attempts authen | 2026-04-27 |
| 13 | #45244  | Database | Branching silently wedges when source Postgres patch version is older than  | 2026-04-25 |
| 14 | #45210  | Auth | Auth: invite and recovery links create a persistent authenticated session b | 2026-04-24 |
| 15 | #45024 📎 | Frontend | Self-hosted Studio: Auth → Sign In / Providers stuck on skeleton loaders (I | 2026-04-19 |
| 16 | #44369 📎 | Frontend | Scrolling not working (Mac) | 2026-03-30 |
| 17 | #44175 📎 | Edge Fn | Disabling or removing an edge function from config.toml doesn't work with b | 2026-03-25 |
| 18 | #44007  | Auth | Linked email identity `last_sign_in_at` stays stale after password sign-in | 2026-03-20 |
| 19 | #43895  | Auth | Auth Issue: Apple Relay Email Conflict | 2026-03-18 |
| 20 | #43884  | Database | Unexpected Default EXECUTE Privileges on Functions in API Schema | 2026-03-17 |
| 21 | #43365  | Auth | Native Sign in with Apple fails — OIDC issuer mismatch | 2026-03-04 |
| 22 | #42323 📎 | Auth | [Auth] URLs reset in non-production branches | 2026-01-30 |
| 23 | #42183  | Database | PostgREST schema cache not updating - PGRST204 errors | 2026-01-26 |
| 24 | #41968 📎 | Auth | Supabase Auth - `onAuthStateChange` does not trigger intermittently, and `r | 2026-01-18 |
| 25 | #41088  | Branching | HTTP hook configuration for preview branches | 2025-12-04 |
| 26 | #41085 📎 | Frontend | Table Editor silently modifies tenant_id when editing composite FK columns | 2025-12-04 |
| 27 | #41068 📎 | Studio | Foreign key relation displays wrong table when composite foreign keys exist | 2025-12-04 |
| 28 | #41027  | Studio | Management API queries of `function_logs` table fail silently if time range | 2025-12-03 |
| 29 | #40582  | Self-hosted | Bug: enable_signup=false disables entire email/phone provider instead of ju | 2025-11-18 |
| 30 | #39654 📎 | Self-hosted | [Bug] AI Assistant crashes with TypeError: Cannot read properties of undefi | 2025-10-19 |
| 31 | #39329 📎 | Self-hosted | Can't Change AI Permissions when running locally – 404 Not Found on API Req | 2025-10-07 |
| 32 | #39287  | Edge Fn | [Edge Runtime] Supabase Edge Function break when returning a response befor | 2025-10-06 |
| 33 | #38620  | Studio | Stripe FDW - not compatible with Sandbox Simulations | 2025-09-11 |
| 34 | #38611  | Studio | Bring Your Own Key using JWT Signing Keys fails - custom JWTs return "Inval | 2025-09-10 |

> 📎 = linked PR files found

---

## Files by Issue (PRs found for 15 of 34)

### #47540 — Studio: Stale table metadata after saving table editor changes

- `SidePanelEditor.tsx` — `apps/studio/components/interfaces/TableGridEditor/SidePanelEditor/SidePanelEditor.tsx`
- `SidePanelEditor.utils.tsx` — `apps/studio/components/interfaces/TableGridEditor/SidePanelEditor/SidePanelEditor.utils.tsx`
- `database-column-delete-mutation.ts` — `apps/studio/data/database-columns/database-column-delete-mutation.ts`
- `database-queues-create-mutation.ts` — `apps/studio/data/database-queues/database-queues-create-mutation.ts`
- `keys.ts` — `apps/studio/data/database/keys.ts`
- `table-create-mutation.ts` — `apps/studio/data/tables/table-create-mutation.ts`
- `table-delete-mutation.ts` — `apps/studio/data/tables/table-delete-mutation.ts`
- `table-update-mutation.ts` — `apps/studio/data/tables/table-update-mutation.ts`

### #46593 — Bug: Navigation race condition in SignInPartner causing unintended red

- `SignInPartner.tsx` — `apps/studio/components/interfaces/SignIn/SignInPartner.tsx`

### #46429 — GoTrue Auth silent freeze on Pro project — POST endpoints dead while /

- `UsersV2.tsx` — `apps/studio/components/interfaces/Auth/Users/UsersV2.tsx`

### #45904 — Hosted Data API can keep non-existent public/api schemas in PostgREST 

- `PostgrestConfig.tsx` — `apps/studio/components/interfaces/Settings/API/PostgrestConfig.tsx`

### #45547 — Architectural Flaw: Silent Failures on Destructive Mutations in Storag

- `TableRowComponent.tsx` — `apps/studio/components/interfaces/Storage/AnalyticsBuckets/AnalyticsBucketDetails/NamespaceWithTables/TableRowComponent.tsx`
- `useAnalyticsBucketAssociatedEntities.tsx` — `apps/studio/components/interfaces/Storage/AnalyticsBuckets/AnalyticsBucketDetails/useAnalyticsBucketAssociatedEntities.tsx`

### #45269 — Self-hosted Studio AI Assistant ignores OPENAI_BASE_URL and attempts a

- `model.test.ts` — `apps/studio/lib/ai/model.test.ts`
- `model.ts` — `apps/studio/lib/ai/model.ts`
- `docs.ts` — `apps/studio/pages/api/ai/docs.ts`

### #45024 — Self-hosted Studio: Auth → Sign In / Providers stuck on skeleton loade

- `auth-config-query.ts` — `apps/studio/data/auth/auth-config-query.ts`

### #44369 — Scrolling not working (Mac)

- `Tabs.tsx` — `apps/studio/components/layouts/Tabs/Tabs.tsx`

### #44175 — Disabling or removing an edge function from config.toml doesn't work w

- `EdgeFunctionsDiffPanel.tsx` — `apps/studio/components/interfaces/BranchManagement/EdgeFunctionsDiffPanel.tsx`

### #42323 — [Auth] URLs reset in non-production branches

- `BasicAuthSettingsForm.tsx` — `apps/studio/components/interfaces/Auth/BasicAuthSettingsForm.tsx`
- `ProtectionAuthSettingsForm.tsx` — `apps/studio/components/interfaces/Auth/ProtectionAuthSettingsForm/ProtectionAuthSettingsForm.tsx`

### #41968 — Supabase Auth - `onAuthStateChange` does not trigger intermittently, a

- `github-authorization-query.ts` — `apps/studio/data/integrations/github-authorization-query.ts`

### #41085 — Table Editor silently modifies tenant_id when editing composite FK col

- `SidePanelEditor.tsx` — `apps/studio/components/interfaces/TableGridEditor/SidePanelEditor/SidePanelEditor.tsx`

### #41068 — Foreign key relation displays wrong table when composite foreign keys 

- `tables.ts` — `packages/pg-meta/src/sql/tables.ts`

### #39654 — [Bug] AI Assistant crashes with TypeError: Cannot read properties of u

- `ProfileImage.tsx` — `apps/studio/components/ui/ProfileImage.tsx`

### #39329 — Can't Change AI Permissions when running locally – 404 Not Found on AP

- `OrgProjectSwitcher.tsx` — `apps/studio/components/interfaces/App/CommandMenu/OrgProjectSwitcher.tsx`
- `SettingsDatabaseEmptyStateLocal.tsx` — `apps/studio/components/interfaces/Settings/Database/SettingsDatabaseEmptyStateLocal.tsx`
- `APIKeysLayout.tsx` — `apps/studio/components/layouts/APIKeys/APIKeysLayout.tsx`
- `Auth.Commands.tsx` — `apps/studio/components/layouts/AuthLayout/Auth.Commands.tsx`
- `JWTKeysLayout.tsx` — `apps/studio/components/layouts/JWTKeys/JWTKeysLayout.tsx`
- `ProjectSettings.Commands.tsx` — `apps/studio/components/layouts/ProjectSettingsLayout/ProjectSettings.Commands.tsx`
- `SettingsMenu.utils.tsx` — `apps/studio/components/layouts/ProjectSettingsLayout/SettingsMenu.utils.tsx`
- `Reports.Commands.tsx` — `apps/studio/components/layouts/ReportsLayout/Reports.Commands.tsx`
- `index.ts` — `apps/studio/lib/constants/index.ts`
- `404.tsx` — `apps/studio/pages/404.tsx`
- `settings.tsx` — `apps/studio/pages/project/[ref]/database/settings.tsx`
- `index.tsx` — `apps/studio/pages/project/[ref]/settings/api-keys/index.tsx`
- `api.tsx` — `apps/studio/pages/project/[ref]/settings/api.tsx`
- `general.tsx` — `apps/studio/pages/project/[ref]/settings/general.tsx`
- `index.tsx` — `apps/studio/pages/project/[ref]/settings/jwt/index.tsx`

---

## All 39 Files by Area

### Auth (3 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `BasicAuthSettingsForm.tsx` | `apps/studio/components/interfaces/Auth/BasicAuthSettingsForm.tsx` | 1 |
| `ProtectionAuthSettingsForm.tsx` | `apps/studio/components/interfaces/Auth/ProtectionAuthSettingsForm/ProtectionAuthSettingsForm.tsx` | 1 |
| `Auth.Commands.tsx` | `apps/studio/components/layouts/AuthLayout/Auth.Commands.tsx` | 1 |

### Auth/JWT (2 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `JWTKeysLayout.tsx` | `apps/studio/components/layouts/JWTKeys/JWTKeysLayout.tsx` | 1 |
| `index.tsx` | `apps/studio/pages/project/[ref]/settings/jwt/index.tsx` | 1 |

### Auth/SignIn (1 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `SignInPartner.tsx` | `apps/studio/components/interfaces/SignIn/SignInPartner.tsx` | 3 |

### Auth/Users (1 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `UsersV2.tsx` | `apps/studio/components/interfaces/Auth/Users/UsersV2.tsx` | 1 |

### Branching (1 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `EdgeFunctionsDiffPanel.tsx` | `apps/studio/components/interfaces/BranchManagement/EdgeFunctionsDiffPanel.tsx` | 1 |

### Other (4 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `github-authorization-query.ts` | `apps/studio/data/integrations/github-authorization-query.ts` | 1 |
| `OrgProjectSwitcher.tsx` | `apps/studio/components/interfaces/App/CommandMenu/OrgProjectSwitcher.tsx` | 1 |
| `404.tsx` | `apps/studio/pages/404.tsx` | 1 |

### Settings (4 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `PostgrestConfig.tsx` | `apps/studio/components/interfaces/Settings/API/PostgrestConfig.tsx` | 1 |
| `SettingsDatabaseEmptyStateLocal.tsx` | `apps/studio/components/interfaces/Settings/Database/SettingsDatabaseEmptyStateLocal.tsx` | 1 |
| `ProjectSettings.Commands.tsx` | `apps/studio/components/layouts/ProjectSettingsLayout/ProjectSettings.Commands.tsx` | 1 |
| `SettingsMenu.utils.tsx` | `apps/studio/components/layouts/ProjectSettingsLayout/SettingsMenu.utils.tsx` | 1 |

### Storage/AnalyticsBuckets (2 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `TableRowComponent.tsx` | `apps/studio/components/interfaces/Storage/AnalyticsBuckets/AnalyticsBucketDetails/NamespaceWithTables/TableRowComponent.tsx` | 1 |
| `useAnalyticsBucketAssociatedEntities.tsx` | `apps/studio/components/interfaces/Storage/AnalyticsBuckets/AnalyticsBucketDetails/useAnalyticsBucketAssociatedEntities.tsx` | 1 |

### TableGridEditor (2 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `SidePanelEditor.tsx` | `apps/studio/components/interfaces/TableGridEditor/SidePanelEditor/SidePanelEditor.tsx` | 2 |
| `SidePanelEditor.utils.tsx` | `apps/studio/components/interfaces/TableGridEditor/SidePanelEditor/SidePanelEditor.utils.tsx` | 1 |

### components/ui (1 file)

| File | Full Path | Issue Hits |
|---|---|---|
| `ProfileImage.tsx` | `apps/studio/components/ui/ProfileImage.tsx` | 2 |

### data/auth (1 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `auth-config-query.ts` | `apps/studio/data/auth/auth-config-query.ts` | 1 |

### data/database (3 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `database-column-delete-mutation.ts` | `apps/studio/data/database-columns/database-column-delete-mutation.ts` | 1 |
| `database-queues-create-mutation.ts` | `apps/studio/data/database-queues/database-queues-create-mutation.ts` | 1 |
| `keys.ts` | `apps/studio/data/database/keys.ts` | 1 |

### data/tables (3 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `table-create-mutation.ts` | `apps/studio/data/tables/table-create-mutation.ts` | 1 |
| `table-delete-mutation.ts` | `apps/studio/data/tables/table-delete-mutation.ts` | 1 |
| `table-update-mutation.ts` | `apps/studio/data/tables/table-update-mutation.ts` | 1 |

### layouts (3 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `Tabs.tsx` | `apps/studio/components/layouts/Tabs/Tabs.tsx` | 1 |
| `APIKeysLayout.tsx` | `apps/studio/components/layouts/APIKeys/APIKeysLayout.tsx` | 1 |
| `Reports.Commands.tsx` | `apps/studio/components/layouts/ReportsLayout/Reports.Commands.tsx` | 1 |

### lib (3 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `model.test.ts` | `apps/studio/lib/ai/model.test.ts` | 1 |
| `model.ts` | `apps/studio/lib/ai/model.ts` | 1 |
| `index.ts` | `apps/studio/lib/constants/index.ts` | 1 |

### packages/pg-meta (1 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `tables.ts` | `packages/pg-meta/src/sql/tables.ts` | 1 |

### pages/api (1 file)

| File | Full Path | Issue Hits |
|---|---|---|
| `docs.ts` | `apps/studio/pages/api/ai/docs.ts` | 1 |

### pages/project (4 files)

| File | Full Path | Issue Hits |
|---|---|---|
| `settings.tsx` | `apps/studio/pages/project/[ref]/database/settings.tsx` | 1 |
| `index.tsx` | `apps/studio/pages/project/[ref]/settings/api-keys/index.tsx` | 1 |
| `api.tsx` | `apps/studio/pages/project/[ref]/settings/api.tsx` | 1 |
| `general.tsx` | `apps/studio/pages/project/[ref]/settings/general.tsx` | 1 |

---

## Issues With No Linked PR (19 — unaddressed)

| Issue | Area | Title |
|---|---|---|
| #46918 | Studio | Intermittent login delays and failures using Email/Password on Supabase Dashboar |
| #46802 | Branching | [staging branch] GoTrue returns "Database error querying schema" on password aut |
| #46525 | Database | Type generation incorrectly treats PostgreSQL ROWS 1 RPC functions as returning  |
| #45743 | Auth | [Authentication] Receiving email send rate limit on sign up in spite of using Au |
| #45671 | Database | PostgREST URL-keyed cache returns deleted rows; survives DELETE, `NOTIFY pgrst,  |
| #45492 | Database | Subject: PostgREST schema cache permanently corrupted after DROP + CREATE FUNCTI |
| #45244 | Database | Branching silently wedges when source Postgres patch version is older than the l |
| #45210 | Auth | Auth: invite and recovery links create a persistent authenticated session before |
| #44007 | Auth | Linked email identity `last_sign_in_at` stays stale after password sign-in |
| #43895 | Auth | Auth Issue: Apple Relay Email Conflict |
| #43884 | Database | Unexpected Default EXECUTE Privileges on Functions in API Schema |
| #43365 | Auth | Native Sign in with Apple fails — OIDC issuer mismatch |
| #42183 | Database | PostgREST schema cache not updating - PGRST204 errors |
| #41088 | Branching | HTTP hook configuration for preview branches |
| #41027 | Studio | Management API queries of `function_logs` table fail silently if time range is l |
| #40582 | Self-hosted | Bug: enable_signup=false disables entire email/phone provider instead of just si |
| #39287 | Edge Fn | [Edge Runtime] Supabase Edge Function break when returning a response before con |
| #38620 | Studio | Stripe FDW - not compatible with Sandbox Simulations |
| #38611 | Studio | Bring Your Own Key using JWT Signing Keys fails - custom JWTs return "Invalid AP |

---

*Source: supabase/supabase — 1,000 issues searched, PRs fetched for open reliability bugs | 2026-07-06*