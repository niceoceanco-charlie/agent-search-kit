# Set up Agent Search

About 20 minutes. Have your resume handy (PDF or Word). You'll copy and paste three short prompts. That's it.

**What you need**
- A paid Claude plan: Pro, Max, Ultra, Team or Enterprise. Scheduled tasks don't run on the free plan.
- The Claude desktop app (Mac or Windows), signed in.
- A computer that's on, awake and has the Claude app open when the tasks run. The tasks read and write your folder, and Claude says a task with a folder "runs only while your computer is awake and Claude Desktop is open." If the computer was asleep, run the task by hand from **Scheduled** when you get to it.

---

## 1. Add the plugin

Use **one** of these.

**A. From the zip file** (`agent-search.zip`, inside the download)
1. In the Claude desktop app, click your name (bottom left), then **Settings**, then **Plugins**.
2. Select **Add**, then **Upload plugin**.
3. Pick `agent-search.zip` from the folder you downloaded. Don't unzip that file.

**B. From GitHub**
1. In the Claude desktop app, click your name (bottom left), then **Settings**, then **Plugins**.
2. Select **Add**, then **Add marketplace**.
3. Type: `niceoceanco-charlie/agent-search-kit`
4. Open **Discover**, select **Agent Search**, then **Add**.

Either way, the plugin is saved to your Claude account, so it's there in Cowork and in chat.

## 2. Make your folder

1. On your computer, make a folder, for example **Documents/Agent Search**.
2. In the Claude desktop app, open **Cowork**. (Cowork is the part of the app where Claude works with the files in a folder on your computer.) Start a new task and pick that folder for it.
3. Type: `set up agent search`

Claude makes `master-resume.md`, `tracker.csv`, `gap-questions.md` and the folders `leads`, `applications` and `reviews`.

## 3. Add your resume

1. Copy your resume (PDF or Word) into your **Agent Search** folder.
2. In the same task, type: `build my master resume`

Claude reads your resume and copies everything into `master-resume.md`. Then it asks about six short questions a resume doesn't answer: the roles you want, full-time or contract, your lowest pay, remote or on-site and how far you'll commute, when you can start, and anything that rules a job out. Say "skip" to skip one.

Open `master-resume.md` any time to check or fix it. Got a newer resume later? Drop it in the folder and type `build my master resume` again.

## 4. Schedule the three tasks

For each task below:
1. In the Claude app, select **Scheduled** in the left sidebar. (Don't see it? Go to claude.ai/scheduled-task.)
2. Select **New task**, then **Set up manually**.
3. Fill in the fields as shown. For the folder, pick your **Agent Search** folder every time.
4. Save.

**Approval mode:** pick **Auto** so the morning runs don't stop to ask you before searching the web. The skills never apply, sign in or contact anyone, whatever the mode. If you'd rather approve each step, pick **Manual** and check in on the runs.

### Task 1: Morning leads
- **Task name:** `Agent Search: morning leads`
- **How often:** On weekdays (early morning, if you can pick a time)
- **Folder:** Agent Search
- **Prompt:** copy this:
```
Run the agent-search morning-leads skill on this folder. Read master-resume.md and tracker.csv, find up to 8 live leads that fit, add them to tracker.csv and write today's list to the leads folder. Don't apply, sign in or contact anyone. Nobody is watching this run, so don't wait for answers.
```

### Task 2: Gap questions
- **Task name:** `Agent Search: gap questions`
- **How often:** Daily
- **Folder:** Agent Search
- **Prompt:** copy this:
```
Run the agent-search gap-questions skill on this folder. First file any answers I wrote in gap-questions.md into master-resume.md, then add up to 3 new questions for today. Nobody is watching this run, so don't wait for answers.
```

### Task 3: Friday review
- **Task name:** `Agent Search: Friday review`
- **How often:** Weekly, on Friday
- **Folder:** Agent Search
- **Prompt:** copy this:
```
Run the agent-search weekly-review skill on this folder. Count this week from tracker.csv, list follow-ups that are due, suggest one change for next week, and save it to the reviews folder. Don't contact anyone or delete anything.
```

Each run shows up as its own task, so you can read what it did.

## 5. Your day

- **Morning:** open today's morning leads run, or `leads/<today>.md`. Pick the ones you like.
- **Draft:** in a Cowork task on your folder, type `draft 1 and 3` (the numbers from today's list). You get a tailored resume and a short letter for each in `applications/`. Check `questions.md` in that job's folder first, then apply or call yourself. If you got no Word files, type `make my resume a Word file`.
- **Log it:** type `I applied to 1` or `I called 3`. Claude marks it in the tracker and sets a follow-up a week out.
- **Gap questions:** open `gap-questions.md` and type your answers under each question. The next run files them. Or type `gap questions` in a task and answer there.
- **Friday:** read the review, make the follow-up calls.

## Using a Claude project instead (no scheduling)

If you'd rather work in a regular Claude project: add the plugin (step 1), create a project, add the three files from the `templates` folder to the project's files, and paste [PROJECT-INSTRUCTIONS.md](PROJECT-INSTRUCTIONS.md) into the project's instructions. Everything works when you ask for it, but nothing runs on a schedule, and Claude hands you updated files to download and replace in the project, because it can't save there itself.

## If something goes wrong

- **The skills don't show up:** in a task, type `/` and look for `agent-search`. If it's not there, check **your name (bottom left) > Settings > Plugins** and that Agent Search is turned on.
- **A morning run didn't happen:** your computer was asleep or the Claude app was closed. Open **Scheduled** and run it by hand.
- **It asks for your resume first:** `master-resume.md` is empty or "What I'm looking for" is blank. Do step 3.
- **A lead was closed or wrong:** mark it `Passed` in the Status column, or tell Claude "pass on 2". It won't come back.

## Tell us how it went

This is a beta. If you get stuck, call or text the person who shared it with you. We'll check in after your first week.
