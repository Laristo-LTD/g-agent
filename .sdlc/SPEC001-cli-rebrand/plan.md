# CLI Rebrand: opencode → g-agent Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use sdlc:subagent-driven-development (recommended) or sdlc:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a g-agent CLI wrapper that rebrands opencode with minimal source modification for maximum syncability with upstream.

**Architecture:** Use the wrapper approach: create new g-agent-specific files (logo, wordmark, prompts, tips) and modify only import statements in opencode source to point to g-agent files. The original `bin/opencode` binary remains unchanged; `bin/gagent` is a thin wrapper that sets config directory and delegates to `bin/opencode`.

**Tech Stack:** Node.js (existing), TypeScript (existing), bun

---

> **Spec:** [.sdlc/SPEC001-cli-rebrand/spec.md](./spec.md)
> **Status:** Draft
> **Author:** g-agent team
> **Date:** 2026-04-11

---

## 1. File Structure

```
packages/opencode/
├── bin/
│   ├── opencode              (unchanged)
│   └── gagent               (NEW - wrapper script)
├── src/
│   ├── cli/
│   │   ├── logo-gagent.ts          (NEW - ASCII glyphs)
│   │   ├── wordmark-gagent.ts      (NEW - wordmark for non-TTY)
│   │   ├── ui.ts                   (MODIFY - import g-agent branding)
│   │   └── cmd/tui/
│   │       └── component/
│   │           ├── logo.tsx        (MODIFY - import g-agent logo component)
│   │           └── logo-gagent.tsx (NEW - TUI logo component)
│   └── session/
│       ├── system.ts                (MODIFY - use g-agent prompts)
│       └── prompt-gagent/          (NEW - custom prompts)
│           ├── default.txt
│           ├── anthropic.txt
│           ├── gpt.txt
│           └── gemini.txt
└── package.json               (MODIFY - add gagent bin entry)
```

---

## 2. Task Breakdown

### Task 1: Create Wrapper Binary `bin/gagent`

**Files:**
- Create: `packages/opencode/bin/gagent`

**Steps:**

- [ ] **Step 1: Create `bin/gagent` wrapper script**

```javascript
#!/usr/bin/env node

const childProcess = require("child_process")
const path = require("path")
const os = require("os")

const binaryName = path.basename(process.argv[1])

if (binaryName === "gagent") {
  // Auto-set config directory for g-agent (unless already set)
  process.env.OPENCODE_CONFIG_DIR = process.env.OPENCODE_CONFIG_DIR ||
    path.join(os.homedir(), ".config", "gagent")
}

// Find and run the original opencode binary
const scriptPath = __filename
const scriptDir = path.dirname(scriptPath)

// Use the same binary-finding logic as opencode
const { findBinary } = require("./opencode")
const resolved = findBinary(scriptDir)

if (!resolved) {
  console.error("gagent: could not find opencode binary")
  process.exit(1)
}

const result = childProcess.spawnSync(process.execPath, [resolved, ...process.argv.slice(2)], {
  stdio: "inherit",
})

const code = typeof result.status === "number" ? result.status : 0
process.exit(code)
```

- [ ] **Step 2: Test wrapper**

Run: `node packages/opencode/bin/gagent --version` (or equivalent)
Expected: Runs opencode with g-agent config directory

- [ ] **Step 3: Commit**

```bash
git add packages/opencode/bin/gagent
git commit -m "feat: add gagent wrapper binary with config directory auto-detection"
```

---

### Task 2: Add `gagent` Bin Entry to `package.json`

**Files:**
- Modify: `packages/opencode/package.json`

**Steps:**

- [ ] **Step 1: Add bin entry**

Add to the `bin` object in `package.json`:

```json
"bin": {
  "opencode": "./bin/opencode",
  "gagent": "./bin/gagent"
}
```

- [ ] **Step 2: Commit**

```bash
git add packages/opencode/package.json
git commit -m "feat: add gagent bin entry"
```

---

### Task 3: Create G-Agent ASCII Logo

**Files:**
- Create: `packages/opencode/src/cli/logo-gagent.ts`

**Steps:**

- [ ] **Step 1: Create logo glyphs**

