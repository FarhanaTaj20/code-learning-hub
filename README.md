# Code Learning Hub

A browser-based learning app for C, Java, Python, AI, and ML. Students create an account, pick a subject, and complete Basic, Intermediate, and Advanced levels. Each level has a learning topic and five questions that mix quizzes and debugging challenges. After finishing all three levels of a subject, students earn a certificate.

## Features

- Sign up and log in with a full name, username, and password
- Five subjects: C, Java, Python, AI, and ML
- Three levels per subject, with later levels unlocked after passing the one before
- Passing a level requires at least 3 of 5 correct answers
- Dashboard showing completed levels, certificates earned, and best scores
- Printable certificate with a certificate ID and a signature block

## Run it

No install needed. Open `index.html` in any modern browser.

## Project structure

```
code-learning-hub/
├── index.html   # The whole app: HTML, CSS, JavaScript, and all questions
├── README.md    # This file
└── .gitignore   # Files Git should ignore
```

## How it works

- **Accounts and progress** are stored in the browser's `localStorage`. Passwords are hashed with SHA-256 in the browser.
- **Certificates** unlock when all three levels of a subject are complete. The certificate is generated in the browser, and students can print it or save it as a PDF.
- **Questions** live in the `SUBJ` object and the `EXTRA` block inside `index.html`.

## Limitations

- This is suitable for demos and classroom trials, not for real student records, because data is stored in each browser only.
- The certificate isn't verifiable yet, and it shows the date it's printed, not the completion date.

## Planned improvements

- Store the completion date and show it on the certificate
- Add a certificate verification page
- Split CSS, JavaScript, and questions into separate files
- Add a Flask or FastAPI backend with a database for real accounts and teacher dashboards

## License

Not yet chosen. Add a license before sharing the project publicly.
