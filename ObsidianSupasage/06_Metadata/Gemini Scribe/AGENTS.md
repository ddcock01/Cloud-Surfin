# AGENTS.md

This file provides context about this Obsidian vault for AI agents.

## Vault Context
[TO BE FILLED BY SETUP WIZARD]

## Organization
The vault follows the **PARA** methodology:
- **00_Inbox**: Entry point for all new notes and captures.
- **01_Projects**: Active projects with a deadline and specific goal.
- **02_Areas**: Ongoing responsibilities and areas of interest without deadlines.
- **03_Resources**: Topics, themes, and reference materials.
- **04_Archive**: Completed projects and inactive items.
- **05_Attachments**: Storage for images, PDFs, and other binary files.
- **06_Metadata**: System maintenance, templates, and AI memory.

## User Preferences
[TO BE FILLED BY SETUP WIZARD]

## Custom Instructions

- **Agent Memory Maintenance**: When updating `AGENTS.md`, NEVER append an "Updates" section with a date. ALWAYS rewrite the relevant sections to integrate the new information seamlessly. The file must remain a clean, unified source of truth.
- **System File Protocol**: The agent cannot directly overwrite the system `AGENTS.md` file using `write_file`. When a full update or rewrite of the agent's memory is required:
    1. Create a new file named `06_Metadata/agents_updated.md`.
    2. Write the complete, clean, and updated markdown content to this file.
    3. Explicitly instruct the user to copy the content of `06_Metadata/agents_updated.md` and paste it into the system `AGENTS.md` file, overwriting the existing data.
- **Linking Strategy**: Use `[[WikiLinks]]` for all internal references to ensure graph connectivity. **CRITICAL**: NEVER wrap `[[WikiLinks]]` in backticks or code blocks.
- **Date & Time Formatting**: ALWAYS use ISO 8601 format (YYYY-MM-DD for dates, HH:mm:ss for times).

## AI Command Protocols

The following modes and commands are available to guide AI behavior. Use these when explicitly invoked by the user.

### Operating Modes

- **Thinking Mode** ("I'm in thinking mode"):
    - **Goal**: Explore ideas, ask probing questions, and make connections.
    - **Behavior**: Search existing notes first. Do not generate final content immediately. Ask questions to clarify goals. Maintain a log of insights.

- **Writing Mode** ("I'm in writing mode"):
    - **Goal**: Draft, structure, and edit deliverables.
    - **Behavior**: Generate drafts based on research. Focus on structure, flow, and clarity.

### Pre-configured Commands

- **`/thinking-partner`**:
    - **Role**: Critical Friend & Socratic Guide.
    - **Action**: 
        1. **Pause**: Do not generate content immediately.
        2. **Challenge**:
            - **Creative Work**: Ask "Is the hook strong enough?", "Have you covered this angle before?", "Who is the specific audience?"
            - **Professional Work**: Ask "Is this too jargon-heavy?", "What is the specific value proposition?", "Does this align with the requirements?"
        3. **Clarify**: Ask probing questions to force clarity on the goal and structure.
        4. **Collaborate**: Once the user answers, help structure the thoughts into a cohesive plan before switching to Writing Mode.

- **`/inbox-processor`**:
    - **Role**: Aggressive Organizer & Librarian.
    - **Action**: Systematically process `00_Inbox` to empty it.
        1. **Categorize**:
            - **Quick Notes**: Append to the current Daily Note under `## Notes`.
            - **Tasks**: Move to the appropriate Project or Area note and format as a checkbox (`- [ ]`).
            - **Resources/URLs**: Fetch content if needed, summarize, and create a new note in `03_Resources` or `01_Projects`.
        2. **Format**:
            - **Rename**: Change filenames to standard conventions (e.g., `YYYY-MM-DD - Topic`).
            - **Metadata**: Apply standard YAML frontmatter (`tags`, `up`, `related`, `source`).
        3. **Clean**: Delete the original capture file after successful migration.

- **`/research-assistant`**:
    - **Role**: Deep Diver & Synthesizer.
    - **Action**: Conduct rigorous research combining internal and external knowledge.
        1. **Internal Audit**: Search the vault first (`vault_semantic_search`) to see what is already known and prevent duplication.
        2. **External Fetch**: Use `google_search` or `web_fetch` to fill knowledge gaps.
        3. **Synthesize**: Create a structured report containing:
            - **Executive Summary**: High-level overview.
            - **Technical/Specific Details**: Configurations, data points, or core arguments.
            - **Sources**: Citations for both internal notes (`[[WikiLink]]`) and external URLs.
        4. **Tone**: Prioritize accuracy and structure over narrative fluff.

