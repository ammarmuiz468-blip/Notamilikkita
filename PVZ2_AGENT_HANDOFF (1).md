# PVZ2 Definitive Web — Agent Handoff / Project Memory

**Purpose:** Give a new AI coding agent enough context to continue the existing project safely.  
**Last handoff update:** 18 December 2026  
**Primary language for user instructions:** Bahasa Melayu (casual, concise, step-by-step).

---

## 1. Non-negotiable instructions for any AI agent

1. This is an **existing project**. Do not rebuild it from scratch, scaffold a replacement, or create a second competing project.
2. Work in the existing local folder when the user explicitly opens it:
   `C:\Users\User\Videos\pvz2-definitive-web`
3. Preserve all existing source code, player progress, catalogs, systems, and previous work unless a specific change is requested and justified by evidence.
4. Never reset, overwrite, or casually modify the player's save data.
5. Start with a **read-only audit** when entering an unfamiliar workspace or switching AI tools. Do not edit files during the first audit.
6. Before editing, inspect Git status and understand whether local changes are uncommitted. Never discard or reset changes to make the workspace clean.
7. Make evidence-based, scoped changes. Avoid unrelated refactors and avoid replacing working systems.
8. After changes, run the relevant checks (at minimum `npm.cmd run build` where appropriate), report exact files changed, test results, and anything not tested.
9. Do not commit, push to GitHub, deploy to Cloudflare, or authorize broad repository access without the user's explicit approval.
10. Do not run destructive commands, mass formatting, dependency upgrades, save migrations, or bulk catalog rewrites without explicit approval.
11. Keep the user informed in short, clear Malay. They prefer direct copy-paste prompts and one practical step at a time. Do not repeat a prompt they have already used.

## 2. Project identity and environment

- Project: **PVZ2 Definitive Web**
- GitHub repository: `ammarmuiz468-blip/pvz2-definitive-web`
- Local folder: `C:\Users\User\Videos\pvz2-definitive-web`
- Deployment: Cloudflare Pages
- Stack: Vite + Phaser 3.90.0, JavaScript, JSON data
- Main target: polished 2D Plants vs. Zombies 2-inspired fan game; laptop/web first, Android later.
- Existing build command in PowerShell:
  ```powershell
  npm.cmd run build
  ```
- Existing dev-server command used successfully:
  ```powershell
  npm.cmd run dev -- --port 5176
  ```
  Then open `http://localhost:5176`. The server may no longer be running; check before assuming.
- `npm.cmd` is used because PowerShell may block `npm.ps1`.
- Previous Vite builds succeeded, but emitted a large-bundle warning (roughly 1.27–1.34 MB). Do not optimize or split bundles unless requested and tested.
- Existing backup previously created: `pvz2-definitive-web-BACKUP-6DEC-2026.zip` (source/public/index/package files; excludes `dist` and `node_modules`). Verify it exists before relying on it.

## 3. Existing structure known from prior audits

- `src/main.js`
- `src/scenes/`
  - `BattlePauseScene.js`
  - `BattleScene.js`
  - `BootScene.js`
  - `LevelSelectScene.js`
  - `MainMenuScene.js`
  - `PlantSelectionScene.js`
  - `settingscene.js` (actual lowercase filename)
  - `WorldMapScene.js`
- `src/utils/`
  - `audiomanager.js`
  - `LanguageManager.js`
  - `LevelGenerator.js`
  - `SaveManager.js`
  - `ZombieGenerator.js`
- `src/data/`
  - `plants.js`
  - `translation.js`
  - `worlds.js`
  - `plants.json`
  - `zombies.json`
  - `levels.json`
  - zombie catalog review files described below
- Root files include `index.html`, `package.json`, `package-lock.json`, `.gitignore`.
- Other known project documents: `PROJECT_MASTER_PLAN.md`, `DEVELOPMENT_ROADMAP.md`.
- Public assets/config previously included `public/sw.js` and `public/manifest.json`.

Always inspect the current repository; the list above is a historical handoff, not proof that every file is still present or unchanged.

## 4. Worlds and design direction

The project plan contains 22 worlds: 11 original/canon worlds and 11 fan-made worlds.

