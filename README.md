Ledger – MERN Expense Tracker

A full-stack web application for recording personal expenses and seeing where the money goes. Built with MongoDB, Express.js, React and Node.js.

1. Project description

People often lose track of everyday spending because it is scattered across receipts, notes and memory. Ledger gives one place to record each expense and an instant summary of spending by category and date.

2. Features and functionality
Add, view, edit and delete expenses (full CRUD)
Filter the list by category and date range, with a "Clear filters" button
Spending summary by category with colour-coded bars and a total, calculated with a MongoDB aggregation
Client-side and server-side validation (required title, amount greater than 0, allowed categories, length limits)
Consistent JSON error responses (400, 404, 500) and friendly error messages in the UI, including a banner when the API is unreachable
Responsive layout that works on desktop and mobile
3. Technologies used
Layer	Technology
Database	MongoDB (Atlas or local) with Mongoose
Backend	Node.js, Express.js
Frontend	React 18, Vite
Testing	Jest, Supertest, mongodb-memory-server
4. Application architecture
expense-tracker/
├── package.json              root scripts (install:all, dev:server, dev:client, test)
├── server/
│   ├── src/
│   │   ├── models/Expense.js         schema and validation rules
│   │   ├── routes/expenses.js        CRUD, filtering and /summary aggregation
│   │   ├── middleware/errors.js      HttpError, asyncHandler, 404 and error handler
│   │   ├── app.js                    Express app (kept separate so it can be tested)
│   │   └── server.js                 loads .env, connects to MongoDB, starts listening
│   └── tests/expenses.test.js        API tests
└── client/
    └── src/
        ├── api.js                    fetch wrapper, categories, colours, currency format
        ├── App.jsx                   state, filters and data loading
        ├── components/               ExpenseForm, ExpenseList, Summary
        └── styles.css

Request flow: React component → api.js → Vite dev proxy (/api) → Express route → Mongoose model → MongoDB.

API endpoints

Method	Endpoint	Purpose
GET	/api/expenses?category=&from=&to=	List expenses, newest first
GET	/api/expenses/summary?category=&from=&to=	Total and per-category totals
POST	/api/expenses	Create an expense
PUT	/api/expenses/:id	Update an expense (validators run)
DELETE	/api/expenses/:id	Delete an expense

Errors are returned as { "error": "...", "details": [...] }.

5. Setup and installation

Requirements: Node.js 18 or newer, and a MongoDB database (a free MongoDB Atlas cluster, or a local MongoDB Community Server).

bash
git clone https://github.com/Veeresh2005/ledger-mern-expense-tracker.git
cd ledger-mern-expense-tracker
npm run install:all

Create server/.env (see server/.env.example):

dotenv
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/expense_tracker

For Atlas, use your own connection string and add the database name: mongodb+srv://<user>:<password>@<cluster>.mongodb.net/expense_tracker?retryWrites=true&w=majority

The .env file is excluded by .gitignore. Never commit credentials.

Windows note: if PowerShell says running scripts is disabled, run Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned once and reopen the terminal.

6. Running the application

Use two terminals, both in the project root:

bash
npm run dev:server    # API on http://localhost:5000 (prints "MongoDB connected")
npm run dev:client    # app on http://localhost:5173

Open http://localhost:5173.

Run the tests:

bash
npm test

The first run downloads an in-memory MongoDB binary, so it needs internet access.

7. Screenshots and demo

Ledger main screen showing the add expense form, filters, expense list and spending summary

The main screen: add or edit an expense on the left, filter and browse expenses on the right, and see spending by category with a total.

Demo video: [ADD LINK]

8. AI development experience

I used an AI coding assistant (Code0) throughout development for application understanding, component development, API creation, database integration, debugging, and testing. I treated its output as a draft: I read it, ran it, checked the results myself, and fixed what did not work.

What worked well: fast scaffolding, clear explanations of each layer, and quick diagnosis of environment errors when I pasted the terminal output.

Where I had to step in: the first generated setup commands did not create three server files (the model, routes and error middleware) because of a shell issue. A syntax check on every file exposed this, and it was fixed before I used the code. Its first-run instructions also assumed a folder layout and shell that did not match my Windows machine, so I checked each step against my own terminal output.

What I learned: run and verify generated code instead of trusting it, and keep secrets such as database passwords out of chats and out of the repository.

9. Specific tasks where Code0 was used
Task 1: Understanding the problem and scaffolding the MERN architecture
How it helped: proposed an expense tracker, defined the core workflows, and generated the structure: Mongoose model, Express routes, central error middleware, and the React client with form, list and summary components.
What I verified: I read through each layer to understand it, started the API and client locally, and tested add, edit, delete and filtering in the browser. [Add: confirmed saved data appears in MongoDB under expense_tracker > expenses]
Outcome: a working full-stack app with a clear separation of model, routes, middleware and UI.
Task 2: API creation, validation and error handling
How it helped: wrote the REST endpoints, including the /summary aggregation, schema validation, an allow-list for request bodies, and consistent JSON errors for validation failures, bad ids, bad dates and malformed JSON.
What I verified: I tested the endpoints with invalid input (empty title, amount 0, invalid id) and confirmed the correct status codes and messages. [Add any extra checks, e.g. Thunder Client requests]
Outcome: the API rejects bad input with clear messages, and the UI displays them.
Task 3: Automated testing
How it helped: generated a Jest and Supertest suite against an in-memory MongoDB, covering create, validation failures, filtering, summary totals, update, delete, invalid ids and unknown routes.
What I verified: I ran npm test myself. [Paste the real result, e.g. "15 tests passed". If any test failed, describe the failure and how you fixed it.]
Outcome: the main API workflows are covered by repeatable tests.
Task 4: Debugging environment and database connection issues
How it helped: I pasted terminal errors and received explanations and fixes: the PowerShell execution policy blocking npm, the project sitting in a nested folder so package.json and server\.env were not found, and building a correct MongoDB Atlas connection string (user, IP allowlist, database name).
What I verified: I ran each suggested command, checked folder contents with dir, and confirmed the API logged MongoDB connected and API listening on http://localhost:5000. I rotated my Atlas password after it was exposed in my chat, and confirmed .env is not in the repository.
Outcome: both servers start reliably, and the app stores data in a cloud database with credentials kept out of source control.
Task 5: UI redesign and refactoring from a screenshot
How it helped: I shared a screenshot of the dark theme I disliked and a layout where the filter bar overlapped the form. It rewrote the CSS and components with a new colour theme, a fixed grid layout, clear field labels, category colours and a "Clear filters" button, and moved shared colour and currency helpers into api.js.
What I verified: I viewed the result in the browser at desktop and mobile widths and re-tested add, edit, delete and filtering after the change. [Describe anything you adjusted]
Outcome: a cleaner, readable interface with labelled inputs and no overlapping elements.
Testing

server/tests/expenses.test.js covers: creating an expense, validation failures, field allow-listing, malformed JSON, listing order, category and date filters, invalid date filters, summary totals, update with validation, delete, 404 and 400 on ids, and unknown routes. The full user workflow (add, edit, filter, delete) was also tested manually in the browser.

Known limitations
No authentication, so all data is shared by anyone using the API
Single currency (INR formatting)
No pagination; the list loads every matching expense
No automated frontend tests
Amounts are stored as floating-point numbers and totals are rounded to two decimals; integer minor units would be safer for production
The to date filter uses UTC midnight, so it excludes expenses later on that day
Possible improvements

User accounts and login, pagination, monthly budgets and charts, CSV export, multi-currency support, and frontend tests.
