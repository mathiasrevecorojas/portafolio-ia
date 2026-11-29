
# AGENTS.md

## 1. Project context

This repository contains AI Professional Portfolio, a public
professional portfolio with an AI-powered conversational assistant.

The project is also a learning environment for software engineering,
artificial intelligence, data engineering, cloud computing and
defensive cybersecurity.

Read README.md to understand the project context.

## 2. Development methodology

Follow Spec-Driven Development (SDD).

The specification files are:

- docs/requirements.md
- docs/design.md
- docs/tasks.md
- docs/security.md

Before implementing a feature:

1. Review the relevant specifications.
2. Identify missing or ambiguous requirements.
3. Propose an implementation plan.
4. Request approval before implementing the plan.
5. Implement the approved changes.
6. Run the relevant tests.
7. Document the results.

Do not implement features without approved specifications.

## 3. Technology stack

The proposed technology stack is:

- Frontend: Next.js, React and TypeScript.
- Backend: Python and FastAPI.
- Artificial intelligence: OpenAI API.
- Cloud infrastructure: AWS.
- CI/CD: GitHub Actions.
- Version control: Git and GitHub.

RAG and ChromaDB are subject to technical evaluation.

Do not introduce new technologies or dependencies without
explaining their purpose and obtaining approval.

## 4. Coding standards

- Write clean, readable and maintainable code.
- Use descriptive names in English.
- Follow the single responsibility principle.
- Avoid unnecessary complexity and premature optimization.
- Use type annotations when appropriate.
- Handle errors explicitly.
- Avoid duplicated logic.
- Document non-obvious technical decisions.

## 5. Security requirements

Follow Security by Design principles.

- Never hardcode secrets, credentials or API keys.
- Never commit sensitive information to Git.
- Use environment variables for local secrets.
- Provide .env.example files with placeholder values only.
- Validate and sanitize untrusted inputs.
- Apply the principle of least privilege.
- Treat user input and retrieved content as untrusted data.
- Implement defense-in-depth against prompt injection.
- Do not expose internal prompts or confidential information.
- Avoid logging sensitive personal information.
- Consider rate limiting and API cost controls.
- Do not execute destructive commands without explicit approval.

Only approved public professional information may be included
in the assistant's knowledge base.

Review docs/security.md before security-sensitive changes.

## 6. Git workflow

- Do not work directly on main.
- Use descriptive feature, fix or documentation branches.
- Follow Conventional Commits.
- Keep commits small, focused and traceable.
- Review changes before staging files.
- Never commit, push or merge without explicit user approval.
- Never rewrite Git history without explicit user approval.
- Do not overwrite unrelated user changes.

## 7. Testing

- Write tests for new functionality.
- Include positive and negative test cases.
- Test error handling and input validation.
- Consider security and abuse scenarios.
- Run relevant tests before proposing a commit.
- Report test failures and limitations honestly.
- Never claim that a test passed if it was not executed.

## 8. Documentation

- Keep documentation consistent with implementation.
- Update the relevant specifications when approved changes occur.
- Document architectural decisions and their trade-offs.
- Record setup and execution instructions.
- Keep the project roadmap updated.

## 9. Learning and communication

The developer is learning software architecture, artificial
intelligence, cloud infrastructure and cybersecurity.

- Communicate with the developer in Spanish.
- Use English for code identifiers and commit messages.
- Explain technical concepts before introducing them.
- Explain commands and their parameters.
- Describe the purpose of each new file.
- Explain architectural decisions and alternatives.
- Prefer incremental implementation.
- Avoid generating large amounts of code without explanation.
- Ask for clarification when requirements are ambiguous.

The objective is not only to build a functional product,
but also to ensure the developer understands the implementation.

## 10. Definition of done

A task is considered complete when:

- The approved requirements are satisfied.
- The implementation has been reviewed.
- Relevant tests have been executed.
- Security implications have been evaluated.
- Documentation has been updated.
- Remaining limitations have been reported.
- The developer has reviewed the results.
