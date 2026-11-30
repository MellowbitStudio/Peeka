# Peeka agent skill

Peeka extends Finder’s Quick Look to more file types. Select a supported file and press Space to preview archives, databases, app packages, and more.

This folder publishes the **`peeka`** agent skill, version **0.2.3**, for installing, configuring, and troubleshooting Peeka on macOS. **Peeka app 0.2.3 is now available on the Mac App Store.**

The [feature matrix](peeka/references/features-and-plans.md) covers Free and Pro capabilities, including free and Pro audio playback, Pro video playback, and free supplemental MP4 decoding on macOS 15 or later. Peeka 0.2.2 is the latest version approved for TestFlight. See the [TestFlight 0.2.2 reference](peeka/references/testflight-0.2.2.md) for the invitation.

The skill uses the portable `SKILL.md` format with bundled references. Codex, Claude Code, and other agents supported by the [Skills CLI](https://github.com/vercel-labs/skills) can install it. It provides instructions, product knowledge, and the bundled Python Preview Doctor; performing desktop actions requires the agent's own local tools. The Peeka app requires **macOS 14 or later**.

## Install from GitHub

After these files are published to the repository's default branch:

```sh
npx skills add MellowbitStudio/Peeka --skill peeka
```

The interactive installer lets you select agents. To target Codex and Claude Code explicitly:

```sh
npx skills add MellowbitStudio/Peeka --skill peeka --agent codex claude-code
```

Add `--global` to make the skill available across projects instead of only the current project:

```sh
npx skills add MellowbitStudio/Peeka --skill peeka --agent codex claude-code --global
```

Use `--list` to inspect published skills without installing:

```sh
npx skills add MellowbitStudio/Peeka --list
```

These commands install the **agent skill**. To download the **Peeka app**, follow the [Mac App Store listing](https://apps.apple.com/app/peeka-ultimate-quicklook-app/id6813012289) and the skill's setup instructions. No npm package or hosted service for Peeka is required.

## Try local changes

From the repository root, discover or install the local skill before publishing:

```sh
npx skills add ./skills --list
npx skills add ./skills --skill peeka --agent codex claude-code
```

Installation requires a Node.js/npm environment capable of running `npx skills`. The Skills CLI handles each agent's installation location; keep the distributable source in `skills/peeka/`.

## Local preview diagnostics

[Preview Doctor](peeka/references/preview-doctor.md) requires **Python 3.9+** and macOS 14+, with no third-party Python dependencies. It works from an installed skill without the repository checkout. If Python is unavailable, install it separately; neither the skill nor helper installs dependencies automatically.

From the repository root:

```sh
python3 skills/peeka/scripts/preview_doctor.py diagnose '/path/to/file.mmd' --json
python3 skills/peeka/scripts/preview_doctor.py repair '/path/to/file.mmd'
python3 skills/peeka/scripts/preview_doctor.py report '/path/to/file.mmd' --output '/tmp/peeka-issue.md'
```

Diagnosis is read-only; repair/restore require `--apply` to change settings. Disabling any whole competing extension requires separate confirmation. The agent directly enables a supported format's switch through Peeka's UI, explains necessary Pro features, and leaves final payment confirmation to the user. Unsupported formats prompt AI research; GitHub drafts are reviewed before submission. Normal JSON is local diagnostic data containing paths; use `report` for a redacted draft.

## Example requests

- “Use the Peeka skill to install the app from the Mac App Store and set up Finder previews.”
- “Can Peeka preview an XAPK? Is Pro required?”
- “Preview my Mermaid diagram. Why does Markdown show its source instead?”
- “Does Peeka recognize Android Studio Logcat, and are structured details free?”
- “Turn off Peeka's Markdown previews and keep source-code previews enabled.”
- “My `.ts` file still shows a different preview. Help me diagnose it.”
- “Diagnose this `.mmd` file, enable Peeka’s Mermaid switch if off, and explain whether Pro is needed.”
- “Find a preview solution for this unsupported format, or prepare a GitHub issue draft if appropriate.”
- “Peeka Pro was purchased before. Help me restore it.”
- “使用 Peeka skill，帮我开启 JSON 文件预览。”

Invoke `$peeka` in agents that support that syntax; other agents can load it through their skill mechanism. Responses follow the user's language. Apple Account authentication and purchase confirmation remain with the user.

## Contents and maintenance

```text
skills/
├── README.md
└── peeka/
    ├── SKILL.md
    ├── agents/openai.yaml
    ├── scripts/
    │   ├── preview_doctor.py
    │   ├── macos_types.js
    │   └── test_preview_doctor.py
    └── references/
        ├── install-and-controls.md
        ├── media-preview.md
        ├── features-and-plans.md
        ├── source-coverage.md
        ├── testflight-0.1.6.md
        ├── testflight-0.1.8.md
        ├── testflight-0.2.0.md
        ├── testflight-0.2.2.md
        ├── troubleshooting.md
        ├── preview-doctor.md
        └── format-catalog.json
```

`agents/openai.yaml` supplies optional Codex UI metadata; the portable instructions are in `SKILL.md` and `references/`, with executable helpers in `scripts/`. Those references travel with the installed skill and work without this repository checkout.

Maintain the skill version in `SKILL.md` under `metadata.version` as a quoted string. It identifies the skill package; installation/update behavior is determined by the installer. Update bundled facts and review dates against the app's canonical format/licensing documents and implementation. Distinguish the source baseline, published skill, and live app availability. Keep all eight root READMEs consistent (English, Simplified Chinese, Traditional Chinese, Japanese, Korean, German, French, and Spanish), use StoreKit's displayed price, and verify settings labels against the installed macOS/app version. The app's source code is not included in this public repository.
