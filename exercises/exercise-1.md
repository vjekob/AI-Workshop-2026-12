# Exercise 1: Just Implement It

**Time:** ~10 minutes

## The point of this exercise

You are going to **vibe code** a real requirement: paste it into Claude Code, tell it "Implement this", let it run without interruptions, and then judge whether the result is any good.

This workshop is not about writing code. It is about building the scaffolding around an agent so that it produces good code. We don't care which language you use; we care about the agentic concepts. This first exercise is your baseline. In Exercise 2 you will implement the **exact same requirement** again, differently, and compare.

## Work in groups, on a real project

**You work in groups. You pick a real customer project, and everything you do, you do inside that project. Pick a project that you are familiar with, one that you know well, and pick the language in which you are most comfortable. Make sure the project satisfies those criteria.**

The language doesn't matter (AL, TypeScript, C#, or anything else). Use the same project, and the same requirement, for the next exercise too.

## What you need

- Your group's real project, on your computer, **in a Git repository with no uncommitted changes**. (Git is how you will undo everything at the end.)
- Any command-line interface.
- Claude Code installed and signed in.
- A **requirement** for that project: something fresh, such as a customer request you just received, or a Jira task that explains what needs to be done. Small and concrete is better than big and vague. Have its full text ready to copy, and **keep it: you will use it again in Exercise 2.**

---

## Step 1: Open the project and protect it

1. Open a command line **inside your project's folder**.
2. Check that your working tree is clean:

   ```text
   git status
   ```

   **Observe:** it says there is nothing to commit. If not, commit or stash your changes first.
3. Create a throwaway branch:

   ```text
   git switch -c exercise-1
   ```

4. **Observe:** `git status` now shows you are on `exercise-1`.

## Step 2: Start Claude Code

1. Type:

   ```text
   claude
   ```

2. Press **Enter**.
3. **Observe:** the Claude Code interface opens with an input box at the bottom.
4. If it asks whether you trust this folder, choose **Yes**. It is your own project.

## Step 3: Switch to auto mode

In auto mode Claude makes edits without asking you for permission each time.

1. Press **Shift+Tab** to cycle through the modes (you may need to press it a few times). Watch the line under the input box.
2. Stop when it shows **auto-accept edits on** (in some versions it says **auto mode**).
3. **Observe:** the indicator under the input box shows the mode you chose.

## Step 4: Paste the requirement and implement it

1. Type this line, then press **Shift+Enter** for a new line (or just continue on the next line):

   ```text
   Implement this:
   ```

2. Paste the requirement exactly as you received it (customer email, Jira task, whatever it is). **Do not rewrite or improve it.**
3. Press **Enter**.
4. **Observe:** Claude starts reading your project and making changes. Let it work. If it asks permission to run a command (for example a build), approve it. **Do not read the code while it works, and do not steer it.**
5. Wait until Claude says it has finished.

## Step 5: Judge the result

Look at what Claude produced, as a group. Use your normal tools (`git diff`, your editor, your VS Code or other IDE that you use in your daily work).

Discuss and make notes on:

- **Does the code work?** Build it, run it, or run the tests, however you normally check.
- Does it do what the requirement asked, **and nothing else**?
- Did it follow your project's **conventions and structure**?
- Did it write or update **tests**? Should it have?
- Did it understand the requirement fully? Did it **guess** about anything? How can you tell?
- How **confident** are you in the result, and what is that confidence based on?
- Would you **merge** this? Would you hand it to a colleague?

**Keep your notes.** In Exercise 2 you will compare them with a second attempt.

Be ready to share your group's answers in class.

## Step 6: Undo everything

You are going to throw all of this away so Exercise 2 starts from a clean project.

1. Exit Claude Code: press **Ctrl+C** twice (or type `/exit` and press **Enter**).
2. Discard every change, including new files Claude created:

   ```text
   git reset --hard
   git clean -fd
   ```

3. Go back to the branch you started from, and delete the throwaway branch:

   ```text
   git switch -
   git branch -D exercise-1
   ```

4. Check that everything is clean:

   ```text
   git status
   ```

5. **Observe:** it reports a clean working tree on your original branch, with nothing to commit.
