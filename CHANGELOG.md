# Changelog

All notable changes to the Venice Translator add-on are listed in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the add-on follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.1] — 2026-12-25

### Changed

- The model list follows the Venice catalog of December 2026. Gemma 4 Uncensored and Mistral Small 4 were retired, and Venice answers requests for them with GLM 5.3 Flash Uncensored and Mistral Small 3.2, so those two take their places. The output limit of DeepSeek V4 Flash is now 262144 tokens.

### Fixed

- After a token rate limit (HTTP 429) the engine waits until the limit really resets. It read `x-ratelimit-reset-tokens` as a number of seconds, but Venice sends a timestamp in milliseconds, so every such wait lasted the full 60 seconds.

## [1.1.0] — 2026-10-22

What the first long batch translation showed: running out of credit mid-run, rows lost to the order of escaping patterns, and reasoning models that take a temperature only with reasoning turned off.

### Changed

- HTTP 401, 402 and 403 now stop the whole batch translation. Asking again cannot help, so the Venice message is shown once and the remaining batches are left empty without sending anything and without the pause between batches — an exhausted balance used to produce one failed request and one full *Batch delay* per batch to the end of the run. The saved delay is not changed, and single translations and the tester are unaffected.

### Fixed

- A row is no longer emptied when one Custom escape pattern hides text that another pattern has already hidden. Translator++ hands such a placeholder to the escape algorithm's `restore()`, which cannot parse it and drops the whole segment; the engine now unescapes it instead, so the game codes come back, and says once in the log which pattern to move.
- A parameter a model rejected is now remembered for the model together with the *Reasoning Effort* value, not for the model alone. Some reasoning models accept a custom temperature only with `reasoning_effort` set to `none`; after such a rejection, choosing *None* used to have no effect until Translator++ restarted, because the temperature stayed dropped for that model.

## [1.0.0] — 2026-09-21

The first release.

### The engine

- Translator engine **Venice Translator** for the Venice.ai chat completions API, with buttons for Venice Uncensored 1.2 and Venice Role Play Uncensored; any other Venice text model can be typed in.
- Rows are sent as JSON, numbered (recommended) or as an array, with a strict JSON schema. Game codes are hidden behind `${dat[n]}` placeholders by the Translator++ escaping patterns and put back after translation.
- `max_tokens` is sized to each request — about 1.5 tokens per character of the packed rows plus 200, never more than *Maximum Tokens* — so a model that gets stuck repeating itself stops after a few hundred tokens instead of using up the whole limit.
- Request timeout, automatic waiting on rate limits and server errors, and automatic removal of parameters a model does not accept. *Maximum Tokens* is capped at the output limit of the selected model.

### Checking the reply

- The number of rows and, optionally, the number of lines in each row.
- Every row on its own: JSON instead of text or the source repeated unchanged, text left untranslated, a lost `${dat[n]}` placeholder.
- A reply that fails goes back to the model with an explanation. If the retries do not help, the request is split in two and translated separately, down to single rows.
- A reply cut off by the token limit never writes a half-finished row; the alternative *Repair* mode closes the reply and keeps it.
- Repetition loops: long runs are shortened before sending, a looping reply is rescued with its rows intact, and a row that cannot be rescued is translated once more at a higher temperature with a hint to keep repeats short.
- A row that could not be translated is written as an empty cell, so *untranslated only* picks it up next time.

### Prompt and settings

- Bundled prompts that name the target language, protect the placeholders and the line breaks, ask for consistent gender and speech, and keep screams short. They live in `lib/venicePrompts.js` and are shared by the settings form, the presets and the tests.
- Presets **Game dialogue** and **RPG Maker**, both with context enabled.
- Context, a character glossary and Translator++ reference tables in the prompt; sample dialogue that is converted when the packing format changes; extra request parameters.
- Settings form in four tabs — Connection, Prompt, Generation, Extra parameters — plus batching, retries and packing.

### Tools

- A tester window that runs the whole pipeline without touching the project and shows the result, the raw reply and the HTTP exchange.
- The **Ask Venice** toolbar button, which opens the Translator++ chat assistant with the endpoint, key and model already filled in.
- The API key is never written to the console, the batch logs or the tester.

### Documentation and tests

- A readme covering the settings, the recovery, the log messages and advice for Japanese source text.
- 44 unit tests for the helpers, the model list, the presets and the prompts (`node --test`).
- `tools/buildPresets.js` builds the presets from the prompts; a test fails when a preset file is out of date.

[1.1.1]: https://github.com/just-killy/veniceTranslator/releases/tag/v1.1.1
[1.1.0]: https://github.com/just-killy/veniceTranslator/releases/tag/v1.1.0
[1.0.0]: https://github.com/just-killy/veniceTranslator/releases/tag/v1.0.0
