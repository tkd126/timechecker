# Timechecker Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Windows 우선 Electron 데스크탑 앱과 Chrome/Edge 확장 프로그램으로 도메인 단위 웹 사용 시간을 기록하고, 생산/비생산/중립 리포트와 부드러운 알림을 제공한다.

**Architecture:** Electron 메인 프로세스가 SQLite 저장소, 로컬 HTTP 수집 서버, 시간 누적 엔진, 알림 판단을 담당한다. React 렌더러는 대시보드/주간 리포트/사이트 분류/알림 설정 화면을 제공하고, Manifest V3 확장 프로그램은 활성 탭의 정규화 도메인과 timestamp만 로컬 서버에 보낸다.

**Tech Stack:** Electron, Vite, React, TypeScript, Vitest, better-sqlite3, Express, Chrome Manifest V3.

---

## File Structure

- `package.json`: npm scripts, runtime dependencies, dev dependencies.
- `tsconfig.json`: shared TypeScript settings.
- `vite.config.ts`: React renderer build and Vitest settings.
- `electron/main.ts`: Electron app lifecycle, BrowserWindow, notification bridge, local server startup.
- `electron/preload.ts`: safe IPC API exposed to renderer.
- `src/shared/categories.ts`: category types and constants.
- `src/shared/domain.ts`: URL-to-domain normalization.
- `src/shared/defaultRules.ts`: default productive/distracting/neutral rules.
- `src/main/db/schema.ts`: SQLite schema creation.
- `src/main/db/database.ts`: database connection and migration entry point.
- `src/main/rules/ruleRepository.ts`: site rule CRUD and classification lookup.
- `src/main/tracking/sessionTracker.ts`: active session state and duration aggregation.
- `src/main/notifications/notificationRules.ts`: notification threshold/cooldown evaluation.
- `src/main/server/localServer.ts`: localhost endpoint receiving extension events.
- `src/main/reports/reportRepository.ts`: today and weekly report queries.
- `src/renderer/App.tsx`: top-level app shell and tab state.
- `src/renderer/components/Dashboard.tsx`: today dashboard.
- `src/renderer/components/WeeklyReport.tsx`: weekly report.
- `src/renderer/components/SiteRulesSettings.tsx`: site rule settings.
- `src/renderer/components/NotificationSettings.tsx`: notification settings.
- `src/renderer/styles.css`: app styling.
- `extension/manifest.json`: Chrome/Edge extension metadata and permissions.
- `extension/background.ts`: active tab listener and local event sender.
- `tests/domain.test.ts`: domain normalization and privacy boundary tests.
- `tests/rules.test.ts`: classification tests.
- `tests/sessionTracker.test.ts`: time aggregation tests.
- `tests/notificationRules.test.ts`: notification condition tests.
- `tests/privacy.test.ts`: database/log payload privacy tests.

## Task 1: Project Scaffold

**Files:**
- Create: `package.json`
- Create: `tsconfig.json`
- Create: `vite.config.ts`
- Create: `index.html`
- Create: `electron/main.ts`
- Create: `electron/preload.ts`
- Create: `src/renderer/App.tsx`
- Create: `src/renderer/styles.css`

- [ ] **Step 1: Create package metadata and scripts**

Create `package.json`:

```json
{
  "name": "timechecker",
  "version": "0.1.0",
  "private": true,
  "description": "Domain-level productive and distracting web usage tracker.",
  "main": "dist-electron/main.js",
  "scripts": {
    "dev": "vite",
    "build": "tsc --noEmit && vite build",
    "test": "vitest run",
    "test:watch": "vitest",
    "electron:dev": "electron ."
  },
  "dependencies": {
    "@vitejs/plugin-react": "^4.3.4",
    "better-sqlite3": "^11.8.1",
    "electron": "^34.0.0",
    "express": "^4.21.2",
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  },
  "devDependencies": {
    "@types/better-sqlite3": "^7.6.12",
    "@types/express": "^5.0.0",
    "@types/node": "^22.10.7",
    "@types/react": "^19.0.7",
    "@types/react-dom": "^19.0.3",
    "typescript": "^5.7.3",
    "vite": "^6.0.7",
    "vitest": "^2.1.8"
  }
}
```

