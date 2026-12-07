[EECS 183 Lectures](../)

# Codex in the ChatGPT App – Mac Setup Guide (Classroom Version)

## 🎯 Goal

By the end of this guide you will have:

- A free ChatGPT account
- The ChatGPT desktop app installed
- Codex selected in the app and ready for the demo

No Terminal, Node.js, or paid plan is needed.

---

## 📋 Before You Start

- You need **macOS 14 (Sonoma) or later**. Apple Silicon and Intel Macs both work.
- To check: click the **Apple menu** > **About This Mac** and look at the macOS version.
- A **free** ChatGPT account is enough for this demo.

👉 If your Mac is on macOS 13 or earlier and cannot update, pair up with a neighbor for the demo.

---

## ⚙️ Step 1: Create a Free ChatGPT Account

1. Go to [chatgpt.com](https://chatgpt.com)
2. Click **Sign up**
3. Sign up with email, Google, Apple, or Microsoft
4. Complete any verification steps

👉 Already have an account? Skip to Step 2.

---

## ⚙️ Step 2: Download the ChatGPT Desktop App

1. Go to [chatgpt.com/download](https://chatgpt.com/download)
2. Download the **macOS** version
3. Open the downloaded `.dmg` file
4. Drag **ChatGPT** into your **Applications** folder

### ⚠️ Already have an older ChatGPT app?

The app that includes Codex was released in July 2026. If your app has no **Codex** option in Step 5, download the current version from the link above.

---

## ⚙️ Step 3: Open the App

1. Press **Command + Space**, type `ChatGPT`, and press **Enter**
2. If macOS asks whether you want to open an app downloaded from the internet, click **Open**

---

## ⚙️ Step 4: Sign In

1. Click **Log in**
2. Finish signing in using the account from Step 1 (a browser window may open)
3. Return to the app when it says you are signed in

### ✅ If the app shows you are signed in

Continue to Step 5.

### ❌ If Safari says "Safari can't open the page"

You may see this message after logging in:

```
Navigation failed because the request was for an HTTP URL with HTTPS-Only enabled
```

Your login worked. Safari is blocking the last step, which sends the result back to the app on your own computer. The address in Safari will start with `http://127.0.0.1` or `http://localhost`. This only happens if a Safari security setting is turned on.

👉 Try these in order. Stop as soon as one works.

**Fix 1: Add the page to your Reading List**

1. Leave the error page open
2. Move your pointer over the left end of Safari's address bar
3. Click the **+** in a circle (**Add page to Reading List**)
4. Go back to the ChatGPT app

![Safari's address bar with the Add page to Reading List button circled](safari_reading_list.png)

Do this right away. The login code in the address expires after a short time.

👉 No **+** button? Choose **Bookmarks** > **Add to Reading List** from the menu bar instead.

**Fix 2: Sign in with a different browser**

If you have Chrome or Firefox installed:

1. Go back to the ChatGPT app and click **Log in** again
2. When the login page opens in Safari, copy the address from the address bar
3. Paste it into Chrome or Firefox and finish signing in there

**Fix 3: Turn the Safari setting off for a minute**

1. In Safari, choose **Safari** > **Settings**
2. Click **Security** (on some versions it is under **Advanced**)
3. Uncheck **Warn before connecting to a website over HTTP**
4. Go back to the ChatGPT app and click **Log in** again
5. After you are signed in, turn the setting back on

---

## ⚙️ Step 5: Switch to Codex

1. Find the **ChatGPT** dropdown at the top of the sidebar
2. Select **Codex**

### ✅ If you see Codex

You are set. Continue to Step 6.

### ❌ If there is no Codex option

- Make sure you installed the current app (see Step 2)
- Quit the app completely (**Command + Q**) and reopen it
- If it is still missing, your account may not have access yet 👉 pair up with a neighbor

---

## ⚙️ Step 6: Set Permissions

1. Look just below the message box for the permissions control
2. Select **Ask for approval**

This means Codex must ask you before it does anything outside the folder you give it.

👉 Do **not** choose **Full access**.

---

## 🛠 Common Issues

### "ChatGPT can't be opened" or the app will not install

Your macOS version is probably older than 14. Check **Apple menu** > **About This Mac**.

### Login problems

Make sure you finished the login in the browser window, then return to the app.

If Safari shows "Safari can't open the page" or keeps sending you back to the login screen, see the fixes in Step 4.

### "You've reached your limit"

Free accounts have a small Codex allowance. Wait for it to reset, or follow along with a neighbor.

---

## ➡️ Next Step

[Continue to the Agent Demo](agent_demo.html)

[Back to AI Demo Overview](./)
