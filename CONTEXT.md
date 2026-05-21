# Context: skill-demo-webui #1

## Work item

- **Source:** GitHub #1 — https://github.com/PR3MM/skill-demo-webui/issues/1
- **Summary:** Staged user page should not display Password policy and Kerberos ticket sections
- **Why:** The staged user settings page shows blank Password Policy and Kerberos ticket sections. These policies are not applicable to staged users, so the empty sections confuse users and clutter the page.
- **Acceptance criteria:**
  - [ ] Password policy section is hidden on the staged user settings page
  - [ ] Kerberos ticket section is hidden on the staged user settings page
  - [ ] Corresponding JumpLinks sidebar entries are removed for staged users

## Scope

| Area             | Files (expected)                                     | Notes                                                                                                           |
| ---------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| User settings UI | `src/components/UsersSections/UserSettings.tsx`      | Conditionally hide Password policy + Kerberos ticket sections and JumpLinks when `props.from === "stage-users"` |
| Tests (optional) | `src/components/UsersSections/UserSettings.test.tsx` | Create only if a lightweight render test is straightforward; no existing test file today                        |

**Estimated touch:** ~1–2 files

## Plan

1. In `UserSettings.tsx`, gate the Password policy and Kerberos ticket **JumpLinksItem** entries behind `props.from !== "stage-users"`.
2. Gate the matching **TitleLayout** + **UsersPasswordPolicy** and **TitleLayout** + **UsersKerberosTicket** content blocks with the same condition (mirror the existing `props.from === "active-users"` pattern in `UsersAccountSettings.tsx`).
3. Leave `StageUsersTabs.tsx` and `useStageUserSettings` unchanged unless we later want to skip unused policy fetches (out of scope for this ticket).
4. Run `npm run lint`, `npm run prettier`, and `npm test`.
5. Manually verify in the dev environment: open a staged user → Settings tab shows no Password policy / Kerberos ticket sections or jump links; active and preserved users unchanged.

- [x] Plan approved

## Project

- **Repo:** skill-demo-webui (FreeIPA Web UI fork; remote `origin` → PR3MM/skill-demo-webui)
- **Stack:** React 18, TypeScript, PatternFly 6, Redux Toolkit, Vite 6, Vitest, Cypress
- **Layout:** `src/components/` (UI sections), `src/pages/` (route pages), `src/hooks/` (data hooks), `src/services/` (RPC/RTK Query), `cypress/` (e2e)
- **Patterns:**
  - Shared `UserSettings` component reused across active, staged, and preserved users via a `from` prop (`"active-users" | "stage-users" | "preserved-users"`)
  - Conditional UI already keyed off `props.from` elsewhere (e.g. certificates hidden for non-active users in `UsersAccountSettings.tsx`)
  - PatternFly `JumpLinks` + section `TitleLayout` with anchor IDs for in-page navigation
  - Path alias imports (`src/...`)
- **Test commands:** `npm test` (vitest), `npm run test:watch`, `npm run cypress` (e2e; needs dev env)
- **Lint/format:** `npm run lint`, `npm run lint:fix`, `npm run prettier`, `npm run prettier:fix`
- **PR template:** none found

## Test strategy

### Automated

- Command: `npm test`
- Scope: full vitest suite; add a focused `UserSettings` render test only if low-friction
- CI alignment: `.github/workflows/gating.yml` runs `npm run prettier`, `npm run lint`, `npm run knip`, `npm run build`, then `npm test`

### Manual

- Start dev env (`./developer/dev-env.sh`, `npm run dev`)
- Navigate to **Stage users** → pick a staged user → **Settings** tab
- Confirm Password policy and Kerberos ticket sections and sidebar jump links are absent
- Spot-check an **Active user** and **Preserved user** settings page still shows both sections

## Progress

- [x] Kickoff complete
- [x] Plan approved
- [x] Implemented
- [x] Tests green
- [x] Reviewed
- [ ] Committed
- [ ] PR opened

## Links

- GitHub (work item): https://github.com/PR3MM/skill-demo-webui/issues/1
- Upstream reference: https://github.com/freeipa/freeipa-webui/issues/1001
