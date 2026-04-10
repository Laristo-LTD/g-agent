# CLI Rebrand: opencode → g-agent

> **Status:** Draft
> **Author:** g-agent team
> **Date:** 2026-04-10
> **Related Issues:** N/A
> **Spec ID:** SPEC001
> **Approach:** V2 - Minimal Source Mod + Wrapper (maximize syncability)

---

## 1. Problem Statement

### 1.1 User Problem

Genation Co., LTD đang fork opencode để tạo g-agent - một CLI agent nội bộ cho công ty. Hiện tại, toàn bộ UI-facing text (logo, prompts, tips) vẫn hiển thị "opencode", cần thay đổi sang "g-agent".

### 1.2 Business Impact

- Tăng nhận diện thương hiệu nội bộ cho g-agent
- Cải thiện trải nghiệm user khi sử dụng CLI nội bộ
- Hỗ trợ cài đặt song song với opencode gốc (nếu cần)

### 1.3 Success Criteria

- [ ] CLI binary rename: `opencode` → `gagent`
- [ ] Logo ASCII hiển thị "G-AGENT" thay vì "OPENCODE"
- [ ] Wordmark hiển thị "G-AGENT" thay vì "opencode"
- [ ] Session prompts có identity là "g-agent"
- [ ] Tips view không còn references đến "opencode"
- [ ] Dialog URLs (opencode.ai) được loại bỏ
- [ ] Auto-detect config directory: `gagent` dùng `~/.config/gagent`, `opencode` dùng `~/.config/opencode`
- [ ] Có thể chạy `gagent` và `opencode` song song với different config dirs

---

## 2. User Stories & Acceptance Criteria

### Story 1: CLI Binary Rename

**As a** developer using g-agent CLI,
**I want** to run commands with `gagent` instead of `opencode`,
**so that** the CLI feels like a distinct tool from opencode.

#### Acceptance Criteria

- **Given** user has installed g-agent package,
  **When** user runs `gagent --version`,
  **Then** output shows version and binary name is "gagent".

- **Given** user runs `gagent run hello.ts`,
  **When** command executes,
  **Then** binary name in logs is "gagent", not "opencode".

### Story 2: Logo & Wordmark

**As a** developer,
**I want** to see "G-AGENT" branding in the terminal,
**so that** I know I'm using g-agent.

#### Acceptance Criteria

- **Given** user launches `gagent`,
  **When** TUI initializes,
  **Then** ASCII logo displays "G-AGENT" in tech/AI style.
- **Given** user runs `gagent` with non-TTY output,
  **When** wordmark is printed,
  **Then** wordmark text is "G-AGENT".

### Story 3: Session Prompts

**As a** AI agent running in g-agent,
**I want** my identity to be "g-agent",
**so that** I respond appropriately to user.

#### Acceptance Criteria

- **Given** new session starts,
  **When** system prompt is loaded,
  **Then** prompt contains "You are g-agent" as the identity.

### Story 4: Config Directory Auto-Detection

**As a** developer with both opencode and g-agent installed,
**I want** each tool to use its own config directory,
**so that** settings don't conflict.

#### Acceptance Criteria

- **Given** user runs `gagent`,
  **When** tool starts,
  **Then** config directory defaults to `~/.config/gagent`.
- **Given** user runs `opencode`,
  **When** tool starts,
  **Then** config directory defaults to `~/.config/opencode`.

### Story 5: Tips View Cleanup

**As a** user,
**I want** tips to reference g-agent commands,
**so that** I learn correct usage.

#### Acceptance Criteria

- **Given** user sees a random tip,
  **When** tip is displayed,
  **Then** tip does not contain "opencode" or "OpenCode" references.
- **Given** tip mentions commands,
  **When** displayed,
  **Then** tip shows `gagent` instead of `opencode` commands.

---

## 3. Functional Requirements

### 3.1 Core Behaviors

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Rename CLI binary from `opencode` to `gagent` | Must |
| FR-2 | Create ASCII logo "G-AGENT" (4 lines, tech AI style) | Must |
| FR-3 | Update wordmark in CLI output | Must |
| FR-4 | Update all session prompts to use "g-agent" identity | Must |
| FR-5 | Remove/rewrite tips referencing opencode | Must |
| FR-6 | Remove opencode.ai URLs from dialogs | Must |
| FR-7 | Implement auto-detect config directory based on binary name | Must |

### 3.2 Edge Cases

