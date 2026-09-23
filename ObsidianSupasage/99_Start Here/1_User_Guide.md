# The Complete AI-Powered PARA User Guide

Welcome to your new **AI-Enhanced Personal Knowledge Management System**.

This isn't just a bunch of folders; it's a fully integrated workflow designed to help you capture ideas instantly, organise them effortlessly, and actually *use* the info you save.

This guide is for everyone—whether you're a coding wizard or someone who just wants their notes to work. We'll walk through every setting to make sure your system runs perfectly.

---

## 📚 Table of Contents
1. [[#The Philosophy|The Philosophy]]
2. [[#Phase 1: Installation (Start Here)|Phase 1: Installation (Start Here)]]
3. [[#Phase 2: Verifying Settings|Phase 2: Verifying Settings]]
4. [[#Phase 3: Setting Up the AI (GeminiScribe)|Phase 3: Setting Up the AI (GeminiScribe)]]
5. [[#Phase 4: Running the Setup Wizard|Phase 4: Running the Setup Wizard]]
6. [[#Phase 5: Synchronization (Optional)|Phase 5: Synchronization (Optional)]]
7. [[#Core Workflows (Daily Routine)|Core Workflows (Daily Routine)]]
8. [[#Advanced AI Command Center|Advanced AI Command Center]]
9. [[#Mastering the AI: Best Practices|Mastering the AI: Best Practices]]

---

## The Philosophy
**"Organise for Action."**

Most people organise their lives by **topic** (e.g., "Marketing", "Psychology", "Recipes"). The problem with this is that when you sit down to *do* a task, you have to search through five different topical folders to find the files you need.

This vault uses the **PARA** method (created by Tiago Forte), which organises information by **actionability**: *How actionable is this information right now?*

This structure is dynamic. Information flows between categories as your life changes.

### The 4 Pillars of PARA

#### 1. Projects (Most Actionable)
*   **Definition:** Short-term efforts active *now* with a specific **goal** and **deadline**.
*   **The Key Question:** "What am I actively working on this week or month?"
*   **Examples:** "Hire new assistant", "Complete Q3 Report", "Plan Paris Holiday".
*   **Why:** This is your workbench. 80% of your time should be spent here.

#### 2. Areas (Ongoing Responsibility)
*   **Definition:** Long-term responsibilities with **no deadline** but a standard to be maintained.
*   **The Key Question:** "What am I responsible for maintaining long-term?"
*   **Examples:** "Health", "Finances", "Car Maintenance", "Professional Development".
*   **Distinction:** You *finish* a Project; you *maintain* an Area. If you ignore a Project, it fails. If you ignore an Area, it degrades (e.g., health gets worse).

#### 3. Resources (Reference & Interest)
*   **Definition:** Topics of **ongoing interest** that may be useful in the future.
*   **The Key Question:** "What am I interested in learning about or referencing?"
*   **Examples:** "Graphic Design", "Coffee Brewing", "Coding Snippets".
*   **Distinction:** Unlike Areas, if you ignore a Resource (e.g., stop reading about coffee), there are no negative consequences. It is purely for reference.

#### 4. Archive (Inactive)
*   **Definition:** Completed projects, inactive areas, or resources you no longer care about.
*   **The Key Question:** "What have I finished?"
*   **Why:** This prevents digital hoarding. You never delete; you just move to Archive. It keeps your active folders (Projects) clean and fast.

### The Flow
Notes should flow between categories:
*   **Project $\to$ Archive:** When "Plan Paris Holiday" is done, move it to Archive.
*   **Area $\to$ Project:** If your "Car" (Area) breaks down, create a "Fix Transmission" (Project).
*   **Resource $\to$ Project:** If you want to use your "Web Design" notes (Resource) to build a site, that becomes a Project.

---

## Phase 1: Installation (Start Here)

You've downloaded the template, so the hard work is already done.

### Step 1: Unzip and Rename
1.  Find the **Zip file** you downloaded.
2.  **Extract/Unzip** the contents to where you want your notes to live (like your Documents folder).
3.  You'll see a folder named `AI_Template_Vault` (or similar).
4.  **Rename this folder** to whatever you want your "Second Brain" to be called.
    *   *Examples: "Paul's Vault", "My Brain", "Knowledge Base".*

### Step 2: Open in Obsidian
1.  Open the **Obsidian** app.
2.  On the start screen, look for: **"Open folder as vault"**.
3.  Click **Open**.
4.  Navigate to the folder you just renamed and select it.

### Step 3: Verify the Structure
Once opened, your file explorer (left sidebar) should look like this:

*   **00_Inbox** (Landing zone)
    *   `Daily Notes`
*   **01_Projects** (Active work)
*   **02_Areas** (Responsibilities)
*   **03_Resources** (Reference)
*   **04_Archive** (Old stuff)
*   **05_Attachments** (Images/PDFs)
*   **06_Metadata** (System files)
*   **99_Start Here** (Guides)

---

## Phase 2: Verifying Settings

The settings should have transferred with the template, but let's double-check them to ensure nothing broke during the move.

### Step 1: Check Attachment Settings
This keeps images in the right place so they don't clutter your folders.
1.  Click the **Settings** icon (gear ⚙️) in the bottom left.
2.  Go to **Files & Links**.
3.  Look at **Default location for new attachments**.
4.  It should say: **In the folder specified below**.
5.  The folder path should be: `05_Attachments`.

### Step 2: Check Templates
This connects your Daily Note button to the correct design.
1.  Go to **Core Plugins** (in Settings).
2.  Click the gear icon ⚙️ next to **Templates**.
3.  **Template folder location** should be: `06_Metadata/Templates`.

### Step 3: Check Daily Notes
1.  Go to **Core Plugins** (in Settings).
2.  Click the gear icon ⚙️ next to **Daily Notes**.
3.  **New file location**: `00_Inbox/Daily Notes`.
4.  **Template file location**: `06_Metadata/Templates/Daily Note.md`.

---

## Phase 3: Setting Up the AI (GeminiScribe)

This is the brain of the operation. You'll need to connect the **GeminiScribe** plugin to Google.

### Step 1: Get an API Key
You'll need a "key" to chat with Google's AI. It's free for most personal use.
1.  Go to [Google AI Studio](https://aistudio.google.com/).
2.  Click **"Get API Key"**.
3.  Click **"Create API Key"**.
4.  Copy the long string of text it gives you. *Keep this secret!*

### Step 2: Configure the Plugin
1.  In Obsidian Settings, go to the bottom under **Community Plugins**.
2.  Click **GeminiScribe**.
3.  **API Key**: Paste the key you copied from Google.
4.  **Model**: Select `gemini-2.5-pro` (Recommended for reasoning) or `gemini-2.5-flash` (For speed).
5.  **Context File**: This is critical. Ensure it says exactly:
    `06_Metadata/Gemini Scribe/AGENTS.md`
    *   *This file contains the "personality" and instructions for your AI.*
6.  **Formatting**: Ensure "Render Markdown" is **ON**.

### Step 3: Pro Tips for GeminiScribe (Read This!)
Now the plugin is set up, here are a few nuances to be aware of so you can use it like a pro.

#### 1. Permissions & Control (You are the Boss)
GeminiScribe puts safety first. It **cannot** modify your files without your explicit permission.
*   **The Pop-up**: When the AI wants to write to a file (e.g., creating your Daily Plan), a pop-up will ask for confirmation.
*   **The Checkbox**: If you're doing a big task (like rewriting a whole note) and don't want to click "Allow" ten times, look for the checkbox in the chat window that says **"Don't ask again for this session"**. Check this box, then click **Allow**. The AI will then have permission to make edits until you close Obsidian.
*   **Declining**: If the AI suggests an edit you don't like, just click **Cancel**. You're always in control of your data.

#### 2. Chat History & Memory
You can save your conversations with the AI if you want.
*   **How to enable**: In the GeminiScribe settings, look for **"Enable Session History"** and turn this toggle on.
*   **The Benefit**: This saves your chats into a folder inside `06_Metadata/Gemini Scribe`. You can pause a conversation today and pick it up tomorrow exactly where you left off. It also gives the AI more "long-term memory" about your discussions.
*   **The Trade-off**: This creates more files in your vault. If you use Obsidian Sync or a cloud drive, these files will be synced too. If you prefer a cleaner vault, leave this off, and the AI will "forget" the conversation once you close the chat.

---

## Phase 4: Running the Setup Wizard

Now the engine's running, let's tune it to your style.

1.  Navigate to the folder `99_Start Here`.
2.  Open the file `2_Setup_Wizard.md`.
3.  Read the instructions. You'll see a prompt to "Run the Wizard".
4.  Open your command palette (Ctrl+P or Cmd+P) and type `GeminiScribe`. Select **"Gemini Scribe: Open Gemini Chat"**.
5.  Tell the AI: *"I am ready to start the interview."*

The AI will ask you questions about your job, hobbies, and goals. Answer naturally!

### The "Memory Handshake" (Important!)
At the end of the interview, the AI **cannot** automatically save your answers to the main system file due to security restrictions. It will ask you to do a "Handshake":

1.  The AI will create a new file called `06_Metadata/agents_updated.md`.
2.  It will write your customised profile there.
3.  **Your Job**:
    *   Open `06_Metadata/agents_updated.md`.
    *   **Select All** (Ctrl+A / Cmd+A) and **Copy** (Ctrl+C / Cmd+C).
    *   Open the main file `06_Metadata/Gemini Scribe/AGENTS.md`.
    *   **Select All** and **Paste** (replacing the old content with the new).
    *   Delete the temporary `agents_updated.md` file.

*Congratulations! Your AI is now trained on YOU.*

---

## Phase 5: Synchronization (Optional)

You'll probably want your notes on your phone or another computer. Here are your options.

### Option A: Obsidian Sync (Easiest)
This is the official paid service from the Obsidian developers. It's the easiest to set up and works perfectly across iPhone, Android, Mac, and Windows.
*   **How to set up**: Go to Settings -> **Sync** and follow the prompts.
*   [Learn more about Obsidian Sync](https://obsidian.md/sync)

### Option B: Cloud Drives (Free)
You can store your vault folder in a cloud drive like **iCloud Drive** (best for Mac/iPhone users) or **Google Drive**.

*   **Warning**: Do NOT use two sync methods at once (e.g., don't use iCloud AND Obsidian Sync). This will corrupt your data.
*   **iCloud**: Move your vault folder into the `iCloud Drive/Obsidian` folder.
*   **Google Drive**: Ensure you have the Google Drive desktop app installed so the folder appears on your computer.

---

## Core Workflows (Daily Routine)

### Morning: The Plan ☀️
1.  Open your **Daily Note** (if it does not open automatically).
2.  Open the AI Chat.
3.  Type: `/morning-plan`.
4.  **Brain Dump**: Tell the AI everything on your mind. *"I need to email Sarah, finish the report, maybe go for a run, and don't forget to buy milk."*
5.  **Resource Check**: The AI might ask if you need specific files (like scripts or previous notes) to help you get started.
6.  **Action**: The AI will format your dump into a neat Task list in your Daily Note, linking to your Projects automatically.

### Evening: The Review 🌙
1.  Open your **Daily Note**.
2.  Open the AI Chat.
3.  Type: `/daily-review`.
4.  The AI will:
    *   Look at your `00_Inbox` and help you file items.
    *   Scan what you completed today.
    *   Update your Daily Summary.

---

## Advanced AI Command Center

Your AI can do a lot more than just daily planning. Here are the power-user commands built into this template.

### 🧠 `/thinking-partner`
**Use this when:** You're stuck, procrastinating, or need to brainstorm.
**How it works:** The AI enters Socratic mode. It won't give you answers; it will ask you questions to help clarify your own thinking.
*   *Example: "I want to start a newsletter but I don't know the topic. Run /thinking-partner."*

### 📥 `/inbox-processor`
**Use this when:** Your `00_Inbox` is overflowing with random notes and links.
**How it works:** The AI acts as a librarian. It reads every file in your Inbox, analyses the content, and suggests exactly where it should go in your PARA structure (Project, Area, or Resource). It'll even add tags for you.

### 🕵️ `/research-assistant`
**Use this when:** You need to find connections between your notes.
**How it works:** Ask the AI to research a topic within your vault. It will search your files, read them, and synthesise a report based *only* on your own knowledge base.

### ✍️ `/de-aiify`
**Use this when:** You used AI to write a draft, but it sounds robotic.
**How it works:** The AI rewrites the text to sound human, direct, and conversational. It cuts fluff like "In conclusion" or "It is important to note."

---

## Mastering the AI: Best Practices

To get the most out of this system, treat the AI like a junior employee, not a search engine.

### 1. Give it Context
The AI can see your notes, but you need to point it in the right direction.
*   **Bad:** "Write a blog post."
*   **Good:** "I want to write a blog post about the notes I took in `[[Project Alpha]]`. The audience is beginners. Please outline it first."

### 2. Iterate (The Conversation)
Don't settle for the first result. If the AI gives you a generic answer, push back.
*   *You: "That's too formal. Make it sound more casual, like I'm talking to a friend."*
*   *You: "You missed the point about X. Please rewrite the second paragraph to focus on that."*

### 3. Use "Thinking Mode" vs. "Writing Mode"
You can explicitly tell the AI what "mode" to be in:
*   **"I'm in thinking mode"**: The AI focuses on exploration, connections, and questions. It won't try to finish the job for you; it helps you explore the problem space.
*   **"I'm in writing mode"**: The AI shifts to production. It focuses on structure, grammar, flow, and output.

### 4. The "Brain Dump" Technique
The most powerful way to use this system is to stop worrying about structure. Open a note, turn on your microphone (or type fast), and just dump your messy thoughts.
*   Then ask the AI: *"Clean this up, extract the tasks, and summarize the key points."*
*   **Result:** You get the benefit of messy creativity with the structure of a strict project manager.

---

### Need Help?
Check the `99_Start Here` folder for more tips, or just ask the AI: *"How do I organise a new project?"*
