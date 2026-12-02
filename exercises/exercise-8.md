# Exercise 8: Build a Verification Loop

**Time:** 45–60 minutes

## The point of this exercise

Until now, the agent wrote code and **you** checked it. In this exercise you build a system where the agent **proves its own work** before it comes back to you.

An **agentic feedback loop** works like this:

1. The agent **writes** the code and the tests.
2. The code is **built**.
3. Independent **verifiers** check the result and report what is wrong.
4. The agent **fixes** what the verifiers found, and the verifiers check again.
5. This repeats until every verifier passes, and only then does the agent report back.

This is where you apply your understanding of software engineering, your understanding of what matters, and the knowledge you gained in the earlier exercises. **The instructions here are deliberately light.** What matters in *your* project, and how you judge that a change is correct, is for your group to discuss and decide. There is no single right answer. The point is to make those decisions deliberately and see how they hold up when the loop runs.

## What you need

- The same group and project as before.
- The project in a Git repository with a clean working tree.
- The **same requirement** you used in Exercises 1 and 2. Doing it a third time lets you compare all three results.
- Claude Code installed and signed in, and your `CLAUDE.md` from Exercise 3 (if it is not on your current branch, bring it over).

You will keep the work from this exercise: it lives in `.claude/`.

---

## Step 1: Create a branch (1 min)

```text
git switch -c exercise-8
```

## Step 2: Discuss and decide (10 min)

**Do not touch Claude yet.** Discuss in your group, and write your decisions down.

First, discuss the ground rules:

- What does **"correct"** mean for a change in *this* project? Who decides?
- How can you **tell** that a change is correct, short of reading every line yourself?
- What has gone **wrong** in this project before, with human or agent code? What would a careful reviewer always check?
- What is **automatic** in your project today (build, tests, linters), and what is only checked by people?

Then decide on your **verifiers**: independent checks, each answering one question about a change. Pick **three to five**. For each one, write down:

| What to decide | Example of the kind of answer (not a suggestion) |
|---|---|
| The **question** it answers | "Is there any debug output left in the code?" |
| What it **looks at** | The changed files |
| What counts as **pass** and **fail** | Pass if none found; fail with file and line for each |
| Does it only **read**, or does it also **run** something? | Read-only |

A few things to keep in mind:

- Each verifier answers **one** question. Several small, sharp verifiers beat one vague one.
- A verifier should **judge**, not fix. Fixing is not its job.
- Think about which verifiers are **independent** of each other, so they could run at the same time.
- Some questions can only be answered by running something (a build, a test run). Others only by reading and thinking. Decide which are which.

Also decide:

- **When to stop:** how many rounds of fixing are acceptable before the agent must stop and ask you?

## Step 3: Create the verifiers (15 min)

**Every verifier is a sub-agent.** Create them in Claude Code, as you did in Exercise 6.

1. Start Claude Code with `claude`.
2. Press **Shift+Tab** until it shows **auto-accept edits on**. Do **not** use plan mode in this step.
3. Create your verifiers, one per prompt (or all at once if you are confident). For each one, describe in prose:
   - Its **name**.
   - Its **description**: when it is to be used (it will be started by a coordinator, so say it is used to verify a change).
   - What it **checks**, and what it **looks at**.
   - What counts as **pass** and what counts as **fail**.
   - Which **tools** it gets. If it only reads, give it only reading and searching tools. If it must build or run tests, it also needs a way to run commands.
   - How it **reports**. This part is critical. Require that **the very first line of its report is `PASS` or `FAIL`**, followed, if it failed, by a list of concrete findings, each with the file and the line and what exactly is wrong. The coordinator has to be able to act on the report without guessing.

   To show the shape of such a prompt, here is one for a verifier **you probably will not need**:

   ```text
   Create a sub-agent called debug-output-verifier in this project. It is used to verify a change before it is accepted. It checks that the files changed in the current branch do not contain leftover debug output, such as print or console statements added for debugging. It only reads: give it only the tools for reading and searching files, and use git to find the changed files. It reports PASS or FAIL on the very first line. On FAIL, it lists every finding with the file, the line, and the offending statement. It never edits anything.
   ```

   Write yours in your own words, based on your Step 2 decisions.

4. **Observe** each one being created. Open the files in `.claude/agents` and read them. Does each one say what you decided?
5. **Try each verifier once on its own**, before you build the loop: ask Claude to run it on some code in your project. Does it give a useful PASS or FAIL? Fix any verifier that is vague or wrong now. A bad verifier will make the whole loop bad.

## Step 4: Create the coordinating skill (10 min)

Now create **one skill** that runs the whole loop. It is used when a change is implemented, and it spawns the verifiers when necessary and coordinates their work.

Create it with a prompt, in prose, as in Exercise 5. Describe:

- Its **name** and its **description**: when it is to be used (whenever a feature or change is implemented).
- The **flow**, which keeps three concerns **separate**:
  - **Write:** produce the code and the tests.
  - **Build:** build the project and confirm it builds. (If it doesn't, fix that before verifying anything.)
  - **Verify:** run your verifiers.
- **Which verifiers** it must run, by name, and which of them can run **in parallel**.
- What to do with the results: if any verifier fails, **the main agent fixes the findings** (verifiers never fix), then **builds again and runs the verifiers again**.
- **When to stop:** the number of rounds you decided on in Step 2, and what to do then (stop and report what is still failing).
- What the **final report** to the user contains: what was done, which verifiers ran, how many rounds it took, and the result of the last round.

Then:

1. **Observe:** Claude creates the skill. Open `.claude/skills` and read it. Does it describe the flow you decided?
2. Restart Claude: type `/exit`, then run `claude` again. You can check your sub-agents with `/agents`.

## Step 5: Run it on a real change (15 min)

1. Press **Shift+Tab** until it shows **plan mode on**.
2. Type:

   ```text
   I want you to plan the implementation for this:
   ```

   Paste the **same requirement** as in Exercises 1 and 2, and press **Enter**.
3. Judge the plan as you learned in Exercise 2. Approve it with **Yes, and auto-accept edits** when your group is satisfied.
4. **Observe** the loop work:
   - Does Claude use the **skill** on its own?
   - Does it write, then build, then verify, in that order?
   - Do the verifiers **run in parallel**?
   - What did the verifiers find the first time? What did Claude fix?
   - How many **rounds** did it take? Did it stop when it should?

   If Claude does not use the skill, that is a finding: your skill's description does not say clearly enough when to use it. Fix the description, restart Claude, and try again.

## Step 6: Judge the loop (5 min)

Look at the result as a group, using your normal tools (`git diff`, your IDE).

- Does the code work? Would you merge it?
- Compare with Exercises 1 and 2: is this better? What exactly is better?
- Did the verifiers catch real problems? Did they report anything that was wrong (a **false alarm**)? Did they **miss** something you can see yourselves?
- Which verifier was the most valuable? Which was useless?
- What would you change in the loop?

If time allows, change **one** thing (sharpen a verifier, add one you missed) and run the loop again.

## Step 7: Save it (1 min)

```text
git add .claude
git commit -m "Add verification loop"
```

(The code the loop produced is not part of this commit. Discard it with `git restore .` and `git clean -fd` if you do not want to keep it.)

## Be ready to discuss in class

- Which verifiers did you choose, and why those?
- How did you decide what "correct" means for your project?
- What did the loop catch that you would have missed?
- What did it miss? Is there a way to verify that?
- How much did you trust the result? How much more than in Exercise 1?
- What would it take to use this loop on your real work?