- **gagent run với existing opencode config:** Nếu user có `~/.config/opencode/opencode.json`, gagent sẽ không đọc file này (dùng `~/.config/gagent/` thay thế)
- **Symlink/hardlink:** Không tạo symlink từ `opencode` → `gagent` (Phương án 1)
- **Package upgrades:** Khi npm/bun upgrade `@opencode-ai/opencode`, cả binary `opencode` và `gagent` đều được update (vì cùng package)

### 3.3 Error Handling

| Scenario | Expected Behavior |
|----------|-------------------|
| Binary `gagent` not found | Show error: "gagent: command not found" |
| Config dir `~/.config/gagent` not exist | Auto-create on first run |
| opencode.ai URL in dialog | Remove URL, show generic message |

---

## 4. Non-Functional Requirements

### 4.1 Performance

- Logo rendering: < 10ms
- Config dir detection: < 5ms (simple env check)

### 4.2 Security

- Không hardcode sensitive data trong UI text
- Config files vẫn dùng existing encryption/storage

### 4.3 Constraints

- Platform: Cross-platform (Windows, macOS, Linux)
- Package: Giữ nguyên `@opencode-ai/opencode`
- Dependencies: Không thêm dependencies mới
- Backward compat: `opencode` binary vẫn hoạt động (nhưng dùng `~/.config/opencode/`)

---

## 5. Boundaries

### [ALLOW] Always Do

- Tạo **file mới** cho g-agent customizations (logo, prompts, tips)
- Modify **import statements** để point đến g-agent files
- Tạo wrapper binary `bin/gagent`
- Set env vars cho config directory detection
- **KHÔNG sửa đổi business logic** của opencode

### [CAUTION] Ask First

- Thay đổi package name
- Thay đổi business logic trong source files
- Sửa file trong `packages/sdk/`

### [FORBID] Never Do

- Xóa files gốc của opencode
- Sửa business logic của opencode
- Thay đổi `@opencode-ai/*` imports

---

## 6. Files Structure (V2 Approach)

### 6.1 New Files (G-Agent Customizations)

| File | Description |
|------|-------------|
| `packages/opencode/bin/gagent` | NEW: Wrapper binary |
| `packages/opencode/src/cli/logo-gagent.ts` | NEW: G-Agent ASCII logo |
| `packages/opencode/src/cli/wordmark-gagent.ts` | NEW: G-Agent wordmark |
| `packages/opencode/src/cli/cmd/tui/component/logo-gagent.tsx` | NEW: G-Agent TUI logo component |
| `packages/opencode/src/cli/cmd/tui/feature-plugins/home/tips-view-gagent.tsx` | NEW: G-Agent tips view |
| `packages/opencode/src/session/prompt-gagent/` | NEW: Directory for custom prompts |
| `packages/opencode/src/session/prompt-gagent/default.txt` | NEW: Custom default prompt |
| `packages/opencode/src/session/prompt-gagent/anthropic.txt` | NEW: Custom anthropic prompt |
| `packages/opencode/src/session/prompt-gagent/gpt.txt` | NEW: Custom GPT prompt |
| `packages/opencode/src/session/prompt-gagent/gemini.txt` | NEW: Custom Gemini prompt |

### 6.2 Source Modifications (Minimal - Import Changes Only)

| File | Change Type | Description |
|------|-------------|-------------|
| `packages/opencode/bin/opencode` | Modify | Keep as-is (original binary) |
| `packages/opencode/package.json` | Modify | Add bin entry for `gagent` |
| `packages/opencode/src/cli/cmd/tui/component/logo.tsx` | Modify | Change import to use `logo-gagent.tsx` |
| `packages/opencode/src/cli/cmd/tui/routes/home.tsx` | Modify | Change import to use `tips-view-gagent.tsx` |
| `packages/opencode/src/cli/ui.ts` | Modify | Import wordmark from `wordmark-gagent.ts` |
| `packages/opencode/src/session/prompt/index.ts` | Modify | Load prompts from `prompt-gagent/` directory |

### 6.3 Total Changes

- **New files:** ~10 files
- **Source modifications:** ~5 files (import changes only)
- **No business logic changes** in opencode source

---

## 7. Detailed Changes

### 7.1 Binary Rename & Auto-Detect

**File:** `packages/opencode/bin/opencode` → `packages/opencode/bin/gagent`

```javascript
// Add at top of bin/gagent:
const binaryName = path.basename(process.argv[1])
if (binaryName === "gagent") {
  // Auto-set config directory for g-agent
  process.env.OPENCODE_CONFIG_DIR = process.env.OPENCODE_CONFIG_DIR || 
    path.join(os.homedir(), ".config", "gagent")
}
```

**File:** `packages/opencode/package.json`

```json
{
  "bin": {
    "gagent": "./bin/gagent"
  }
}
```

