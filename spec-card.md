# Spec card

A spec is the short, exact description of a job you give to AI. AI fills every gap with its own guess, and it does not tell you which guesses it made. The spec decides the answer.

It grows every session. Before you ask AI for code, write the five lines. Before you trust the code, run the check from the last line.

## The five lines

| Line | What it must say |
|---|---|
| **Goal** | What you want, and what it is for (one sentence). |
| **Inputs** | What already exists, with its **exact name**: files, tables, variables, functions. |
| **Constraints** | Units, conventions and rules: everything AI would otherwise choose for you. |
| **Output** | What comes back: its **name**, its shape, its units. |
| **Check** | How you will know it is right: a **number** you already have, a total it must match, a range. Never "check it works". |

A short request to AI can be a one-line spec: what you want (Goal), from which table (Inputs), under which name (Output). The check cell is your Check line.

## Session 2

1. **Put the client's rules in Constraints.**
   A rule nobody wrote down does not exist for AI.
   *In class:* "the lowest-risk mix of A, B and C" gave 72% / 50% / -22%: a short position. The client cannot short, and the spec never said so. With "long only, no short", the answer is 65% / 35% / 0%, at 12.56% volatility.

2. **Swap specs before you ask.**
   Read your neighbour's spec and mark one thing AI would have to guess. It takes three minutes and catches most gaps.

3. **The Check line gives a number.**
   *In class:* "correlation 1 gives the weighted average (21.5%)" is a check. "Make sure it is correct" is not.

## Session 3

4. **Name the conventions, or AI picks them.**
   Horizon, frequency, column, units: if your spec does not say it, AI chooses, and does not tell you.
   *In class:* "Apple's beta" gave 1.16 (5 years of daily returns, chosen silently). The data provider's 1.06 needed one more line in Constraints: "2 years of weekly returns, Friday close". In the PDF: "the Three Months Ended September 27, 2025 column, USD millions".

5. **Give the exact names of what exists, and say "do not redefine".**
   Gemini in Colab can read your notebook, but it cannot tell which names matter or which must not change. It invents names, or overwrites yours.
   *In class:* a vague request for the sensitivity table chose its own growth rates (7 columns instead of 4), and one answer replaced `value_per_share` with a function of the same name. The full spec named `betas`, `growths` and `gordon_value`, and the table was right.

6. **The Check line names a cell you already know.**
   Labels change from one AI answer to the next; numbers you computed do not.
   *In class:* the sensitivity table must be 6 x 4, and its first row, third column must equal step 2's $98.09.

## Session 4

7. **When you solve for one input, say what stays fixed.**
   A solver moves one number. Everything you tied to it moves too, unless the spec says it stays put.
   *In class:* "exit at the entry multiple" was right at $63. Asked for the highest price for a 20% return, AI kept that rule, so the exit value rose with the price: $70.64. One more line in Constraints, "the exit multiple stays at `entry_multiple` x 2029 EBITDA, whatever price you try", gave $65.78.

8. **Read the assumptions AI lists, and test the one that matters.**
   AI often writes its assumptions under the code. Read them, find what is missing, then move the one with the most weight and see what happens.
   *In class:* your request for 3G's return did not say how 3G sells: AI chose the entry multiple and listed it. When a colleague wrote "exit at the entry multiple" into the request, neither AI answer listed it: AI lists what it chose, not what you gave it. The heaviest assumption is that exit multiple: selling at 8.0x instead of 8.65x takes 22.9% to 19.7%.