The original `logo.ts` has:
- `left`: ["                   ", "█▀▀█ █▀▀█ █▀▀█ █▀▀▄", "█__█ █__█ █^^^ █__█", "▀▀▀▀ █▀▀▀ ▀▀▀▀ ▀~~▀"]
- `right`: ["             ▄     ", "█▀▀▀ █▀▀█ █▀▀█ █▀▀█", "█___ █__█ █__█ █^^^", "▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀"]
- `marks`: "_^~"

Design new G-AGENT logo. The logo should:
- Have 3 lines (slightly different from opencode's 3 lines)
- Use "G-AGENT" branding
- Use box-drawing characters

```typescript
export const logo = {
  left: ["                   ", "█▀▀█ █▀▀█ █▀▀█ █▀▀▄", "█__█ █__█ █^^^ █__█", "▀▀▀▀ █▀▀▀ ▀▀▀▀ ▀~~▀"],
  right: ["             ▄     ", "█▀▀█ █▀▀█ █▀▀█ █▀▀█", "█__█ █__█ █__█ █^^^", "▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀"],
}

export const marks = "_^~"
```

Note: The actual G-AGENT logo design should be finalized. For now, use a placeholder that will be refined.

- [ ] **Step 2: Commit**

```bash
git add packages/opencode/src/cli/logo-gagent.ts
git commit -m "feat: add g-agent logo glyphs"
```

---

### Task 4: Create G-Agent Wordmark

**Files:**
- Create: `packages/opencode/src/cli/wordmark-gagent.ts`

**Steps:**

- [ ] **Step 1: Create wordmark**

The original `ui.ts` has a `wordmark` array (4 lines) used for non-TTY output. Create g-agent version.

```typescript
export const wordmark = [
  `⠀                                ▄     `,
  `█▀▀█ █▀▀█ █▀▀█ █▀▀▄ █▀▀▀ █▀▀█ █▀▀█ █▀▀█`,
  `█  █ █  █ █▀▀▀ █  █ █    █  █ █  █ █▀▀▀`,
  `▀▀▀▀ █▀▀▀ ▀▀▀▀ ▀  ▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀`,
]
```

Note: Design actual G-AGENT wordmark.

- [ ] **Step 2: Commit**

```bash
git add packages/opencode/src/cli/wordmark-gagent.ts
git commit -m "feat: add g-agent wordmark"
```

---

### Task 5: Modify `ui.ts` to Support G-Agent Branding

**Files:**
- Modify: `packages/opencode/src/cli/ui.ts:1-12`

**Steps:**

- [ ] **Step 1: Check binary name and conditionally import g-agent branding**

In `ui.ts`, check if running as gagent and import from `wordmark-gagent.ts` instead of using inline wordmark:

```typescript
import z from "zod"
import { EOL } from "os"
import { NamedError } from "@opencode-ai/util/error"
import { logo as glyphs } from "./logo"

// Check if running as gagent
const isGagent = process.argv[1]?.includes("gagent")

// Use g-agent wordmark if running as gagent
import { wordmark as gagentWordmark } from "./wordmark-gagent"

export namespace UI {
  const wordmark = isGagent ? gagentWordmark : [
    `⠀                                ▄     `,
    `█▀▀█ █▀▀█ █▀▀█ █▀▀▄ █▀▀▀ █▀▀█ █▀▀█ █▀▀█`,
    `█  █ █  █ █▀▀▀ █  █ █    █  █ █  █ █▀▀▀`,
    `▀▀▀▀ █▀▀▀ ▀▀▀▀ ▀  ▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀`,
  ]
  // ... rest unchanged
```

- [ ] **Step 2: Typecheck**

Run: `cd packages/opencode && bun typecheck`
Expected: PASS (or fix any issues)

- [ ] **Step 3: Commit**

```bash
git add packages/opencode/src/cli/ui.ts
git commit -m "feat: conditionally use g-agent wordmark based on binary name"
```

---

### Task 6: Create G-Agent TUI Logo Component

**Files:**
- Create: `packages/opencode/src/cli/cmd/tui/component/logo-gagent.tsx`

**Steps:**

- [ ] **Step 1: Copy and modify `logo.tsx`**

Copy the content of `logo.tsx` and change the import:

```tsx
import { TextAttributes, RGBA } from "@opentui/core"
import { For, type JSX } from "solid-js"
import { useTheme, tint } from "@tui/context/theme"
import { logo, marks } from "@/cli/logo-gagent"  // Changed from @/cli/logo

// ... rest is same as original logo.tsx
```

- [ ] **Step 2: Commit**

```bash
git add packages/opencode/src/cli/cmd/tui/component/logo-gagent.tsx
git commit -m "feat: add g-agent TUI logo component"
```

---

### Task 7: Modify `logo.tsx` to Use G-Agent Logo

**Files:**
- Modify: `packages/opencode/src/cli/cmd/tui/component/logo.tsx:4`

**Steps:**

- [ ] **Step 1: Change import**

Change line 4 in `logo.tsx` from:
```typescript
import { logo, marks } from "@/cli/logo"
```
to:
```typescript
import { logo, marks } from "@/cli/logo-gagent"
```

- [ ] **Step 2: Typecheck**

Run: `cd packages/opencode && bun typecheck`
Expected: PASS

- [ ] **Step 3: Commit**

```bash
git add packages/opencode/src/cli/cmd/tui/component/logo.tsx
git commit -m "feat: use g-agent logo in TUI"
```

---

### Task 8: Create Custom G-Agent Prompts

**Files:**
- Create: `packages/opencode/src/session/prompt-gagent/default.txt`
- Create: `packages/opencode/src/session/prompt-gagent/anthropic.txt`
- Create: `packages/opencode/src/session/prompt-gagent/gpt.txt`
- Create: `packages/opencode/src/session/prompt-gagent/gemini.txt`

**Steps:**

- [ ] **Step 1: Create `prompt-gagent/default.txt`**

Based on `prompt/default.txt`, change references from "opencode" to "g-agent":
- Line 1: "You are opencode" → "You are g-agent"
- Line 6: "/help" → keep (still works)
- Line 7: GitHub URL → remove or update
- Line 9: "opencode.ai" → remove or update

- [ ] **Step 2: Create `prompt-gagent/anthropic.txt`**

Based on `prompt/anthropic.txt`:
- Line 1: "You are OpenCode" → "You are G-Agent"
- Line 9-12: GitHub/docs URLs → remove or update

- [ ] **Step 3: Create `prompt-gagent/gpt.txt`**

Copy from `prompt/gpt.txt` and update "opencode" references.

- [ ] **Step 4: Create `prompt-gagent/gemini.txt`**

Copy from `prompt/gemini.txt` and update "opencode" references.

- [ ] **Step 5: Commit**

```bash
git add packages/opencode/src/session/prompt-gagent/
git commit -m "feat: add g-agent custom prompts"
```

---

### Task 9: Modify `system.ts` to Use G-Agent Prompts

**Files:**
- Modify: `packages/opencode/src/session/system.ts:5-9`

**Steps:**

- [ ] **Step 1: Check binary name and conditionally import g-agent prompts**

Change the imports in `system.ts`:

```typescript
import { Ripgrep } from "../file/ripgrep"
import { Instance } from "../project/instance"

// Check if running as gagent
const isGagent = typeof process !== "undefined" && process.argv?.[1]?.includes("gagent")

// Conditionally import prompts
import PROMPT_ANTHROPIC_G from "./prompt-gagent/anthropic.txt"
import PROMPT_DEFAULT_G from "./prompt-gagent/default.txt"
import PROMPT_BEAST_G from "./prompt-gagent/beast.txt"
import PROMPT_GEMINI_G from "./prompt-gagent/gemini.txt"
import PROMPT_GPT_G from "./prompt-gagent/gpt.txt"
import PROMPT_KIMI_G from "./prompt-gagent/kimi.txt"

import PROMPT_ANTHROPIC from "./prompt/anthropic.txt"
import PROMPT_DEFAULT from "./prompt/default.txt"
import PROMPT_BEAST from "./prompt/beast.txt"
import PROMPT_GEMINI from "./prompt/gemini.txt"
import PROMPT_GPT from "./prompt/gpt.txt"
import PROMPT_KIMI from "./prompt/kimi.txt"

import PROMPT_CODEX from "./prompt/codex.txt"
import PROMPT_TRINITY from "./prompt/trinity.txt"
import type { Provider } from "@/provider/provider"
import type { Agent } from "@/agent/agent"
import { Permission } from "@/permission"
import { Skill } from "@/skill"

export namespace SystemPrompt {
  export function provider(model: Provider.Model) {
    const P = isGagent ? { beast: PROMPT_BEAST_G, codex: PROMPT_CODEX, gpt: PROMPT_GPT_G, gemini: PROMPT_GEMINI_G, anthropic: PROMPT_ANTHROPIC_G, trinity: PROMPT_TRINITY, kimi: PROMPT_KIMI_G, default: PROMPT_DEFAULT_G } : { beast: PROMPT_BEAST, codex: PROMPT_CODEX, gpt: PROMPT_GPT, gemini: PROMPT_GEMINI, anthropic: PROMPT_ANTHROPIC, trinity: PROMPT_TRINITY, kimi: PROMPT_KIMI, default: PROMPT_DEFAULT }
    if (model.api.id.includes("gpt-4") || model.api.id.includes("o1") || model.api.id.includes("o3"))
      return [P.beast]
    if (model.api.id.includes("gpt")) {
      if (model.api.id.includes("codex")) {
        return [P.codex]
      }
      return [P.gpt]
    }
    if (model.api.id.includes("gemini-")) return [P.gemini]
    if (model.api.id.includes("claude")) return [P.anthropic]
    if (model.api.id.toLowerCase().includes("trinity")) return [P.trinity]
    if (model.api.id.toLowerCase().includes("kimi")) return [P.kimi]
    return [P.default]
  }
```

- [ ] **Step 2: Typecheck**

Run: `cd packages/opencode && bun typecheck`
Expected: PASS

- [ ] **Step 3: Commit**

```bash
git add packages/opencode/src/session/system.ts
git commit -m "feat: conditionally use g-agent prompts based on binary name"
```

---

### Task 10: Create G-Agent Tips View

**Files:**
- Create: `packages/opencode/src/cli/cmd/tui/feature-plugins/home/tips-view-gagent.tsx`

**Steps:**

- [ ] **Step 1: Read original tips array**

Read the full content of `tips-view.tsx` to get the TIPS array.

- [ ] **Step 2: Create g-agent version**

Copy `tips-view.tsx` to `tips-view-gagent.tsx` and:
- Remove tips referencing "opencode"
- Replace "opencode" with "g-agent" or "gagent"
- Remove tips about opencode.ai, GitHub integration, Docker images

- [ ] **Step 3: Commit**

```bash
git add packages/opencode/src/cli/cmd/tui/feature-plugins/home/tips-view-gagent.tsx
git commit -m "feat: add g-agent custom tips"
```

---

### Task 11: Modify `tips.tsx` to Use G-Agent Tips

**Files:**
- Modify: `packages/opencode/src/cli/cmd/tui/feature-plugins/home/tips.tsx:3`

**Steps:**

- [ ] **Step 1: Change import**

Change line 3 in `tips.tsx` from:
```typescript
import { Tips } from "./tips-view"
```
to:
```typescript
import { Tips } from "./tips-view-gagent"
```

- [ ] **Step 2: Typecheck**

Run: `cd packages/opencode && bun typecheck`
Expected: PASS

- [ ] **Step 3: Commit**

```bash
git add packages/opencode/src/cli/cmd/tui/feature-plugins/home/tips.tsx
git commit -m "feat: use g-agent tips"
```

---

## 3. Verification

### Manual Testing

- [ ] `gagent --version` runs and shows version
- [ ] `gagent run` executes correctly
- [ ] Logo displays G-AGENT in terminal
- [ ] Wordmark shows G-AGENT in non-TTY output
- [ ] Session prompts contain "g-agent" identity
- [ ] Tips show gagent commands, no "opencode" references
- [ ] `gagent` uses `~/.config/gagent/` by default
- [ ] `opencode` uses `~/.config/opencode/` by default
- [ ] Both binaries can run concurrently

### Typecheck

- [ ] Run `cd packages/opencode && bun typecheck` - all checks pass

---

## 4. Out of Scope (Technical)

- Modifying opencode.ai URLs in dialogs (pending decision)
- Package name changes
- Config file name changes
- SDK package changes

---

## 5. Change Log

| Date | Version | Changed By | Change Summary | Reason | Affected Sections |
|------|---------|------------|----------------|--------|-------------------|
| 2026-04-11 | v0.1 | g-agent team | Initial plan | First draft | All |
