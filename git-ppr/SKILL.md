---
name: git-ppr
description: A workflow for pushing code and creating GitHub pull requests.
---

# Git Push and Pull Request Skill

## Workflow
1. **Push changes**:
   - Push with `git push origin [current_branch]`.

2. **Create a pull request**:
   - Use the GitHub CLI to create a PR.
   - Always open the pull request from the current branch to the remote `stg` branch.
   - First, check whether the remote `stg` branch exists before pushing, so that you do not create it accidentally. If it is missing, ask the user for further instructions instead of forcing the creation of a remote `stg`.
   - Example CLI command: `gh pr create --base stg --title "Your PR Title" --body "Description of changes"`
   - Further details and guidelines are provided in the next sections.

3. **Output a WhatsApp PR summary to stdout**:
   - Finally, print a shorter version of the PR suitable for WhatsApp, using WhatsApp formatting.
   - The WhatsApp summary headline should include the PR number and its main scope (see the "WhatsApp Summary" section).
   - Include a TLDR.



## Filling in PR fields

TITLE
Language: EN (international ESL variety)
One or two sentences at most

DESCRIPTION
Language: EN (international ESL variety), except for code fragments, which must remain in their original language (do not translate them).

Structure:
```
## What this does
[1-2 sentences]

## How to use it
[Code example]

## How it works
[Brief technical explanation]

## Testing
[How you tested it]

**TLDR:** [xxxx]

```

Include only the necessary information and keep the language clear. The goal is to let any reviewer quickly grasp the big picture and the key changes.


## PR Description Example

PR DESCRIPTION
```
<include the first PR description approved by the user here, or a short redacted version for simplicity>
```


## WhatsApp Summary

WHATSAPP SUMMARY
```
*PR #[number]* ([YYYY-MM-DD]) — [tag] / [tag] / [tag] / [tag]

• [brief sentence].
• [brief sentence].
• [brief sentence].

*TLDR:* [xxx]

https://github.com/Docstage/app-backend/pull/[number]
```


## Notes
- Make sure you are not on the `main` or `master` branch before pushing.
- Keep each PR reviewable (< 400 lines of functional code).
- If you use the `opencode-skillful` plugin, you can lazy-load this skill for specific tasks.
