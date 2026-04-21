# Privacy and Git Hygiene

[Deutsch](Datenschutz-und-Git-Hygiene) | [English](Privacy-and-Git-Hygiene)

## Goal

Do not push local runtime data, system config, and user-generated benchmark data to git.

## Sensitive local files

- `data/systems.json`
- `data/prompts.json`
- `data/prompt_profiles.json`
- `data/runs.json`
- `data/meta/`
- `data/Config.cfg`

## Recommended ignore strategy

```gitignore
data/*
!data/Default_promt.json
!data/Default_promt-orig.json
!data/Default_promt_.json
```

## Meta cloud security note

- use token protection when exposing meta endpoints
- configure router/port forwarding carefully
- close exposure after use
- operator is responsible for infrastructure/network security
