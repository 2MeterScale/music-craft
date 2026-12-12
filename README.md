# music-craft

Ten agent skills (SKILL.md format) for writing music with code: scores written as data, played by your own synthesizer, checked by reading the score first and by an audio-analysis tool second. The method is built around one idea: start from what you want to feel, not from reference songs or stock devices.

## Install

Each skill is a folder with a `SKILL.md` (Agent Skills format: `name` and `description` only). Copy or symlink the folders into the skills directory of your harness. Keep the real files in one place and link to them.

| Harness | Project | User |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex CLI | `.agents/skills/` | `~/.agents/skills/` |
| Gemini CLI | `.gemini/skills/` or `.agents/skills/` | `~/.gemini/skills/` or `~/.agents/skills/` |
| OpenCode, Goose | `.agents/skills/` (also `.claude/skills/`) | `~/.agents/skills/` |
| VS Code / Copilot | `.github/skills/` | `~/.copilot/skills/` |

Example: `ln -s "$PWD"/skills/* ~/.claude/skills/`. If your harness has no skills, add one line to its always-on file (AGENTS.md or equivalent): "for music work, read `skills/music/SKILL.md` first". Tool-by-tool differences: `skills/music/references/harnesses.md`.

Start with `music`; it points to the others. The skills refer to each other by name, so install all of them together.

## Skills

| Skill | One line |
|---|---|
| `music` | Entry point: the order of stages and the few real rules. |
| `music-wish` | Write what you want to feel, in your own words, before any notes. |
| `music-score` | Write many small sketches, pick the ones that pull you, grow them. |
| `music-read` | Read your own score: a first reaction, then a table of what changes where, at phrase, development and whole-song length. |
| `music-sound` | Design each part's sound from its role, using the synth as a synth. |
| `music-perform` | Add a player's breath, timing and hands instead of imitating an instrument. |
| `music-listen` | Measure only what the score cannot show (timbre, mix, loudness, onset timing) and screen out obvious failures. |
| `music-ears` | Predict what the audience will feel, send, then calibrate from their reaction. |
| `music-theory` | A lookup dictionary of theory (expectation, harmony, melody, rhythm, form, register, jazz, electronic, history of forms). Used to name what you felt, never as a rulebook. |
| `music-benchmark` | Study how real music does a part, only to learn how it is made, never to copy its shape. |

## How it works

1. Wish: say what you want to feel and where (a scene, in first person).
2. Sketch: write ten to thirty short fragments in different directions; react in one word each; keep what pulls.
3. Read: render the score as a part-by-part table and read it. Count what changes on the same beat, which notes appear for the first time, how bass and melody move.
4. Sound and play: give each part a role, shape it on the synth, then add human timing and breath.
5. Measure: use an audio-analysis tool for what is not in the notation. Machines screen failures; they do not decide taste.
6. Send and learn: write predictions with timestamps, send one whole MP3, count hits and misses, and keep a notebook of your own taste.

The theory skill is a dictionary: each entry says what a device is, why it works on an audience, how skilled writers bend it, and what to count in a score. It is meant to name an unease after you feel it, not to steer the first draft.

The skills assume an environment where you can write scores in code, render with your own synth, and call an audio-analysis tool (for example an MCP server that measures loudness and describes audio). Adapt the tool steps to what you have.

## License

MIT, see `LICENSE`.

## 日本語

コードで譜を書き、自分のシンセで鳴らして曲を作るための スキル十本です。軸は一つ、「手本や部品からではなく、自分が何を感じたいかから始める」。

導入: `skills/` の中身を `~/.claude/skills/` かプロジェクトの `.claude/skills/` にコピーします。スキル同士は名前で呼び合うので、全部一緒に入れてください。入口は `music` です。

流れ: 欲を書く、切れ端をたくさん書く、譜を読む、音色を作って弾き方を付ける、譜に無い物だけ機械で測る、予言を書いて出し、外れを数えて好みの帳面を育てる。理論の辞書（`music-theory`）は規則ではなく、感じた事に名前を付けて直す手を三つ以上並べるために引きます。本文は日本語です。
