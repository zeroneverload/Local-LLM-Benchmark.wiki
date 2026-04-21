# Systems Configuration

[Deutsch](Systeme-konfigurieren) | [English](Systems-Configuration)

## Goal

In the **Systems** tab, you configure up to 4 benchmark slots.

## Per-slot options

- platform / API type
- base URL
- optional API key
- model (after `Check Models`)
- optional hardware details (CPU, GPU, RAM, notes)
- optional LLM settings (temperature, top_p, max_context)

## Important note

Hardware fields (CPU/GPU/RAM/notes) are metadata only. They are added to details/meta context but do not change runtime measurements.

## Typical workflow

1. Select platform
2. Enter host/base URL
3. Run `Check Models`
4. Pick target model
5. Optional: fill hardware/LLM metadata
6. Save

## Config persistence

- System configuration is persisted and reloaded on app restart.
- You can also export/import system configuration.
