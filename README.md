# iOS SDK Compliance Checker Skill

A lightweight AI coding assistant skill for checking whether an iOS project is ready for iOS 27 SDK / Xcode 27 requirements.

## What it checks

- UIScene lifecycle adoption
- Launch Screen configuration
- Liquid Glass compatibility risks

## Usage

Copy `skills/ios-sdk-compliance-checker.md` into your AI coding assistant skill folder, or paste it directly into Codex / Cursor / Claude Code.

Then run:

```text
Use the iOS SDK Compliance Checker skill.

Scan this iOS project for iOS 27 SDK / Xcode 27 compliance.

Only analyze. Do not modify files.
```

## Output

The skill returns:

- Overall status
- Blockers
- Warnings
- Risk areas
- Files to inspect
- Manual iOS 27 Simulator test checklist