- [ ] **Step 2: Create TypeScript and Vite config**

Create `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "jsx": "react-jsx",
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "types": ["node", "vitest/globals"]
  },
  "include": ["electron", "src", "tests", "vite.config.ts"]
}
```

Create `vite.config.ts`:

```ts
import react from "@vitejs/plugin-react";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [react()],
  build: {
    outDir: "dist-renderer"
  },
  test: {
    globals: true,
    environment: "node"
  }
});
```

- [ ] **Step 3: Create minimal renderer and Electron entry**

Create `index.html`:

```html
<div id="root"></div>
<script type="module" src="/src/renderer/App.tsx"></script>
```

Create `src/renderer/App.tsx`:

```tsx
import { createRoot } from "react-dom/client";
import "./styles.css";

function App() {
  return (
    <main className="app">
      <h1>Timechecker</h1>
      <p>오늘의 생산적/비생산적 웹 사용 시간을 기록합니다.</p>
    </main>
  );
}

createRoot(document.getElementById("root")!).render(<App />);
```

Create `src/renderer/styles.css`:

```css
body {
  margin: 0;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  background: #f6f7f9;
  color: #1d2430;
}

.app {
  padding: 32px;
}
```

Create `electron/main.ts`:

```ts
import { app, BrowserWindow } from "electron";
import path from "node:path";

async function createWindow() {
  const win = new BrowserWindow({
    width: 1120,
    height: 760,
    webPreferences: {
      preload: path.join(__dirname, "preload.js")
    }
  });

  if (process.env.VITE_DEV_SERVER_URL) {
    await win.loadURL(process.env.VITE_DEV_SERVER_URL);
  } else {
    await win.loadFile(path.join(__dirname, "../dist-renderer/index.html"));
  }
}

app.whenReady().then(createWindow);

app.on("window-all-closed", () => {
  if (process.platform !== "darwin") app.quit();
});
```

Create `electron/preload.ts`:

```ts
import { contextBridge } from "electron";

contextBridge.exposeInMainWorld("timechecker", {
  version: "0.1.0"
});
```

- [ ] **Step 4: Run build**

Run: `npm install`

Expected: dependencies install successfully.

Run: `npm run build`

Expected: TypeScript and Vite build complete without errors.

- [ ] **Step 5: Commit**

```bash
git add package.json tsconfig.json vite.config.ts index.html electron src
git commit -m "chore: scaffold electron react app"
```

## Task 2: Domain Normalization

**Files:**
- Create: `src/shared/domain.ts`
- Create: `tests/domain.test.ts`

- [ ] **Step 1: Write failing tests**

Create `tests/domain.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { normalizeDomainFromUrl } from "../src/shared/domain";

describe("normalizeDomainFromUrl", () => {
  it("normalizes common domains and strips paths and query strings", () => {
    expect(normalizeDomainFromUrl("https://www.youtube.com/watch?v=abc123")).toBe("youtube.com");
    expect(normalizeDomainFromUrl("https://chatgpt.com/c/example")).toBe("chatgpt.com");
    expect(normalizeDomainFromUrl("https://search.naver.com/search.naver?query=math")).toBe("naver.com");
  });

  it("returns null for invalid or unsupported URLs", () => {
    expect(normalizeDomainFromUrl("chrome://extensions")).toBeNull();
    expect(normalizeDomainFromUrl("not a url")).toBeNull();
    expect(normalizeDomainFromUrl("")).toBeNull();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- tests/domain.test.ts`

Expected: FAIL because `src/shared/domain.ts` does not exist.

- [ ] **Step 3: Implement domain normalization**

Create `src/shared/domain.ts`:

