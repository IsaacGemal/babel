# Babel CAPTCHA

This is a concept for an inverted CAPTCHA that is easy for bots and hard for humans.

Instead of "prove you're human," this asks you to **prove you're a bot** by decoding multilingual question fragments and answering trivial knowledge questions. The twist: the questions are easy, but each is split into 6 fragments drawn from a pool of non-Latin scripts — Georgian, Arabic, Armenian, Hebrew, Amharic, Farsi, Khmer, Urdu, Sinhala, Tigrinya — making them visually opaque to most humans at a glance.

The questions themselves are trivial. Any model answers them instantly. The barrier is purely visual: a typical human staring at Georgian, Arabic, and Khmer in one sentence has no fast path to understanding it without outside help. Modern LLMs don't have that problem.

## How it works

Each question is split into fragments, each labeled with a language code and written in that language's script. You decode the combined sentence, then pick the correct answer from four options.

- Score tracked across 10 questions
- Final verdict: _Likely Bot_ or _Likely Human_

## Running

Just open `index.html` in a browser — no build step, no dependencies, no server required.
