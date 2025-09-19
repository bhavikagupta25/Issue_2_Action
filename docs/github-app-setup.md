# GitHub App Setup Guide for Issues2Action

## Introduction

Issues2Action leverages a GitHub App for secure and granular access to your GitHub repositories and issues. A GitHub App provides a robust way for applications to interact with GitHub on your behalf, offering more control over permissions than traditional OAuth applications.

To run Issues2Action locally or deploy it, you will need to create and configure your own GitHub App. This guide will walk you through the necessary steps to set up your GitHub App, allowing Issues2Action to analyze your issues, suggest pull request structures, and manage tasks.

## Table of Contents

1.  [Prerequisites](#1-prerequisites)
2.  [Creating a New GitHub App](#2-creating-a-new-github-app)
    *   [2.1. Navigate to Developer Settings](#21-navigate-to-developer-settings)
    *   [2.2. Register GitHub App Details](#22-register-github-app-details)
3.  [Configuring Permissions & Events](#3-configuring-permissions--events)
    *   [3.1. Repository Permissions](#31-repository-permissions)
    *   [3.2. Subscribe to Events](#32-subscribe-to-events)
4.  [Generating Private Key](#4-generating-private-key)
5.  [Obtaining App ID](#5-obtaining-app-id)
6.  [Updating Environment Variables](#6-updating-environment-variables)
7.  [Installation](#7-installation)
8.  [Troubleshooting](#8-troubleshooting)
9.  [Glossary](#9-glossary)
10. [References](#10-references)

---

## 1. Prerequisites

Before you begin, ensure you have:

*   A GitHub account.

## 2. Creating a New GitHub App

Follow these steps to create your GitHub App.

### 2.1. Navigate to Developer Settings

1.  Go to your GitHub profile.
2.  Click on your profile picture in the top-right corner, then select **Settings**.
3.  In the left sidebar, scroll down and click **Developer settings**.
4.  In the Developer settings sidebar, click **GitHub Apps**.
5.  Click the **New GitHub App** button.

### 2.2. Register GitHub App Details

Fill in the following details for your new GitHub App:

*   **GitHub App name:** Choose a unique and descriptive name.
    *   *Example for local development:* `My-Issues2Action-Dev`
    *   *Example for deployed application:* `Issues2Action-Prod`
*   **Homepage URL:** This is the public URL of your application.
    *   *For local development:* `http://localhost:3000`
    *   *For deployed application:* `https://your-domain.com`
*   **User authorization callback URL:** This is where GitHub redirects users after they authorize your app.
    *   *For local development:* `http://localhost:3000/auth/github/callback`
    *   *For deployed application:* `https://your-domain.com/auth/github/callback`
*   **Webhook URL:** This URL receives events from GitHub (e.g., when an issue is opened or updated).
    *   *For local development:* `http://localhost:3000/api/github/webhook`
        *   **Note:** The current Issues2Action application primarily uses the GitHub API via installation tokens and does not actively process incoming webhooks for its core functionality. You can use a dummy URL or set up a public tunnel (like ngrok) if you intend to implement webhook handling in the future.
    *   *For deployed application:* `https://your-domain.com/api/github/webhook`
*   **Webhook secret:** Leave this field blank for now. If you plan to implement webhook handling in the future, you should generate a secret for security.
*   **SSL Verification:** For local development, you might need to disable SSL verification if you are not using HTTPS. **Caution:** Never disable SSL verification in a production environment.

## 3. Configuring Permissions & Events

Set the minimum required permissions and subscribe to the necessary events for Issues2Action to function correctly.

### 3.1. Repository Permissions

Scroll down to the "Permissions" section and configure the following:

*   **Issues:** Set to **Read & write**.
    *   *Purpose:* Allows Issues2Action to read issue content for analysis and potentially create/update tasks or comments.
*   **Pull requests:** Set to **Read & write**.
    *   *Purpose:* Enables Issues2Action to suggest PR structures and descriptions.
*   **Contents:** Set to **Read-only**.
    *   *Purpose:* Provides general read access to repository content, which can be useful for various AI contexts, although not strictly required by the current core plan generation logic.
*   **Metadata:** Set to **Read-only**.
    *   *Purpose:* Allows Issues2Action to retrieve basic repository information.

### 3.2. Subscribe to Events

In the "Subscribe to events" section, check the following boxes:

*   **Issues:** Check this box.
    *   *Purpose:* Although the current application does not actively listen to these events for real-time updates, it is a common integration point for GitHub Apps and allows for future extensibility.
*   **Pull request:** Check this box.
    *   *Purpose:* Similar to issues, this enables the app to receive events related to pull requests for future features.

## 4. Generating Private Key

After configuring permissions and events, scroll down and click **Create GitHub App**.

Once created, you will be redirected to the app's settings page. On this page, navigate to the "Private keys" section and click **Generate a private key**.

**Important:** A `.pem` file will be downloaded to your computer. This file contains the private key for your GitHub App and is crucial for authenticating your application with GitHub.

**Handling the Private Key:**

1.  Open the downloaded `.pem` file with a text editor.
2.  Copy its entire content.
3.  When pasting this content into your `.env.local` file (or your deployment environment variables), you **must** replace all actual newline characters (`\n`) with the literal `\n` string. This ensures the private key is stored as a single-line string.

    *   **Example:** If your `.pem` file content looks like this:
        ```
        -----BEGIN RSA PRIVATE KEY-----
        MIIEpAIBAAKCAQEAw...
        ...
        -----END RSA PRIVATE KEY-----
        ```
    *   Your `GITHUB_APP_PRIVATE_KEY` environment variable should look like this (all on one line):
        ```
        GITHUB_APP_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----\nMIIEpAIBAAKCAQEAw...\n...\n-----END RSA PRIVATE KEY-----\n"
        ```

## 5. Obtaining App ID

On the same GitHub App settings page, locate the **App ID**. This is a numeric identifier unique to your GitHub App. Copy this ID.

## 6. Updating Environment Variables

Use the obtained `App ID` and the formatted `Private Key` to populate the following environment variables in your `.env.local` file (for local development) or your deployment environment:

*   `GITHUB_APP_ID=YOUR_GITHUB_APP_ID`
*   `GITHUB_APP_PRIVATE_KEY="YOUR_FORMATTED_PRIVATE_KEY"`

**Reference File:** `pnpm-lock.yaml` (shows `GITHUB_APP_ID` and `GITHUB_APP_PRIVATE_KEY` as environment variables).

## 7. Installation

After creating and configuring your GitHub App, you need to install it on your personal account or an organization and grant it access to the repositories you want Issues2Action to manage.

1.  On your GitHub App's settings page, click the **Install App** tab.
2.  Select the account or organization where you want to install the app.
3.  Choose which repositories the app should have access to (e.g., "All repositories" or "Only select repositories").
4.  Complete the installation.

Once installed, Issues2Action will be able to interact with the selected repositories.

## 8. Troubleshooting

Here are some common issues and their solutions when setting up your GitHub App:

*   **"Installation not found" or "Unauthorized" errors:**
    *   **Cause:** The GitHub App might not be installed on the correct account/organization, or it doesn't have access to the specific repository.
    *   **Solution:** Ensure the GitHub App is installed and has access to the repositories you intend to use with Issues2Action.
*   **"Failed to fetch issues/repositories" errors:**
    *   **Cause:** Incorrect repository permissions.
    *   **Solution:** Double-check that the `Issues`, `Pull requests`, `Contents`, and `Metadata` permissions are set correctly (Read & Write or Read-only as specified).
*   **Private key formatting errors:**
    *   **Cause:** Newline characters (`\n`) in the private key were not properly escaped in the environment variable.
    *   **Solution:** Review the "Generating Private Key" section and ensure all newlines are replaced with `\n` literally. The entire key should be on a single line within double quotes.
*   **Invalid callback URL errors:**
    *   **Cause:** The `User authorization callback URL` in your GitHub App settings does not match the URL your application is using.
    *   **Solution:** Verify that the callback URL configured in GitHub matches your local development URL (`http://localhost:3000/auth/github/callback`) or your deployed domain (`https://your-domain.com/auth/github/callback`).
*   **Webhook delivery failures:**
    *   **Cause:** If you configure a webhook URL for local development without a public tunnel (like ngrok), GitHub cannot reach your local machine.
    *   **Solution:** For local development, if you need webhooks, set up a public tunnel. Otherwise, for the current Issues2Action functionality, webhooks are not strictly required, so a dummy URL can be used.

## 9. Glossary

*   **GitHub App:** A secure and official way to integrate third-party applications with GitHub, providing granular permissions and token-based authentication.
*   **Installation ID:** A unique identifier generated by GitHub when a GitHub App is installed on a user's account or organization. It is used to obtain temporary access tokens.
*   **Private Key:** A cryptographic key (stored in a `.pem` file) used by your GitHub App to sign JSON Web Tokens (JWTs) for authentication with GitHub's API.
*   **Public Tunnel (e.g., ngrok):** A service that creates a secure tunnel from a public endpoint to a locally running application, useful for testing webhooks during local development.
*   **Webhook:** An automated message sent from GitHub to a specified URL when certain events occur (e.g., an issue is opened, a pull request is merged).

## 10. References

*   `src/app/api/github/oauth/route.ts`: Handles the OAuth callback and saves the installation ID.
*   `src/app/api/repos/route.ts`: Fetches repositories using the GitHub App installation token.
*   `src/app/api/repos/[owner]/[repo]/issues/route.ts`: Fetches issues using the GitHub App installation token.
*   `src/app/auth/callback/page.tsx`: Initiates the GitHub App installation flow.
*   `src/app/auth/github/callback/callback-client.tsx`: Processes the GitHub App installation callback.
*   `src/middleware.ts`: Defines public routes and protects others, including Clerk authentication.
*   `package.json`: Lists `octokit` and `jsonwebtoken` as dependencies, used for GitHub API interaction.
*   `pnpm-lock.yaml`: Specifies environment variables for GitHub App credentials.