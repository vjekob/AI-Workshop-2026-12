# Exercise 6: Create a Sub-Agent

**Time:** ~15 minutes

## The point of this exercise

Answering "how does our codebase do X?" means reading many files. If the main agent does that itself, all those files end up in its **context**, and the context fills up with details that are only relevant to the research. A crowded context makes the agent slower, more expensive and less accurate.

A **sub-agent** solves this. It runs in its **own, separate context**. It can read as many files as it needs and get as polluted as it likes. When it finishes, it hands back **only the relevant information**: which files and which functions matter. The main agent is relieved of knowing the details, and its context stays clean for the actual work.

You will build a **codebase researcher** sub-agent, and then measure the difference it makes.

## What you need

- The same group and project as before.
- The project in a Git repository with a clean working tree.
- Claude Code installed and signed in.

---

## Step 1: Create a branch (1 min)

```text
git switch -c exercise-6
```

## Step 2: Create the sub-agent (4 min)

1. Start Claude Code with `claude`.
2. Press **Shift+Tab** until it shows **auto-accept edits on**. Do **not** use plan mode in this exercise.
3. Type this prompt:

   ```text
   Create a sub-agent called codebase-researcher in this project. Its description must say that it is to be used every single time we need to find out how something is done in the codebase, or where something is implemented.

   Its task is to answer that question by researching the code. It identifies the files that are involved in performing the task, and the functions within those files. It only reads: it must never create, edit or delete anything, so give it only the tools for searching and reading files.

   It reports back briefly: a short answer to the question in a few sentences, then a list of the involved files with their paths, the relevant functions in each file with a one-line description of what each does, and how they call or depend on each other. It never pastes large blocks of code or whole files into its report.
   ```

4. **Observe:** Claude creates the sub-agent. Type `/agents` and press **Enter** to see it in the list. Open its file and read it. Does it say when to use it, what it returns, and that it is read-only?
5. Restart Claude: type `/exit`, then run `claude` again, and switch to **auto-accept edits on** again.

## Step 3: Use it (3 min)

Type this prompt:

```text
How does this project handle errors?
```

**Observe:**

- Claude **starts the `codebase-researcher` sub-agent**. You will see a line showing the agent running, and it may read many files.
- When it finishes, the main agent answers using the sub-agent's **short report**: files, functions, how they connect.
- Did you ever see the contents of all those files in the main conversation? No. That is the point.

Now check how much of the main agent's context this used. Type:

```text
/context
```

**Write down** the amount of context in use.

## Step 4: Compare without it (4 min)

1. Clear the conversation: type `/clear` and press **Enter**.
2. Type this prompt:

   ```text
   How does this project handle errors? Do not use any sub-agent.
   ```

3. **Observe:** Claude now reads the files itself, and everything it reads stays in the main conversation.
4. Type `/context` again and **compare** with the number from Step 3.

## Step 5: Save it (1 min)

```text
git add .claude/agents
git commit -m "Add codebase-researcher sub-agent"
```

## Be ready to discuss in class

- How did the context usage compare, with and without the sub-agent?
- Was the sub-agent's report enough to answer the question? What was missing?
- Why does it matter that the sub-agent can only read?
- What other jobs in your project produce lots of reading but a small answer?
