# Exercise 5: Create a Skill

**Time:** ~10 minutes

## The point of this exercise

A **rule** is always there. A **skill** is knowledge that Claude **pulls in by itself, only when the task needs it**. Claude reads the skill's short `description`, and when the task matches, it loads the full instructions.

You will create a skill that explains **how your team writes tests**. Then you will ask Claude to build a function, and to write tests for it, without mentioning the skill. Then you will check whether the tests follow the skill.

## What you need

- The same group and project as before.
- The project in a Git repository with a clean working tree.
- Claude Code installed and signed in.

---

## Step 1: Create a branch (1 min)

```text
git switch -c exercise-5
```

## Step 2: Create the skill (3 min)

1. Start Claude Code with `claude`.
2. Press **Shift+Tab** until it shows **auto-accept edits on**. Do **not** use plan mode in this exercise.
3. Type this prompt:

   ```text
   Create a skill called writing-tests in this project. Its description must say that it is to be used whenever automated tests are written, added or changed. The skill explains how our team writes tests.

   Naming: every test is named after the feature under test, followed by two underscores, followed by the expected outcome. Adapt the casing to the language's conventions, but always keep the two underscores. For example: CalculateTotal__AddsTaxToLineAmount, ParseOrder__ThrowsWhenQuantityIsNegative, ApplyDiscount__ReturnsZeroForEmptyBasket.

   Structure: every test follows Given-When-Then. Given sets up all the data the test needs, When performs the single action under test, and Then checks the result. Each of the three parts is marked with a comment.

   Rules: each test checks one behavior and has exactly one When. Assertions appear only in Then. Tests contain no if statements or loops. Tests are independent of each other. Every function gets at least one normal case, one edge case and one failure case.
   ```

4. **Observe:** Claude writes the skill. Open `.claude/skills/writing-tests/SKILL.md` and read it. Does it cover the naming, the structure and the rules you described? Does the `description` at the top say when the skill should be used?
5. Restart Claude: type `/exit`, then run `claude` again, and switch to **auto-accept edits on** again.

## Step 3: Build a function (2 min)

Type this prompt. If your project has no `src` folder, replace `src` with the folder where your source code lives:

```text
Create a function in the src folder that formats a date. It takes a date and a style, either "short" or "long". Short looks like 31/01/2025. Long looks like 31 January 2025.
```

**Observe:** Claude creates the function. This prompt is not about tests, so the skill is not expected to be used here.

## Step 4: Write the tests (2 min)

Type this prompt:

```text
Write tests for the date formatting function.
```

**Observe:** Claude should show that it is using the `writing-tests` skill (look for a skill line in the output), even though you never mentioned it. If it asks permission to run the tests, approve.

## Step 5: Check the tests against the skill (2 min)

Open the test file with your group and check each point:

- Are the tests named `feature__expected outcome`?
- Does every test have the `Given`, `When` and `Then` comments?
- Is there exactly one `When` per test, and one behavior per test?
- Are all assertions in the `Then` part, and is there no `if` or loop?
- Is the test data written out in each `Given`?
- Is there at least one normal, one edge and one failure case?

## Step 6: Save it (1 min)

```text
git add .claude/skills/writing-tests/SKILL.md
git commit -m "Add writing-tests skill"
```

## Be ready to discuss in class

- Did Claude use the skill without being asked? How could you tell?
- Which rules did it follow, and which did it break?
- Why does the `description` matter so much?
- What other know-how in your project would make a good skill?
