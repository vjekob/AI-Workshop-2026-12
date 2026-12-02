# Exercise 3: Teach the Agent Your Project with CLAUDE.md

**Time:** ~20 minutes

## The point of this exercise

Every time you start Claude Code, it knows nothing about your project's rules. It guesses. A **CLAUDE.md** file fixes that: it is a Markdown file in your project that Claude reads at the start of every session. The principles and rules that every agent working on your project must follow belong in there.

Your group will write a CLAUDE.md, then check whether the agent's plan changes.

## What you need

- The same group, project and requirement as in Exercises 1 and 2.
- The project in a Git repository with a clean working tree.
- The **plan Claude produced in Exercise 2** (your notes). It is your baseline.
- Claude Code installed and signed in.

---

## Step 1: Create a branch (1 min)

In a command line inside your project folder:

```text
git switch -c exercise-3
```

**Observe:** `git status` shows you are on `exercise-3`. You will keep this work.

## Step 2: Decide the rules as a group (4 min)

Before touching Claude, agree on what every agent must know. Pick the **3 to 6 things** that matter most. Think about:

- How to **build, run and test** the project.
- **Conventions** you always follow, and patterns you never use.
- **Hard rules** ("always" and "never"), for example "always add a test for new business logic".
- **Definition of done:** when is a change really finished?

Keep each rule **short and specific**. "Write good code" is useless. A rule is good if you could check whether it was followed.

## Step 3: Create the file (6 min)

1. Start Claude Code:

   ```text
   claude
   ```

2. Type `/init` and press **Enter**.
3. **Observe:** Claude explores the project and writes a `CLAUDE.md` in the project root. Approve when it asks.
4. Read the file as a group. Delete anything wrong or obvious.
5. Now add your rules from Step 2. Type:

   ```text
   Add these rules to CLAUDE.md: <your rules>
   ```

   (Or open `CLAUDE.md` in your IDE and type them in yourself. Either is fine.)

## Step 4: Test whether it works (8 min)

1. **Restart Claude** so it loads the file: type `/exit`, then run `claude` again.
2. Press **Shift+Tab** until it shows **plan mode on**.
3. Type:

   ```text
   I want you to plan the implementation for this:
   ```

   Paste the **same requirement** as in Exercises 1 and 2, and press **Enter**.
4. Read the plan. Do not approve it.
5. **Compare it with your plan from Exercise 2** and discuss:
   - Is it different? How?
   - Does it reflect your rules?
   - Is it better?
   - Did Claude **ignore** any rule? Why do you think so?

If a rule was ignored, fix its wording in CLAUDE.md, restart Claude and try again.

## Step 5: Save it (1 min)

```text
git add CLAUDE.md
git commit -m "Add CLAUDE.md"
```

## Be ready to discuss in class

- Which rules did you choose, and why?
- What changed in the plan?
- Which rules did Claude ignore, and why?
