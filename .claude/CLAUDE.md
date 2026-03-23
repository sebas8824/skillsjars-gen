# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This is a Maven project that downloads and extracts [SkillsJars](https://www.skillsjars.com/) — knowledge packages that give AI coding assistants context about Spring best practices. There is no application to run; the only goal is to resolve skill dependencies and extract them.

## Key Command

```bash
# Download and extract all skills to ./skills
./mvnw skillsjars:extract -Ddir=./skills
```

## Project Structure

- `pom.xml` — Declares skill dependencies and the `com.skillsjars:maven-plugin:0.0.6`
- `skills/` — Extracted skill modules (output of the extract command)
- `.claude/CLAUDE.md` — This file

## Included Skills

| Skill | Topic |
|---|---|
| `sivalabs-agent-skills__spring-boot` | Spring Boot architecture & REST APIs |
| `spring-testing-skills` | Testing: JPA, MVC, Security, WebFlux, WebSocket |
| `cursor-rules-java` | Maven best practices & dependency management |
| `obra__superpowers` | Subagent-driven development, systematic debugging, verification |
| `github__awesome-copilot__refactor` | Refactoring patterns |
| `jamesward__skills__zen-of-james` | Code quality principles |

## Adding Skills

Find skills at [skillsjars.com](https://www.skillsjars.com/), add the dependency to `pom.xml`, re-run the extract command.