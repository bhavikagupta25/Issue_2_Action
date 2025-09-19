# Architecture Overview

## Introduction
The Issues2Action project is a web application designed to help developers and teams transform unstructured GitHub issues into clear, actionable sprint plans using artificial intelligence. It automates the process of analyzing issue content, suggesting pull request PR structures, breaking down work into manageable tasks, and estimating timelines. This document provides a comprehensive overview of the system's architecture, detailing its core components, their interactions, and the flow of data through the system.

## Table of Contents
1.  [Introduction](#introduction)
2.  [Overall Architecture Diagram](#overall-architecture-diagram)
3.  [Component Breakdown](#component-breakdown)
    *   [Frontend Nextjs](#frontend-nextjs)
    *   [Backend Nextjs API Routes](#backend-nextjs-api-routes)
    *   [Authentication Clerk](#authentication-clerk)
    *   [GitHub Integration](#github-integration)
    *   [Database Supabase](#database-supabase)
    *   [Asynchronous Processing Inngest](#asynchronous-processing-inngest)
    *   [AI Model Google Gemini](#ai-model-google-gemini)
4.  [Data Flow](#data-flow)
5.  [Security Considerations](#security-considerations)
6.  [Glossary](#glossary)

## Overall Architecture Diagram

```mermaid
graph TD
    A[User Browser] --> B[Next.js Frontend];
    B -- Authentication --> C[Clerk];
    C --> B;
    B -- Connect GitHub --> D[GitHub OAuth & App API];
    D -- Installation ID --> F[Next.js API Routes];
    F -- Save Installation ID --> G[Supabase Database];
    B -- Fetch Repos/Issues --> F;
    F -- Get Access Token --> D;
    F -- Query GitHub API --> D;
    F -- Trigger Plan Generation --> H[Inngest Event Bus];
    H --> I[Inngest Functions];
    I -- Call AI Agent --> J[Google Gemini AI Model];
    J -- Generated Plan Data --> I;
    I -- Save Plan & Tasks --> G;
    F -- Retrieve Plans/Tasks --> G;
    G --> F;
    F -- Display Data --> B;
    B --> A;

    subgraph External Services
        C[Clerk Authentication]
        D[GitHub OAuth and App API]
        J[Google Gemini AI Model]
    end

    subgraph Application Backend
        F[Next.js API Routes]
        H[Inngest Event Bus]
        I[Inngest Functions]
        G[Supabase Database]
    end
```

## Component Breakdown

### Frontend Nextjs
The Next.js Frontend (`src/app/page.tsx`, `src/app/dashboard/page.tsx`, `src/components/`) is responsible for providing the user interface and handling all user interactions. It renders dynamic content, manages application state, and communicates with the backend API routes to fetch and display data. Key UI components, such as `IssueCard`, `PlanCard`, `RepositoryCard`, and the Kanban board, are located within the `src/components` directory, facilitating a modular and maintainable design. The frontend also integrates directly with Clerk for user authentication, managing user sessions and access control.

### Backend Nextjs API Routes
The Next.js API Routes serve as the backend for the application, handling requests from the frontend, interacting with external services like GitHub, and managing data persistence in Supabase.

*   **`src/app/api/github/oauth/route.ts`**: This route is crucial for the initial GitHub App integration. It handles the callback from GitHub after a user installs the Issues2Action GitHub App. It receives the `installationId` from GitHub and associates it with the Clerk `userId`, storing this mapping in the `user_tokens` table in Supabase. This `installationId` is later used to obtain a temporary access token for GitHub API calls.

*   **`src/app/api/repos/route.ts`**: This route is responsible for fetching a list of GitHub repositories accessible to the installed GitHub App for the authenticated user. It retrieves the `installationId` from Supabase, generates a GitHub App JWT, and then uses this JWT to obtain a temporary installation access token from GitHub. Finally, it uses this token with Octokit to list the accessible repositories.

*   **`src/app/api/repos/[owner]/[repo]/issues/route.ts`**: This route fetches open issues for a specific GitHub repository. Similar to the `/api/repos` route, it uses the user's `installationId` to get an installation Octokit instance. It then queries the GitHub API to retrieve details of open issues for the specified `owner` and `repo`.

*   **`src/app/api/repos/plan/[userid]/[repo]/plans/route.ts`**: This route allows the frontend to retrieve previously generated plans from the Supabase database. It queries the `plans` table, filtering by `user_id` and `repo_full_name`, to fetch all relevant planning data.

*   **`src/app/api/trigger-plan/route.ts`**: This is the primary entry point for initiating the AI-powered plan generation. When a user selects issues and requests a plan, this route receives the selected issues and user information. It then triggers an Inngest function (specifically `issue2action/plan.requested`) to offload the long-running AI processing task, preventing frontend timeouts. It also includes a polling mechanism to wait for the plan to be generated and saved to Supabase before returning the new plan's ID to the frontend.

### Authentication Clerk
Clerk is used for comprehensive user authentication and management. It handles user sign-up, sign-in, and session management, providing a secure and scalable authentication solution. For Issues2Action, Clerk provides the `userId` which is critical for associating user data like GitHub App installations and generated plans in the Supabase database.

### GitHub Integration
Issues2Action integrates deeply with GitHub using GitHub Apps for secure and granular access to user repositories.
*   The application uses the Octokit library for interacting with the GitHub API.
*   The process involves installing the Issues2Action GitHub App on a user's account or organization, which provides an `installationId`.
*   This `installationId` is then used to generate temporary, short-lived installation access tokens, ensuring that the application only has the necessary permissions for the duration of a request and does not store long-lived user credentials.
*   The private key for the GitHub App is securely stored as an environment variable (`process.env.GITHUB_APP_PRIVATE_KEY!`).

### Database Supabase
Supabase serves as the primary database for Issues2Action, providing a PostgreSQL database with real-time capabilities and built-in authentication/authorization features.
*   **`user_tokens` table**: Stores the `installation_id` received from GitHub, linked to the Clerk `user_id`. This table is essential for the application to authenticate with GitHub on behalf of the user.
*   **`plans` table**: Stores the high-level details of each AI-generated plan, including the plan title, description, estimated days, a list of suggested PRs (`pr_suggestions`), creation timestamp, selected GitHub issues, and associated repository information.
*   **`tasks` table**: Stores the granular, actionable tasks generated for each plan. Each task includes details like title, description, status, priority, estimated time (`eta`), and a reference to the related PR. Tasks are linked to their parent plan via `plan_id`.
*   The `supabaseAdmin` client (`src/lib/supabase/serverClient.ts`) is used for server-side operations that require elevated permissions, such as inserting new plans and tasks.

### Asynchronous Processing Inngest
Inngest is an event-driven serverless platform used for reliable and scalable background processing, particularly for the long-running AI plan generation tasks. This prevents frontend requests from timing out and ensures that plan generation can be retried if it fails.
*   The Inngest client is initialized in `src/inngest/client.ts`.
*   The Inngest API endpoint is exposed via `src/app/api/inngest/route.ts`, allowing Inngest to trigger functions based on events.
*   The core AI planning logic resides in the Inngest function `src/inngest/functions/generate-plan.ts`. This function takes the selected GitHub issues as input, calls the AI model, and then saves the generated plan and tasks to Supabase.
*   The AI model interaction is orchestrated through `src/inngest/networks/plannerNetwork.ts` and `src/inngest/agents/plannerAgent.ts`. The `plannerNetwork` defines how different AI agents interact, and `plannerAgent` specifically encapsulates the logic for calling the Google Gemini AI model and formatting its output into a structured plan.

### AI Model Google Gemini
Google Gemini is the underlying large language model LLM that powers the intelligent plan generation within Issues2Action. It is accessed via the `@inngest/agent-kit` library within the `plannerAgent` (`src/inngest/agents/plannerAgent.ts`). The `plannerAgent` is configured with a detailed system prompt that guides Gemini to analyze GitHub issues, identify relationships, define PRs, break down tasks, and provide time estimates.

## Data Flow

The data flow in Issues2Action follows a clear path, from user interaction to AI processing and back to the user interface:

1.  **User Authentication and GitHub Connection**:
    *   A user accesses the Next.js Frontend.
    *   The frontend uses Clerk for user authentication.
    *   Upon successful authentication, the user is prompted to connect their GitHub account by installing the Issues2Action GitHub App. This redirects them to GitHub for OAuth and App installation.
    *   GitHub sends a callback to the `src/app/api/github/oauth/route.ts` API route, providing an `installationId`.
    *   This API route saves the `installationId` in the Supabase `user_tokens` table, linked to the Clerk `userId`.

2.  **Repository and Issue Retrieval**:
    *   From the Next.js Frontend, the user requests to view their GitHub repositories or issues within a specific repository.
    *   The frontend calls the `src/app/api/repos/route.ts` or `src/app/api/repos/[owner]/[repo]/issues/route.ts` API routes.
    *   These API routes retrieve the `installationId` from Supabase and use it to obtain a temporary access token from GitHub.
    *   The API routes then use Octokit to query the GitHub API for the requested repository or issue data.
    *   The fetched data is returned to the Next.js Frontend for display.

3.  **Plan Generation**:
    *   The user selects one or more issues in the Next.js Frontend and initiates plan generation.
    *   The frontend sends these selected issues and user details to the `src/app/api/trigger-plan/route.ts` API route.
    *   This API route triggers an event (`issue2action/plan.requested`) on the Inngest Event Bus.
    *   An Inngest Function (`src/inngest/functions/generate-plan.ts`) is invoked by the event.
    *   Inside the Inngest function, the `plannerAgent` which uses Google Gemini processes the issue data based on its system prompt.
    *   The AI model returns a structured plan, including PR suggestions and detailed tasks.
    *   The Inngest function then saves this generated plan data into the `plans` and `tasks` tables in the Supabase Database.
    *   The `src/app/api/trigger-plan/route.ts` route polls Supabase for the newly created plan and returns its ID to the frontend once available.

4.  **Plan Display and Interaction**:
    *   The Next.js Frontend receives the new plan's ID and navigates to the plan's view.
    *   It fetches the complete plan and associated tasks from Supabase via `src/app/api/repos/plan/[userid]/[repo]/plans/route.ts`.
    *   The plan and tasks are displayed in the Kanban board and PR suggestions section.
    *   User interactions with the Kanban board (e.g., moving tasks) are handled by the frontend, with updates potentially persisted back to Supabase.

## Security Considerations

Security is a paramount concern for Issues2Action, particularly given its interaction with sensitive GitHub data.
*   **Authentication Clerk**: Clerk provides robust, industry-standard authentication mechanisms, handling user credentials and sessions securely.
*   **GitHub App Token-Based Authorization**: Instead of storing long-lived user access tokens, Issues2Action leverages GitHub Apps to obtain short-lived (hourly) installation access tokens. This minimizes the risk of token compromise, as even if a token is intercepted, its validity period is extremely limited. The private key for the GitHub App is stored as an environment variable and never exposed client-side.
*   **Supabase Security**:
    *   **Row-Level Security RLS**: Supabase's RLS can be configured to ensure that users can only access and modify data e.g., plans, tasks that belongs to them, preventing unauthorized data access.
    *   **Encrypted Storage**: Data stored in Supabase is encrypted at rest.
    *   **`supabaseAdmin`**: The `supabaseAdmin` client is used exclusively on the server-side (`src/lib/supabase/serverClient.ts`) and is configured with a service role key that has elevated permissions. This key is never exposed to the client, ensuring sensitive operations are performed securely.
*   **Environment Variables**: All sensitive keys and credentials e.g., GitHub App ID, private key, Supabase URL, Supabase service role key are stored as environment variables and are not committed to the codebase, following best practices for secure application development.
*   **Inngest for AI Processing**: Offloading AI processing to Inngest helps isolate the intensive, potentially resource-heavy AI calls from the main API server, contributing to overall system stability and security by managing task queues and retries.

## Glossary

*   **AI Agent**: A component within Inngest's Agent Kit that encapsulates an AI model and its specific instructions for a task.
*   **Clerk**: A user authentication and management service used for handling user sign-up, sign-in, and sessions.
*   **GitHub App**: A secure way to integrate with GitHub, providing token-based access to repositories with granular permissions.
*   **Inngest**: An event-driven serverless platform used for background jobs, retries, and asynchronous workflows.
*   **Installation ID**: A unique identifier provided by GitHub when a GitHub App is installed on a user's account or organization. Used to obtain temporary access tokens.
*   **JWT JSON Web Token**: A compact, URL-safe means of representing claims to be transferred between two parties. Used for authenticating with GitHub Apps.
*   **Kanban Board**: A visual workflow management tool used to track tasks through different stages of completion.
*   **Octokit**: A collection of client libraries for the GitHub API.
*   **PR Pull Request**: A mechanism for developers to propose changes to a codebase and have them reviewed before merging.
*   **RLS Row-Level Security**: A database feature that restricts access to rows in a table based on user roles or other conditions.
*   **Supabase**: An open-source Firebase alternative providing a PostgreSQL database, authentication, and other backend services.