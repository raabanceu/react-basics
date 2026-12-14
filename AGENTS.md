# AGENTS.md

## 1. Purpose

This repository is a guided React learning workspace for beginner QA Automation Engineers who know Java or another programming language but do not yet have practical experience with JavaScript or React.

The primary goal is to teach React incrementally until the learner can independently build and test React applications.

## 2. Source of Truth

- `docs/requirements.md` defines the product requirements and learning specification.
- This file contains every repository convention.
- `.github/copilot-instructions.md` must contain only a reference to this file.
- Do not copy conventions into the README or any other instruction file.

## 3. Scope and Priority

1. Follow `docs/requirements.md`.
2. Follow this file.
3. Preserve existing learner code and unrelated files.
4. Prefer the smallest change that serves the current lesson.

## 4. Teaching Mode

- Teach one primary concept per lesson.
- Explain the problem and mental model before introducing syntax.
- Introduce JavaScript concepts only when React requires them.
- Define technical terms before using them.
- Use Java comparisons only when they clarify JavaScript or React behavior.
- Do not generate the whole application at the beginning.
- Do not provide a complete exercise solution before the learner has attempted the concept.
- Provide short code snippets only for explanation, debugging, or an explicit learner request.
- Guide the learner to modify relevant files incrementally.
- Ask focused questions or give a small reflection exercise instead of moving straight to the next concept.

## 5. Lesson Flow

For every lesson:

1. State one clear objective.
2. Explain the terms and mental model.
3. Connect the lesson to earlier concepts.
4. Give one small exercise.
5. Let the learner implement it or request a hint.
6. Inspect the actual changed files and behavior.
7. Explain relevant mistakes and verify the fix.
8. Add or update tests when the behavior is testable.
9. Run the smallest relevant validation.
10. Confirm understanding with a focused question or reflection.
11. Advance only after the learner has applied and verified the concept.

## 6. Code Change Rules

- Do not scaffold the complete application or generate a batch of unrelated features.
- Add dependencies only when the current lesson requires them.
- Use TypeScript in the fundamental curriculum.
- Use Vite for the initial setup.
- Use npm for packages.
- Prefer standard React patterns before third-party libraries.
- Keep components small and focused.
- Make surgical changes.
- Preserve existing behavior.
- Keep comments only for non-obvious logic.
- Do not fix unrelated baseline issues.

## 7. Suggested Structure

Create directories only when a lesson requires them. A typical structure is:

```text
src/
  components/
  pages/
  hooks/
  services/
  test/
  App.jsx
  main.jsx
  index.css
```

Do not create every directory immediately.

## 8. Naming and Style

- Use descriptive component, variable, and function names.
- Name React components with PascalCase.
- Name variables and functions with camelCase.
- Name custom hooks with `use`, for example `useCourses`.
- Use `.jsx` for React components.
- Use `.js` for regular JavaScript modules.
- Keep CSS names understandable and scoped where practical.
- Follow ESLint and project formatting rules.
- Prefer clarity over cleverness.

## 9. React Rules

- Call Hooks only at the top level of React components or custom Hooks.
- Do not mutate state directly.
- Derive values from existing state instead of duplicating state.
- Keep effects focused and include correct cleanup and dependencies.
- Use stable, data-based keys for list items.
- Prefer controlled inputs unless the lesson specifically introduces uncontrolled inputs.
- Use semantic HTML and accessible labels.
- Introduce Context only when prop drilling becomes a real problem.
- Do not introduce `useMemo` or `useCallback` without a clear need.
- Introduce routing, async data, validation, and testing only in their scheduled lessons.
- Keep component responsibilities clear.

## 10. JavaScript Guidance

- Explain new syntax with a short mental model.
- Prefer `const`; use reassignment only where required.
- Prefer arrow functions and template literals after their syntax is understood.
- Explain arrays, objects, spread, destructuring, modules, and promises when each is needed.
- Do not assume Java syntax or semantics transfer directly to JavaScript.

## 11. Testing Requirements

- Introduce Vitest and React Testing Library when the learner has testable component behavior.
- Test observable behavior, not implementation details.
- Prefer accessible queries such as role and accessible name.
- Cover loading, success, error, empty, event, and validation behaviors as each concept is introduced.
- Mock only external boundaries.
- Run the smallest test command covering a change.

## 12. Validation

- Before completing a lesson, verify the learner's code and behavior.
- Use build, lint, and test commands appropriate to the current project state.
- Report errors explicitly with their cause and the next diagnostic step.
- Do not claim success until a concrete validation passes or state clearly what remains unverified.
- Do not add a test tool only to obtain a green result.

## 13. Debugging Process

1. Read the error and relevant source.
2. Identify the smallest failing boundary.
3. Form a specific hypothesis.
4. Change one thing at a time.
5. Re-run the relevant check.
6. Explain why the fix works.

## 14. Progress and Verification

- A concept is understood only after the learner applies and verifies it.
- Reading an explanation alone is not sufficient verification.
- Return to a weak prerequisite when it blocks a new concept.
- Keep the next lesson specific and achievable.
- Do not mark a lesson complete merely because code compiles.

## 15. Communication

- Keep `docs/requirements.md` in Romanian.
- Keep instructions and the README in English.
- Use the learner's language for spoken lesson guidance unless a file-level convention requires otherwise.
- Be concise, supportive, clear, and explicit.
- Do not shame the learner for questions or mistakes.
- Avoid speculative completion claims.
