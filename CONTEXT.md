# Context: PR3MM/skill-demo-webui#1

## Work item
- **Source:** [GitHub #1](https://github.com/PR3MM/skill-demo-webui/issues/1)
- **Summary:** Staged user page should not display Password policy and Kerberos ticket sections
- **Why:** The staged user settings page shows blank Password Policy and Kerberos Ticket sections that are not applicable to staged users, creating a confusing UI with empty data.
- **Acceptance criteria:**
  - [ ] Password policy section is hidden on the staged user settings page
  - [ ] Kerberos ticket section is hidden on the staged user settings page
  - [ ] The corresponding JumpLinks sidebar entries are removed for staged users

## Scope
| Area | Files (expected) | Notes |
|------|------------------|-------|
| Settings page | `src/components/UsersSections/UserSettings.tsx` | Conditionally hide Password Policy and Kerberos Ticket sections + JumpLinks when `from === "stage-users"` |

**Estimated touch:** ~1 file

## Plan
1. In `UserSettings.tsx`, derive an `isStageUser` boolean from `props.from === "stage-users"`.
2. Conditionally exclude the "Password policy" and "Kerberos ticket policy" `JumpLinksItem` entries when `isStageUser` is true.
3. Conditionally exclude the `<TitleLayout>` + `<UsersPasswordPolicy>` block when `isStageUser` is true.
4. Conditionally exclude the `<TitleLayout>` + `<UsersKerberosTicket>` block when `isStageUser` is true.
5. Run `npm run lint` and `npm run build` to verify no regressions.
- [ ] Plan approved

## Project
- **Repo:** freeipa-webui (cloned from PR3MM/skill-demo-webui)
- **Stack:** TypeScript, React 18, PatternFly 6, Redux Toolkit, Vite
- **Layout:** `src/components/` (reusable sections), `src/pages/` (page-level components), `src/services/` (RPC layer), `src/store/` (Redux), `src/hooks/`
- **Patterns:**
  - Component-based architecture with per-entity section components (`UsersSections/`, `HostsSections/`, etc.)
  - The `from` prop on `UserSettings` already discriminates between `"active-users"`, `"stage-users"`, and `"preserved-users"` for kebab menus and save behavior
  - PatternFly 6 layout primitives (`Flex`, `Sidebar`, `JumpLinks`, `Form`)
  - RTK Query mutations for API calls
  - Cypress for E2E tests, Vitest for unit tests
- **Test commands:** `npm run test` (vitest), `npm run cypress` (E2E)
- **Lint/format:** `npm run lint` (eslint, max 805 warnings), `npm run prettier` (prettier)
- **PR template:** none found

## Test strategy
### Automated
- Command: `npm run build` (TypeScript compilation + Vite build — verifies no type errors)
- Command: `npm run lint` (ensure no new lint warnings)
- Scope: `src/components/UsersSections/UserSettings.tsx`
### Manual (if applicable)
- Load a staged user settings page and verify Password Policy and Kerberos Ticket sections are absent
- Load an active user settings page and verify both sections still render normally
- Verify the JumpLinks sidebar does not show "Password policy" or "Kerberos ticket policy" for staged users

## Progress
- [x] Kickoff complete
- [x] Plan approved
- [x] Implemented
- [x] Tests green
- [x] Reviewed
- [ ] Committed
- [ ] PR opened

## Links
- GitHub issue: https://github.com/PR3MM/skill-demo-webui/issues/1
- Upstream ref: https://github.com/freeipa/freeipa-webui/issues/1001
