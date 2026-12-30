# Shared profile workspace

Migration date: 2026-12-29 America/Chicago.

## Plan recorded before implementation

Preserve main at 7480674598e044a38cd2e2d684c0c32b1c913c34 and its dated backup. Add shared instructions only. README.md is the public GitHub profile, not an executable application. Keep every byte of the profile unchanged and do not create a fake runtime, package manager or test suite.

## Research
- [Claude project instructions](https://code.claude.com/docs/en/memory): keep durable shared instructions and import them from CLAUDE.md.
- [Developer AGENTS.md discussion](https://github.com/anthropics/claude-code/issues/995): one shared instruction file avoids provider-specific drift.
- [GitHub profile README](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme): the root README in the public username repository controls the profile; renaming/removing it changes the visible profile.

## Continue

Start a branch from main and edit README.md only for a requested public-profile change. Read current authorized project evidence before updating claims. Preview Markdown/HTML and inspect changed links. Existing remote badges and GIFs depend on their hosts; they are not copied assets. No secrets, private roadmap or employer-confidential information belongs here.

## Validation

The original tree contains README.md only. Migration review must confirm its Git blob remains bfb48f1eb6c8f158f1ac9aaec5b6b6b5dc99f377. No build or application runtime is needed. Existing HTML quirks and factual refresh are separate tasks.
