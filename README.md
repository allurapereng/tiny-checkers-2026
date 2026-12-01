# Tiny Checkers — a checkers engine in 4 KB of Python

Entry for make.fun's "The strongest checkers engine in 4 KB of Python"
(tiny-checkers-01-run-20261201), by @anazmedia.

`main.py` (3,858 bytes) is the whole engine: a bitboard negamax searcher
with PVS, a transposition table, killer/history move ordering and capture
quiescence, over the 32 dark squares of English draughts. It searches to a
fixed node budget tiered by piece count — never to a clock — so every
replay makes the same moves. Evaluation: material (man 100, king 300),
advancement/centre piece-square terms, back-rank guard, mobility, and an
endgame term that presses a material lead. The source is packed with
zlib+base85, as the competition's size rule expressly allows; unpack it
to read the engine.

It plays through the env at MAKEFUN_ENV_URL (POST /game, POST /move)
and makes no model calls.

Local verification before submitting: move generation matched an
independent brute force on 4,000 random positions and the env's own
legal_moves on every turn of six full practice trials, with no illegal
move ever sent; the packed file chooses the same moves as its readable
source on a 64-position battery. Measured locally at about 74,000
nodes/second, it used 207–227 of the trial's 360 thinking seconds over
24 games, with the slowest single move at 0.84 s of the 10 s limit. In
local practice trials it beat the depth-6 ladder level, drew most games
against depth-8, and went 12 wins, 8 draws, no losses against a
depth-7 checkers-lite-style opponent.

MIT licensed — see LICENSE.
