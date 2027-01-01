---
title: "I Lost a Chess Game. So I Built My Own AI Coach."
subtitle: "Combining Free Chess Software and Your Game History into an Offline AI Coach You Can Talk To"
description: "Turn your old chess games into your own personal, locally running AI coach! This post shows how to pair free chess tools like python-chess and Stockfish with a compact language model that turns cryptic engine moves into plain-English advice. You'll see how careful training makes a small AI genuinely useful with its tools—and how to run the conversational trainer on your own computer."
date: 2026-12-29
tags: [ai, chess, local-ai, qlora, tools, python]
---

# I Lost a Chess Game. So I Built My Own AI Coach.

### Combining Free Chess Software and Your Game History into an Offline AI Coach You Can Talk To

> Turn your old chess games into your own personal, locally running AI coach! This post shows how to pair free chess tools like `python-chess` and Stockfish with a compact language model that turns cryptic engine moves into plain-English advice. You'll see how careful training makes a small AI genuinely useful with its tools—and how to run the conversational trainer on your own computer.

![Chess Mistake Coach UI showing an anonymized puzzle and AI Coacher conversation](/images/trainer-screen-anonymized.png)

## How It Started: A Family Rematch I Refused to Lose Again

A while ago, I sat down to play chess with a young relative. I walked into the game thinking I had reached the wise stage of life where it was my duty to teach and mentor the younger generation.

Then he crushed me.

Not just a normal loss — a decisive, humiliating defeat. Naturally, I decided I *did* need to teach him a lesson: you don't mess with me like that. Before asking for a rematch, I spent a few hours building a personal training tool out of my own past games, drilled my own recurring mistakes, and went back for round two.

Guess what? Out of two games, I actually won one! *(Full disclosure: that may have happened right after his mom gently scolded him — and I casually hinted that my gift on the next visit might be a bit less generous...)*

Still, the tool worked well enough that I wanted to share how I built it — and how you can turn free chess software and your own game history into a conversational AI coach.

The best part? It runs locally on your computer, without needing a ChatGPT or Gemini subscription or an internet connection during everyday use. And one day, I hope to get it running directly on my iPhone.

---

## What Tools and Data Do We Actually Have?

If you've ever played online chess (especially casual **5-minute blitz**, where you barely have time to think), you already have a goldmine of data sitting on the server: your own game history. I exported **thousands of** my past games.

Online chess sites store games in a simple, license-free plain-text format called **PGN (Portable Game Notation)**. Here is a short, anonymized example of what a PGN looks like:

```pgn
[Event "Casual Blitz Game"]
[Site "Online"]
[Date "2025.06.14"]
[Round "1"]
[White "Player A"]
[Black "Player B"]
[Result "1-0"]

1. e4 e5 2. Qh5 Nc6 3. Bc4 Nf6 4. Qxf7# 1-0
```

It has two parts:
* **Headers** in brackets (who played, when, and the result `1-0`).
* **Moves** in standard notation (`1. e4 e5 ... 4. Qxf7#`, where `#` means checkmate).

