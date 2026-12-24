# Exam Room Builder

Plan a school exam week in your browser: build the schedule, assign rooms and proctors, check for conflicts, and export to Excel or CSV.

## Use it

1. Click **Open project file** and choose your project file. It brings back your rooms, rules, sessions and times.
2. Work down the steps in the sidebar: **Files**, **Sessions and rules**, **Schedule**, **Rooms**, **Proctors**, **Teacher view**, **Export**.
3. Open **Teacher view** to see where each person is in every period, who is free, and who is double-booked.
4. Click **Save project file** when you finish.

The page opens with made-up sample data. Blank templates are in the `templates` folder and on the **Files** step.

## Where your data lives

The files you load are read in your browser and aren't uploaded. Your work saves in that one browser, so the project file is your backup and the way to move to another computer. On a shared computer, save the project file and then click **Start over**.

Never add class lists, rosters, project files or schedules to this repository. They can hold names, room numbers and exam times. The `.gitignore` file blocks the common file types, but uploading through the GitHub website skips that check.

## Schedules to share

The **Export** step has three versions, all laid out like the Word schedule:

- **Exams and teachers:** each exam and its teachers.
- **Everything:** exams, teachers, rooms, proctors, floaters, library and gym.
- **For students:** exams, teachers and rooms, with no proctors or other staff posts.

## Editing by hand in a spreadsheet

On the **Export** step, download the Excel workbook. Change the **Master** tab, save, and upload the file as your exam sections on the **Files** step. The tool reads your edits from the Master tab, not the period tabs. Everything in the file comes in locked, so the tool keeps your changes. Keep the same project open, because the workbook doesn't hold your room chart, roster or rules.

## Two people with the same last name

Enter the roster with first names, last name first (Smith Ann, Smith Bob). The tool lists them as Smith A and Smith B. Use those names in the class list and proctor notes.

## How it's built

Everything is in `index.html`. There is no build step. Excel and Word support load from public code libraries (SheetJS, ExcelJS, JSZip), so the page needs an internet connection.
