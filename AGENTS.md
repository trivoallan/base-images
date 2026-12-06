<!-- ontrack:begin -->
## Project instructions (ontrack)

When asked to review, rule on or supersede an ADR, run `npx -p @trivoallan/ontrack ontrack review [adr]` and follow its output. When asked to record a new decision, run `npx -p @trivoallan/ontrack ontrack decide` and follow its output. Before pushing, run `npx -p @trivoallan/ontrack ontrack check` and fix what it reports.

### Record architecture decisions (surdesrails/SDR-0001-record-architecture-decisions)

```yaml
record-architecture-decisions:
    format: MADR
    limit: 500
```

### Localization (surdesrails/SDR-0002-localization)

```yaml
localization:
  language:
    code: anglais
    comments:
    commits:
    default: français
    documentation:
```

### Validation (surdesrails/SDR-0005-validation)

```yaml
validation:
  boundary: aucune
  data_files: json-schema
```

### Commits (surdesrails/SDR-0006-commits)

```yaml
commits:
  scopes: []
  tool: aucun
```

### Documentation (surdesrails/SDR-0008-documentation)

```yaml
docs:
  tool: aucun
  root: .
  audience: public
```

### Branching (surdesrails/SDR-0009-branching)

```yaml
branching:
  model: github-flow
  merge: squash
  prefixes: [feat, fix, docs, chore]
```

### Forge and continuous integration (surdesrails/SDR-0010-forge-and-ci)

```yaml
forge:
  vendor: github
  gate: informative
```

<!-- ontrack:end -->
