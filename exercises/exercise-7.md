# Exercise 7: Connect an MCP Server (Microsoft Learn)

**Time:** ~12 minutes

## The point of this exercise

Claude knows what it learned in training. That knowledge has a cutoff, and it can be wrong or out of date. An **MCP server** gives Claude extra tools that connect it to something outside: a live documentation site, your ticket system, a database.

You will connect the **Microsoft Learn MCP server**. It lets Claude search and read the official Microsoft documentation (Azure, .NET, Dynamics 365, Business Central and more). It is a remote server: there is nothing to install and no account is needed.

You will ask the same question twice, once without the server and once with it, and compare.

## What you need

- The same group and project as before.
- Claude Code installed and signed in.
- Internet access that can reach `learn.microsoft.com`.

Nothing in your project changes in this exercise, so you don't need a branch.

---

## Step 1: Ask without the server (3 min)

1. Open a command line **inside your project's folder** and start Claude Code:

   ```text
   claude
   ```

2. Type this prompt:

   ```text
   What is the recommended way to authenticate to Azure Blob Storage from application code? Include links to the documentation.
   ```

3. **Observe and write down:**
   - Where did the answer come from? Did Claude search anything?
   - Are the links real? Open one or two in your browser.
   - How sure does Claude sound?

4. Leave Claude: type `/exit` and press **Enter**.

## Step 2: Add the server (2 min)

In the command line (not inside Claude), run:

```text
claude mcp add --transport http microsoft-learn https://learn.microsoft.com/api/mcp
```

Then check it:

```text
claude mcp list
```

**Observe:** `microsoft-learn` appears in the list. It may show as connected right away, or only after Claude starts.

## Step 3: Check it inside Claude (1 min)

1. Start Claude Code again:

   ```text
   claude
   ```

2. Type `/mcp` and press **Enter**.
3. **Observe:** `microsoft-learn` is listed and connected. Select it to see the **tools** it provides, for example one that searches the documentation and one that fetches a page. Press **Esc** to go back.

## Step 4: Ask the same question with the server (3 min)

1. Type exactly the same prompt as in Step 1:

   ```text
   What is the recommended way to authenticate to Azure Blob Storage from application code? Include links to the documentation.
   ```

2. **Observe:**
   - Claude **calls a tool** from the `microsoft-learn` server. You will see the tool name in the output.
   - The first time, Claude **asks for permission** to use it. Choose **Yes**.
   - The answer is based on what it found in the documentation.
3. **Compare with Step 1:**
   - Is the answer different? More specific? More current?
   - Did it cite documentation pages? Open one or two links.
   - Do you trust this answer more? Why?

## Step 5: Ask your own question (2 min)

Think of a Microsoft technology that your project really uses. Ask a question about it, for example:

```text
What does the Microsoft documentation say about <your topic>? Summarize it in five bullet points with links.
```

Replace `<your topic>` with your own topic before you press **Enter**.

**Observe:** Did Claude find the right pages? Was anything missing or wrong?

## Be ready to discuss in class

- What changed between the answer without the server and the answer with it?
- What did Claude do differently, and how could you tell?
- What would you not want an MCP server to be able to do?
- Which other systems in your project would you like to connect Claude to?
