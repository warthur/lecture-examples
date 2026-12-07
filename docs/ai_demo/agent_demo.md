[EECS 183 Lectures](../)

# Agent Demo – Codex in the ChatGPT App

## 🎯 Goal

Use an AI agent that works directly on files on your computer. You will:

- Give Codex a folder to work in
- Have it fix a bug
- Have it write a new program
- Have it change that program

👉 Finish the [Mac Setup](mac_setup.html) or [Windows Setup](windows_setup.html) first.

---

## ⚙️ Step 1: Download and Unzip the Demo Files

1. Download the demo files: [demo-files.zip](demo-files.zip)
2. Unzip it inside your **Downloads** folder
   - **Mac:** double-click the zip file
   - **Windows:** right-click the zip file > **Extract All** > **Extract**
3. Check that you now have a folder named `demo-files`

---

## ⚙️ Step 2: Look at the Files

Open the `demo-files` folder in **Finder** (Mac) or **File Explorer** (Windows). You should see:

```
AGENTS.md
bug.cpp
numbers.txt
```

- `bug.cpp` is a short program with a bug
- `numbers.txt` is a list of numbers
- `AGENTS.md` controls how the AI behaves

👉 Open `AGENTS.md` and read it. It tells the agent to act as a C++ tutor for beginners: explain first, keep code simple, add comments.

---

## ⚙️ Step 3: Open the Folder in Codex

1. Open the **ChatGPT** desktop app
2. Make sure **Codex** is selected in the dropdown at the top of the sidebar
3. Choose **Open folder** (you may need to click **New chat** or **Projects** first)
4. Select `Downloads` > `demo-files`
5. If asked whether you trust this folder, choose **Yes**
6. Check that **Ask for approval** is selected below the message box

### ✅ You are ready when

The folder name `demo-files` appears in the app and you can type in the message box.

---

## ⚙️ Step 4: Fix a Bug

Type this prompt and press **Enter**:

```
Fix the bug in bug.cpp
```

Watch what happens:

- Codex reads the file itself. You did not paste any code.
- It explains the bug before changing anything, because `AGENTS.md` told it to.
- It edits `bug.cpp` on your computer.

👉 If Codex asks for approval to do something, read the request, then approve it.

👉 Open `bug.cpp` from your `demo-files` folder. The file has changed.

---

## ⚙️ Step 5: Generate a Program

```
Create average.cpp, a C++ program that reads numbers.txt and prints the average
```

👉 Look in your `demo-files` folder. There is a new file, `average.cpp`.

---

## ⚙️ Step 6: Open the Program in Your IDE

**Mac:**

```
Open average.cpp in Xcode
```

**Windows:**

```
Open average.cpp in Visual Studio
```

Approve the request if Codex asks.

👉 If that does not work, open `average.cpp` yourself from the `demo-files` folder.

---

## ⚙️ Step 7: Modify the Program

```
Change average.cpp so it also prints the maximum number
```

👉 Look at the file in your IDE again. Codex changed the existing file instead of starting over.

---

## 🧠 What Just Happened

| A prompt | `AGENTS.md` |
| --- | --- |
| What you want **right now** | How the AI behaves **always** |
| "Fix the bug in bug.cpp" | "Explain your reasoning before giving code" |

You gave four short goals. Codex found the files, planned the steps, made the edits, and saved the results on your computer.

---

## ⚠️ Important

AI makes mistakes. Always:

- **Read** the output
- **Test** the code
- **Verify** the result (the average of 1 through 10 is 5.5, and the maximum is 10)
- **Understand** what the AI did

---

## 🛠 Common Issues

### Codex did not explain anything, it just changed the file

It may not be working in the `demo-files` folder, so it never saw `AGENTS.md`. Repeat Step 3.

### Codex says it cannot compile or run the program

That is fine. Your computer may not have a command-line compiler. Build and run the file in Xcode or Visual Studio instead.

### "You've reached your limit"

Free accounts have a small Codex allowance. Follow along with a neighbor for the remaining steps.

---

[Back to AI Demo Overview](./)
