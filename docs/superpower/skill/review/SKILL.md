---
name: review
description: Use when reviewing a code change, PR, or diff for quality, rules compliance, and test coverage before it's marked complete.
---

# Skill: Code Review


## Objectives

- Ensure code quality, readability, maintainability, and alignment with the constraints in `docs/superpower/rules.md`.
- Verify correctness and proper handling of edge cases.

## Checklist

1. **Design & Structure**: Verify the change fits the architecture and avoids unnecessary complexity.
2. **Rules Compliance**: Check if any constraints from `rules.md` (e.g., no force pushing, no direct commits to main, no credentials committed) are violated.
3. **Tests**: Verify that corresponding test cases are added or updated. Ensure tests are run and passing.
4. **Performance & Security**: Check for resource leaks, performance bottlenecks, and potential security issues.