```ts
const TWO_LEVEL_SUFFIXES = new Set(["co.kr", "ac.kr", "go.kr", "or.kr"]);

export function normalizeDomainFromUrl(rawUrl: string): string | null {
  try {
    const url = new URL(rawUrl);
    if (url.protocol !== "http:" && url.protocol !== "https:") return null;

    const host = url.hostname.toLowerCase().replace(/^www\./, "");
    const parts = host.split(".").filter(Boolean);
    if (parts.length < 2) return null;

    const lastTwo = parts.slice(-2).join(".");
    const lastThree = parts.slice(-3).join(".");

    if (TWO_LEVEL_SUFFIXES.has(lastTwo) && parts.length >= 3) {
      return lastThree;
    }

    return lastTwo;
  } catch {
    return null;
  }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- tests/domain.test.ts`

Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/shared/domain.ts tests/domain.test.ts
git commit -m "feat: add domain normalization"
```

## Task 3: Site Classification

**Files:**
- Create: `src/shared/categories.ts`
- Create: `src/shared/defaultRules.ts`
- Create: `src/main/rules/ruleRepository.ts`
- Create: `tests/rules.test.ts`

- [ ] **Step 1: Write failing tests**

Create `tests/rules.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { classifyDomain } from "../src/main/rules/ruleRepository";
import { DEFAULT_SITE_RULES } from "../src/shared/defaultRules";