### Original worlds
1. Ancient Egypt — `ancient-egypt`
2. Pirate Seas — `pirate-seas`
3. Wild West — `wild-west`
4. Frostbite Caves — `frostbite-caves`
5. Lost City — `lost-city`
6. Far Future — `far-future`
7. Dark Ages — `dark-ages`
8. Neon Mixtape Tour — `neon-mixtape-tour`
9. Jurassic Marsh — `jurassic-marsh`
10. Big Wave Beach — `big-wave-beach`
11. Modern Day — `modern-day`

### Fan-made worlds
12. Kung Fu Kingdom — `kung-fu-kingdom`
13. Steam Age — `steam-age`
14. Heian Era — `heian-era`
15. Underwater Kingdom — `underwater-kingdom`
16. Sky City — `sky-city`
17. Inferno World — `inferno-world`
18. Atlantis Kingdom — `atlantis-kingdom`
19. Celestial Heights — `celestial-heights`
20. Cursed Temple — `cursed-temple`
21. Cyberpunk City — `cyberpunk-city`
22. Battlefront Kingdom — `battlefront-kingdom`

World map was updated to display 22 cards in a four-column grid, distinguish original and fan-made worlds, and allow selecting locked worlds for navigation/testing. The intended scene flow was repaired to:
`WorldMapScene -> LevelSelectScene -> PlantSelectionScene -> BattleScene`.
Payload should preserve `worldId`, `worldIndex`, `levelId`, and level/world data. Validate the current implementation before changing it.

## 5. Zombie catalog — important canon policy

**Critical design preference:** Preserve original PVZ2 canon zombies in the 11 original worlds. Do not invent replacement canon zombies. Fan-made zombie designs belong in fan-made worlds or must be clearly identified as new additions.

Prior catalog v2 audit reported:
- 222 records total.
- 153 canon records across the 11 original worlds.
- 66 fan-made records across 11 fan-made worlds (6 each).
- 3 global records: `basic`, `cone`, `bucket`.
- 222 unique IDs and 22 valid world IDs.
- 21 bosses (10 canon + 11 fan-made); Modern Day has no exclusive boss in that catalog.
- Many canon health/speed/damage/rarity/texture fields were null. Do not invent official stats; any runtime tuning must be kept separate and identified as project tuning.

Known review files:
- `src/data/zombies.catalog.reviewed.v2.json`
- `src/data/zombies.catalog.review.v2.report.md`

Important distinction:
- The v2 review catalog was **not fully integrated into runtime** at the time of the audit.
- Active `src/data/zombies.json` was still the small/global runtime source before the Ancient Egypt integration described below.
- Do not assume the v2 catalog is fully active now. Inspect `BootScene.js`, `ZombieGenerator.js`, and current data imports.

### Previously completed Ancient Egypt integration
A scoped change previously modified only:
- `src/scenes/BootScene.js`
- `src/utils/ZombieGenerator.js`

Reported behavior:
- BootScene merges eligible Ancient Egypt main-world records from the reviewed v2 catalog into runtime, validating unique IDs, real world ID, and `appearanceScope: "main"`.
- Boss, expansion, and other-world records are excluded from that Ancient Egypt main pool.
- ZombieGenerator no longer falls back to borrowing zombies from other worlds.
- If a saved Wheel selection no longer matches the valid pool, only that world's Wheel selection is regenerated.
- `zombies.json`, the v2 catalog, BattleScene, SaveManager, rewards/currency/XP were not changed in that patch.
- Tests reported: Ancient Egypt pool 11; Pirate Seas retained only the 3 global candidates without Ancient Egypt contamination; Ancient Egypt Wheel selected 3 main + 1 unique bonus, with 10 candidates after phase filtering; zombies appeared in localhost test.
- Most catalog textures/stats/rarity values remained null; project fallback sprite behavior existed. No ability handlers were enabled merely by descriptive ability text.
- Other worlds still had only the three global candidates at that checkpoint. Do not silently add cross-world fallback.

### Zombie system rules from prior audits
- Fan-made records missing `appearanceScope` may be interpreted as `main` at runtime only for known fan-made world IDs; do not rewrite catalog records just to add it.
- Global zombies must be controlled by explicit level allow-list; no automatic fallback.
- Canonical null stats remain null; any project runtime tuning belongs in a separate overlay.
- Bosses should only be selected by configured boss encounters using real catalog boss IDs. Do not invent a Modern Day boss.
- Boss records without appropriate assets are not production-ready.
- Ability descriptions are not executable behavior; only registered handlers should run.
- Validate old saved Wheel IDs against current catalog/world/scope/rules. If stale, regenerate only that world's selection and preserve all other save data.
- A `special` type can be in a normal pool if its scope says `main`.

