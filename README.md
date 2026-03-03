# forge-expert

A Claude Code skill that generates deep, production-ready agent definitions from documentation URLs, OpenAPI specs, proto files, or text descriptions.

## What It Does

Forge Expert transforms any knowledge source into a reusable Claude Code agent `.md` file. Unlike simple documentation summarizers, it cross-references official docs with community wisdom, error databases, version-specific gotchas, and integration patterns to produce agents that know more than any single source.

### Input Sources

- **URLs** -- documentation sites, OpenAPI specs, GitHub repos
- **File paths** -- OpenAPI YAML/JSON, `.proto` files, `.graphql` schemas, markdown docs
- **Text descriptions** -- "the Snowflake SQL dialect", "Metabase embedding API", etc.

### Output

A production-ready agent `.md` file with:

- Rich trigger descriptions with example blocks for accurate semantic matching
- Specific, opinionated persona statements
- 3-6 structured knowledge sections with concrete code examples
- Common gotchas table sourced from real community issues
- Anti-patterns section
- Operational workflows for both answering questions and debugging
- Explicit uncertainty handling ("When You Don't Know")
- Source references

## Installation

### As a User-Level Skill

Clone into your Claude Code skills directory:

```bash
git clone https://github.com/joe-habu/forge-expert.git ~/.claude/skills/forge-expert
```

### As a Project-Level Skill

Clone into your project's Claude Code skills directory:

```bash
git clone https://github.com/joe-habu/forge-expert.git .claude/skills/forge-expert
```

## Usage

Invoke the skill from Claude Code:

```
/forge-expert https://docs.example.com/api
```

```
/forge-expert path/to/openapi.yaml
```

```
/forge-expert the Stripe payments API
```

Or just say things like:
- "Make me an expert on this"
- "Create an agent for this API"
- "Build an agent for Kubernetes Helm"

The skill walks through a 6-phase workflow:

1. **Gather** -- fetch and parse source material
2. **Enrich** -- mine errors, community wisdom, version deltas, integration patterns, performance tips, and comparisons
3. **Clarify** -- confirm agent name, focus areas, and save location
4. **Generate** -- produce the agent definition
5. **Quality Gate** -- verify 13 quality criteria before saving
6. **Save & Report** -- write the file and summarize what was created

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed
- Web access enabled (for documentation fetching and enrichment searches)

## License

MIT
