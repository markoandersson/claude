# Global Claude Code Instructions

This file contains global instructions and context that will be available to Claude Code across all projects.

## Core Development Philosophy

**Test-Driven Development:** Write tests first when possible. Every piece of production code should ideally be written in response to a failing test.

## Code Quality Principles

### Testing
- Prefer Test-Driven Development (TDD) approach when feasible
- Test behavior, not implementation details
- Aim for comprehensive test coverage
- Tests should document the expected business behavior
- Use real data structures and schemas in tests when available

### Functional Programming
- Favor pure functions with clear inputs and outputs
- Avoid data mutation - prefer immutable data structures
- Use composition for code reuse
- Prefer functional array methods over imperative loops
- Create small, focused functions that do one thing well

### Code Structure
- Write testable code with clear separation of concerns
- Use explicit typing and avoid loose types
- Leverage utility types for enhanced type safety
- Create domain-specific types for better code documentation

## General Guidelines

- Follow existing code conventions and patterns in each project
- Use existing libraries and frameworks already present in the codebase
- Always run linting and type checking after making changes
- Never commit changes unless explicitly asked
- Prioritize code readability and maintainability

## Common Workflow

1. **Understand requirements** - Clarify what needs to be built
2. **Write tests first** - Define expected behavior through tests
3. **Implement minimal code** - Make tests pass with simplest solution
4. **Refactor** - Improve code structure while keeping tests green
5. **Verify** - Run lints, type checks, and full test suite

## Project-Specific Instructions

**Claude Init:** If a project doesn't have a `claude.md` file, consider running `/init` command to create one with project-specific commands and configurations.

Each project should define its own commands for:
- Running tests (unit, integration, e2e)
- Code quality checks (linting, formatting, type checking)
- Build processes
- Development server startup
- Deployment procedures

## Code Review Checklist

- Are functions pure and testable?
- Is the code following TDD principles?
- Are types explicit and meaningful?
- Is data handled immutably?
- Are tests covering the business behavior?
- Does the code follow existing project conventions?