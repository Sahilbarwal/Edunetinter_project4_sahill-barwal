 <p align="center">
  <img src="Project4_results/Screenshot%202026-11-28%20022547.png" alt="Login Screen" width="32%">
  <img src="Project4_results/Screenshot%202026-11-28%20022605.png" alt="Registration Screen" width="32%">
  <img src="Project4_results/Screenshot%202026-11-28%20022616.png" alt="Expense Dashboard" width="32%">
</p>

# Personal Finance & Expense Management System

A full-stack web application developed using the **MERN stack (MongoDB, Express.js, React.js and Node.js)** to help users record, organise and monitor their daily income and expenses.

The application provides user registration and login, transaction management, date-based filtering and visual summaries to make personal financial tracking easier.

**Developer:** Sahil Barwal  
**Repository:** [Edunetinter_project4_sahill-barwal](https://github.com/Sahilbarwal/Edunetinter_project4_sahill-barwal)

---

## 1. Project Overview

Managing personal finances requires keeping track of daily expenses, income and spending patterns. Recording these transactions manually can make it difficult to organise financial information and review past activity.

The Personal Finance System addresses this by providing a centralised web application where users can record transactions, organise them by category and review financial activity through a dashboard.

The application uses React for the frontend, Node.js and Express.js for backend services, and MongoDB for data persistence.

## 2. Project Objectives

- Develop a web-based platform for managing personal income and expenses.
- Provide user registration and login functionality.
- Enable users to add, update, view and delete financial transactions.
- Organise transactions according to predefined categories.
- Allow users to filter transactions by date range and transaction type.
- Present financial summaries through a visual dashboard.
- Provide an accessible and responsive user interface.

## 3. Key Features

### User Registration and Login

- User registration with name, email address and password.
- Login using registered email credentials.
- Password hashing using bcrypt.
- Email validation through the backend user model.
- Client-side login state management using browser Local Storage.

### User Profile and Avatar

- Avatar selection during the initial application experience.
- Randomly generated avatar options using the DiceBear avatar service.
- Storage of the selected avatar URL in the user's profile.

### Transaction Management

Users can manage their financial transactions through the dashboard.

Each transaction contains:

- Transaction title
- Amount
- Description
- Date
- Category
- Transaction type

Supported transaction types:

- **Credit:** Represents income or money received.
- **Expense:** Represents money spent.

Users can add new transactions, edit existing transaction information and delete records.

### Transaction Categories

The application provides predefined categories:

- Groceries
- Rent
- Salary
- Tip
- Food
- Medical
- Utilities
- Entertainment
- Transportation
- Other

### Transaction Filtering

The dashboard provides filtering options to help users review their transactions.

**Frequency filters:**

- Last Week
- Last Month
- Last Year
- Custom Date Range

**Transaction type filters:**

- All
- Expense
- Credit (Earned)

The Reset Filter option restores the default filtering settings.

### Financial Dashboard

The dashboard provides two viewing modes:

**1. Table View**

Displays transaction details in a structured table containing:

- Date
- Title
- Amount
- Transaction Type
- Category
- Available actions

**2. Analytics View**

Provides visual summaries based on the retrieved transactions, including:

- Total number of transactions.
- Number of income transactions.
- Number of expense transactions.
- Combined transaction amount.
- Total income and expense amounts.
- Category-wise income summaries.
- Category-wise expense summaries.

The visual summaries use circular and linear progress indicators.

## 4. Application Screenshots

### Login Page

The login interface allows registered users to access their accounts using their email address and password.

![Login Page](Project4_results/Screenshot%202026-11-28%20022547.png)

### Registration Page

New users can create an account by providing their name, email address and password.

![Registration Page](Project4_results/Screenshot%202026-11-28%20022605.png)

### Expense Management Dashboard

The dashboard provides transaction filtering, table/chart view selection, and the option to add new financial transactions.

![Expense Management Dashboard](Project4_results/Screenshot%202026-11-28%20022616.png)

## 5. Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js 18 |
| Frontend Routing | React Router DOM |
| UI Framework | React Bootstrap, Bootstrap 5 |
| UI Components | Material UI |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Password Hashing | bcrypt |
| HTTP Requests | Axios |
| Date Handling | Moment.js |
| Date Selection | React Datepicker |
| Notifications | React Toastify |
| Background Effects | React tsParticles |
| Development Tools | Nodemon, npm |

## 6. System Architecture

The application follows a client-server architecture in which the React frontend communicates with the Express backend through REST API endpoints.

### Architecture Overview

```text
                  USER
                    |
                    v
             REACT FRONTEND
                    |
          +---------+----------+
          |                    |
          v                    v
      Login Page         Dashboard
          |                    |
          v                    v
    Registration       Transaction Management
          |                    |
          |             +------+------+
          |             |      |      |
          |             v      v      v
          |            Add   Update  Delete
          |             |      |      |
          +-------------+------+------+
                         |
                         v
                  EXPRESS SERVER
                         |
                         v
                    REST APIs
                         |
                         v
                   MONGODB
                         |
                         v
                  TRANSACTION DATA
                         |
                         v
                 DASHBOARD SUMMARY
```

### Frontend

The frontend is developed using React.js.

Its responsibilities include:

- Displaying registration and login interfaces.
- Managing application navigation.
- Providing transaction entry forms.
- Displaying transaction records.
- Providing filtering controls.
- Displaying financial summaries.
- Communicating with backend APIs using Axios.

### Backend

The backend is developed using Node.js and Express.js.

Its responsibilities include:

- Processing registration and login requests.
- Validating incoming transaction information.
- Performing database operations.
- Retrieving transactions according to the selected filters.
- Updating and deleting transaction records.

### Database

MongoDB is used to store user information and transaction records.

Mongoose provides schema definitions and database interaction.

## 7. Database Design

The application uses two primary MongoDB models.

### User Model

The User model stores account information.

| Field | Description |
|---|---|
| name | User's full name |
| email | User's email address |
| password | Hashed password |
| isAvatarImageSet | Avatar selection status |
| avatarImage | Selected avatar URL |
| transactions | Associated transaction references/data |
| createdAt | Account creation date |

### Transaction Model

The Transaction model stores individual financial records.

| Field | Description |
|---|---|
| title | Transaction title |
| amount | Transaction amount |
| category | Transaction category |
| description | Transaction description |
| transactionType | Credit or expense |
| date | Transaction date |
| user | Associated User document reference |
| createdAt | Transaction creation timestamp |

### Relationship

Each transaction stores a reference to the associated user through MongoDB's ObjectId reference mechanism.

This allows the application to retrieve transactions associated with a particular user.

## 8. Backend API Endpoints

The Express backend exposes REST API endpoints for authentication and transaction management.

### Authentication APIs

| Endpoint | Method | Description |
|---|---|---|
| `/api/auth/register` | POST | Register a new user |
| `/api/auth/login` | POST | Authenticate an existing user |
| `/api/auth/setAvatar/:id` | POST | Save the selected avatar |

### Transaction APIs

| Endpoint | Method | Description |
|---|---|---|
| `/api/v1/addTransaction` | POST | Create a transaction |
| `/api/v1/getTransaction` | POST | Retrieve filtered transactions |
| `/api/v1/updateTransaction/:id` | PUT | Update an existing transaction |
| `/api/v1/deleteTransaction/:id` | POST | Delete a transaction |

### Example: Add Transaction Request

```json
{
  "title": "Monthly Groceries",
  "amount": 2500,
  "description": "Monthly grocery shopping",
  "category": "Groceries",
  "date": "2026-11-28",
  "transactionType": "expense",
  "userId": "USER_OBJECT_ID"
}
```

### Example: Retrieve Transactions Request

```json
{
  "userId": "USER_OBJECT_ID",
  "frequency": "30",
  "startDate": null,
  "endDate": null,
  "type": "all"
}
```

For a custom date range, the `frequency` field is set to `custom`, and the request includes `startDate` and `endDate`.

## 9. Project Structure

The repository is organised into separate frontend and backend directories.

```text
Edunetinter_project4_sahill-barwal/
│
├── backend/
│   │
│   ├── DB/
│   │   └── Database.js
│   │
│   ├── Routers/
│   │   ├── Transactions.js
│   │   └── userRouter.js
│   │
│   ├── controllers/
│   │   ├── transactionController.js
│   │   └── userController.js
│   │
│   ├── models/
│   │   ├── TransactionModel.js
│   │   └── UserSchema.js
│   │
│   ├── app.js
│   ├── package.json
│   └── package-lock.json
│
├── frontend/
│   │
│   ├── public/
│   │
│   ├── src/
│   │   ├── Pages/
│   │   │   ├── Auth/
│   │   │   │   ├── Login.jsx
│   │   │   │   └── Register.jsx
│   │   │   │
│   │   │   ├── Avatar/
│   │   │   │   └── setAvatar.jsx
│   │   │   │
│   │   │   └── Home/
│   │   │       ├── Home.jsx
│   │   │       ├── Analytics.jsx
│   │   │       ├── TableData.jsx
│   │   │       ├── ModelForm.jsx
│   │   │       └── CardBox.jsx
│   │   │
│   │   ├── components/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── index.jsx
│   │
│   ├── package.json
│   └── package-lock.json
│
├── Project4_results/
│   ├── Screenshot 2026-11-28 022547.png
│   ├── Screenshot 2026-11-28 022605.png
│   └── Screenshot 2026-11-28 022616.png
│
├── .gitignore
├── package-lock.json
└── README.md
```

## 10. Installation and Local Setup

### Prerequisites

Before running the project, ensure that the following are installed:

- Node.js
- npm
- MongoDB or MongoDB Atlas account
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/Sahilbarwal/Edunetinter_project4_sahill-barwal.git
```

Navigate to the project directory:

```bash
cd Edunetinter_project4_sahill-barwal
```

### Step 2: Configure the Backend

Navigate to the backend directory:

```bash
cd backend
```

Install the backend dependencies:

```bash
npm install
```

Create a `.env` file inside the `backend` directory.

Add the following environment variables:

```env
MONGO_URL=your_mongodb_connection_string
PORT=5000
```

Replace the MongoDB connection string with your actual database connection URI.

### Step 3: Start the Backend Server

Run:

```bash
npm run dev
```

The backend server starts on:

```text
http://localhost:5000
```

### Step 4: Configure and Start the Frontend

Open a second terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install frontend dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm start
```

The frontend will typically run on:

```text
http://localhost:3000
```

### Step 5: Access the Application

Open the frontend URL in your browser:

```text
http://localhost:3000
```

Create a new account or log in using an existing account to access the dashboard.

## 11. Environment Configuration

The backend requires the following environment variables:

| Variable | Description |
|---|---|
| `MONGO_URL` | MongoDB connection URI |
| `PORT` | Backend server port (defaults to 5000) |

The frontend API configuration is located in:

```text
frontend/src/utils/ApiRequest.js
```

The current source uses:

```javascript
const host = "http://localhost:5000";
```

For a cloud deployment, this API base URL must be configured to point to the deployed backend.

**Important:** Never commit database credentials, passwords or other sensitive environment variables to GitHub. The repository's `.gitignore` excludes `.env` files.

## 12. Authentication and Data Handling

The current implementation provides basic registration and login functionality.

During registration, the backend uses bcrypt to hash the supplied password before storing it in MongoDB.

During login, bcrypt compares the submitted password against the stored password hash.

The frontend stores the returned user information in browser Local Storage and uses it to maintain the client-side login state.

The current implementation does not include JWT-based request authorization middleware, despite the JWT package being present in the backend dependencies.

For a production application, server-side authentication, transaction ownership checks and protected API endpoints should be implemented before handling real financial information.

## 13. Limitations and Future Enhancements

The project provides the core functionality of a personal finance tracking application. The following improvements would make it more comprehensive and production-ready.

### Security Improvements

- Implement JWT-based authentication and authorization middleware.
- Protect transaction APIs through server-side user verification.
- Validate transaction ownership before editing or deleting records.
- Improve backend input validation and error handling.
- Introduce secure password recovery functionality.

### Functional Improvements

- Allow users to create and manage custom categories.
- Add receipt and document attachments.
- Introduce monthly and yearly financial reports.
- Implement downloadable reports in PDF and CSV formats.
- Add budget planning and spending-limit notifications.
- Improve transaction search functionality.

### Dashboard Improvements

- Add richer charts for income and expense trends.
- Provide monthly spending comparisons.
- Display savings and balance summaries.
- Add more detailed category-based analytics.

### Deployment Improvements

- Configure environment-based frontend API URLs.
- Add production-specific CORS configuration.
- Improve application monitoring and logging.
- Introduce automated backend and frontend tests.

## 14. Project Context

This project was developed as part of the **Edunet Foundation internship programme**.

It provided practical experience in full-stack web application development, including:

- Designing and developing a React-based frontend.
- Building REST APIs using Node.js and Express.js.
- Integrating MongoDB through Mongoose.
- Implementing password hashing and basic user authentication.
- Managing transaction records through CRUD operations.
- Developing dashboard interfaces and filtering functionality.

## 15. Author

**Sahil Barwal**

Computer Engineering Graduate

- [GitHub Profile](https://github.com/Sahilbarwal)
- [LinkedIn Profile](https://www.linkedin.com/in/sahil-barwal-195053259/)

---

<p align="center">
  Developed as a full-stack personal finance management project.
</p>
