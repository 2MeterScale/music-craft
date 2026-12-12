# music-craft

Ten agent skills (SKILL.md format) for writing music with code: scores written as data, played by your own synthesizer, checked by reading the score first and by an audio-analysis tool second. The method is built around one idea: start from what you want to feel, not from reference songs or stock devices.

## Install

Each skill is a folder with a `SKILL.md` (Agent Skills format: `name` and `description` only). Copy or symlink the folders into the skills directory of your harness. Keep the real files in one place and link to them.

Tested in Claude Code. The other tools in this table read the same format; their paths were checked against each tool's docs, not run.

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

## Questions and answers

**Who is it for?**
Someone who writes songs, loops or cues as code and plays them on their own synthesizer, with an AI agent doing the writing. The method starts from what you want to feel, not from reference songs.

**What do I need first, and what does it cost?**
A tool that reads SKILL.md. Tested in Claude Code; other tools in the table are format-supported (paths checked against their docs). The skills assume you can write scores in code, render them with your own synthesizer, and call an audio-analysis tool. One example is earshot by Leon Lin (MIT, https://github.com/Leonxlnx/earshot): it runs locally and is free, except its `llm_critique` step, which uploads audio to Gemini. The repository has no scripts. No paid service besides the agent tool you already use. MIT-licensed.

**How is it different from nearby tools?**
kennethreitz/pytheory is a Python library with a built-in synthesizer (`pip install pytheory`) and a separate Claude Code plugin that composes with it. music-craft ships no synthesizer and no library: it is a method (wish, sketch, read, sound, perform, measure, send and learn) that works with whatever synth and analysis tool you bring.

**What does a session look like?**
You ask for a song. The agent first writes, in the first person, a scene and what you want to feel; then ten to thirty short sketches, one word of reaction each; renders the score as a part-by-part table and reads it; shapes each part's sound; measures only what the score cannot show; and sends one whole MP3 with timestamped predictions.

## License

MIT, see `LICENSE`.

## 日本語

コードで譜を書き、自分のシンセで鳴らして曲を作るための スキル十本です。軸は一つ、「手本や部品からではなく、自分が何を感じたいかから始める」。

導入: `skills/` の中身を `~/.claude/skills/` かプロジェクトの `.claude/skills/` にコピーします。スキル同士は名前で呼び合うので、全部一緒に入れてください。入口は `music` です。

流れ: 欲を書く、切れ端をたくさん書く、譜を読む、音色を作って弾き方を付ける、譜に無い物だけ機械で測る、予言を書いて出し、外れを数えて好みの帳面を育てる。理論の辞書（`music-theory`）は規則ではなく、感じた事に名前を付けて直す手を三つ以上並べるために引きます。本文は日本語です。

### よくある質問

- **誰のため?** 曲、ループ、キュー（場面用の短い曲）をコードで書き、自分のシンセで鳴らす人（書くのは AI エージェント）。手本の曲ではなく、自分が何を感じたいかから始めます。
- **要る物、お金は?** スキルを読む道具。Claude Code で試しています。Install の表の他の道具は、形式は対応で、置き場は各道具の文書で確かめました（動かしてはいません）。コードで譜を書いて自分のシンセで鳴らせる環境と、音の解析の道具が要ります。例は earshot（作者 Leon Lin さん、MIT、https://github.com/Leonxlnx/earshot）で、手元で動いて無料です。ただし `llm_critique` だけは音を Gemini に送ります。この倉はスクリプトを持ちません。使っているエージェント自体の料金のほかに、有料のサービスは出てきません。MIT ライセンス。
- **似た物との違い:** kennethreitz/pytheory はシンセ内蔵の Python ライブラリです。music-craft はシンセもライブラリも持たず、手順（欲、切れ端、譜を読む、音色、弾き方、測る、出して学ぶ）だけを書いています。
- **例:** 曲を頼むと、まず場面と感じたい事を一人称で書き、切れ端を十から三十書いて一言ずつ反応し、譜を表にして読み、音色を作り、譜に無い物だけ測り、予言つきで MP3 を一本出します。
