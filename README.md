# Enterprise MERN Boilerplate

A production-ready MERN stack starter kit designed for scalability, maintainability, and enterprise-grade development.

## 🚀 Features

- **Scalable Architecture**: Monorepo-style structure with clear separation of concerns.
- **TypeScript**: Full type safety across the entire stack (Frontend & Backend).
- **Frontend**: React (Vite) for blazing fast development.
- **Backend**: Node.js & Express with a structured service-controller pattern.
- **Database**: MongoDB with Mongoose for data modeling.
- **Code Quality**:
  - **ESLint** & **Prettier** for consistent code style.
  - **Husky** & **lint-staged** for pre-commit hooks to ensure quality.
- **Security**: Helmet and CORS configured out of the box.

## 📂 Project Structure

```
/
├── client/          # React + TypeScript (Vite)
│   ├── src/
│   │   ├── components/  # Reusable UI components
│   │   ├── pages/       # Application routes/pages
│   │   ├── services/    # API integration
│   │   ├── hooks/       # Custom React hooks
│   │   ├── context/     # Global state management
│   │   └── styles/      # Global styles
├── server/          # Node + Express + TypeScript
│   ├── src/
│   │   ├── config/      # DB and environment config
│   │   ├── controllers/ # Request handlers
│   │   ├── models/      # Database schemas
│   │   ├── routes/      # API routes
│   │   ├── services/    # Business logic
│   │   ├── middleware/  # Custom middleware
│   │   └── utils/       # Helper functions
├── .husky/          # Git hooks
└── package.json     # Root orchestration
```

## 🛠️ Getting Started

### Prerequisites

- Node.js (v14+)
- MongoDB (Local or Atlas)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/enterprise-mern-boilerplate.git
    cd enterprise-mern-boilerplate
    ```

2.  **Install dependencies:**
    ```bash
    # Install backend dependencies
    cd server
    npm install

    # Install frontend dependencies
    cd ../client
    npm install
    ```

3.  **Environment Setup:**
    - Create a `.env` file in the `server` directory.
    - Add your MongoDB URI:
      ```env
      MONGO_URI=mongodb://localhost:27017/mern-boilerplate
      PORT=5000
      ```

### Running the Project

1.  **Start the Backend:**
    ```bash
    cd server
    npm run dev
    ```

2.  **Start the Frontend:**
    ```bash
    cd client
    npm run dev
    ```

## 🧪 Code Quality

This project uses Husky to run linting before every commit. To run checks manually:

```bash
# Backend Lint
cd server
npm run lint

# Frontend Lint
cd client
npm run lint
```

## 📄 License

This project is licensed under the ISC License.
