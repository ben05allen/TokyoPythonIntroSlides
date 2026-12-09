---
theme: default
title: Code Golf – Beta Night
colorSchema: dark
transition: slide-left
duration: 10min
layout: cover
class: christmas-cover
---

<img class="cover-art" src="/kakapo-pohutukawa.webp" alt="Two kākāpō beneath a flowering pōhutukawa on the New Zealand coast" />

<div class="cover-copy">

<div class="cover-hosts">Tokyo Python × Python NZ</div>

<h1>Code Golf <span>Beta Testers</span></h1>

<p class="cover-tagline italic">Be as inquisitive as a kākāpō.</p>

<p class="cover-date">9 December 2026 · Python NZ</p>

</div>

---
layout: default
class: with-pohutukawa
---

# A little background

- Inspired bythe Christchurch meetup, I built a code golf app for Tokyo Python.
- Tonight is an opportunity to test with the Python NZ online community.
- Thanks to everyone for helping me test it!

<div class="mt-12 text-2xl text-gold">Let's find the bugs 🐞</div>

---
layout: default
---

# What is Code Golf? ⛳

Solve programming challenges in as few bytes of Python as possible.

Just like golf, **the lowest score wins!**

- There are nine questions to answer.
- Unanswered questions score 1,000 bytes.
- Correctly answered questions are capped at 999 bytes.
- Multiple attempts at each question are permitted.

---
layout: default
---

# Code Golf Example

Write a function `f` that returns the sum of the integers from 1 to n.

### <span class="text-leaf">Solution 1</span>

```python
def f(n):
    total = 0
    for i in range(1, n + 1):
        total += i
    return total
```

- 89 bytes.


<v-click>

<br />

### <span class="text-leaf">Solution 2</span>

```python
def f(n):return sum(range(1,n+1))
```

- 33 bytes.
- The shortest solution I know of is 19 bytes.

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
  <div class="border border-gold rounded p-3 text-center">Waitress + Flask</div>
  <div class="grid grid-cols-2 gap-2 text-center text-gray-400"><span>↓</span><span>↓</span></div>
  <div class="grid grid-cols-2 gap-2">
    <div class="border border-gray-500 rounded p-2 text-center">SQLite</div>
    <div class="border border-leaf rounded p-2 text-center">Docker</div>
  </div>
</div>
<div>

### A small Python web application

- Python 3.13, Flask and Jinja templates
- SQLite for accounts, submissions and scores
- JSON for challenge definitions
- TOML for community branding
- uv for dependency management

<div class="mt-6 text-leaf">Submitted Python code in an isolated Docker container.</div>

</div>
</div>

---
layout: default
---

# From submission to score

<div class="grid grid-cols-4 gap-3 mt-6 text-center">
  <div class="border border-gold rounded p-3">1. Submit<br/><code>f(...)</code></div>
  <div class="border border-gray-500 rounded p-3">2. Count<br/>UTF-8 bytes</div>
  <div class="border border-leaf rounded p-3">3. Judge<br/>Test cases</div>
  <div class="border border-gold rounded p-3">4. Update<br/>Best score</div>
</div>

<div class="grid grid-cols-2 gap-8 mt-8">
<div>

### The judge

- Public example and hidden tests
- Fresh Docker container for each submission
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

<div class="mt-4 text-gold">Only the shortest accepted solution counts towards your score.</div>

---
layout: default
---

# How to play

- Enter the competition pass phrase.
- Register as a new user (passwords are salted and hashed.)
- Choose a question.
- Write a function that meets the requirements.
- Submit your solution.
- Try to make it shorter.
- Repeat until all questions are answered.

---
layout: default
---

# Please test my app.

Your mission is to put this app through its paces.

- Try unusual inputs and edge cases.
- Tell me what's confusing.
- Report bugs, ideally with steps to reproduce them.
- Suggest missing features.

**This session will not be recorded.**

<div class="mt-8 text-gold text-2xl">And have fun!</div>

---
layout: center
class: text-center christmas-kickoff
---

# Let the games begin!

<div class="text-3xl text-gold mt-6">https://codegolf.online</div>

<div class="text-2xl mt-6">Pass phrase: <span class="text-gold"></span></div>

---
layout: default
class: with-pohutukawa christmas-closing
---

# What did you think?

- What worked well?
- What didn't work?
- Was the application intuitive?
- What would make it better?
- Email me at `ben.allen@thundermail.com`.

<div class="mt-10 text-3xl text-gold">🎄 Meri Kirihimete!</div>
