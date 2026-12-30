# Team Pulse

A live team board: everyone sets Available, Busy or Away with a short note, and every open screen updates at once through Server-Sent Events.

**Live app:** https://workora-task-5-team-pulse-1.onrender.com

**GitHub Repository:** https://github.com/gajavellirasagnya-netizen/workora-task-5-team-pulse

**Built for:** Workora Full Stack Development, Task 5 (Team Availability Tracker)

![Screenshot of the app](screenshot.png)

## What it does

- Set your status and a note of up to 80 characters.
- Every open screen updates within a second, with no reload (Server-Sent Events).
- Reconnects automatically and catches up after a dropped connection.
- Counts by status and team, and filters by status and team.
- Clear badges that show the status in words as well as colour.

## Start it on your computer

1. Install Node.js 22 or newer.
2. In this folder, run `npm install`.
3. Run `npm run dev` and open http://localhost:3000.
4. To reset every status, stop the server and run `npm run reset`.

## API

| Method | Address | What it does |
|---|---|---|
| GET | /api/members?status=&team= | The team, A to Z, optionally filtered. |
| PATCH | /api/members/:id/status | Changes `{ status, note }`. |
| GET | /api/summary | Counts by status and by team. |
| GET | /api/events | A Server-Sent Events stream for every change. |

Every error comes back as JSON.

## How I checked it

- Ran `npm run check` successfully: 14 out of 14 checks passed.
- Tested the live Render API: 14 out of 14 checks passed.
- Tested status changes in two browser windows and confirmed that updates appeared automatically.

## What this project taught me

I learned how to build a team availability tracker using Node.js and Express. I learned how to update and save team member statuses using API requests and how Server-Sent Events help update multiple screens in real time. Testing and deploying the application on Render helped me understand the full-stack development process.