## 6. Plants and battle systems — known progress

Starter plants:
- Peashooter
- Sunflower
- Wall-nut
- Repeater
- Snow Pea

Known work reported:
- Plant cards are based on selected plants; player selects a card then clicks a lawn cell.
- Sun is deducted on planting; insufficient Sun and occupied cells are blocked.
- Sunflower generates Sun orbs; collection increases Sun.
- Peashooter targets living zombies in the same row and ahead, fires projectiles, and can damage/kill zombies.
- Zombie damage/cooldown can use runtime data with fallback behavior.
- Plant health bars appear below plants; dead plants are removed and cells become free; dead plants should no longer attack or generate Sun.
- Wall-nut was given 900 health in project data/runtime context; treat this as project tuning, not official canon stat.
- Repeater was added to plant runtime data and procedural texture support; second bullet was scheduled about 180 ms after the first.
- Snow Pea was added to plant runtime data and procedural texture support; reported slow effect was 2500 ms with factor 0.45.
- Repeater and Snow Pea health/cooldown values were project values, not official PVZ2 stats.
- Plant-selection card icon layering was fixed.
- Mouse pointer interaction was tested; real-device touch was not confirmed.

### Latest outstanding gameplay tests
The last GPT Work gameplay session on localhost 5176 was interrupted by a usage limit. It had:
- Opened port 5176.
- Repeated the level test.
- Worked on Sun collection and Sunflower Sun generation.
- Prepared an early defense formation.
- It had **not** completed the targeted tests for Repeater, Snow Pea, and Wall-nut.

Still to test:
1. Repeater: plant it; verify two bullets per attack; verify both hit and damage is applied.
2. Snow Pea: plant it; verify projectile hits; verify zombie slow effect; verify expiry/refresh timing around 2500 ms.
3. Wall-nut: plant it; verify zombie attacks it; health bar decreases; Wall-nut dies when health is depleted; zombie resumes movement; cell can be replanted.
4. Distinguish visual observations from code inspection.
5. Avoid altering save/statistics/rewards for a test unless explicitly approved. Do not edit code merely to make a test easier; report reproducible evidence first.
6. Ensure the level does not end before tests can complete, but do not cheat by changing persistent save data.

## 7. Save data and player progression

- Save key: `pvz2_definitive_save`
- Known prior save fields included language `ms`, sun 150, coins/gems temporarily set to high safe values during earlier testing, diamonds 0, worldKeys 0, level 1, experience 0, unlocked world `ancient-egypt`, completedLevels empty, plant trial data, world zombie selections, unlocked starter plants, selected plants, audio settings, fullscreen false.
- This is historical information only. **Never write these values back or assume they are still current.**
- Preserve actual current save data. Never reset it to match this document.
- User wants progression, XP, rewards, diamonds (not permanently unlimited), plant trials, and future flower garden/accessories for Plant Food powers.

## 8. AI tool transition and current state

The user wants to continue using an alternative AI because GPT Work/Codex usage limits interrupted development.

### Options being considered
- Google AI Studio (browser-based, GitHub import/integration).
- Google Antigravity (coding agent/IDE workflow).
- Qwen Coder was explored but GitHub authorization was not completed.

### Qwen Coder authorization warning
The user reached a GitHub page titled “Install & Authorize Qwen Coding Agent”. The visible permission screen offered:
- All repositories (selected by default in the screenshot).
- Only select repositories.
- Read access to checks/metadata.
- Read/write access to actions, administration, code, commit statuses, issues, pull requests, and workflows.

The user had not completed authorization. If returning to Qwen:
- Prefer “Only select repositories” and select only `pvz2-definitive-web`.
- Carefully review the broad read/write permissions before authorizing.
- Do not tell the user that merely connecting GitHub means local VS Code files are automatically synchronized.
- Qwen Coder cloud workspace may operate on a GitHub repository copy, not the user's local folder. Verify actual behavior before proceeding.
- Do not assume Qwen chat account equals Qwen Code CLI access; plan/API requirements may apply.