Along with the PGN files, we have two remarkable free, open-source (GPLv3) tools:
1. **[python-chess](https://python-chess.readthedocs.io/)** — *The Referee & Translator.* It reads PGN files, enforces every rule of chess, knows which piece sits on every square, and checks which moves are legal.
2. **[Stockfish](https://stockfishchess.org/)** — *The Grandmaster Calculator.* One of the strongest chess engines in the world. Given a board position, it calculates who is winning and what the best moves are.

### The Missing Piece: Turning Cryptic Output into a Conversation

Here is the catch: **Stockfish doesn't talk.** If you make a terrible move—what chess players call a **blunder** (a major mistake like giving away a piece for free or walking into checkmate)—Stockfish spits out something cryptic like:

```text
info depth 14 score cp -9990 pv g5g2
bestmove e5f7 -> refutation: g5g2#
```

Whereas what you actually *want* to read is:

> *"Your move `Nxf7` was a blunder because it leaves Black's queen on `g5` free to capture your pawn on `g2` with checkmate (`Qxg2#`). Stockfish's best move, `g3`, attacks the queen on `g5` and keeps your king safe."*

I like to imagine it as simply hiring a personal assistant I can talk to—someone who reads what Stockfish and `python-chess` are saying and explains it to me in plain, natural language, customized to my needs and without recurring cloud AI fees.

Crucially, I do **not** expect this conversational assistant to be a chess master on its own. I just need it to translate verified tool outputs into clear human coaching.

---

## The Gameplan: Hardware, Budget, and Starting Small

Before writing a single training script, here is what I had on my desk:
* **GPU:** My trusty **RTX 3060 (12 GB VRAM)**
* **Target phone:** **iPhone 17**
* **Budget:** Pocket money — roughly **$20** in API credits

If this were a formal research paper, I might have started with a massive 70B model and slowly compressed it. Since this is a practical side project, I went the other way: **start with a small model that might eventually run directly on an iPhone 17**, and learn by iterating.

I chose **`Qwen/Qwen3.5-2B`** (~2.2B parameters). Quantized to 4-bit, its weights take roughly **1.5–2.0 GB of RAM**, which gives reason for optimism that a future on-device build could fit alongside Stockfish (~50 MB) on an 8 GB+ phone. Right now, though, the application runs locally on my computer and my phone accesses it through a browser — getting it running natively on the iPhone remains future work. Maybe 2B will turn out to be too small, or maybe it'll work great with the right tools — either way, the method we build along the way is the real asset.

### Picking One Concrete Task First: Blunders

"Be a chess coach" is way too vague. So I narrowed the first version down to one specific, high-value job: **analyzing my blunders**.

In chess analysis, engines typically classify suboptimal moves into three severity tiers based on how much advantage (measured in pawns) you lose:
* **Inaccuracy (~0.5–1.0 pawns lost):** A slightly imprecise move that nudges the evaluation, usually not fatal.
* **Mistake (~1.0–2.0 pawns lost):** A clear error that noticeably weakens your position or misses a better tactic.
* **Blunder (2.0+ pawns lost, or walking into checkmate):** A major, often game-deciding error—like leaving a piece undefended or missing a forced mate.

Playing 5-minute blitz produces blunders in bulk, so starting there gives us the biggest payoff right away.

The design looked like this:
1. Scan my past PGN games with **Stockfish** and extract **hundreds of opening blunders** into an interactive puzzle trainer.
2. Use **`python-chess`** to validate moves and inspect the board deterministically.
3. Let the **small 2B language model** focus purely on explaining the mistake and answering follow-up questions in plain English.

```mermaid
flowchart LR
    PGN["Past PGN Games"] --> SF["Stockfish 19 (Calculator)"]
    PGN --> PC["python-chess (Rules & Board Eyes)"]
    SF --> Puzzles["1,000 Opening Blunder Puzzles"]
    PC --> Tools["Deterministic Board Tools"]
    SF --> Tools
    Puzzles --> UI["Offline Trainer UI"]
    Tools --> LLM["Local 2B AI Coacher (QLoRA)"]
    LLM --> UI
```

---

## First Attempt: Building the App and the Prompt

After a few rounds of UI polish (making sure the board works nicely on both desktop and phone), I had the interactive blunder trainer shown at the top of this post.

Now came the interesting part: **the conversational AI Coacher**.

To keep the small 2B model grounded in reality, we built a prompt that feeds it Stockfish's evaluation plus live deterministic facts from `board_tools.py` (`python-chess` + Stockfish) — which piece is on each square, whether a move is legal, what it attacks or defends after moving, and the immediate refutation:

![Prompt sent to the local 2B Chess Coach with deterministic board tool output](/images/prompt-example.png)

On easy examples like Scholar's Mate (`Nf6` vs `g6`), the output looked promising. **But once I started reading more validation examples and chatting with it, the cracks showed immediately** — wrong piece colors, invented tactics, and even truncated or garbled sentences.

Time to iterate — and first, we needed a way to measure progress.

---

## Training the Small Model with QLoRA (and Why Perplexity Isn't Enough)

To train a small model cheaply, the standard recipe is **knowledge distillation**: have a strong "teacher" model generate clean explanations, and fine-tune the small "student" model to mimic them. (Since closed models like Gemini don't allow distilling their outputs into another model, I used **DeepSeek**, whose licensing/terms permit it.)

Instead of retraining all 2.2 billion parameters, I used **LoRA** + **QLoRA**:
* **Why LoRA?** Rather than updating 100% of the weights, LoRA freezes 99% of the model and trains tiny adapter layers (<1% of parameters, ~84 MB on disk). Training is much faster, you avoid **catastrophic forgetting** (the model keeps its general English skills), and you don't overfit on a ~500-example dataset.
* **Why QLoRA?** QLoRA compresses the frozen base model down to **4-bit** in GPU memory while training the adapters in 16-bit (`bf16`). That cuts VRAM usage by ~3–4× so `Qwen3.5-2B` trains comfortably on a single **12 GB RTX 3060**.

### The Perplexity Trap

At first, I tracked the simplest metric in language modeling: **perplexity** (which measures how surprised the model is when predicting the next token of the teacher's answer).

After fine-tuning, perplexity dropped nicely from **`5.52` down to `2.31`**. Look at that number — problem solved, right?

**Not even close.** When I actually read the answers, the model was still making **factual chess errors 51.0% of the time** — claiming a bishop captured a knight when it took a pawn, confusing White and Black, or inventing threats that didn't exist.

*Haven't your teacher taught you anything?!*

That's when it became clear: **perplexity only measures style and next-token fluency, not chess truth.**

---

## Heavy-Duty Evaluation: LLM-as-a-Judge + Deterministic Checks

To stop fooling ourselves with perplexity, I built a proper evaluation script (`eval_llm_judge.py`) combining two checks on ~50 unseen games:
1. **Deterministic checks (`python-chess` / string checks):** Did the model mention both the played blunder and Stockfish's best move? Is the output clean English without garbled tokens?
2. **LLM-as-a-Judge:** A strong judge model compares every student answer against the exact Stockfish + board facts, gives a **1–5 coaching score**, and flags **`factual_error: true/false`**.

---

## The Iteration Scoreboard

![Factual Chess Error Rate Across Iterations](/images/iterations-chart.png)

Once we could actually measure factual errors, the path forward became crystal clear:

| Iteration | What Changed | Mean Perplexity | Judge Score (1–5) | Factual Error Rate |
| :--- | :--- | :---: | :---: | :---: |
| **Baseline SFT (`Qwen3.5-2B`)** | Trained on Stockfish summaries (no live board tools) | `2.31` | `3.59` | `51.0%` (`25/49`) |
| **Bolting Tools On at Inference** | Injected `board_tools.py` only at test time (no retraining) | `2.36` | `3.43` | `46.9%` (`23/49`) |
| **Tool-Trained (`v1`)** | Trained `Qwen3.5-2B` **directly with `board_tools.py` in the prompt** | `2.30` | `3.80` | `30.6%` (`15/49`) |
| **Richer Tools (`v2`)** | Expanded dataset + multi-move breakdown (`max_len=896`) | `1.86` | `3.98` | `46.0%` (`23/50`) |
| **Cleaned SFT (`v4`, Set A)** | Cleaner tool-grounded training set (`526` examples) | `1.76` | `4.24` | `28.0%` (`14/50`) |
| **GRPO (`v3`, Set A)** | Added `$0`-cost deterministic `python-chess` RL (`chess_reward.py`) | `1.88` | `4.28` | **`18.0%` (`9/50`)** |
| **Larger Dataset SFT (`v6`, Set B)** | Combined personal + `1,059` public Lichess games (`2,375` examples) | **`1.66`** | **`4.38`** | `20.0%` (`10/50`) |
| **KL-Regularized GRPO (`v8`, Set B)** | Refined `v6` with KL-anchored GRPO (`beta=0.08`, `100` steps) | `1.67` | `4.36` | **`16.0%` (`8/50`)** |

![Paired SFT to GRPO Factual Error Rates](/images/grpo-results.png)

Three big lessons jumped straight out of this progression:

1. **You can't just bolt tools onto a small model at inference time.** When we pasted `board_tools.py` output into the prompt without training on it, errors barely budged (`51.0%` → `46.9%`). Only when we **trained the 2B model directly with the tool output** did it learn to read and trust the facts — cutting factual errors from **`51.0%` down to `30.6%`**.
2. **Scaling clean data (`v6`) + verifiable RL (`GRPO`) beats SFT alone.** Adding `1,059` diverse public Lichess games dropped SFT errors to **`20.0%`**, and adding `$0`-API-cost **GRPO** (scoring generated explanations deterministically with `python-chess` for illegal moves, wrong piece names, and false attack/defense claims) pushed errors down to **`16.0%` (`8/50`)** while keeping coaching quality at **`4.36 / 5`**.
3. **Methodological honesty matters:** Validation Set A (`n=50`) and Set B (`n=50`) use different positions, and `n=50` is still a small sample (not statistically significant at `p < 0.05` on its own). We also hit dead ends along the way—like a 126-pair DPO run that collapsed to `98%` factual errors. All raw evaluation files and failed runs are documented in [`EXPERIMENTS.md`](https://github.com/Ori226/chess-coach-distill/blob/master/EXPERIMENTS.md).

---

## Run It Yourself (Installation & Usage)

If you want to run this on your own machine with your own exported PGN files:

### 1. Prerequisites
* **Python 3.10+**
* **Stockfish** (`sudo apt install stockfish` on Ubuntu/Debian, `brew install stockfish` on macOS, or download a binary from [stockfishchess.org](https://stockfishchess.org/download/))
* *(Optional, only for fine-tuning or running the local GPU model)* An NVIDIA GPU with 12 GB+ VRAM (or Apple Silicon Mac) + an OpenRouter API key in `OPENROUTER_API_KEY` if you want to generate your own distillation dataset.

### 2. Clone & Install
```bash
git clone https://github.com/Ori226/chess-coach-distill.git
cd chess-coach-distill

# Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Core trainer & Stockfish tools:
pip install -e .           # or: uv pip install -e .

# Optional: add [train] extras on an NVIDIA GPU machine for QLoRA fine-tuning
pip install -e ".[train]"  # or: uv pip install -e ".[train]"
```

### 3. Build Your Personal Blunder Trainer
Export your games as a PGN file from your preferred chess platform, then run:

```bash
# Quick CPU-only demo (no PGN or Stockfish run needed):
chess-coach-build-trainer --puzzles examples/demo_puzzles.json
chess-coach-serve

# Or scan your own PGN file with Stockfish and build the trainer:
chess-coach-analyze \
  --pgn path/to/your_games.pgn \
  --stockfish /path/to/stockfish \
  --out . \
  --limit 1600 --max-move-num 10 --per-game 1 --max-puzzles 1000

chess-coach-build-trainer
chess-coach-serve
```
Then open `http://127.0.0.1:8765/` in your browser (or pass `--host 0.0.0.0` to open the printed LAN URL from your phone on a trusted Wi-Fi network). This gives you the full interactive Stockfish blunder trainer (with optional Ollama or cloud API chat in Settings). *(Platform-specific download helpers are also documented in the repository's README.)*

### 4. (Optional) Train & Enable the Local 2B AI Coach
No pre-trained adapter is bundled in the repository, so to enable the built-in offline 2B coach (`Local Offline AI Coacher`), generate a dataset and train your own adapter:

```bash
# Generate a tool-grounded training set with DeepSeek via OpenRouter
export OPENROUTER_API_KEY="your-key-here"
chess-coach-distill --provider openrouter --teacher deepseek/deepseek-v4-pro-0813 --lang en --limit 650 --out-dir dataset_en_tools

# Fine-tune Qwen3.5-2B with QLoRA on a 12 GB NVIDIA GPU
# (Note: naming the output chess_qwen35_2b_en_tools_v2_lora lets chess-coach-serve auto-detect it)
chess-coach-train --model Qwen/Qwen3.5-2B --dataset-dir dataset_en_tools --output-dir chess_qwen35_2b_en_tools_v2_lora --epochs 3 --lora-r 32 --max-len 896 --batch-size 1 --grad-accum 8

# Evaluate with Perplexity + python-chess + LLM-as-a-Judge
chess-coach-eval --base Qwen/Qwen3.5-2B --lora chess_qwen35_2b_en_tools_v2_lora --val dataset_en_tools/val.jsonl
```

Once training finishes, restart `chess-coach-serve` in the same directory and it will automatically load `Qwen/Qwen3.5-2B` with your `chess_qwen35_2b_en_tools_v2_lora` adapter.

---

## Where We Are Now (And What Might Come Next)

Right now, the project runs end-to-end on my machine and over my local network on my phone:
* **Thousands of** PGN games downloaded → **hundreds of** opening blunder puzzles extracted with Stockfish 19 (plus `1,059` public Lichess training examples).
* **An offline local server** (`serve_trainer.py`) running `Qwen3.5-2B` + our fine-tuned LoRA adapter + `board_tools.py` directly on GPU, with one-tap coaching questions in the browser.
* Best factual error rate so far: **`16.0%` (`8/50`)** with **`GRPO v8`** (down from **`51.0%`**), with **`4.36 / 5.0`** coaching quality and **`1.67`** perplexity.

It's already genuinely fun to use — **and `16.0%` factual errors is still higher than I'd like** for a coach you want to trust without double-checking. In a future post, I may explore ways to push that error rate down further (such as tighter board-tool constraints, larger held-out benchmarks, or packaging the model for iPhone 17) — or take this same tool-grounded approach somewhere new. And perhaps that's the most exciting part: once you realize you can build a personal AI around something as simple as your chess games, you start wondering what else you could create.

