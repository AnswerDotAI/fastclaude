# Release notes

<!-- do not remove -->

## 0.0.14

### Breaking Changes

- Separate native tool availability from permission grants ([#18](https://github.com/AnswerDotAI/fastclaude/pull/18)), thanks to [@jph00](https://github.com/jph00)


## 0.0.13

### New Features

- Find the newest Claude transcript for a project ([#17](https://github.com/AnswerDotAI/fastclaude/pull/17)), thanks to [@jph00](https://github.com/jph00)


## 0.0.12

### New Features

- Keep parallel tool results in Claude session history ([#16](https://github.com/AnswerDotAI/fastclaude/pull/16)), thanks to [@jph00](https://github.com/jph00)


## 0.0.11

### New Features

- Build Claude transcript records without inventing token counts ([#15](https://github.com/AnswerDotAI/fastclaude/pull/15)), thanks to [@jph00](https://github.com/jph00)


## 0.0.10

### Bug Fixes

- Preserve conversation history when appending to a forked Claude session ([#14](https://github.com/AnswerDotAI/fastclaude/pull/14)), thanks to [@jph00](https://github.com/jph00)


## 0.0.9

### Bug Fixes

- Propagate initialization failures to the event iterator ([#13](https://github.com/AnswerDotAI/fastclaude/pull/13)), thanks to [@jph00](https://github.com/jph00)


## 0.0.8

### Bug Fixes

- Preserve transcript identity and clean up failed starts ([#12](https://github.com/AnswerDotAI/fastclaude/pull/12)), thanks to [@jph00](https://github.com/jph00)
- Join the split messages of one reply so parallel tool results stay paired ([#11](https://github.com/AnswerDotAI/fastclaude/pull/11)), thanks to [@KeremTurgutlu](https://github.com/KeremTurgutlu)


## 0.0.7

### Bugs Squashed

- Preserve native Claude Code messages in Msg.raw and expand raw `claude_code` exchanges when compiling history ([#10](https://github.com/AnswerDotAI/fastclaude/issues/10))


## 0.0.6

### New Features

- Add optional `prompt_cache_key` to retain account-context reminders across runs and default `setting_sources` to none ([#9](https://github.com/AnswerDotAI/fastclaude/issues/9))


## 0.0.5

### New Features

- Raise FileNotFoundError with a clear message when the claude executable is missing instead of failing during subprocess spawn ([#7](https://github.com/AnswerDotAI/fastclaude/issues/7))


## 0.0.4

### New Features

- Continue a tool round by deferral rather than a paused process ([#6](https://github.com/AnswerDotAI/fastclaude/pull/6)), thanks to [@jph00](https://github.com/jph00)


## 0.0.3

### New Features

- Replace deferred-tool hack with paused MCP tool calls: runs now pause at a complete tool batch and resume in the same Claude process ([#4](https://github.com/AnswerDotAI/fastclaude/issues/4))


## 0.0.2

### New Features

- Return control of the tool loop to the caller: advertise tool schemas, defer tool calls via PreToolUse hook, and continue from tool results ([#3](https://github.com/AnswerDotAI/fastclaude/issues/3))


## 0.0.1

### New Features

- Preserve str subclass types across tool results using `wrap_typed`/`unwrap_typed` from fastllm.types ([#2](https://github.com/AnswerDotAI/fastclaude/issues/2))
- Add session transcript codec, stream-json protocol layer, and astream/ClaudeRun stateless completions via Claude Code CLI ([#1](https://github.com/AnswerDotAI/fastclaude/issues/1))
