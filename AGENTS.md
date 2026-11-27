# Git commit messages

Follow the [Angular commit message guidelines](https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md) with the body rules below.

- Use `<type>(<scope>): <summary>` or `<type>: <summary>`. The scope is optional and identifies the affected package when applicable.
- Use `build`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, or `test`.
- Write a short English summary in the imperative present tense. Start with a lowercase letter and omit the final period.
- The body is optional for every type. If present, put a blank line after the header and use concise `- ` bullets. Use one point per bullet and explain the motivation or impact in the imperative present tense. The body must be at least 20 characters in total.
- Separate any footer with a blank line and use Angular's footer format for issue references, breaking changes, and deprecations.
- For reverts, use `revert: <original header>`. If a body is included, record the reverted SHA and the reason in bullets.

```text
feat: add waterline branding

- Keep the header mark legible in both themes
```
