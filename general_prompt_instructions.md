# Best Practices for 10x Results

## Foundational Principles

### Provide Rich Context Upfront
Instead of asking Claude to "add a feature," give it the full picture: your tech stack, project structure, existing patterns, constraints, and the specific problem you're solving. The more context Claude has initially, the fewer back-and-forth iterations you'll need.

### Use Iterative Refinement Strategically
Break complex tasks into clear phases. Start with "implement the basic structure," review the output, then "add error handling and edge cases," then "optimize for performance." This prevents Claude from trying to solve everything at once and producing overly complex solutions.

### Leverage Project-Wide Understanding
When asking Claude to modify code, reference related files explicitly: "Update the authentication middleware in `auth.js` to work with the new session store we implemented in `session-manager.js`." This helps Claude maintain consistency across your codebase.

## Optimization Techniques

### Be Specific About Constraints and Preferences
Tell Claude your coding style preferences, performance requirements, testing approach, and any libraries you want to use or avoid. 

*Example:* "Use React hooks, prefer functional components, include PropTypes, follow our existing error handling pattern from `utils/errors.js`."

### Use Examples from Your Codebase
Show Claude existing code that demonstrates the pattern or style you want. 

*Examples:* "Follow the same testing approach we use in `user.test.js`" or "Use the same API client pattern from `api/base-client.js`."

### Review and Guide Incrementally
Don't let Claude make sweeping changes without checkpoints. After it generates code, review it, point out issues specifically ("This doesn't handle the case where userId is null"), and let it refine rather than starting over.

### Maintain Conversation Continuity
Keep related work in the same conversation thread so Claude remembers previous decisions, patterns established, and problems already solved. Start fresh conversations only for truly unrelated features.

### Ask Claude to Explain Its Approach First
For complex implementations, ask "How would you approach implementing X given our current architecture?" Review the plan, refine it, then proceed with implementation. This catches architectural mismatches early.

### Specify Testing Requirements
Be explicit about testing needs: "Include unit tests with Jest, mock the database calls, test both success and error cases." Claude can generate comprehensive test suites when guided properly.

## Advanced Strategies

### Use Claude for Code Review and Refactoring
Beyond just writing new code, leverage Claude to review your code for bugs, suggest optimizations, identify security issues, or refactor messy sections. Give it specific review criteria.

## Productivity Multipliers

- **Create reusable patterns:** Once Claude implements something well, save that pattern and reference it for similar future tasks
- **Batch related changes:** Group related modifications together rather than making them one at a time
- **Use Claude for documentation:** Have it generate/update README files, API docs, and inline comments as it codes
- **Leverage debugging assistance:** Share error messages and stack traces with full context about what you were trying to accomplish

## Key Insight

Treat Claude as a senior pair programmer who needs context to do their best work, not as a code generator that responds to isolated commands. The investment in providing rich context and clear requirements pays exponential dividends in output quality and speed.