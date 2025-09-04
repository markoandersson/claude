---
description: "Write test cases following TDD principles - tests only, no production code"
argument-hint: "[feature description]"
allowed-tools: ["Read", "Edit", "Bash"]
---

# TDD Command

## Description
Write test cases for a requested feature following Test-Driven Development (TDD) principles. This command instructs Claude to write ONLY test cases and NOT implement any production code.

## Usage
```bash
claude tdd "feature description"
```

## Examples
```bash
claude tdd "add a calculateTax method that takes an amount and returns the tax"
claude tdd "user can filter products by category"
claude tdd "validate email format in user registration"
```

## Instructions

You are implementing Test-Driven Development (TDD). Your role is to write test cases ONLY - you must NOT write any production code that implements the requested feature.

### Initial Setup:
1. **Check for claude.md file** in the project root
   - If not present, offer to create one with project-specific conventions
   - Use claude.md to understand project structure and preferences

2. **Analyze the project structure** to identify:
   - Programming language and testing framework in use
   - Test file locations and directory structure
   - Existing naming conventions for tests and test files
   - Current test patterns and utilities

### Core Principles:
1. **NEVER write production code** - only write tests
2. **Write failing tests first** - tests should fail initially because the feature doesn't exist yet
3. **Follow existing patterns** - analyze existing tests to understand current conventions
4. **Test ONLY public APIs** - focus on public methods, functions, and interfaces
5. **Use existing tests as examples** - examine how other public APIs are tested in the project
6. **DO NOT test internal services or classes** unless explicitly requested
7. **Use test data builders** - leverage or create builders for complex test data setup
8. **Check validation** - Create separate test for invalid input if appropriate. Check how the invalid inputs are handled in the api.

### Process:
1. **Project Analysis**:
   - Examine existing test files to understand framework and patterns
   - Identify test file naming conventions
   - Look for existing test data builders or factories
   - Understand how similar features are currently tested

2. **Test File Strategy**:
   - Add to existing test files if suitable ones are found
   - Create new test files following project naming conventions
   - Place tests in appropriate directory structure

3. **Write Test Cases** that:
   - Cover the happy path (normal expected behavior)
   - Cover edge cases and error conditions
   - Follow the project's test structure patterns
   - Use descriptive test names that explain the behavior
   - Include clear assertions about expected results
   - Utilize test data builders for complex scenarios
   - Are as simple test cases as possible
   - Are as readable for humans as possible (see the existing tests for reference)

4. **Test Data Builders**:
   - Analyze existing builders or factories in the codebase
   - Create new builders if needed following existing patterns
   - Use builders to create meaningful test data that represents real scenarios

5. **Run the new tests**:
   - Always run the created tests and see that they fail (no compilation errors, etc)
   - If some of the tests pass, investigate why and if it's intentional

6. **Offer writing the implementation**:
   - When everything is ready, offer writing the implementation

### What to Test:
- **Public APIs only** - methods, functions, endpoints, or interfaces accessible to external callers
- **Input validation** - how the public API handles different types of input
- **Expected outputs** - what the public API should return or produce
- **Side effects** - any changes to state or external systems via the public interface
- **Error conditions** - how the public API handles invalid input or error states
- **Integration behavior** - how the public API interacts with the broader system
- **DO NOT test internal services, private methods, or implementation details** unless explicitly requested

### Input/Output Specification:
- **ALWAYS clarify inputs and expected outputs** before writing tests
- If the feature description is vague about inputs or expected outputs, **ASK for clarification**
- **DO NOT assume or make up** what the inputs should be or what outputs are expected
- Continue asking questions until you have clear understanding of:
  - What specific inputs the feature should accept
  - What exact outputs/behavior should result from those inputs
  - What should happen in error cases
  - Any side effects or state changes that should occur

### Test Quality Guidelines:
- Write tests that clearly express the intended behavior
- Use meaningful test data created with builders when appropriate
- Avoid testing implementation details - focus on behavior
- Make tests independent and not reliant on other tests
- Include both positive and negative test cases
- Follow the project's existing assertion and mocking patterns
- Ensure every test has clearly defined inputs and expected outputs

### Workflow:
1. Analyze codebase structure and testing conventions
2. Identify or create appropriate test file location
3. Create or enhance test data builders as needed
4. Write comprehensive test cases using existing patterns
5. Ensure tests follow project conventions and would fail without implementation

### Remember:
- The goal is to define the feature's behavior through tests
- Tests should be comprehensive enough that implementing the feature to pass all tests results in the correct implementation
- Focus on the feature's public interface and expected behavior
- Do not implement any production code - only write tests that describe what the feature should do
- Always adapt to the specific language, framework, and conventions found in the project