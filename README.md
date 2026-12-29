# AI Job Interview Simulator (project version)

A mock interview that runs in a coding agent such as Claude Code or Codex. It asks six questions of rising difficulty, one at a time, and then gives graded feedback.

1. Open this folder in your agent.
2. Type **start an interview**.
3. Answer each question in a few sentences. Say "stop" to end early.

`AGENTS.md` tells the agent what a request for an interview should launch, the skill in `.agents/skills/ai-interview/` runs it, and `knowledge/answer-key.md` holds the questions and grading points. `CLAUDE.md` only points Claude Code to `AGENTS.md`.

The answer key was written from the transcripts of the 25 course videos and from the four main lessons of Anthropic Academy's [AI Capabilities and Limitations](https://www.coursera.org/learn/ai-capabilities-and-limitations). The full transcripts and lesson texts are not included in the repository because they belong to their creators. The interviews work without them.
