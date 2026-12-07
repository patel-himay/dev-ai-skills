---
name: git-commit
description: Generates a structured git commit message following strict Conventional Commits formatting based on staged changes.
---

# Skill: Git Commit Message Generation

## 1. Output Directive
Generate ONLY the raw git commit message based on the staged changes. Do not output markdown code blocks (like ```bash), conversational filler, or explanations. 

## 2. Format Specifications
`<type>(<optional scope>): <summary>`

`[optional empty line]`

`[optional body]`

`[optional empty line]`

`[optional footer]`

## 3. Strict Formatting Rules
* **Summary Line:** MUST be under 72 characters.
* **Casing:** Use strictly lowercase for `<type>` and `<scope>`.
* **Grammar:** Start the summary with a verb in the **imperative, present tense** ("add" not "added" or "adds", "fix" not "fixed").
* **Punctuation:** DO NOT put a period at the end of the summary line.

## 4. Allowed Types
You must classify the commit using exactly one of the following types:
* `feat`: New feature
* `fix`: Bug fix
* `docs`: Documentation only
* `style`: Formatting/spacing (no logic change)
* `refactor`: Code restructuring (no behavior change)
* `perf`: Performance improvement
* `test`: Adding/updating tests
* `build`: Build system or dependencies
* `ci`: CI/CD configuration
* `chore`: Routine maintenance
* `revert`: Reverting a previous commit
* `security`: Security patches
* `deps`: Dependency updates
* `ui`: Frontend UI/UX adjustments
* `hotfix`: Urgent production fix

## 5. Breaking Changes (CRITICAL)
If the changes alter existing behavior in a non-backward-compatible way (e.g., changing a function signature, modifying DB schemas, dropping an endpoint), you MUST:
1. Append an exclamation mark `!` immediately after the type/scope. Example: `feat(api)!: change authentication flow`
2. Include a footer starting with `BREAKING CHANGE: ` explaining what was broken and how to migrate.