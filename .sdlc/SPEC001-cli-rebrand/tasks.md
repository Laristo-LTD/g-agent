# CLI Rebrand: opencode → g-agent - Tasks

## Task Summary

| # | Task | Status |
|---|------|--------|
| 1 | Create wrapper binary `bin/gagent` | Pending |
| 2 | Add `gagent` bin entry to `package.json` | Pending |
| 3 | Create G-Agent ASCII logo | Pending |
| 4 | Create G-Agent wordmark | Pending |
| 5 | Modify `ui.ts` for G-Agent branding | Pending |
| 6 | Create G-Agent TUI logo component | Pending |
| 7 | Modify `logo.tsx` to use G-Agent logo | Pending |
| 8 | Create custom G-Agent prompts | Pending |
| 9 | Modify `system.ts` to use G-Agent prompts | Pending |
| 10 | Create G-Agent tips view | Pending |
| 11 | Modify `tips.tsx` to use G-Agent tips | Pending |

---

## Task 1: Create Wrapper Binary `bin/gagent`

**Status:** Pending

**Files:**
- Create: `packages/opencode/bin/gagent`

**Prerequisites:** None

**Steps:**
- [ ] Create `packages/opencode/bin/gagent` wrapper script
- [ ] Test wrapper
- [ ] Commit

---

## Task 2: Add `gagent` Bin Entry to `package.json`

**Status:** Pending

**Files:**
- Modify: `packages/opencode/package.json`

**Prerequisites:** Task 1 complete

**Steps:**
- [ ] Add `"gagent": "./bin/gagent"` to bin entry
- [ ] Commit

---

## Task 3: Create G-Agent ASCII Logo

**Status:** Pending

**Files:**
- Create: `packages/opencode/src/cli/logo-gagent.ts`

**Prerequisites:** None

**Steps:**
- [ ] Create logo-gagent.ts with ASCII glyphs for "G-AGENT"
- [ ] Commit

---

## Task 4: Create G-Agent Wordmark

**Status:** Pending

**Files:**
- Create: `packages/opencode/src/cli/wordmark-gagent.ts`

**Prerequisites:** None

**Steps:**
- [ ] Create wordmark-gagent.ts with wordmark for non-TTY output
- [ ] Commit

---

## Task 5: Modify `ui.ts` for G-Agent Branding

**Status:** Pending

**Files:**
- Modify: `packages/opencode/src/cli/ui.ts`

**Prerequisites:** Task 4 complete

**Steps:**
- [ ] Add conditional import for g-agent wordmark
- [ ] Typecheck
- [ ] Commit

---

## Task 6: Create G-Agent TUI Logo Component

**Status:** Pending

**Files:**
- Create: `packages/opencode/src/cli/cmd/tui/component/logo-gagent.tsx`

**Prerequisites:** Task 3 complete

**Steps:**
- [ ] Copy and modify logo.tsx to use g-agent logo
- [ ] Commit

---

## Task 7: Modify `logo.tsx` to Use G-Agent Logo

**Status:** Pending

**Files:**
- Modify: `packages/opencode/src/cli/cmd/tui/component/logo.tsx`

**Prerequisites:** Task 6 complete

**Steps:**
- [ ] Change import from @/cli/logo to @/cli/logo-gagent
- [ ] Typecheck
- [ ] Commit

---

## Task 8: Create Custom G-Agent Prompts

**Status:** Pending

**Files:**
- Create: `packages/opencode/src/session/prompt-gagent/default.txt`
- Create: `packages/opencode/src/session/prompt-gagent/anthropic.txt`
- Create: `packages/opencode/src/session/prompt-gagent/gpt.txt`
- Create: `packages/opencode/src/session/prompt-gagent/gemini.txt`

**Prerequisites:** None

**Steps:**
- [ ] Create default.txt with "g-agent" identity
- [ ] Create anthropic.txt with "g-agent" identity
- [ ] Create gpt.txt with "g-agent" identity
- [ ] Create gemini.txt with "g-agent" identity
- [ ] Commit

---

## Task 9: Modify `system.ts` to Use G-Agent Prompts

**Status:** Pending

**Files:**
- Modify: `packages/opencode/src/session/system.ts`

**Prerequisites:** Task 8 complete

**Steps:**
- [ ] Add conditional import for g-agent prompts
- [ ] Typecheck
- [ ] Commit

---

## Task 10: Create G-Agent Tips View

**Status:** Pending

**Files:**
- Create: `packages/opencode/src/cli/cmd/tui/feature-plugins/home/tips-view-gagent.tsx`

**Prerequisites:** None

**Steps:**
- [ ] Read original tips-view.tsx
- [ ] Create tips-view-gagent.tsx without "opencode" references
- [ ] Commit

---

## Task 11: Modify `tips.tsx` to Use G-Agent Tips

**Status:** Pending

**Files:**
- Modify: `packages/opencode/src/cli/cmd/tui/feature-plugins/home/tips.tsx`

**Prerequisites:** Task 10 complete

**Steps:**
- [ ] Change import from ./tips-view to ./tips-view-gagent
- [ ] Typecheck
- [ ] Commit

---

## Final Verification

**Status:** Pending

**Steps:**
- [ ] Run `cd packages/opencode && bun typecheck`
- [ ] Manual test: `gagent --version`
- [ ] Manual test: check logo display
- [ ] Manual test: check prompts
- [ ] Manual test: check tips
- [ ] Verify config directory isolation
