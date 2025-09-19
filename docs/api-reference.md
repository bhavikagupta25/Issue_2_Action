# API Reference

## Introduction
The Issues2Action application leverages a robust internal API to facilitate seamless interaction between its Next.js frontend, GitHub's extensive API, and powerful AI services. This API acts as the central nervous system, handling user authentication, managing GitHub repository access, orchestrating AI-driven plan generation, and persisting data in the Supabase database. It is designed to provide a secure and efficient bridge, enabling developers and teams to transform unstructured GitHub issues into actionable sprint plans with the power of artificial intelligence.

## Table of Contents
1.  [Authentication](#authentication)
2.  [Endpoints](#endpoints)
    *   [`GET /api/repos`](#get-apirepos)
    *   [`GET /api/repos/{owner}/{repo}/issues`](#get-apireposownerrepoissues)
    *   [`GET /api/repos/plan/{userid}/{repo}/plans`](#get-apireposplanuseridrepoplans)
    *   [`POST /api/github/oauth`](#post-apigithuboauth)
    *   [`POST /api/trigger-plan`](#post-apitrigge-plan)
3.  [Error Handling](#error-handling)
4.  [Glossary](#glossary)

## Authentication
Access to the Issues2Action API endpoints is tightly integrated with Clerk for user authentication and GitHub Apps for repository access.

1.  **Clerk Authentication**: All protected API routes (`/api/repos`, `/api/repos/{owner}/{repo}/issues`, `/api/repos/plan/{userid}/{repo}/plans`, `/api/trigger-plan`) require an authenticated Clerk user. The `userId` provided by Clerk is used to identify the user and retrieve their associated GitHub App installation ID from the Supabase database.
2.  **GitHub App Installation**: For interactions with GitHub (e.g., fetching repositories or issues), the application uses a pre-configured GitHub App. When a user first connects their GitHub account, they are prompted to install this GitHub App on their repositories or organization. This process provides an `installationId`.
3.  **Installation ID Storage**: The `installationId` is securely stored in the `user_tokens` table within Supabase, linked to the Clerk `userId`. This mapping is crucial for the application to make authenticated calls to the GitHub API on behalf of the user.
4.  **Temporary Access Tokens**: Instead of storing long-lived user access tokens, the application dynamically generates short-lived (hourly) installation access tokens using the stored `installationId` and the GitHub App's private key. This token is then used with the Octokit library for all subsequent GitHub API requests, minimizing the risk of token compromise.

## Endpoints

### `GET /api/repos`
Retrieves a list of GitHub repositories accessible to the installed GitHub App for the authenticated user.

*   **Method:** `GET`
*   **Authentication:** Requires an authenticated Clerk user with a linked GitHub App installation.
*   **Request:**
    *   No parameters in the URL or body.
*   **Response:** A JSON object containing an array of repository objects.
    ```json
    {
      "repos": [
        {
          "id": 123456789,
          "node_id": "MDEwOlJlcG9zaXRvcnkxMjM0NTY3ODk=",
          "name": "example-repo",
          "full_name": "octocat/example-repo",
          "private": false,
          "owner": {
            "login": "octocat",
            "id": 1,
            "node_id": "MDQ6VXNlcjE=",
            "avatar_url": "https://github.com/images/error/octocat_happy.gif",
            "gravatar_id": "",
            "url": "https://api.github.com/users/octocat",
            "html_url": "https://github.com/octocat",
            "followers_url": "https://api.github.com/users/octocat/followers",
            "following_url": "https://api.github.com/users/octocat/following{/other_user}",
            "gists_url": "https://api.github.com/users/octocat/gists{/gist_id}",
            "starred_url": "https://api.github.com/users/octocat/starred{/owner}{/repo}",
            "subscriptions_url": "https://api.github.com/users/octocat/subscriptions",
            "organizations_url": "https://api.github.com/users/octocat/orgs",
            "repos_url": "https://api.github.com/users/octocat/repos",
            "events_url": "https://api.github.com/users/octocat/events{/privacy}",
            "received_events_url": "https://api.github.com/users/octocat/received_events",
            "type": "User",
            "site_admin": false
          },
          "html_url": "https://github.com/octocat/example-repo",
          "description": "A sample repository for testing purposes.",
          "fork": false,
          "url": "https://api.github.com/repos/octocat/example-repo",
          "forks_url": "https://api.github.com/repos/octocat/example-repo/forks",
          "keys_url": "https://api.github.com/repos/octocat/example-repo/keys{/key_id}",
          "collaborators_url": "https://api.github.com/repos/octocat/example-repo/collaborators{/collaborator}",
          "teams_url": "https://api.github.com/repos/octocat/example-repo/teams",
          "hooks_url": "https://api.github.com/repos/octocat/example-repo/hooks",
          "issue_events_url": "https://api.github.com/repos/octocat/example-repo/issues/events{/number}",
          "events_url": "https://api.github.com/repos/octocat/example-repo/events",
          "assignees_url": "https://api.github.com/repos/octocat/example-repo/assignees{/user}",
          "branches_url": "https://api.github.com/repos/octocat/example-repo/branches{/branch}",
          "tags_url": "https://api.github.com/repos/octocat/example-repo/tags",
          "blobs_url": "https://api.github.com/repos/octocat/example-repo/git/blobs{/sha}",
          "git_tags_url": "https://api.github.com/repos/octocat/example-repo/git/tags{/sha}",
          "git_refs_url": "https://api.github.com/repos/octocat/example-repo/git/refs{/sha}",
          "trees_url": "https://api.github.com/repos/octocat/example-repo/git/trees{/sha}",
          "statuses_url": "https://api.github.com/repos/octocat/example-repo/statuses/{sha}",
          "languages_url": "https://api.github.com/repos/octocat/example-repo/languages",
          "stargazers_url": "https://api.github.com/repos/octocat/example-repo/stargazers",
          "contributors_url": "https://api.github.com/repos/octocat/example-repo/contributors",
          "subscribers_url": "https://api.github.com/repos/octocat/example-repo/subscribers",
          "subscription_url": "https://api.github.com/repos/octocat/example-repo/subscription",
          "commits_url": "https://api.github.com/repos/octocat/example-repo/commits{/sha}",
          "git_commits_url": "https://api.github.com/repos/octocat/example-repo/git/commits{/sha}",
          "comments_url": "https://api.github.com/repos/octocat/example-repo/comments{/number}",
          "issue_comment_url": "https://api.github.com/repos/octocat/example-repo/issues/comments{/number}",
          "contents_url": "https://api.github.com/repos/octocat/example-repo/contents/{+path}",
          "compare_url": "https://api.github.com/repos/octocat/example-repo/compare/{base}...{head}",
          "merges_url": "https://api.github.com/repos/octocat/example-repo/merges",
          "archive_url": "https://api.github.com/repos/octocat/example-repo/{archive_format}{/ref}",
          "downloads_url": "https://api.github.com/repos/octocat/example-repo/downloads",
          "issues_url": "https://api.github.com/repos/octocat/example-repo/issues{/number}",
          "pulls_url": "https://api.github.com/repos/octocat/example-repo/pulls{/number}",
          "milestones_url": "https://api.github.com/repos/octocat/example-repo/milestones{/number}",
          "notifications_url": "https://api.github.com/repos/octocat/example-repo/notifications{?since,all,participating}",
          "labels_url": "https://api.github.com/repos/octocat/example-repo/labels{/name}",
          "releases_url": "https://api.github.com/repos/octocat/example-repo/releases{/id}",
          "deployments_url": "https://api.github.com/repos/octocat/example-repo/deployments",
          "created_at": "2024-01-01T00:00:00Z",
          "updated_at": "2024-01-15T12:30:00Z",
          "pushed_at": "2024-01-15T12:00:00Z",
          "git_url": "git://github.com/octocat/example-repo.git",
          "ssh_url": "git@github.com:octocat/example-repo.git",
          "clone_url": "https://github.com/octocat/example-repo.git",
          "svn_url": "https://svn.github.com/octocat/example-repo",
          "homepage": "https://example.com",
          "size": 108,
          "stargazers_count": 80,
          "watchers_count": 80,
          "language": "TypeScript",
          "has_issues": true,
          "has_projects": true,
          "has_downloads": true,
          "has_wiki": true,
          "has_pages": false,
          "has_discussions": false,
          "forks_count": 9,
          "mirror_url": null,
          "archived": false,
          "disabled": false,
          "open_issues_count": 20,
          "license": {
            "key": "mit",
            "name": "MIT License",
            "spdx_id": "MIT",
            "url": "https://api.github.com/licenses/mit",
            "node_id": "MDc6TGljZW5zZTEz"
          },
          "allow_forking": true,
          "is_template": false,
          "web_commit_signoff_required": false,
          "topics": [
            "example",
            "github-app"
          ],
          "visibility": "public",
          "forks": 9,
          "open_issues": 20,
          "watchers": 80,
          "default_branch": "main",
          "permissions": {
            "admin": true,
            "maintain": true,
            "push": true,
            "triage": true,
            "pull": true
          }
        }
      ]
    }
    ```
*   **Example Usage:**
    ```bash
    curl -X GET "http://localhost:3000/api/repos" \
    -H "Authorization: Bearer YOUR_CLERK_SESSION_TOKEN"
    ```

### `GET /api/repos/{owner}/{repo}/issues`
Fetches a list of open issues for a specified GitHub repository.

*   **Method:** `GET`
*   **Path Parameters:**
    *   `owner`: The GitHub username or organization that owns the repository (e.g., `octocat`).
    *   `repo`: The name of the repository (e.g., `example-repo`).
*   **Authentication:** Requires an authenticated Clerk user with a linked GitHub App installation.
*   **Request:**
    *   No body.
*   **Response:** A JSON object containing an array of simplified GitHub issue objects.
    ```json
    {
      "issues": [
        {
          "id": 12345,
          "number": 1,
          "title": "Bug: Login button not working on mobile",
          "labels": ["bug", "frontend"],
          "state": "open",
          "assignee": "john-doe",
          "comments": 5,
          "body": "The login button does not respond to taps on iOS devices using Safari browser. Works fine on desktop.",
          "created_at": "2024-01-05T10:00:00Z",
          "url": "https://github.com/octocat/example-repo/issues/1"
        },
        {
          "id": 12346,
          "number": 2,
          "title": "Feature: Implement dark mode toggle",
          "labels": ["enhancement", "ui/ux"],
          "state": "open",
          "assignee": null,
          "comments": 2,
          "body": "Users should be able to switch between light and dark themes.",
          "created_at": "2024-01-10T14:30:00Z",
          "url": "https://github.com/octocat/example-repo/issues/2"
        }
      ]
    }
    ```
*   **Example Usage:**
    ```bash
    curl -X GET "http://localhost:3000/api/repos/octocat/example-repo/issues" \
    -H "Authorization: Bearer YOUR_CLERK_SESSION_TOKEN"
    ```

### `GET /api/repos/plan/{userid}/{repo}/plans`
Retrieves all previously generated AI plans for a specific Clerk user and repository from the Supabase database.

*   **Method:** `GET`
*   **Path Parameters:**
    *   `userid`: The Clerk user ID (e.g., `user_2f9r3n2f9r3n2f9r3n2f9r3n`).
    *   `repo`: The full name of the repository (e.g., `octocat/example-repo`).
*   **Authentication:** Implicitly tied to the authenticated Clerk user (though the `userid` is part of the path, it should match the authenticated user for proper authorization).
*   **Request:**
    *   No body.
*   **Response:** A JSON object containing an array of plan details.
    ```json
    {
      "plans": [
        {
          "id": "plan-uuid-1",
          "plan_title": "Authentication System Implementation",
          "plan_description": "Comprehensive plan for OAuth integration and user management.",
          "pr_suggestions": [
            {
              "title": "feat: oauth-provider-setup",
              "complexity": "medium",
              "description": "Includes OAuth callbacks, session tokens, and redirect handling for GitHub and Google providers.",
              "relatedIssues": "#1, #3"
            }
          ],
          "estimated_days": "5 days",
          "created_at": "2024-07-25T14:00:00Z",
          "selected_issues": [1, 2, 3],
          "repo_full_name": "octocat/example-repo",
          "repo_id": "repo-id-from-github"
        },
        {
          "id": "plan-uuid-2",
          "plan_title": "UI Refresh for Dashboard",
          "plan_description": "Plan to update dashboard UI components and improve responsiveness.",
          "pr_suggestions": [],
          "estimated_days": "3 days",
          "created_at": "2024-07-20T10:00:00Z",
          "selected_issues": [5, 6],
          "repo_full_name": "octocat/example-repo",
          "repo_id": "repo-id-from-github"
        }
      ]
    }
    ```
*   **Example Usage:**
    ```bash
    curl -X GET "http://localhost:3000/api/repos/user_2f9r3n2f9r3n2f9r3n2f9r3n/octocat/example-repo/plans" \
    -H "Authorization: Bearer YOUR_CLERK_SESSION_TOKEN"
    ```

### `POST /api/github/oauth`
This endpoint handles the callback from GitHub after a user installs the Issues2Action GitHub App. It associates the GitHub `installationId` with the Clerk `userId` in the Supabase `user_tokens` table.

*   **Method:** `POST`
*   **Authentication:** No direct authentication is required as this is a callback endpoint initiated by GitHub.
*   **Request Body:** A JSON object with the following fields:
    *   `installationId` (string): The ID of the GitHub App installation.
    *   `userId` (string): The Clerk user ID to associate with the installation.
    ```json
    {
      "installationId": "12345678",
      "userId": "user_2f9r3n2f9r3n2f9r3n2f9r3n"
    }
    ```
*   **Response:** A JSON object indicating success.
    ```json
    {
      "success": true
    }
    ```
*   **Example Usage:**
    ```bash
    curl -X POST "http://localhost:3000/api/github/oauth" \
    -H "Content-Type: application/json" \
    -d '{
      "installationId": "12345678",
      "userId": "user_2f9r3n2f9r3n2f9r3n2f9r3n"
    }'
    ```

### `POST /api/trigger-plan`
Initiates the AI-powered plan generation process for a set of selected GitHub issues. It triggers an Inngest background job and then polls for the completion of the plan generation.

*   **Method:** `POST`
*   **Authentication:** Requires an authenticated Clerk user.
*   **Request Body:** A JSON object with the following fields:
    *   `repo` (string): The full name of the repository (e.g., `example-org/example-repo`).
    *   `owner` (string): The GitHub username or organization owner of the repository (e.g., `example-org`).
    *   `user_id` (string): The Clerk user ID.
    *   `issues` (array of objects): An array of simplified GitHub issue objects. Each object should contain:
        *   `number` (number): The issue number.
        *   `title` (string): The issue title.
        *   `body` (string): The issue description.
        *   `labels` (array of strings): Labels associated with the issue.
    ```json
    {
      "repo": "example-org/example-repo",
      "owner": "example-org",
      "user_id": "user_2f9r3n2f9r3n2f9r3n2f9r3n",
      "issues": [
        {
          "number": 1,
          "title": "Bug: Login form validation",
          "body": "Users can submit empty login forms.",
          "labels": ["bug", "frontend"]
        },
        {
          "number": 3,
          "title": "Refactor: Authentication module",
          "body": "The current authentication module is monolithic and hard to test.",
          "labels": ["refactor", "backend"]
        }
      ]
    }
    ```
*   **Response:** A JSON object indicating success and the ID of the newly generated plan.
    ```json
    {
      "status": "success",
      "plan_id": "uuid-of-new-plan"
    }
    ```
*   **Example Usage:**
    ```bash
    curl -X POST "http://localhost:3000/api/trigger-plan" \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer YOUR_CLERK_SESSION_TOKEN" \
    -d '{
      "repo": "octocat/example-repo",
      "owner": "octocat",
      "user_id": "user_2f9r3n2f9r3n2f9r3n2f9r3n",
      "issues": [
        {
          "number": 1,
          "title": "Bug: Login form validation",
          "body": "Users can submit empty login forms.",
          "labels": ["bug", "frontend"]
        }
      ]
    }'
    ```

## Error Handling
The Issues2Action API returns standard HTTP status codes to indicate the success or failure of a request. Error responses typically include a JSON object with an `error` field providing a descriptive message.

*   **`400 Bad Request`**: Indicates that the server cannot process the request due to a client error (e.g., malformed request syntax, invalid request message framing, or deceptive request routing).
    *   Example: `{"error": "Missing parameters"}`
    *   Example: `{"error": "Installation not found"}`
*   **`401 Unauthorized`**: Occurs when the request lacks valid authentication credentials. This typically means the Clerk session token is missing or invalid.
    *   Example: `{"error": "Unauthorized"}`
*   **`404 Not Found`**: The requested resource could not be found. This might happen if a specific repository or plan ID does not exist.
    *   Example: `{"error": "No issues found"}`
*   **`500 Internal Server Error`**: A generic error message, given when an unexpected condition was encountered and no more specific message is suitable. This can indicate issues with external service integrations (GitHub API, Supabase, Inngest) or internal application logic.
    *   Example: `{"error": "Failed to fetch repositories"}`
    *   Example: `{"error": "Failed to fetch plans: Database connection error"}`
    *   Example: `{"error": "Unexpected error"}`
    *   Example: `{"status": "error", "message": "Plan generation failed"}`

## Glossary

*   **Clerk**: A user authentication and management service used for handling user sign-up, sign-in, and sessions. It provides the `userId` used throughout the application for user identification.
*   **GitHub App**: A secure way to integrate with GitHub, providing token-based access to repositories with granular permissions. Issues2Action uses a GitHub App to interact with user repositories.
*   **Installation ID**: A unique identifier provided by GitHub when a GitHub App is installed on a user's account or organization. This ID is crucial for the application to obtain temporary access tokens for GitHub API calls.
*   **Inngest**: An event-driven serverless platform used for reliable and scalable background processing. In Issues2Action, it orchestrates the long-running AI-powered plan generation tasks.
*   **Octokit**: A collection of client libraries for the GitHub API. The application uses Octokit to make requests to GitHub.
*   **Supabase**: An open-source Firebase alternative providing a PostgreSQL database, authentication, and other backend services. Issues2Action uses Supabase to store user data, GitHub App installation IDs, and generated plans and tasks.
*   **Supabase Admin Client (`supabaseAdmin`)**: A Supabase client initialized with a service role key, granting it elevated permissions to perform server-side operations (e.g., inserting new plans and tasks) without being restricted by Row-Level Security policies. This key is never exposed client-side.
*   **AI Agent**: A component within Inngest's Agent Kit that encapsulates an AI model and its specific instructions for a task, such as analyzing issues and generating plans.