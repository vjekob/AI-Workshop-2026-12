# Exercise 2: Plan Mode

**Time:** ~30–40 minutes

## The point of this exercise

We are now doing **plan**. You will implement the **same requirement, in the same project**, as in Exercise 1. The only difference: this time Claude must **think and show its plan before it touches any code**, and you will judge that plan before approving it.

Then you compare the result with Exercise 1.

## What you need

- The same group, the same project, and the **same requirement** (full text) as in Exercise 1.
- The project in a Git repository with a clean working tree. (If you finished Step 6 of Exercise 1, it is.)
- Any command-line interface.
- Claude Code installed and signed in.

---

## Step 1: Open the project and protect it

1. Open a command line **inside your project's folder**.
2. Check that your working tree is clean:

   ```text
   git status
   ```

   **Observe:** it says there is nothing to commit.
3. Create a throwaway branch:

   ```text
   git switch -c exercise-2
   ```

4. **Observe:** `git status` now shows you are on `exercise-2`.

## Step 2: Start Claude Code

1. Type:

   ```text
   claude
   ```

2. Press **Enter**.
3. **Observe:** the Claude Code interface opens with an input box at the bottom.
4. If it asks whether you trust this folder, choose **Yes**.

## Step 3: Switch to plan mode

In plan mode Claude can read your code and ask questions, but it **cannot change anything** until you approve.

1. Press **Shift+Tab** to cycle through the modes (you may need to press it a few times). Watch the line under the input box.
2. Stop when it shows **plan mode on** (something like `⏸ plan mode on`).
3. **Observe:** the indicator under the input box now says plan mode.

> **Alternative:** if Shift+Tab doesn't work in your terminal, type `/plan` and press **Enter**.

## Step 4: Paste the requirement

1. Type this line, then continue on the next line:

   ```text
   I want you to plan the implementation for this:
   ```

2. Paste the **same requirement** you used in Exercise 1, exactly as you received it. **Do not rewrite or improve it.**
3. Press **Enter**.
4. **Observe:** Claude starts reading files in your project. It may search, open files, and **ask you clarifying questions**. If it asks, answer them as your group would answer the customer.
5. Wait until Claude presents a **plan**. It will appear as a structured document: summary, steps, files to change, and so on.

## Step 5: Read the plan and judge it

**Do not approve yet.** Read the entire plan with your group. Scroll if needed.

Discuss these questions and note your answers:

- Does the plan **correctly identify the feature** being requested?
- Does it **understand everything** in the requirement? Is anything missing or misread?
- Does it find the **right places** in your project to change? Do you know of places it missed?
- Does the plan **intend to write tests**?
  - If yes: did it identify the **correct tests** (right kind, right place, right things covered)?
  - If no: do you think tests are **needed** for this change? Why?
- Is anything in the plan something you would **not want** done (too big, too risky, unrelated cleanup)?
- Would you be comfortable giving this plan to a colleague to implement?

You are only judging the plan. Don't ask Claude to change anything yet.

## Step 6: Approve, or push back

When Claude finishes the plan, Claude Code asks you what to do. The wording varies a little between versions, but you will see options like these:

| Option | What it does |
|---|---|
| **Yes, and auto-accept edits** | Approves the plan and lets Claude edit files without asking each time. **This is the one you want.** |
| **Yes, and manually approve edits** | Approves the plan, but Claude asks permission for every edit. |
| **No, keep planning** | Rejects the plan and stays in plan mode. You type what to change. |

(Some versions also offer "clear context" variants of the Yes options. These start the implementation in a fresh conversation containing only the plan. For this exercise you can choose either.)

**If your group is not happy with the plan:**

1. Choose **No, keep planning**.
2. Type what is wrong in plain words, for example: "You missed X", "This also needs tests", "Don't touch Y".
3. Press **Enter** and wait for the revised plan.
4. Go back to Step 5 and judge it again.
5. **Repeat until the group is satisfied.** Two or three rounds is normal.

**If your group is happy with the plan:**

1. Choose **Yes, and auto-accept edits**. You are on a separate branch, so there is no risk, and you don't need to approve every edit.
2. **Observe:** Claude leaves plan mode and starts implementing the plan. You can watch the edits scroll by.

Wait until Claude says it has finished. If it asks permission to run a command (for example a build or the tests), approve it.

## Step 7: Review the result

Look at what Claude produced, as a group. Use your normal tools (`git diff`, your editor, your VS Code or other IDE that you use in your daily work).

Discuss and note your answers:

- **Does the code work?** Build it, run it, or run the tests, however you normally check.
- Does it do what the requirement asked, **and nothing else**?
- Did it follow your project's **conventions and structure**?
- Did it do what the **plan** said? Did anything in the plan not get done, or anything extra get done?
- Compare with your notes from Exercise 1: is this result **better**? Do you **feel** it is? What exactly is different, and what caused the difference?

Be ready to share your group's answers in class.
