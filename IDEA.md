# Redraft

This will be an automated code refactoring tool. The goal is to build a tool that uses AI agents to analyze Nodejs/Typescript repository and automatically refactor it into a desired architecture.

We should first find out a way to have a repository analyzed. For example, we want to allow the user to upload a zip folder of the codebase and the system will be able to mount and read its file contents

We should be able to index the codebase (Check AST) and be able to store it in a vector db

I am thinking about having multiple agents, for example:

- Auditor: Scans the codebase for architectural problems (e.g. database logic inside a controller)
- Architect: Plans the new structure, identifying where each part of the code should live
- Refactor: Executes the code changes
- QA: Runs existing tests and uses LLM to verify that the business logic hasn't changed.

Having a human in the loop is also desirable, like a dashboard where the user can approve/reprove the changes