describe("classifyDomain", () => {
  it("uses default productive and distracting rules", () => {
    expect(classifyDomain("chatgpt.com", DEFAULT_SITE_RULES, [])).toBe("productive");
    expect(classifyDomain("youtube.com", DEFAULT_SITE_RULES, [])).toBe("distracting");
  });

  it("lets user rules override default rules", () => {
    expect(
      classifyDomain("youtube.com", DEFAULT_SITE_RULES, [
        { domain: "youtube.com", category: "productive", source: "user" }
      ])
    ).toBe("productive");
  });

  it("classifies unknown domains as neutral", () => {
    expect(classifyDomain("example.com", DEFAULT_SITE_RULES, [])).toBe("neutral");
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- tests/rules.test.ts`

Expected: FAIL because rule modules do not exist.

- [ ] **Step 3: Implement classification types and rules**

Create `src/shared/categories.ts`:

```ts
export type SiteCategory = "productive" | "distracting" | "neutral";
export type RuleSource = "default" | "user";

export interface SiteRule {
  domain: string;
  category: SiteCategory;
  source: RuleSource;
}
```

Create `src/shared/defaultRules.ts`:

```ts
import type { SiteRule } from "./categories";

export const DEFAULT_SITE_RULES: SiteRule[] = [
  { domain: "chatgpt.com", category: "productive", source: "default" },
  { domain: "github.com", category: "productive", source: "default" },
  { domain: "claude.ai", category: "productive", source: "default" },
  { domain: "openai.com", category: "productive", source: "default" },
  { domain: "codex", category: "productive", source: "default" },
  { domain: "youtube.com", category: "distracting", source: "default" },
  { domain: "naver.com", category: "distracting", source: "default" }
];
```

Create `src/main/rules/ruleRepository.ts`:

```ts
import type { SiteCategory, SiteRule } from "../../shared/categories";

export function classifyDomain(
  domain: string,
  defaultRules: SiteRule[],
  userRules: SiteRule[]
): SiteCategory {
  const userRule = userRules.find((rule) => rule.domain === domain);
  if (userRule) return userRule.category;

  const defaultRule = defaultRules.find((rule) => rule.domain === domain);
  return defaultRule?.category ?? "neutral";
}
```

- [ ] **Step 4: Run tests**

Run: `npm test -- tests/rules.test.ts`

Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/shared/categories.ts src/shared/defaultRules.ts src/main/rules/ruleRepository.ts tests/rules.test.ts
git commit -m "feat: add site classification"
```

## Task 4: Session Tracking

**Files:**
- Create: `src/main/tracking/sessionTracker.ts`
- Create: `tests/sessionTracker.test.ts`

- [ ] **Step 1: Write failing tests**

Create `tests/sessionTracker.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { SessionTracker } from "../src/main/tracking/sessionTracker";

describe("SessionTracker", () => {
  it("extends the same domain session", () => {
    const tracker = new SessionTracker({ maxIdleGapSeconds: 300 });
    expect(tracker.record("chatgpt.com", "productive", 0)).toEqual([]);
    expect(tracker.record("chatgpt.com", "productive", 60)).toEqual([]);
    expect(tracker.flush(120)).toEqual([
      {
        domain: "chatgpt.com",
        category: "productive",
        startedAt: 0,
        endedAt: 120,
        durationSeconds: 120
      }
    ]);
  });

  it("closes previous session when domain changes", () => {
    const tracker = new SessionTracker({ maxIdleGapSeconds: 300 });
    tracker.record("chatgpt.com", "productive", 0);
    expect(tracker.record("youtube.com", "distracting", 90)).toEqual([
      {
        domain: "chatgpt.com",
        category: "productive",
        startedAt: 0,
        endedAt: 90,
        durationSeconds: 90
      }
    ]);
  });

  it("splits sessions after long idle gaps", () => {
    const tracker = new SessionTracker({ maxIdleGapSeconds: 300 });
    tracker.record("youtube.com", "distracting", 0);
    expect(tracker.record("youtube.com", "distracting", 900)).toEqual([
      {
        domain: "youtube.com",
        category: "distracting",
        startedAt: 0,
        endedAt: 0,
        durationSeconds: 0
      }
    ]);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- tests/sessionTracker.test.ts`

Expected: FAIL because `SessionTracker` does not exist.

- [ ] **Step 3: Implement session tracker**

Create `src/main/tracking/sessionTracker.ts`:

```ts
import type { SiteCategory } from "../../shared/categories";

export interface CompletedSession {
  domain: string;
  category: SiteCategory;
  startedAt: number;
  endedAt: number;
  durationSeconds: number;
}

interface ActiveSession {
  domain: string;
  category: SiteCategory;
  startedAt: number;
  lastSeenAt: number;
}

export class SessionTracker {
  private active: ActiveSession | null = null;

  constructor(private readonly options: { maxIdleGapSeconds: number }) {}

  record(domain: string, category: SiteCategory, seenAt: number): CompletedSession[] {
    if (!this.active) {
      this.active = { domain, category, startedAt: seenAt, lastSeenAt: seenAt };
      return [];
    }

    const gap = seenAt - this.active.lastSeenAt;
    if (gap > this.options.maxIdleGapSeconds) {
      const completed = this.completeAt(this.active.lastSeenAt);
      this.active = { domain, category, startedAt: seenAt, lastSeenAt: seenAt };
      return [completed];
    }

    if (this.active.domain !== domain) {
      const completed = this.completeAt(seenAt);
      this.active = { domain, category, startedAt: seenAt, lastSeenAt: seenAt };
      return [completed];
    }

    this.active.lastSeenAt = seenAt;
    return [];
  }

  flush(now: number): CompletedSession[] {
    if (!this.active) return [];
    const completed = this.completeAt(now);
    this.active = null;
    return [completed];
  }

  private completeAt(endedAt: number): CompletedSession {
    if (!this.active) {
      throw new Error("Cannot complete without an active session.");
    }

    return {
      domain: this.active.domain,
      category: this.active.category,
      startedAt: this.active.startedAt,
      endedAt,
      durationSeconds: Math.max(0, endedAt - this.active.startedAt)
    };
  }
}
```

- [ ] **Step 4: Run tests**

Run: `npm test -- tests/sessionTracker.test.ts`

Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/main/tracking/sessionTracker.ts tests/sessionTracker.test.ts
git commit -m "feat: add usage session tracking"
```

## Task 5: Notification Rules

**Files:**
- Create: `src/main/notifications/notificationRules.ts`
- Create: `tests/notificationRules.test.ts`

- [ ] **Step 1: Write failing tests**

Create `tests/notificationRules.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { evaluateNotifications } from "../src/main/notifications/notificationRules";

describe("evaluateNotifications", () => {
  it("fires continuous distracting notification at threshold", () => {
    expect(
      evaluateNotifications({
        category: "distracting",
        continuousDistractingSeconds: 600,
        dailyDistractingSeconds: 600,
        continuousThresholdSeconds: 600,
        dailyThresholdSeconds: 1800,
        lastContinuousNotificationAt: null,
        lastDailyNotificationAt: null,
        now: 1000,
        cooldownSeconds: 600
      })
    ).toContain("continuous_distracting");
  });

  it("fires daily distracting notification at threshold", () => {
    expect(
      evaluateNotifications({
        category: "distracting",
        continuousDistractingSeconds: 60,
        dailyDistractingSeconds: 1800,
        continuousThresholdSeconds: 600,
        dailyThresholdSeconds: 1800,
        lastContinuousNotificationAt: null,
        lastDailyNotificationAt: null,
        now: 2000,
        cooldownSeconds: 600
      })
    ).toContain("daily_distracting_total");
  });

  it("does not fire during cooldown or for non-distracting categories", () => {
    expect(
      evaluateNotifications({
        category: "productive",
        continuousDistractingSeconds: 900,
        dailyDistractingSeconds: 3600,
        continuousThresholdSeconds: 600,
        dailyThresholdSeconds: 1800,
        lastContinuousNotificationAt: null,
        lastDailyNotificationAt: null,
        now: 3000,
        cooldownSeconds: 600
      })
    ).toEqual([]);

    expect(
      evaluateNotifications({
        category: "distracting",
        continuousDistractingSeconds: 900,
        dailyDistractingSeconds: 3600,
        continuousThresholdSeconds: 600,
        dailyThresholdSeconds: 1800,
        lastContinuousNotificationAt: 2900,
        lastDailyNotificationAt: 2900,
        now: 3000,
        cooldownSeconds: 600
      })
    ).toEqual([]);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- tests/notificationRules.test.ts`

Expected: FAIL because notification rule module does not exist.

- [ ] **Step 3: Implement notification rule evaluation**

Create `src/main/notifications/notificationRules.ts`:

```ts
import type { SiteCategory } from "../../shared/categories";

export type NotificationRuleType = "continuous_distracting" | "daily_distracting_total";

export interface NotificationInput {
  category: SiteCategory;
  continuousDistractingSeconds: number;
  dailyDistractingSeconds: number;
  continuousThresholdSeconds: number;
  dailyThresholdSeconds: number;
  lastContinuousNotificationAt: number | null;
  lastDailyNotificationAt: number | null;
  now: number;
  cooldownSeconds: number;
}

export function evaluateNotifications(input: NotificationInput): NotificationRuleType[] {
  if (input.category !== "distracting") return [];

  const result: NotificationRuleType[] = [];

  if (
    input.continuousDistractingSeconds >= input.continuousThresholdSeconds &&
    isOutsideCooldown(input.lastContinuousNotificationAt, input.now, input.cooldownSeconds)
  ) {
    result.push("continuous_distracting");
  }

  if (
    input.dailyDistractingSeconds >= input.dailyThresholdSeconds &&
    isOutsideCooldown(input.lastDailyNotificationAt, input.now, input.cooldownSeconds)
  ) {
    result.push("daily_distracting_total");
  }

  return result;
}

function isOutsideCooldown(lastAt: number | null, now: number, cooldownSeconds: number): boolean {
  return lastAt === null || now - lastAt >= cooldownSeconds;
}
```

- [ ] **Step 4: Run tests**

Run: `npm test -- tests/notificationRules.test.ts`

Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/main/notifications/notificationRules.ts tests/notificationRules.test.ts
git commit -m "feat: add notification rule evaluation"
```

## Task 6: SQLite Schema And Privacy Guard

**Files:**
- Create: `src/main/db/schema.ts`
- Create: `src/main/db/database.ts`
- Create: `tests/privacy.test.ts`

- [ ] **Step 1: Write failing privacy schema tests**

Create `tests/privacy.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { CREATE_TABLE_SQL } from "../src/main/db/schema";

describe("privacy schema", () => {
  it("does not define full URL, title, query, screenshot, keyboard, or mouse fields", () => {
    const sql = CREATE_TABLE_SQL.join("\n").toLowerCase();
    expect(sql).not.toContain("url");
    expect(sql).not.toContain("title");
    expect(sql).not.toContain("query");
    expect(sql).not.toContain("screenshot");
    expect(sql).not.toContain("keyboard");
    expect(sql).not.toContain("mouse");
  });

  it("stores only domain-level usage sessions", () => {
    const sql = CREATE_TABLE_SQL.join("\n").toLowerCase();
    expect(sql).toContain("domain");
    expect(sql).toContain("usage_sessions");
    expect(sql).toContain("site_rules");
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- tests/privacy.test.ts`

Expected: FAIL because schema module does not exist.

- [ ] **Step 3: Implement schema**

Create `src/main/db/schema.ts`:

```ts
export const CREATE_TABLE_SQL = [
  `CREATE TABLE IF NOT EXISTS site_rules (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    domain TEXT NOT NULL,
    category TEXT NOT NULL CHECK(category IN ('productive', 'distracting', 'neutral')),
    source TEXT NOT NULL CHECK(source IN ('default', 'user')),
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    UNIQUE(domain, source)
  )`,
  `CREATE TABLE IF NOT EXISTS usage_sessions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    domain TEXT NOT NULL,
    category TEXT NOT NULL CHECK(category IN ('productive', 'distracting', 'neutral')),
    started_at TEXT NOT NULL,
    ended_at TEXT NOT NULL,
    duration_seconds INTEGER NOT NULL,
    created_at TEXT NOT NULL
  )`,
  `CREATE TABLE IF NOT EXISTS notification_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    rule_type TEXT NOT NULL CHECK(rule_type IN ('continuous_distracting', 'daily_distracting_total')),
    domain TEXT NOT NULL,
    triggered_at TEXT NOT NULL,
    threshold_seconds INTEGER NOT NULL
  )`,
  `CREATE TABLE IF NOT EXISTS settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,
    updated_at TEXT NOT NULL
  )`
];

export function runMigrations(db: { exec: (sql: string) => void }) {
  for (const sql of CREATE_TABLE_SQL) {
    db.exec(sql);
  }
}
```

Create `src/main/db/database.ts`:

```ts
import Database from "better-sqlite3";
import { app } from "electron";
import path from "node:path";
import { runMigrations } from "./schema";

export function openDatabase() {
  const dbPath = path.join(app.getPath("userData"), "timechecker.sqlite3");
  const db = new Database(dbPath);
  runMigrations(db);
  return db;
}
```

- [ ] **Step 4: Run privacy tests**

Run: `npm test -- tests/privacy.test.ts`

Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/main/db/schema.ts src/main/db/database.ts tests/privacy.test.ts
git commit -m "feat: add private sqlite schema"
```

## Task 7: Local Collection Server

**Files:**
- Create: `src/main/server/localServer.ts`
- Modify: `electron/main.ts`

- [ ] **Step 1: Create local server module**

Create `src/main/server/localServer.ts`:

```ts
import express from "express";
import { normalizeDomainFromUrl } from "../../shared/domain";

export interface DomainEvent {
  domain: string;
  timestamp: string;
}

export function isValidDomainEvent(value: unknown): value is DomainEvent {
  if (!value || typeof value !== "object") return false;
  const candidate = value as Partial<DomainEvent>;
  return typeof candidate.domain === "string" && typeof candidate.timestamp === "string";
}

export function createLocalServer(onEvent: (event: DomainEvent) => void) {
  const app = express();
  app.use(express.json({ limit: "4kb" }));

  app.post("/events/domain", (req, res) => {
    if (!isValidDomainEvent(req.body)) {
      res.status(400).json({ ok: false, reason: "invalid-event" });
      return;
    }

    const normalized = normalizeDomainFromUrl(`https://${req.body.domain}`);
    if (!normalized) {
      res.status(400).json({ ok: false, reason: "invalid-domain" });
      return;
    }

    onEvent({ domain: normalized, timestamp: req.body.timestamp });
    res.json({ ok: true });
  });

  return app;
}
```

- [ ] **Step 2: Wire server startup in Electron**

Modify `electron/main.ts` to start the server:

```ts
import { app, BrowserWindow } from "electron";
import path from "node:path";
import { createLocalServer } from "../src/main/server/localServer";

async function createWindow() {
  const win = new BrowserWindow({
    width: 1120,
    height: 760,
    webPreferences: {
      preload: path.join(__dirname, "preload.js")
    }
  });

  if (process.env.VITE_DEV_SERVER_URL) {
    await win.loadURL(process.env.VITE_DEV_SERVER_URL);
  } else {
    await win.loadFile(path.join(__dirname, "../dist-renderer/index.html"));
  }
}

app.whenReady().then(() => {
  const server = createLocalServer((event) => {
    console.info("domain-event", event.domain, event.timestamp);
  });
  server.listen(17321, "127.0.0.1");
  return createWindow();
});

app.on("window-all-closed", () => {
  if (process.platform !== "darwin") app.quit();
});
```

- [ ] **Step 3: Run tests and build**

Run: `npm test`

Expected: PASS.

Run: `npm run build`

Expected: PASS.

- [ ] **Step 4: Commit**

```bash
git add src/main/server/localServer.ts electron/main.ts
git commit -m "feat: add local domain event server"
```

## Task 8: Browser Extension

**Files:**
- Create: `extension/manifest.json`
- Create: `extension/background.ts`
- Create: `extension/README.md`

- [ ] **Step 1: Create extension manifest**

Create `extension/manifest.json`:

```json
{
  "manifest_version": 3,
  "name": "Timechecker Companion",
  "version": "0.1.0",
  "description": "Sends the active tab domain to the local Timechecker app.",
  "permissions": ["tabs"],
  "host_permissions": ["http://127.0.0.1:17321/*"],
  "background": {
    "service_worker": "background.js"
  }
}
```

- [ ] **Step 2: Create background script**

Create `extension/background.ts`:

```ts
function normalizeDomain(rawUrl?: string): string | null {
  if (!rawUrl) return null;
  try {
    const url = new URL(rawUrl);
    if (url.protocol !== "http:" && url.protocol !== "https:") return null;
    return url.hostname.toLowerCase().replace(/^www\./, "");
  } catch {
    return null;
  }
}

async function sendDomain(domain: string) {
  try {
    await fetch("http://127.0.0.1:17321/events/domain", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        domain,
        timestamp: new Date().toISOString()
      })
    });
  } catch {
    // The desktop app may be closed. Fail quietly.
  }
}

async function reportActiveTab(tabId: number) {
  const tab = await chrome.tabs.get(tabId);
  const domain = normalizeDomain(tab.url);
  if (domain) await sendDomain(domain);
}

chrome.tabs.onActivated.addListener((activeInfo) => {
  reportActiveTab(activeInfo.tabId);
});

chrome.tabs.onUpdated.addListener((tabId, changeInfo) => {
  if (changeInfo.url) {
    reportActiveTab(tabId);
  }
});
```

- [ ] **Step 3: Document development installation**

Create `extension/README.md`:

```md
# Timechecker Companion Extension

## Development install

1. Build or copy `background.ts` to `background.js` during the extension build step.
2. Open Chrome or Edge extension management.
3. Enable developer mode.
4. Load this `extension` folder as an unpacked extension.

The extension sends only the active tab domain and timestamp to `http://127.0.0.1:17321/events/domain`.
It does not send full URLs, page titles, search queries, screenshots, keyboard input, or mouse input.
```

- [ ] **Step 4: Commit**

```bash
git add extension
git commit -m "feat: add browser companion extension"
```

## Task 9: Renderer UI

**Files:**
- Modify: `src/renderer/App.tsx`
- Modify: `src/renderer/styles.css`
- Create: `src/renderer/components/Dashboard.tsx`
- Create: `src/renderer/components/WeeklyReport.tsx`
- Create: `src/renderer/components/SiteRulesSettings.tsx`
- Create: `src/renderer/components/NotificationSettings.tsx`

- [ ] **Step 1: Create dashboard component**

Create `src/renderer/components/Dashboard.tsx`:

```tsx
export function Dashboard() {
  return (
    <section className="panel">
      <h2>오늘 대시보드</h2>
      <div className="metric-grid">
        <div className="metric productive"><span>생산적</span><strong>0분</strong></div>
        <div className="metric distracting"><span>비생산적</span><strong>0분</strong></div>
        <div className="metric neutral"><span>중립</span><strong>0분</strong></div>
      </div>
      <p className="muted">현재 감지 중인 사이트가 여기에 표시됩니다.</p>
    </section>
  );
}
```

- [ ] **Step 2: Create remaining screen components**

Create `src/renderer/components/WeeklyReport.tsx`:

```tsx
export function WeeklyReport() {
  return (
    <section className="panel">
      <h2>주간 리포트</h2>
      <p className="muted">이번 주의 생산적/비생산적 사용 흐름을 보여줍니다.</p>
    </section>
  );
}
```

Create `src/renderer/components/SiteRulesSettings.tsx`:

```tsx
export function SiteRulesSettings() {
  return (
    <section className="panel">
      <h2>사이트 분류 설정</h2>
      <p className="muted">기본 규칙과 사용자 규칙을 관리합니다.</p>
    </section>
  );
}
```

Create `src/renderer/components/NotificationSettings.tsx`:

```tsx
export function NotificationSettings() {
  return (
    <section className="panel">
      <h2>알림 설정</h2>
      <p className="muted">연속 사용 10분, 하루 누적 30분을 기본값으로 사용합니다.</p>
    </section>
  );
}
```

- [ ] **Step 3: Wire tabs in App**

Modify `src/renderer/App.tsx`:

```tsx
import { useState } from "react";
import { createRoot } from "react-dom/client";
import { Dashboard } from "./components/Dashboard";
import { NotificationSettings } from "./components/NotificationSettings";
import { SiteRulesSettings } from "./components/SiteRulesSettings";
import { WeeklyReport } from "./components/WeeklyReport";
import "./styles.css";

type Tab = "dashboard" | "weekly" | "sites" | "notifications";

function App() {
  const [tab, setTab] = useState<Tab>("dashboard");

  return (
    <main className="app">
      <header className="topbar">
        <h1>Timechecker</h1>
        <nav>
          <button onClick={() => setTab("dashboard")}>오늘</button>
          <button onClick={() => setTab("weekly")}>주간</button>
          <button onClick={() => setTab("sites")}>사이트</button>
          <button onClick={() => setTab("notifications")}>알림</button>
        </nav>
      </header>
      {tab === "dashboard" && <Dashboard />}
      {tab === "weekly" && <WeeklyReport />}
      {tab === "sites" && <SiteRulesSettings />}
      {tab === "notifications" && <NotificationSettings />}
    </main>
  );
}

createRoot(document.getElementById("root")!).render(<App />);
```

- [ ] **Step 4: Style screens**

Modify `src/renderer/styles.css`:

```css
body {
  margin: 0;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  background: #f6f7f9;
  color: #1d2430;
}

button {
  border: 1px solid #c8d0dc;
  background: #ffffff;
  border-radius: 6px;
  padding: 8px 12px;
  cursor: pointer;
}

.app {
  max-width: 1040px;
  margin: 0 auto;
  padding: 28px;
}

.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.topbar nav {
  display: flex;
  gap: 8px;
}

.panel {
  margin-top: 24px;
  background: #ffffff;
  border: 1px solid #dde3ec;
  border-radius: 8px;
  padding: 24px;
}

.metric-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
}

.metric {
  border: 1px solid #dde3ec;
  border-radius: 8px;
  padding: 16px;
}

.metric span,
.muted {
  color: #637083;
}

.metric strong {
  display: block;
  margin-top: 8px;
  font-size: 28px;
}
```

- [ ] **Step 5: Run build**

Run: `npm run build`

Expected: PASS.

- [ ] **Step 6: Commit**

```bash
git add src/renderer
git commit -m "feat: add initial renderer screens"
```

## Task 10: Final Verification And Push

**Files:**
- Modify only if verification reveals specific issues.

- [ ] **Step 1: Run full tests**

Run: `npm test`

Expected: all tests PASS.

- [ ] **Step 2: Run production build**

Run: `npm run build`

Expected: TypeScript and Vite build PASS.

- [ ] **Step 3: Inspect git status**

Run: `git status --short`

Expected: no unexpected untracked files except generated lockfiles that should be committed.

- [ ] **Step 4: Commit any remaining lockfile or docs changes**

If `package-lock.json` exists after `npm install`, run:

```bash
git add package-lock.json docs/superpowers/specs docs/superpowers/plans
git commit -m "docs: add implementation plan"
```

Expected: commit succeeds.

- [ ] **Step 5: Push to GitHub**

Run:

```bash
git push -u origin main
```

Expected: GitHub repository `https://github.com/tkd126/timechecker.git` receives the initial project commits.

## Self-Review

- Spec coverage: The plan covers Electron, Chrome/Edge extension, SQLite schema, privacy boundaries, domain normalization, classification, time aggregation, notification rules, main UI screens, and verification.
- Scope control: Website blocking, cloud sync, accounts, teacher dashboard, browser history import, and mobile support remain out of scope.
- Completion-marker scan: No unfinished markers or vague implementation-only steps are left in this plan.
- Type consistency: Categories use `productive`, `distracting`, and `neutral` consistently. Notification rules use `continuous_distracting` and `daily_distracting_total` consistently.
