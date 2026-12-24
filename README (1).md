# SeatCraft

Exam seating planner. It seats students, then swaps them to reduce penalty points (lower is better).

## Try it
1. Click **Load 115 sample students** (or upload a CSV: `roll,name,subject,accessible`).
2. Optionally mark broken, pillar or accessible benches.
3. Click **Auto assign** and check the penalty table.
4. To swap, click two benches. Add a late student or break a bench, then click **Fix / improve**.
5. Print the charts, export the CSV, or find a seat by roll number.

## What works
- Sample data and CSV upload
- Three 6x8 rooms with broken, pillar and accessible benches
- Auto assign by random swaps, with a rule-wise penalty breakdown
- Manual swap, late student and broken bench handling
- Print, CSV export and roll number lookup

## What is left
- Changing the number and size of rooms from the screen
- Moving rooms and penalty weights into JSON files
- Saving the plan (closing the tab loses it)
- Testing with measured classrooms
- Confirming the rules and weights with the exam cell and invigilators
- A better screen design

## Run locally
Open `index.html` in a browser. Nothing to install.
