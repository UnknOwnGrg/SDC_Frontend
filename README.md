# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

# React Frontend Architecture & Project Structure

## 1. Project Overview

This project uses a scalable, feature-based frontend architecture built with modern React technologies.

The architecture is designed to keep the codebase clean, maintainable, reusable, and easy to extend as the application grows.

Instead of placing all components, hooks, API calls, and business logic in a single directory, we separate responsibilities into dedicated folders.

## 2. Project Directory Structure

```text
frontend/
│
├── public/
│   ├── images/
│   ├── favicon.ico
│   └── robots.txt
│
├── src/
│   │
│   ├── app/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   ├── router.jsx
│   │   └── providers/
│   │       └── AppProviders.jsx
│   │
│   ├── assets/
│   │   ├── images/
│   │   ├── icons/
│   │   └── fonts/
│   │
│   ├── components/
│   │   ├── ui/
│   │   └── common/
│   │
│   ├── features/
│   │   ├── auth/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   └── index.js
│   │   │
│   │   └── dashboard/
│   │       ├── components/
│   │       ├── hooks/
│   │       └── services/
│   │
│   ├── pages/
│   ├── layouts/
│   ├── hooks/
│   ├── services/
│   ├── lib/
│   ├── utils/
│   ├── constants/
│   ├── styles/
│   └── config/
│
├── .env
├── .env.example
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
└── vite.config.js
```

---

## 3. Folder Responsibilities

### `/public`

Contains static files that should be served directly without being processed by Vite.

Examples:

- Favicon
- Public images
- Robots.txt
- Static files

### `/src/app`

Responsible for application initialization and global configuration.

| File / Folder | Responsibility               |
| ------------- | ---------------------------- |
| App.jsx       | Main application component   |
| main.jsx      | React entry point            |
| router.jsx    | Application routing          |
| providers/    | Global context and providers |

Global providers such as React Query, authentication context, and other application-level providers should be configured here.

### `/src/assets`

Stores application assets that are imported and processed by the build system.

Examples:

- Images
- SVG files
- Fonts
- Other visual resources

Use this folder for assets referenced by components.

### `/src/components`

Contains reusable components that can be shared across different application features.

