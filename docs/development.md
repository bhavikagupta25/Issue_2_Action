# Development Guide

## Introduction
This document serves as a comprehensive guide for developers looking to set up, understand, and contribute to the Issues2Action project. By following the instructions outlined here, you will be able to get the application running in your local environment, understand its core components, and adhere to the project's development standards.

## Table of Contents
1.  [Introduction](#introduction)
2.  [Local Development Setup](#local-development-setup)
    *   [Prerequisites](#prerequisites)
    *   [Cloning the Repository](#cloning-the-repository)
    *   [Installing Dependencies](#installing-dependencies)
    *   [Environment Variables](#environment-variables)
    *   [Running the Development Server](#running-the-development-server)
    *   [Connecting GitHub App](#connecting-github-app)
3.  [Project Structure Overview](#project-structure-overview)
4.  [Key Development Scripts](#key-development-scripts)
5.  [Code Standards and Linting](#code-standards-and-linting)
6.  [Contributing Guidelines](#contributing-guidelines)
7.  [Troubleshooting](#troubleshooting)
8.  [Glossary](#glossary)

## Local Development Setup

To begin developing Issues2Action, follow these steps to set up your local environment.

### Prerequisites
Before you start, ensure you have the following software installed on your machine:

*   **Node.js**: Version 18.18.0 or higher. The exact version is specified in `pnpm-lock.yaml`.
*   **pnpm**: A fast, disk-space efficient package manager. While `npm` or `yarn` can also be used, `pnpm` is recommended for consistency with the project's lockfile.
*   **Git**: For cloning the repository and managing version control.
*   **GitHub Account**: Required for connecting repositories and issues to the application.

### Cloning the Repository
First, clone the Issues2Action repository from GitHub:

```bash
git clone https://github.com/your-repo/issues2action.git
cd issues2action
```

### Installing Dependencies
Navigate into the cloned directory and install the project dependencies using pnpm:

```bash
pnpm install
```

Alternatively, you can use npm or yarn:

```bash
npm install
# or
yarn install
```

### Environment Variables
Issues2Action relies on several environment variables for configuration. Create a `.env.local` file in the root of your project and populate it with the following:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_YOUR_CLERK_PUBLISHABLE_KEY
CLERK_SECRET_KEY=sk_test_YOUR_CLERK_SECRET_KEY

# Supabase Database
SUPABASE_URL=https://YOUR_SUPABASE_PROJECT_REF.supabase.co
SUPABASE_SERVICE_ROLE_KEY=YOUR_SUPABASE_SERVICE_ROLE_KEY

# GitHub App Integration
GITHUB_APP_ID=YOUR_GITHUB_APP_ID
GITHUB_APP_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----\nYOUR_PRIVATE_KEY_CONTENT\n-----END RSA PRIVATE KEY-----\n"

# Inngest (for background processing)
INNGEST_SIGNING_KEY=sign_YOUR_INNGEST_SIGNING_KEY
INNGEST_EVENT_KEY=event_YOUR_INNGEST_EVENT_KEY
```

**Explanation of Environment Variables:**

*   **`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`**, **`CLERK_SECRET_KEY`**: These keys are obtained from your Clerk dashboard. `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` is used on the client-side, while `CLERK_SECRET_KEY` is for server-side operations.
*   **`SUPABASE_URL`**, **`SUPABASE_SERVICE_ROLE_KEY`**: Found in your Supabase project settings. The `SUPABASE_SERVICE_ROLE_KEY` grants elevated permissions for server-side database access, crucial for data management.
*   **`GITHUB_APP_ID`**, **`GITHUB_APP_PRIVATE_KEY`**: These are generated when you set up a GitHub App.
    *   `GITHUB_APP_ID`: A numeric ID assigned to your GitHub App.
    *   `GITHUB_APP_PRIVATE_KEY`: The content of the `.pem` file downloaded from your GitHub App settings. **Ensure you replace actual newline characters with `\n` if pasting it as a single-line string into your `.env.local` file.** For secure handling and detailed setup, refer to `docs/github-app-setup.md`.
*   **`INNGEST_SIGNING_KEY`**, **`INNGEST_EVENT_KEY`**: Used by Inngest for local development and event processing. Refer to the Inngest documentation for how to obtain these, or use dummy values for initial local setup if not connecting to a remote Inngest environment.

### Running the Development Server
Once all environment variables are set, you can start the development server:

```bash
pnpm dev
# or
npm run dev
# or
yarn dev
# or
bun dev
```

The application will be accessible at [http://localhost:3000](http://localhost:3000). It supports hot-reloading, so changes to the codebase will automatically update in your browser.

### Connecting GitHub App
After signing into the application with your Clerk account, you will be redirected to install the Issues2Action GitHub App. This is a critical step that grants the application necessary permissions to access your GitHub repositories and issues.

For detailed instructions on how to create and configure your own GitHub App for development, please refer to the dedicated documentation: [`docs/github-app-setup.md`](./docs/github-app-setup.md).

## Project Structure Overview

The Issues2Action project is structured to promote modularity and maintainability. Here's a high-level overview of key directories:

*   **`src/app/api`**: Contains Next.js API routes that serve as the backend for the application. This includes endpoints for GitHub OAuth integration (`src/app/api/github/oauth/route.ts`), fetching repositories (`src/app/api/repos/route.ts`), fetching issues (`src/app/api/repos/[owner]/[repo]/issues/route.ts`), retrieving plans (`src/app/api/repos/plan/[userid]/[repo]/plans/route.ts`), and triggering AI plan generation (`src/app/api/trigger-plan/route.ts`).
*   **`src/components`**: Houses reusable React UI components used throughout the application, such as `IssueCard`, `PlanCard`, `RepositoryCard`, `KanbanBoard`, and various UI elements from Shadcn/ui.
*   **`src/inngest`**: Dedicated to Inngest-related files for background processing and AI orchestration. This includes the Inngest client setup (`src/inngest/client.ts`), defininitions of serverless functions (`src/inngest/functions/generate-plan.ts`), and AI agent configurations (`src/inngest/agents/plannerAgent.ts`, `src/inngest/networks/plannerNetwork.ts`).
*   **`src/lib`**: Contains utility functions and third-party service integrations. Notably, `src/lib/supabase/serverClient.ts` sets up the Supabase client for database interactions.
*   **`src/types`**: Defines TypeScript interfaces for data structures used across the application, such as `Plan`, `Task`, `Activity`, and `PRSuggestion`.

## Key Development Scripts

The `package.json` file defines several scripts to streamline development workflows:

*   **`dev`**: `next dev --turbopack`
    *   Starts the Next.js development server with Turbopack for faster compilation. This is the primary command for local development.
*   **`build`**: `next build`
    *   Builds the application for production. This command compiles and optimizes all necessary files for deployment.
*   **`start`**: `next start`
    *   Starts the Next.js production server. This command is used to serve the application after it has been built.
*   **`lint`**: `next lint`
    *   Runs ESLint to check for code quality and style issues, ensuring adherence to defined coding standards.

## Code Standards and Linting

Issues2Action enforces code quality and consistency using ESLint. The configuration is defined in `eslint.config.mjs`. Developers are expected to follow the established coding style and resolve any linting errors before committing changes. The `lint` script can be run locally to check your code:

```bash
pnpm run lint
```

## Contributing Guidelines

We welcome contributions to Issues2Action! If you're interested in contributing, please follow these general guidelines:

1.  **Fork the Repository**: Start by forking the Issues2Action repository to your GitHub account.
2.  **Clone Your Fork**: Clone your forked repository to your local machine.
3.  **Create a New Branch**: For each new feature or bug fix, create a new branch from `main` (e.g., `feature/add-dark-mode`, `fix/login-bug`).
4.  **Make Your Changes**: Implement your changes, ensuring they adhere to the project's code standards.
5.  **Test Your Changes**: Thoroughly test your changes to ensure they work as expected and don't introduce new issues.
6.  **Commit Your Changes**: Write clear and concise commit messages.
7.  **Push to Your Fork**: Push your new branch to your forked repository.
8.  **Open a Pull Request**: Submit a pull request to the `main` branch of the original Issues2Action repository. Provide a detailed description of your changes and why they are necessary.

For more detailed contribution guidelines, refer to the `docs/development.md` file (if available).

## Troubleshooting

Here are some common issues you might encounter and their solutions:

*   **"Missing Environment Variables" Error**:
    *   **Issue**: The application fails to start or throws errors related to missing API keys or URLs.
    *   **Solution**: Double-check your `.env.local` file. Ensure all required variables listed in the [Environment Variables](#environment-variables) section are present and correctly populated. Verify there are no typos in variable names.
*   **GitHub App Connection Issues**:
    *   **Issue**: After signing in, the GitHub App installation process fails, or the application cannot fetch repositories/issues.
    *   **Solution**:
        *   Ensure your GitHub App is correctly configured on GitHub.
        *   Verify that the `GITHUB_APP_ID` and `GITHUB_APP_PRIVATE_KEY` in your `.env.local` file are accurate. Pay special attention to the private key format, ensuring `\n` is used for newlines.
        *   Confirm that the GitHub App has the necessary permissions (e.g., `issues:read`, `contents:read`, `metadata:read`) and is installed on the correct repositories or organization.
        *   Refer to `docs/github-app-setup.md` for a detailed guide.
*   **Inngest Function Not Triggering/Failing**:
    *   **Issue**: Plan generation tasks do not start or fail silently.
    *   **Solution**:
        *   Check your `INNGEST_SIGNING_KEY` and `INNGEST_EVENT_KEY` in `.env.local`.
        *   Ensure the Inngest server is running correctly (if running locally, typically part of `pnpm dev`).
        *   Review the Inngest dashboard for logs and error messages related to your functions.
        *   Verify the JSON output from the `plannerAgent` (`src/inngest/agents/plannerAgent.ts`) is strictly adhering to the expected format, as malformed JSON can cause parsing errors.
*   **`pnpm install` or `npm install` errors**:
    *   **Issue**: Dependency installation fails.
    *   **Solution**:
        *   Ensure your Node.js version meets the prerequisite (18.18.0+).
        *   Clear your package manager cache (`pnpm store prune` or `npm cache clean --force`).
        *   Delete `node_modules` and `pnpm-lock.yaml` (or `package-lock.json`/`yarn.lock`) and try installing again.
*   **Frontend UI Not Updating / Data Not Loading**:
    *   **Issue**: After generating a plan, the UI does not reflect the new data, or repositories/issues don't appear.
    *   **Solution**:
        *   Check your browser's developer console for any network errors or JavaScript errors.
        *   Verify that your Supabase instance is running and accessible, and that `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are correct.
        *   Ensure that the `user_tokens`, `plans`, and `tasks` tables in Supabase have the correct Row-Level Security (RLS) policies configured to allow read/write access from the application's service role key.

## Glossary

*   **AI Agent**: A component within Inngest's Agent Kit that encapsulates an AI model and its specific instructions for a task.
*   **Clerk**: A user authentication and management service used for handling user sign-up, sign-in, and sessions.
*   **GitHub App**: A secure way to integrate with GitHub, providing token-based access to repositories with granular permissions.
*   **Inngest**: An event-driven serverless platform used for background jobs, retries, and asynchronous workflows. It handles long-running tasks like AI plan generation.
*   **Installation ID**: A unique identifier provided by GitHub when a GitHub App is installed on a user's account or organization. Used to obtain temporary access tokens.
*   **JWT (JSON Web Token)**: A compact, URL-safe means of representing claims to be transferred between two parties. Used for authenticating with GitHub Apps.
*   **Kanban Board**: A visual workflow management tool used to track tasks through different stages of completion.
*   **LLM (Large Language Model)**: The type of artificial intelligence model, such as Google Gemini, used for understanding and generating human-like text.
*   **Octokit**: A collection of client libraries for the GitHub API, used for interacting with GitHub programmatically.
*   **PR (Pull Request)**: A mechanism for developers to propose changes to a codebase and have them reviewed before merging.
*   **RLS (Row-Level Security)**: A database feature that restricts access to rows in a table based on user roles or other conditions, enhancing data security.
*   **Supabase**: An open-source Firebase alternative providing a PostgreSQL database, authentication, and other backend services.
*   **Turbopack**: A Next.js build tool designed for faster development and production builds.