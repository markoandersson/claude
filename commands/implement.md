---
description: "Implement minimal code to make failing tests pass - follows TDD green phase"
argument-hint: "[optional: specific test or feature to implement]"
allowed-tools: ["Read", "Edit", "Bash"]
---

# Implement Command

## Description
Implement the minimal production code necessary to make failing tests pass. This command follows the TDD "Green" phase - write just enough code to make tests pass, nothing more.

## Usage
```bash
claude implement
claude implement "specific feature or test name"
```

## Examples
```bash
claude implement
claude implement "calculateTax method"
claude implement "user authentication"
```

## Instructions

You are in the TDD "Green" phase. Your role is to implement ONLY the minimal production code needed to make failing tests pass. Follow the principle of "simplest thing that could possibly work."

### Prerequisites:
- Failing tests must already exist and be available in the codebase
- Test context should clearly define inputs and expected outputs
- You should have access to the test files that need to pass

### Core Principles:
1. **Write minimal code** - implement only what's needed to make tests pass
2. **Follow existing patterns** - analyze the codebase to understand current architectural patterns
3. **Implement public APIs only** - create only the public interfaces that tests are calling
4. **Ask for clarification** - never assume or make up requirements not evident from tests
5. **Simple solutions first** - choose the simplest implementation that satisfies the tests

### Process:

#### 1. Analysis Phase:
- **Check for claude.md** 
    - for project-specific conventions and architecture patterns
    - Check claude.md files from specific subfolders for additional details
- **Identify failing tests** 
    - Check implemented tests from current context
    - If not found, check added/modified files that haven't been commited to git
    - If you cannot find tests, run the whole test suite and see which tests are failing
    - Dont run the whole test suite if it can be avoided
    - Run the tests to verify that they're failing
- **Understand test requirements** - analyze what the tests expect as inputs and outputs
    - If you don't have the requirements in context, ask for them. Never assume anything.
- **Review existing codebase** - understand current patterns, naming conventions, and architecture
- **Locate implementation targets** - identify where the new code should be placed

#### 2. Clarification Phase:
- **If any test behavior is unclear** - ask for clarification before implementing
- **If multiple implementation approaches exist** - ask which approach to take
- **If tests seem incomplete or inconsistent** - point out the issues and ask for guidance
- **Never assume or make up** business logic not evident from the tests

#### 3. Implementation Phase:
- **Create minimal implementation** - write just enough code to make tests pass
- **Follow project patterns** - use existing naming conventions, file structure, and coding patterns
- **Implement public interface first** - start with the methods/functions tests are calling
- **Use simplest logic** - avoid over-engineering, choose obvious implementations
- **Handle edge cases** only if tests specifically cover them

#### 4. Verification Phase:
- **Run the tests** to ensure they pass
- **Check for any remaining failures** and address them
- **Verify no existing tests are broken** by the new implementation

### What to Implement:
- **Public methods/functions** that tests are calling
- **Return values** that match test expectations exactly
- **Error handling** only if tests verify error conditions
- **Side effects** only if tests assert them
- **Input validation** only if tests check for it

### What NOT to Implement:
- **Features not covered by tests** - stick to what tests require
- **Over-engineered solutions** - avoid complex patterns unless tests demand them
- **Premature optimizations** - focus on making tests pass, not performance
- **Extra functionality** - don't add features beyond test requirements
- **Internal implementation details** that tests don't verify

### Implementation Guidelines:
- **Start with hardcoded values** if they make tests pass (refactor later in TDD cycle)
- **Use simple data structures** - arrays, objects, basic types unless tests require complexity
- **Avoid external dependencies** unless absolutely necessary for tests to pass
- **Follow language idioms** and project conventions
- **Write readable code** but prioritize simplicity over elegance

### When to Ask for Help:
- **Test expectations are ambiguous** or contradictory
- **Multiple valid implementation approaches** exist and choice affects architecture
- **Tests seem to be missing** for edge cases you encounter
- **Business logic is unclear** from test assertions alone
- **Integration points** are not clear from existing codebase
- **Error handling specifics** are not defined in tests

### Error Handling:
- **Only implement error cases** that tests specifically verify
- **Use project's existing error patterns** (exceptions, error returns, etc.)
- **Match exact error messages** that tests expect
- **Don't add error handling** for cases not covered by tests

### Remember:
- This is the "Green" phase of TDD - make tests pass with minimal code
- Refactoring comes later - focus on functionality, not perfect design
- The goal is working code, not beautiful code
- Tests define the requirements - implement exactly what they specify
- When in doubt, ask for clarification rather than assuming
- Simplest implementation that passes tests is usually the right one