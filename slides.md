---
theme: default
title: Code Golf – Beta Night
colorSchema: dark
transition: slide-left
duration: 10min
layout: cover
---

<div class="text-amber-300 text-xl font-mono">Tokyo Python × Python NZ</div>

# Code Golf – Beta Night

### Short code. Secret flags. Real feedback.

9 December 2026 · Python NZ

---
layout: default
---

# A little background

- I built a code golf application for a Tokyo Python meetup.
- Tonight is an opportunity to try it out with the Python NZ community.
- Thanks to everyone for helping me test it!

<div class="mt-12 text-2xl text-amber-300">I'd rather find the bugs tonight.</div>

---
layout: default
---

# Two challenges. One evening.

<div class="grid grid-cols-2 gap-6 mt-8">
  <div class="border border-amber-400 rounded-lg p-6">
    <h2 class="text-amber-300">⛳ Code Golf</h2>
    <p>How little Python can you write?</p>
    <p>Solve problems, shorten your code and climb the leaderboard.</p>
  </div>
  <div class="border border-green-400 rounded-lg p-6">
    <h2 class="text-green-300">🚩 Capture the Flag</h2>
    <p>How secure is my server?</p>
    <p>Test the isolation and retrieve the secret flag.</p>
  </div>
</div>

<div class="text-center text-2xl mt-8">Choose your challenge. Or try both.</div>

---
layout: default
---

# What is Code Golf? ⛳

Solve programming challenges in as few bytes of Python as possible.

Just like golf, **the lowest score wins!**

- Unanswered questions score 1,000 bytes.
- Correctly answered questions are capped at 999 bytes.

---
layout: default
---

# Code Golf Example

Write a function `f` that returns the sum of the integers from 1 to n.

```python
def f(n):
    total = 0
    for i in range(1, n + 1):
        total += i
    return total
```

<v-click>

```python
def f(n):return sum(range(1,n+1))
```

<div class="absolute right-15 bottom-22 rotate-[-12deg]">
  <div class="border-4 border-red-500 rounded-md p-1 opacity-90">
    <div class="border border-red-500 px-4 py-2 text-red-500 text-4xl font-black font-mono tracking-widest">
      FORGET PEP8
    </div>
  </div>
</div>

</v-click>

---
layout: default
---

# Under the hood

<div class="grid grid-cols-[1fr_2fr] gap-8 mt-5">
<div class="flex flex-col gap-3">
  <div class="border border-gray-500 rounded p-3 text-center">Browser</div>
  <div class="text-center text-gray-400">↓ HTTPS</div>
  <div class="border border-gray-500 rounded p-3 text-center">Caddy</div>
  <div class="text-center text-gray-400">↓ HTTP</div>
  <div class="border border-amber-400 rounded p-3 text-center">Waitress + Flask</div>
  <div class="grid grid-cols-2 gap-2 text-center text-gray-400"><span>↓</span><span>↓</span></div>
  <div class="grid grid-cols-2 gap-2">
    <div class="border border-gray-500 rounded p-2 text-center">SQLite</div>
    <div class="border border-green-400 rounded p-2 text-center">Docker</div>
  </div>
</div>
<div>

### A small Python web application

- Python 3.13, Flask and Jinja templates
- SQLite for accounts, submissions and scores
- JSON for challenge definitions
- TOML for community branding
- uv for dependency management

<div class="mt-6 text-green-300">Docker runs the submitted Python code.</div>

</div>
</div>

---
layout: default
---

# From submission to score

<div class="grid grid-cols-4 gap-3 mt-6 text-center">
  <div class="border border-amber-400 rounded p-3">1. Submit<br/><code>f(...)</code></div>
  <div class="border border-gray-500 rounded p-3">2. Count<br/>UTF-8 bytes</div>
  <div class="border border-green-400 rounded p-3">3. Judge<br/>Test cases</div>
  <div class="border border-amber-400 rounded p-3">4. Update<br/>Best score</div>
</div>

<div class="grid grid-cols-2 gap-8 mt-8">
<div>

### The judge

- Public example and hidden tests
- Fresh Docker container for each case
- Checks return value and type
- All cases must pass

</div>
<div>

### Execution isolation

- Non-root execution
- No network or host mounts
- Read-only filesystem
- Runtime and resource limits

</div>
</div>

<div class="mt-4 text-amber-300">Only the shortest accepted solution counts towards your score.</div>

---
layout: default
---

# How to play

- Join the game.
- Choose a question.
- Write a function that meets the requirements.
- Submit your solution.
- Try to make it shorter!

<div class="mt-10 text-amber-300 text-2xl">Live demonstration</div>

---
layout: default
---

# Capture the Flag

<div class="font-mono">

<div class="text-green-400 text-sm">~/codegolf $</div>

In `/root/flag.txt` on the challenge server there is a secret string, readable only by root.

Your mission is to retrieve that string.

I think my server is reasonably secure, at least for a friendly crowd!

<div class="text-green-400 text-4xl font-bold mt-8">Prove me wrong.</div>

</div>

---
layout: default
---

# Rules of engagement

- Test only the designated challenge server, through the code golf application.
- No denial of service, destructive actions or disruption of other participants.
- Do not access or disclose other participants' data or real credentials.
- Report vulnerabilities and the flag privately to me.

<div class="mt-8 text-green-300">Finding the flag is enough. Please leave the server running!</div>

---
layout: default
---

# Please break my app.

In the non-destructive sense, of course.

- Try unusual inputs and edge cases.
- Tell me what's confusing.
- Report bugs, ideally with steps to reproduce them.
- Suggest missing features.

<div class="mt-8 text-amber-300 text-2xl">And have fun!</div>

---
layout: center
class: text-center
---

# Let the games begin!

<div class="text-3xl text-amber-300 mt-6">https://codegolf.online</div>

Joining instructions and passcode will be shared in the call.

<div class="mt-10">⛳ Code Golf &nbsp; · &nbsp; 🚩 Capture the Flag</div>

---
layout: default
---

# What did you think?

- What worked well?
- What didn't work?
- Was the application intuitive?
- What would make it better?
- Did anyone find the flag?

<div class="mt-10 text-2xl text-amber-300">Thanks for helping me test it!</div>
