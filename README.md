# 🧪 React Testing Course

> **A hands-on React testing project focused on building reliable, maintainable, and production-ready frontend applications with modern testing tools.**

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react\&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript\&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite\&logoColor=white)](https://vite.dev/)
[![Vitest](https://img.shields.io/badge/Vitest-4-6E9F18?logo=vitest\&logoColor=white)](https://vitest.dev/)
[![Testing Library](https://img.shields.io/badge/Testing%20Library-React-E33332?logo=testing-library\&logoColor=white)](https://testing-library.com/)
[![ESLint](https://img.shields.io/badge/ESLint-10-4B32C3?logo=eslint\&logoColor=white)](https://eslint.org/)

---

## 📖 About

**React Testing Course** is a practical learning project designed to understand and apply modern frontend testing techniques in React applications.

The project focuses on writing meaningful tests for React components, user interactions, state changes, and application behavior using **Vitest** and **React Testing Library**.

Rather than testing implementation details, the project emphasizes testing applications from the **user's perspective**.

### 🎯 Goals

* 🧪 Learn modern React testing principles
* ⚛️ Test React components effectively
* 🖱️ Test real user interactions
* 🔄 Test state changes and UI updates
* 🔍 Write reliable assertions
* 🧩 Practice component testing
* 📊 Generate and understand test coverage
* 🚀 Build confidence in production-quality frontend code

---

## 🛠️ Tech Stack

| Technology                   | Purpose                                |
| ---------------------------- | -------------------------------------- |
| ⚛️ **React 19**              | UI development                         |
| 🔷 **TypeScript**            | Type-safe development                  |
| ⚡ **Vite**                   | Development and build tooling          |
| 🧪 **Vitest**                | Test runner                            |
| 🧰 **React Testing Library** | React component testing                |
| 🖱️ **User Event**           | Simulating realistic user interactions |
| ❤️ **jest-dom**              | DOM-specific assertions                |
| 🧹 **ESLint**                | Code quality and linting               |
| 🌐 **JSDOM**                 | Browser-like testing environment       |

---

## 🧪 Testing Stack

This project uses a modern testing workflow:

```text
React Component
      ↓
React Testing Library
      ↓
User Interaction
      ↓
Vitest
      ↓
Assertions
      ↓
Test Results
```

### Core Testing Tools

**Vitest**

Used as the primary test runner for executing and managing tests.

**React Testing Library**

Used to test React components based on how users interact with the application.

**User Event**

Used to simulate realistic interactions such as:

* 🖱️ Clicks
* ⌨️ Typing
* 📝 Form interaction
* 🔄 Keyboard actions

**jest-dom**

Provides additional DOM assertions such as:

```typescript
expect(element).toBeInTheDocument()
```

---

## 🚀 Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/react-testing-course.git
```

### 2️⃣ Navigate into the project

```bash
cd react-testing-course
```

### 3️⃣ Install dependencies

```bash
npm install
```

### 4️⃣ Start the development server

```bash
npm run dev
```

The application will be available at the local Vite development URL.

---

## 🧪 Running Tests

### Run tests

```bash
npm test
```

### Run tests once

```bash
npm test -- --run
```

### Generate test coverage

```bash
npm run coverage
```

### Run ESLint

```bash
npm run lint
```

### Create production build

```bash
npm run build
```

### Preview production build

```bash
npm run preview
```

---

## 📊 Testing Principles

This project follows several important testing principles:

### ✅ Test behavior, not implementation

Tests should focus on what the user can see and do rather than internal implementation details.

### ✅ Prefer accessible queries

Use queries such as:

```typescript
getByRole()
getByLabelText()
getByText()
```

instead of relying heavily on implementation-specific selectors.

### ✅ Simulate realistic interactions

Use `userEvent` when testing user interactions rather than manually triggering low-level DOM events.

### ✅ Keep tests readable

A good test should clearly communicate:

```text
Arrange → Act → Assert
```

---

## 📈 Coverage

Test coverage can be generated with:

```bash
npm run coverage
```

Coverage reports help identify areas of the application that may require additional tests.

> High coverage does not automatically mean high-quality tests. Meaningful behavioral coverage is the primary goal.

---

## 🎓 What You'll Learn

Through this project, you'll practice:

* 🧪 Unit testing
* ⚛️ React component testing
* 🖱️ User interaction testing
* 📝 Form testing
* 🔄 State and UI update testing
* ⏳ Asynchronous testing
* 🔍 DOM queries
* ✅ Custom DOM assertions
* 📊 Test coverage
* 🧩 Component behavior testing
* 🛡️ Regression prevention
* 🚀 Testing strategies for production applications

---

## 💡 Why Testing Matters

Frontend testing helps developers detect regressions before they reach users.

Instead of manually checking every feature after every change, automated tests provide a repeatable way to verify that important application behavior continues to work.

> **Write tests that give you confidence to change your code.**

---

## 🔧 Available Scripts

| Command            | Description                  |
| ------------------ | ---------------------------- |
| `npm run dev`      | Start development server     |
| `npm run build`    | Build production application |
| `npm run preview`  | Preview production build     |
| `npm run lint`     | Run ESLint                   |
| `npm test`         | Run Vitest                   |
| `npm run coverage` | Generate test coverage       |

---

## 🌱 Learning Approach

This repository is being developed progressively, with each exercise focusing on a specific testing concept.

```text
Fundamentals
     ↓
DOM Testing
     ↓
Component Testing
     ↓
User Interactions
     ↓
Async Testing
     ↓
Advanced Testing
     ↓
Production Testing Practices
```

---

## 🤝 Contributing

This repository is primarily a learning project, but suggestions and improvements are welcome.

If you find an issue or have an idea for improving the testing examples, feel free to open an issue or submit a pull request.

---

## 📚 Resources

* [React Documentation](https://react.dev/)
* [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
* [Vitest Documentation](https://vitest.dev/)
* [Testing Library User Event](https://testing-library.com/docs/user-event/intro/)
* [jest-dom Documentation](https://github.com/testing-library/jest-dom)
* [TypeScript Documentation](https://www.typescriptlang.org/docs/)
* [Vite Documentation](https://vite.dev/)

---

## 👨‍💻 Author

**Prabhat Rana**

Frontend Developer focused on building modern, accessible, and reliable web applications with React and TypeScript.

### Connect

* 💼 LinkedIn — [Prabhat Rana](https://www.linkedin.com/)
* 🐙 GitHub — [@prabhatrana666](https://github.com/prabhatrana666)

---

## ⭐ Support

If you find this repository useful for learning React testing, consider giving it a **⭐ star** on GitHub.

---

### 🧪 Built with React • TypeScript • Vite • Vitest • React Testing Library

**Learn → Test → Improve → Ship with confidence.**