### 7.1 Binary Wrapper

**File:** `packages/opencode/bin/gagent` (NEW)

Wrapper binary that:
1. Sets `OPENCODE_CONFIG_DIR` to `~/.config/gagent`
2. Spawns the main opencode entry point

### 7.2 ASCII Logo Design

**File:** `packages/opencode/src/cli/logo-gagent.ts` (NEW)

Create new logo with:
- 4 lines (same height as opencode)
- Left: "G-" glyphs with shadows
- Right: "AGENT" glyphs with shadows
- Style: Tech/AI aesthetic with box-drawing characters

### 7.3 Wordmark

**File:** `packages/opencode/src/cli/wordmark-gagent.ts` (NEW)

Create new wordmark array with "G-AGENT" text.

### 7.4 Session Prompts

**File:** `packages/opencode/src/session/prompt-gagent/` (NEW directory)

Create custom prompts with "You are g-agent..." identity.

### 7.5 Tips View

**File:** `packages/opencode/src/cli/cmd/tui/feature-plugins/home/tips-view-gagent.tsx` (NEW)

Create custom tips with:
- No "opencode" references
- Use `gagent` commands instead
- Keep opencode.ai URLs (pending decision)

---

## 8. Out of Scope

- Package name changes (`@opencode-ai/opencode` stays)
- Config file name changes (`opencode.json`, `tui.json` stay)
- SDK package changes
- SDK internal import changes
- XDG directory base name changes (share/cache/state still use "opencode")
- Creating backward-compat symlinks
- Migration tools for existing opencode users
- Modifying opencode business logic
- Deleting opencode source files

---

## 9. Verification

### 9.1 Test Plan

| Requirement | Test Method | Status |
|-------------|-------------|--------|
| FR-1: Binary wrapper | Manual: `gagent --version` | Pending |
| FR-2: Logo display | Manual: screenshot TUI startup | Pending |
| FR-3: Wordmark | Manual: check non-TTY output | Pending |
| FR-4: Session prompts | Unit test: check prompt content | Pending |
| FR-5: Tips cleanup | Grep: search for "opencode" in tips-gagent | Pending |
| FR-6: URL removal | Keep opencode.ai URLs (pending) | N/A |
| FR-7: Config auto-detect | Manual: run both binaries, check config dirs | Pending |

### 9.2 Acceptance Checklist

- [ ] `gagent --version` works and shows "gagent"
- [ ] `gagent run` executes correctly
- [ ] Logo displays "G-AGENT" in terminal
- [ ] Wordmark shows "G-AGENT"
- [ ] Session prompts contain "g-agent" identity
- [ ] No "opencode" references in tips-gagent
- [ ] `gagent` uses `~/.config/gagent/` by default
- [ ] `opencode` uses `~/.config/opencode/` by default
- [ ] Both binaries can run concurrently
- [ ] Original `bin/opencode` still works unchanged
- [ ] No business logic modified in opencode source

---

## 10. Sync Strategy

### 10.1 Principles

1. **Never modify opencode business logic** - Only create new files and change imports
2. **Isolate g-agent customizations** - All customizations in dedicated files (`*-gagent.ts`, `*-gagent.tsx`, `prompt-gagent/`)
3. **Minimal import changes** - Only change import statements to point to g-agent files

### 10.2 Sync Checklist

When syncing with upstream opencode:

- [ ] Check `bin/gagent` - verify wrapper logic still works
- [ ] Check `src/cli/logo-gagent.ts` - reapply logo design
- [ ] Check `src/cli/wordmark-gagent.ts` - reapply wordmark
- [ ] Check `src/session/prompt-gagent/` - reapply custom prompts
- [ ] Check `src/cli/cmd/tui/feature-plugins/home/tips-view-gagent.tsx` - reapply tips
- [ ] Verify import statements in modified files still point to correct g-agent files

### 10.3 New Files Tracking

| File | Purpose | Sync Priority |
|------|---------|--------------|
| `bin/gagent` | Wrapper binary | High |
| `logo-gagent.ts` | Logo | High |
| `wordmark-gagent.ts` | Wordmark | High |
| `tips-view-gagent.tsx` | Tips | Medium |
| `prompt-gagent/*.txt` | Prompts | Low (rarely changes) |

---

## 11. Change Log

| Date | Version | Changed By | Change Summary | Reason | Affected Sections |
|------|---------|------------|----------------|--------|-------------------|
| 2026-04-10 | v0.1 | g-agent team | Initial spec | Initial draft | All |
| 2026-04-10 | v0.2 | g-agent team | Changed approach to V2 | Max syncability | §6, §7, §10 |
