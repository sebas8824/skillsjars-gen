# skillsjars-gen

A Maven project that downloads and extracts [SkillsJars](https://www.skillsjars.com/) — knowledge packages that give AI coding assistants (Claude, Copilot, Cursor, etc.) context about Spring best practices.

## What it does

SkillsJars are JAR files that bundle markdown-based guidance (best practices, patterns, examples) for specific topics. Once extracted, you point your AI tool at the resulting files so it knows how to work with Spring correctly.

## Usage

**1. Extract skills to a local directory:**

```bash
./mvnw skillsjars:extract -Ddir={YOUR_DESTINATION_FOLDER}
```
Be careful of using /skills right away because if you use Claude Code it will think skills is something it must use.

**2. Load the extracted files into your AI tool** — either by adding the `./skills` directory as context, or referencing it in your agent/copilot configuration.

## Included skills

| Skill | Topic |
|---|---|
| `sivalabs-agent-skills__spring-boot` | Spring Boot architecture & REST APIs |
| `spring-testing-skills` | Testing: JPA, MVC, Security, WebFlux, WebSocket |
| `cursor-rules-java` | Maven best practices & dependency management |
| `obra__superpowers` | Subagent-driven development, systematic debugging, verification |
| `github__awesome-copilot__refactor` | Refactoring patterns |
| `jamesward__skills__zen-of-james` | Code quality principles |

## Adding more skills

Find available skills at [skillsjars.com](https://www.skillsjars.com/), add the dependency to `pom.xml`, and re-run the extract command.
