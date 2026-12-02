# Exercise 4: Create a Rule

**Time:** ~12 minutes

## The point of this exercise

CLAUDE.md applies to everything. Sometimes you want a rule that applies **only to certain files**, for example only to your source code. Claude Code supports this with **rule files**: small Markdown files in `.claude/rules/`. A rule file has a short header (front matter) with a `paths` setting that says which files it targets, using a glob pattern.

You will create one simple rule and test it.

## What you need

- The same group and project as before.
- The project in a Git repository with a clean working tree.
- Claude Code installed and signed in.

---

## Step 1: Create a branch (1 min)

```text
git switch -c exercise-4
```

## Step 2: Create the rule (3 min)

The `paths` setting uses a glob that matches your source files. Pick the one for your language:

| Project | Glob |
|---|---|
| TypeScript | `**/*.ts` |
| Business Central (AL) | `**/*.al` |
| C# | `**/*.cs` |
| Something else | the extension your source files use, like `**/*.py` |

The rule we create says: **every source file must start with a short comment header** explaining what the file does and why it exists.

1. Start Claude Code with `claude`.
2. Press **Shift+Tab** until it shows **auto-accept edits on**. Do **not** use plan mode in this exercise.
3. Type this prompt, replacing `**/*.ts` with your glob:

   ```text
   Create the file .claude/rules/file-header.md with exactly this content:

   ---
   paths:
     - "**/*.ts"
   ---

   Every source file must begin with a comment header, written in the language's comment syntax. The header is one sentence explaining what the file does and why it exists.

   - When you create a file, write the header at the very beginning of the file.
   - When you touch a file that has no header, add one.
   - After every edit, check whether the header is still accurate, and update it if the file's purpose changed.
   ```

4. **Observe:** Claude creates the file. Open it and check that `paths` has your glob.
5. Restart Claude so it loads the rule: type `/exit`, then run `claude` again, and switch to **auto-accept edits on** again.

## Step 3: Test it on an existing file (2 min)

1. Pick any existing source file in your project that does **not** have a header.
2. Type this prompt, replacing `<path to the file>` with the file's path:

   ```text
   In <path to the file>, add a new function that rounds a number to 2 decimals.
   ```

3. **Observe:** open the file. Did Claude also add a header? Is it one sentence? Does it say *what* and *why*?

## Step 4: Test it on a new file (2 min)

1. Type this prompt. If your project has no `src` folder, replace `src` with the folder where your source code lives:

   ```text
   Create a new file in the main source folder in this project with a function that rounds a number to 2 decimals.
   ```

2. **Observe:** open the new file. Is the header at the very beginning? Does it explain what the function is for and why the file exists?

## Step 5: Test a file the rule should NOT apply to (2 min)

1. Type this prompt:

   ```text
   Create a PowerShell script called Find-Duplicates.ps1 that finds duplicate files in a folder.
   ```

2. **Observe:** open the script. It should **not** have the header, because the rule targets only your source files (the glob you chose) and a `.ps1` file doesn't match it.
3. If it did get a header, discuss why. (Hint: look at the glob in `paths`, and at whether Claude simply decided to follow the rule anyway.)

> If your project's language *is* PowerShell, use this prompt instead:
>
> ```text
> Create a Python script called find_duplicates.py that finds duplicate files in a folder.
> ```

## Step 6: Save it (1 min)

```text
git add .claude/rules/file-header.md
git commit -m "Add file header rule"
```

## Be ready to discuss in class

- Did Claude follow the rule on your existing file and your new file, without being reminded?
- Did it correctly leave the PowerShell script alone? What does that tell you about targeting rules at specific files?
- Was the header actually useful, or just noise?
- Why would you target a rule at specific files instead of putting everything in CLAUDE.md?
- What other rules would you create for your project?