**ui/**

Contains small, reusable UI building blocks.

Examples:

- Button.jsx
- Input.jsx
- Modal.jsx
- Dropdown.jsx
- Loader.jsx

**common/**

Contains larger shared components used across multiple pages.

Examples:

- Navbar.jsx
- Footer.jsx
- Sidebar.jsx
- Header.jsx

**Important:** Components that are specific to one feature should stay inside that feature rather than being placed in the global components directory.

### `/src/features`

This is the core of the feature-based architecture.

Each feature has its own components, hooks, services, and related business logic.

Example:

```text
features/
└── auth/
    ├── components/
    │   ├── LoginForm.jsx
    │   └── RegisterForm.jsx
    │
    ├── hooks/
    │   └── useAuth.js
    │
    ├── services/
    │   └── authService.js
    │
    └── index.js
```

**Responsibilities:**

- `components/`: UI components belonging to the feature.
- `hooks/`: Feature-specific React hooks.
- `services/`: API functions related to the feature.
- `index.js`: Public exports of the feature.

When adding a new feature, create its own directory instead of mixing its code with unrelated features.

### `/src/pages`

Contains route-level page components.

Examples:

- Home.jsx
- Login.jsx
- Register.jsx
- Dashboard.jsx
- NotFound.jsx

Pages should primarily compose feature components and shared components rather than contain large amounts of business logic.

### `/src/layouts`

Contains reusable layouts that define the overall structure of pages.

Examples:

- MainLayout.jsx
- DashboardLayout.jsx
- AuthLayout.jsx

A layout can contain a navbar, sidebar, footer, and an outlet for nested routes.

### `/src/hooks`

Contains globally reusable custom React hooks.

Examples:

- useDebounce.js
- useLocalStorage.js
- useClickOutside.js

Feature-specific hooks should remain inside their respective feature directories.

### `/src/services`

Contains application-wide API configuration and shared service functionality.

Examples:

- api.js
- endpoints.js

The Axios instance and common request configuration should be maintained here.

Feature-specific API functions should remain inside their respective feature's `services/` directory.

### `/src/lib`

Contains third-party library initialization and integrations.

Examples:

- utils.js
- queryClient.js

### `/src/utils`

Contains reusable helper functions that are independent of React components.

Examples:

- formatDate.js
- formatCurrency.js
- validators.js

### `/src/constants`

Contains shared application constants.

Examples:

- Navigation items
- Application roles
- Status values
- Configuration constants

### `/src/styles`

Contains global styles and shared styling definitions.

Example:

- index.css

Tailwind CSS v4 should be imported through the global CSS entry point.

### `/src/config`

Contains application configuration and environment-variable handling.

Example:

- env.js

Never expose private backend credentials or secret API keys in frontend environment variables.

---

## 4. Application Architecture and Data Flow

The general application flow should look like this:

```text
                Application Entry
                       |
                    main.jsx
                       |
                    App.jsx
                       |
                   router.jsx
                       |
                 Layout Components
                       |
                  Page Components
                       |
                Feature Components
                       |
                  Custom Hooks
                       |
                  API Services
                       |
                  Backend API
```

### Example: Authentication Flow

When a user logs in:

1. The user opens the Login page.
2. The Login page renders the LoginForm component.
3. The form collects the user's credentials.
4. React Hook Form manages form state.
5. Zod validates the submitted data.
6. The authentication hook coordinates the login operation.
7. The authentication service sends the API request.
8. The backend validates the credentials and returns the appropriate response.
9. The application updates its authentication state.

This separation makes the application easier to debug, test, and maintain.

---

## 5. Development Guidelines

To maintain consistency across the team, everyone should follow these guidelines.

### Component Naming

Use PascalCase for React component filenames.

```text
Button.jsx
Navbar.jsx
LoginForm.jsx
DashboardCard.jsx
```

### Function and Variable Naming

Use camelCase for variables and functions.

```javascript
const userName = "John";

function handleLogin() {
  // Login functionality
}
```

### Constants

Use descriptive names and uppercase for shared constant identifiers.

```javascript
export const API_BASE_URL = "/api";

export const USER_ROLES = {
  ADMIN: "admin",
  USER: "user",
};
```

### Component Structure

Keep components focused on a single responsibility.

Example:

```jsx
function ProfileCard({ user }) {
  return (
    <div className="rounded-xl border p-4">
      <h2 className="text-lg font-semibold">{user.name}</h2>

      <p className="text-gray-500">{user.email}</p>
    </div>
  );
}

export default ProfileCard;
```

### Import Organization

Keep imports organized and consistent.

Recommended order:

1. React and external libraries.
2. Global application imports.
3. Feature imports.
4. Shared components.
5. Local styles or assets.

### Code Reusability

Before creating a new shared component, check whether an existing component can be reused.

Avoid unnecessary duplication.

---

## 6. Environment Configuration

Create a `.env` file in the project root.

Example:

```env
VITE_API_BASE_URL=http://localhost:8000/api
```

Create a `.env.example` file and commit it to GitHub:

```env
VITE_API_BASE_URL=
```

Access the variable using:

```javascript
const API_URL = import.meta.env.VITE_API_BASE_URL;
```

**Security note:** Any variable prefixed with `VITE_` is exposed to browser-side code. Never store passwords, database credentials, or private API keys here.

---

## 7. Getting Started

### Prerequisites

Make sure the following are installed:

- Node.js (LTS recommended)
- npm
- Git

### Step 1: Clone the repository

```bash
git clone <repository-url>
```

### Step 2: Navigate into the project

```bash
cd my-react-app
```

### Step 3: Install dependencies

```bash
npm install
```

### Step 4: Configure environment variables

```bash
cp .env.example .env
```

Update the environment variables according to your local development environment.

### Step 5: Start the development server

```bash
npm run dev
```

### Step 6: Create a production build

```bash
npm run build
```

### Step 7: Preview the production build

```bash
npm run preview
```

---

## 8. Git and Team Collaboration Guidelines

To avoid conflicts and maintain a clean Git history, follow a consistent workflow.

### Branch Naming

Use descriptive branch names.

```text
main
develop
feature/authentication
feature/dashboard
fix/login-validation
refactor/api-service
```

### Commit Message Convention

Use meaningful commit messages.

Examples:

```bash
git commit -m "feat: add authentication page"

git commit -m "fix: resolve login validation issue"

git commit -m "refactor: organize shared components"

git commit -m "style: improve dashboard responsiveness"

git commit -m "docs: update project documentation"
```

### Pull Request Guidelines

Before submitting a pull request:

1. Make sure your code follows the project structure.
2. Test your changes locally.
3. Remove unused imports and unnecessary code.
4. Check that existing functionality is not broken.
5. Write a meaningful pull request description.
6. Request a review from another team member.

Do not directly push unfinished work into the main branch.

---

## 9. Important Architecture Rules

To keep the project maintainable, follow these rules:

- Do not place all components inside one directory.
- Do not put API requests directly inside UI components.
- Do not duplicate reusable UI elements.
- Do not mix unrelated feature logic.
- Do not expose sensitive credentials.
- Do not create unnecessary folders or abstractions.
- Keep components small and focused.
- Keep feature-specific logic within its feature directory.
- Use shared components only when they genuinely serve multiple parts of the application.

---

## 10. Final Note

This architecture is intended to provide a consistent development environment for the entire team.

Every developer should understand the purpose of each directory before adding new files.

As the application grows, new features should follow the same architectural conventions.

**Our primary goals are:**

- Maintainable code
- Reusable components
- Clear separation of concerns
- Consistent coding standards
- Easy collaboration
- Scalable frontend architecture

Let's keep the codebase clean, organized, and developer-friendly.
