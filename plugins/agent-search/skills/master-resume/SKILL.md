---
name: master-resume
description: Builds master-resume.md from the person's own resume file (PDF, Word or text in the folder, or pasted), then asks only the few things a resume doesn't say, like the roles they want and their lowest pay. Use when they say "build my master resume", "here's my resume", "update my master resume", add a new resume file, or when master-resume.md is empty.
---

# Build the master resume from their resume

The person already has a resume. Start from it. Don't interview them about things it already says.

## Step 1: find their resume

1. Read `master-resume.md` (setup-folder says where it lives). If it's missing, run the setup-folder steps first.
2. Look for their resume: a PDF, Word (.docx) or text file in the folder (any name; usually it has "resume" or "CV" in it), a file attached in this chat, or text they pasted. If there's more than one, use the newest and say which.
3. If you can't find one, ask: "Drop your resume (PDF or Word) into the Agent Search folder, or paste it here." In a run with nobody there, stop and say that.

## Step 2: copy it in

1. Read the whole resume.
2. Write what it says into the matching sections of `master-resume.md` under "Contact" and "Confirmed by me": summary, every job (employer, title, dates, the lines under it), projects and results, skills and tools, certifications and licenses, education, other.
3. Keep their wording. Fix only obvious typos. End each line with `(from my resume <YYYY-MM-DD>)`.
4. Don't add, upgrade or reword anything. If you'd say something better, put your version under "Drafts waiting for me".
5. If the folder's master resume already has confirmed lines, add only what's new and keep everything that's there.
6. Never write another person's name into the file (references, managers). Leave them out.

## Step 3: ask only what a resume doesn't say

Ask these, one at a time, skipping any that "What I'm looking for" already answers:

1. What roles do you want next? Titles or kinds of work. And anything you won't take.
2. Full-time, part-time, contract, or any?
3. What's the lowest pay you'd take? Hourly or yearly.
4. Where will you work: remote, hybrid or on-site, and how far will you commute?
5. When can you start?
6. Anything else that rules a job in or out?

Write each answer under "What I'm looking for", in their words, with `(confirmed <date>)`. They can say "skip".

## Step 4: note the gaps

From reading the resume, list under "Still unknown" anything that would make applications stronger and that the resume leaves out or leaves vague: missing dates, a gap between jobs, results with no number, a skill named with no example, a certification with no date. One short question per line, at most 10 on this first pass. The daily gap questions work through these.

## Step 5: finish

1. Tell them in two or three lines what you copied in, how many gap questions are waiting, and that the master resume is the file to fix if anything's wrong.
2. Ask whether they've set up the three scheduled tasks. If not, show the steps and prompts from the setup-folder skill's "The three scheduled tasks" section.
3. In a project with no folder, hand over the updated `master-resume.md`.

## Never

- Never guess dates, employers, titles, pay or certifications.
- Don't ask about health, family, immigration status, criminal record or age. If they bring one up, don't write it to the file unless they ask you to.
- Never apply for anything, sign in anywhere or contact anyone.
