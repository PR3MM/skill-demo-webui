# Context: PR3MM/skill-demo-webui#1

## Work item
- **Source:** [GitHub #1](https://github.com/PR3MM/skill-demo-webui/issues/1)
- **Summary:** Staged user page should not display Password policy and Kerberos ticket sections
- **Why:** The staged user settings page shows blank Password Policy and Kerberos Ticket sections that are not applicable to staged users, creating a confusing UI.
- **Acceptance criteria:**
  - [ ] Password policy section is hidden on the staged user settings page
  - [ ] Kerberos ticket section is hidden on the staged user settings page
  - [ ] The corresponding JumpLinks sidebar entries are removed for staged users

## Scope
| Area | Files (expected) | Notes |
|------|------------------|-------|
| User settings | `src/components/UsersSections/UserSettings.tsx` | Conditionally hide Password policy + Kerberos ticket sections and their JumpLinks when `from === "stage-users"` |

**Estimated touch:** ~1 file

## Plan
1. Derive a `isStagedUser` boolean from `props.from === "stage-users"` at the top of the component
2. Wrap the "Password policy" `JumpLinksItem` (key 2) in a conditional so it only renders when `!isStagedUser`
3. Wrap the "Kerberos ticket policy" `JumpLinksItem` (key 3) in a conditional so it only renders when `!isStagedUser`
4. Wrap the Password policy content section (`TitleLayout` + `UsersPasswordPolicy`) in a conditional so it only renders when `!isStagedUser`
5. Wrap the Kerberos ticket content section (`TitleLayout` + `UsersKerberosTicket`) in a conditional so it only renders when `!isStagedUser`
6. Run lint and type-check to verify no regressions
- [ ] Plan approved

## Project
- **Repo:** PR3MM/skill-demo-webui (fork of freeipa/freeipa-webui)
- **Stack:** TypeScript, React, PatternFly v6, Vite, Vitest
- **Layout:** `src/components/` (reusable components), `src/pages/` (route pages), `src/hooks/` (custom hooks), `src/services/` (RPC layer), `src/store/` (Redux)
- **Patterns:**
  - Component-per-file with co-located section sub-components (e.g. `UsersSections/`)
  - Props-driven rendering — user type determined by `from` prop ("active-users" | "stage-users" | "preserved-users")
  - PatternFly layout primitives (Sidebar, JumpLinks, Flex)
  - RTK Query for API calls, Redux for global state
  - Unit tests co-located with components as `*.test.tsx`
- **Test commands:** `npm test` (vitest run), `npm run test:watch`
- **Lint/format:** `npm run lint` (eslint), `npm run prettier` (prettier)
- **PR template:** none found

## Test strategy
### Automated
- Command: `npm test`
- Scope: No existing unit tests for `UserSettings.tsx`; a new test file could verify conditional rendering, but given ~1 file with minimal logic change, visual/manual verification is sufficient
### Manual (if applicable)
- Navigate to a staged user's settings page and confirm Password policy and Kerberos ticket sections are not visible
- Navigate to an active user's settings page and confirm both sections remain visible
- Navigate to a preserved user's settings page and confirm both sections remain visible

## Progress
- [x] Kickoff complete
- [x] Plan approved
- [x] Implemented
- [x] Tests green
- [x] Reviewed
- [x] Committed
- [ ] PR opened

## Links
- GitHub issue: https://github.com/PR3MM/skill-demo-webui/issues/1
- Upstream ref: https://github.com/freeipa/freeipa-webui/issues/1001