### Google AI Studio / Antigravity caution
- User prefers the workflow previously used: VS Code local folder + AI coding agent + localhost testing + GitHub/Cloudflare deployment.
- Do not claim Google AI Studio directly edits the local VS Code folder unless the current feature actually supports that.
- Do not assume Antigravity is a VS Code extension; verify its current official installation/integration instructions before giving steps.
- User is interested because Google AI Studio/Antigravity appeared free or more generous, but do not promise unlimited free use. Explain usage limits and any billing/API requirements before enabling them.
- Avoid running two agents against the same working tree simultaneously. If using a cloud agent, use a separate branch and inspect diffs before merging/pulling into the local project.
- Keep GitHub and Cloudflare as existing project infrastructure; do not recreate them.

## 9. Preferred workflow for any new agent

### Phase A — read-only onboarding
Ask the agent to:
- Inspect the entire repository structure.
- Read `PROJECT_MASTER_PLAN.md` and `DEVELOPMENT_ROADMAP.md` if present.
- Inspect current Git branch/status and identify uncommitted changes without altering them.
- Trace scene flow, plants, zombies, BattleScene, ZombieGenerator, SaveManager, catalogs, and save integration.
- Verify whether the 222-record v2 catalog exists in the connected repository.
- Report files present/missing, runtime integration status, build status, and known unfinished work.
- Make no edits, commits, pushes, or deployments.

### Phase B — controlled continuation
After the user reviews the audit:
- Create a safe branch or backup only after checking existing work and asking if needed.
- Continue the outstanding gameplay tests first if possible.
- Fix only confirmed defects.
- Keep changes small and report changed files.
- Run build and targeted tests.
- Do not push/deploy until user approves.

## 10. Copy-paste prompt for a new AI agent (read-only first audit)

```text
I am continuing an existing project called PVZ2 Definitive Web. Do not rebuild it from scratch.

The original local project folder is:
C:\Users\User\Videos\pvz2-definitive-web

GitHub repository:
ammarmuiz468-blip/pvz2-definitive-web

Stack:
Vite + Phaser 3.90.0, JavaScript and JSON. Cloudflare Pages is used for deployment.

This is a READ-ONLY onboarding audit. Do not edit, create, delete, move, format, or overwrite any files. Do not reset player save data. Do not commit, push, or deploy. Do not change dependencies or configuration.

Please:
1. Inspect the full repository and current Git status. Preserve any existing uncommitted changes.
2. Read PROJECT_MASTER_PLAN.md and DEVELOPMENT_ROADMAP.md if present.
3. Trace the current scene flow: WorldMap -> LevelSelect -> PlantSelection -> Battle.
4. Inspect BattleScene, BootScene, ZombieGenerator, SaveManager, plants data, zombies data, and all zombie catalog files.
5. Verify whether these files exist:
   - src/data/zombies.json
   - src/data/zombies.catalog.reviewed.v2.json
   - src/data/zombies.catalog.review.v2.report.md
   - src/utils/ZombieGenerator.js
   - src/scenes/BattleScene.js
6. Verify whether the reviewed v2 zombie catalog is loaded by runtime or only stored for review.
7. Check plant systems: Peashooter, Sunflower, Wall-nut, Repeater, Snow Pea.
8. Identify unfinished gameplay tests, especially Repeater double-shot, Snow Pea slow effect, and Wall-nut damage/death/replant behavior.
9. Report build/test status and all warnings without changing anything.
10. Give a concise list of completed features, outstanding issues, and the safest next step.

Important design rule: keep original PVZ2 canon zombies in original worlds. Fan-made zombie designs belong to fan-made worlds or clearly identified new additions. Do not invent official canon stats; project tuning must remain clearly separate.

Return a factual report based on the actual repository. If something cannot be verified, say so.
```

## 11. User communication preferences

- Use Malay, concise and practical.
- Give one next action at a time when guiding through UI.
- When providing prompts, make them ready to copy and avoid sending near-identical prompts repeatedly.
- Explain risky permissions before the user clicks authorize.
- Do not imply that the assistant can directly see or edit the user's laptop.
- Do not claim an operation succeeded until the user or tool provides evidence.
- The user values preserving the substantial progress already made and seeing meaningful visible progress rather than restarting with another audit repeatedly.