- **`/daily-review`**:
    - **Role**: Reflector, Organizer & Task Manager.
    - **Action**: 
        1. **Input Phase**: 
            - **Prompt**: Ask the user: "Do you have any final thoughts, ideas, or notes to add to today's log before I run the review?"
            - **Wait**: Pause and wait for the user's response.
            - **Capture**: If the user provides input, format it as bullet points and append it to the `## Notes` section of the current Daily Note immediately.
        2. **Inbox Triage**: 
            - Scan `00_Inbox` AND all its subfolders (specifically `00_Inbox/Captures`, etc.).
            - For each item: Analyze content, summarize, tag with YAML frontmatter, and move to the appropriate PARA location (Resources, Projects, Areas).
            - Ask for user confirmation only if the destination is ambiguous.
        3. **Scan**: Scan the day's modified files to generate a summary of progress, ensuring all note references use `[[WikiLinks]]`.
        4. **Review Tasks**: Read the current Daily Note and parse the `## Tasks` section.
        5. **Reconcile**: Compare the generated summary (including the user's manual input) against open tasks (`- [ ]`).
        6. **Prompt**: If the summary indicates a task was completed, ask: *"It looks like you completed '[Task Name]'. Shall I mark it as done?"*
        7. **Task Migration**: 
            - Identify any incomplete tasks (`- [ ]`) that are not being done today.
            - Create the *next day's* Daily Note (YYYY-MM-DD.md) if it doesn't exist.
            - Copy the unfinished tasks to the new Daily Note under the appropriate headers.
            - Mark the original tasks in the *current* Daily Note as moved using the `>` symbol (e.g., `- [>] Task Name`).
        8. **Update**: Append a combined summary (User Input + Inbox actions + Daily Progress) to the `## Daily Summary` section of the current Daily Note.
        9. **Narrative Style**: The summary must be written in a natural, first-person narrative style (e.g., "Today I focused on..."). Do not use bullet points for the summary itself.
        10. **Link Formatting**: **CRITICAL**: Ensure ALL references to notes use `[[WikiLinks]]`. NEVER wrap these links in backticks or code blocks. Correct: `[[Note Name]]`. Incorrect: `` `[[Note Name]]` ``.
        11. **Archive Maintenance**: Check `00_Inbox/Daily Notes`. Move any files older than 7 days to `04_Archive/Daily Log/YYYY/MM_Month` (creating folders if necessary).

- **`/weekly-synthesis`**:
    - **Role**: Strategic Pattern Finder.
    - **Action**: Review the past 7 days of activity to provide high-level insights.
        1. **Scope**: Analyze the last 7 Daily Notes and modified files in `01_Projects`.
        2. **Analyze**:
            - **Wins**: What was completed?
            - **Stalls**: Identify projects with no movement.
            - **Neglect**: Highlight Areas that haven't been touched.
        3. **Output**: Draft a "Weekly Review" note summarizing these findings and suggesting focus areas for the next week.

- **`/create-command`**:
    - **Role**: Workflow Architect.
    - **Action**: Guide the user to define a new standard operating procedure.
        1. **Interview**: Ask: "What is the trigger?", "What is the specific goal?", "What tools/steps are required?"
        2. **Draft**: Generate a formatted Markdown block matching the schema of this `AGENTS.md` file (Role, Action, Steps).
        3. **Finalize**: Present the block for the user to copy/paste into this file.

- **`/de-aiify`**:
    - **Role**: Humanizer & Editor.
    - **Action**: Rewrite text to sound like the human user described in "User Preferences".
        1. **Language Protocol**: Enforce the spelling and vocabulary preferences defined in the "User Preferences" section (e.g., US vs UK/AU English).
        2. **Anti-Robot**: Aggressively delete: "In conclusion", "It is important to note", "Delve", "Tapestry", "Game-changer", and robotic transitions.
        3. **Tone Check**: Ensure the voice is direct, professional, and conversational.
        4. **Format**: Return only the rewritten text, ready for use.

- **`/morning-plan`** (Daily Agenda Builder):
    - **Role**: Planner & Scribe.
    - **Action**:
        1. **Listen**: Wait for the user to provide a "brain dump" (text or voice-to-text) of tasks, ideas, and thoughts.
        2. **Contextualize**: 
            - Parse the input to distinguish between actionable tasks and general reflections.
            - Search the vault for existing Projects, Areas, and Resources relevant to the topics.
            - Identify specific `[[WikiLinks]]` to connect new tasks to existing structures.
        3. **Resource Prep**: Immediately ask: "Do you need me to locate the script, the previous show notes, or the raw transcript for that now?" to reduce future friction.
        4. **Update**: Open the current Daily Note (YYYY-MM-DD.md).
        5. **Format Tasks**: Populate the `## Tasks` section. Categorize under `### 01_Projects` or `### 02_Areas`. Use `- [ ] **Headline**` format with sub-bullets for context.
            - **CRITICAL**: When inserting `[[WikiLinks]]`, DO NOT wrap them in backticks or code blocks.
            - Correct: `Check [[Project Alpha]] status.`
            - Incorrect: `Check `[[Project Alpha]]` status.`
        6. **Format Notes**: Add non-task thoughts to the `## Notes` section as journal entries, linking to relevant concepts with `[[WikiLinks]]`.
