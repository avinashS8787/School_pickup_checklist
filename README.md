# PickupPal — School Pickup Checklist

A small, local-device school dismissal checklist built with plain HTML, CSS and JavaScript. It does not need a backend, account, or internet connection after the files are downloaded.

## Features
- Add student names, expected pickup time and optional pickup note.
- Mark pickup as confirmed; confirmation time is captured automatically.
- Undo a confirmation if it was marked by mistake.
- Search students and filter by awaiting pickup / picked up.
- Sort by name, expected pickup time or status.
- Dashboard counts and dismissal progress.
- Export the roster and check-in statuses to CSV.
- Reset today's confirmations while keeping the roster.

## Run it
1. Extract the ZIP file.
2. Open `index.html` in Chrome, Edge or Firefox.
3. Add students using the form or **Add student** button.
4. Mark the check-in action only after the pickup handover is confirmed.

No installation, Python, Flask, database or external dataset is required.

## Project structure
```text
school_pickup_checklist/
├── index.html
├── README.md
└── static/
    ├── style.css
    └── app.js
```

## Local storage and privacy
The roster is saved in this browser's `localStorage` on this device. It is not sent to a server and does not sync to another device or browser. Clearing browser site data can erase the roster, so use **Export** periodically to keep a CSV backup.

## Important operational note
This is a lightweight record-keeping aid, not an identity-verification or child-safeguarding system. Follow your school's authorised adult verification and handover procedures; do not treat a button tap alone as proof that a child was safely released. Use only on a school-approved, access-controlled device and avoid storing sensitive student details beyond what is necessary.
