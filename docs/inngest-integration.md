# Inngest Integration

## Introduction

Issues2Action leverages Inngest, an event-driven serverless platform, to efficiently manage and execute long-running, asynchronous background processes. This integration is crucial for handling computationally intensive tasks, such as AI-powered plan generation, without blocking the main application thread or causing API timeouts. Inngest provides built-in reliability features like automatic retries, ensuring that critical operations are completed successfully even in the face of transient failures. By offloading these tasks to Inngest, Issues2Action maintains a responsive user interface and a robust backend.

## Table of Contents

1.  [Inngest Client Setup](#inngest-client-setup)
2.  [Inngest API Endpoint](#inngest-api-endpoint)
3.  [Event Definition and Triggering](#event-definition-and-triggering)
4.  [Plan Generation Function generate-plan.ts](#plan-generation-function-generate-plan.ts)
5.  [AI Agent and Network Configuration](#ai-agent-and-network-configuration)
6.  [Workflow Diagram](#workflow-diagram)
7.  [Error Handling and Retries](#error-handling-and-retries)
8.  [Local Development with Inngest](#local-development-with-inngest)
9.  [Glossary](#glossary)

## Inngest Client Setup

The core of the Inngest integration begins with the client instance, defined in `src/inngest/client.ts`:

```typescript
// src/inngest/client.ts
import { Inngest } from "inngest";

// Create a client to send and receive events
export const inngest = new Inngest({ id: "issues2action" });
```

This code initializes the Inngest client, providing a unique `id` for the Issues2Action application. This client instance is then used throughout the application to send events and define Inngest functions.

## Inngest API Endpoint

The Inngest API endpoint, located at `src/app/api/inngest/route.ts`, serves as the primary entry point for the Inngest service to trigger functions in response to events.

```typescript
// src/app/api/inngest/route.ts
import { inngest } from "@/inngest/client";
import { helloWorld } from "@/inngest/functions";
import { generatePlan } from "@/inngest/functions/generate-plan";
import { serve } from "inngest/next";

// Opt out of caching; every request should send a new event
export const dynamic = "force-dynamic";

export const { GET, POST, PUT } = serve({
  client: inngest,
  functions: [
    helloWorld,
    generatePlan
  ],
});
```

The `serve` function from `inngest/next` exposes the necessary HTTP methods (`GET`, `POST`, `PUT`) for Inngest to interact with the application. It takes the `inngest` client instance and an array of defined Inngest functions, including `generatePlan`, allowing Inngest to execute these functions when their corresponding events are received. The `export const dynamic = 'force-dynamic';` line is crucial for Next.js applications, ensuring that every request to this API route is processed dynamically and not cached, which is essential for real-time event processing.

## Event Definition and Triggering

Issues2Action defines a custom event, `issue2action/plan.requested`, to initiate the AI-powered plan generation process. This event carries all the necessary context for the Inngest function to perform its task.

The event's data payload includes:

*   `repo`: The name of the GitHub repository.
*   `owner`: The owner of the GitHub repository.
*   `user_id`: The ID of the user requesting the plan.
*   `issues`: An array of selected GitHub issues, each containing `number`, `title`, `body`, and `labels`.

This event is triggered from the `POST /api/trigger-plan` endpoint, defined in `src/app/api/trigger-plan/route.ts`. When a user selects issues and clicks "Generate Plan" in the frontend, a request is sent to this endpoint. The endpoint then uses `inngest.send()` to dispatch the `issue2action/plan.requested` event to Inngest, offloading the heavy lifting.

```typescript
// src/app/api/trigger-plan/route.ts
// ... (imports)
export async function POST(req: Request) {
  try {
    const body = await req.json();
    const schema = z.object({
      repo: z.string(),
      owner: z.string(),
      user_id: z.string(),
      issues: z.array(z.object({
        number: z.number(),
        title: z.string(),
        body: z.string(),
        labels: z.array(z.string()),
      })),
    });

    const input = schema.parse(body);

    // Trigger Inngest function and wait for result
    await inngest.send({
      name: "issue2action/plan.requested",
      data: input,
    });

    // Poll for plan (simplified wait method — or use `waitForCompletion` in dev)
    const checkForPlan = async (retries = 10, delay = 1000): Promise<number> => {
      for (let i = 0; i < retries; i++) {
        const { data } = await supabaseAdmin
          .from("plans")
          .select("id")
          .eq("user_id", input.user_id)
          .eq("repo_full_name", input.repo)
          .order("created_at", { ascending: false })
          .limit(1)
          .single();

        if (data?.id) return data.id;
        await new Promise((r) => setTimeout(r, delay));
      }
      throw new Error("Timeout waiting for plan");
    };

    const planId = await checkForPlan();

    return NextResponse.json({ status: "success", plan_id: planId });
  } catch (err: any) {
    console.error("API Trigger Error:", err);
    return NextResponse.json({ status: "error", message: err.message }, { status: 500 });
  }
}
```

The `checkForPlan` polling mechanism in this route demonstrates a common pattern for handling long-running Inngest functions: the API triggers the function and then periodically checks the database for the result, preventing the frontend request from timing out.

## Plan Generation Function generate-plan.ts

The core logic for AI-powered plan generation resides within the `generatePlan` Inngest function, defined in `src/inngest/functions/generate-plan.ts`. This function is invoked automatically by Inngest when an `issue2action/plan.requested` event is received.

```typescript
// src/inngest/functions/generate-plan.ts
import { supabaseAdmin } from "@/lib/supabase/serverClient";
import { inngest } from "../client";
import { plannerNetwork } from "../networks/plannerNetwork";
import { z } from "zod";

export const generatePlan = inngest.createFunction(
  { id: "generate-plan" },
  { event: "issue2action/plan.requested" },
  async ({ event }) => {
    try {
      // Validate input
      const schema = z.object({
        repo: z.string(),
        owner: z.string(),
        user_id: z.string(),
        issues: z.array(
          z.object({
            number: z.number(),
            title: z.string(),
            body: z.string(),
            labels: z.array(z.string()),
          })
        ),
      });
      const input = schema.parse(event.data);

      // Format issues for the prompt
      const issuesAsText = input.issues
        .map(
          (issue) => `Issue #${issue.number}: ${issue.title}
Description: ${issue.body || "No description provided."}
Labels: ${issue.labels.join(", ") || "None"}`
        )
        .join("\n\n");

      const plannerInput = `Here are the issues for the next sprint:

${issuesAsText}

Instructions:
1. Break these issues into actionable dev tasks.
2. Suggest PR titles and descriptions related to the tasks.
3. Estimate total time required in days.

Return your response in this strict JSON format:
{
  "title": "Sprint Title",
  "description": "Brief plan summary",
  "estimated_days": 5,
  "prs": [{ "title": "Fix login bug", "description": "Resolves Safari login click issue" }],
  "tasks": [{ "title": "Investigate Safari click event", "status": "todo", "pr_related_to": "Fix login bug" }]
}`;

      // Call planner agent with step (important!)
      const result = await plannerNetwork.run(plannerInput);

      const message = result?.state?.results?.[0]?.output?.[0];
      const content = message && 'content' in message ? message.content : "";

      // Clean out ```json and ``` from response
      const cleaned = typeof content === 'string' ? content
        .replace(/^\s*```json\s*/, "")
        .replace(/\s*```$/, "")
        .trim() : "";

      let parsed;
      try {
        parsed = JSON.parse(cleaned);
      } catch (err) {
        throw new Error("Invalid JSON from agent output", { cause: err });
      }

      //   Save plan
      const { data: plan, error } = await supabaseAdmin
        .from("plans")
        .insert([
          {
            user_id: input.user_id,
            repo_full_name: input.repo,
            repo_id: 123, // Assuming repo is unique for plan_id
            selected_issues: input.issues.map((issue) => issue.number),
            plan_title: parsed.title,
            plan_description: parsed.description,
            estimated_days: parsed.estimated_days,
            pr_suggestions: parsed.prs,
          },
        ])
        .select()
        .single();

      if (!plan || error)
        throw new Error(error?.message || "Failed to save plan");

      // Save tasks
      //   if (parsed.tasks?.length > 0) {
      const task = await supabaseAdmin.from("tasks").insert(
            // eslint-disable-next-line @typescript-eslint/no-explicit-any
        parsed.tasks.map((task: any) => ({
          plan_id: plan.id,
          title: task.title,
          description: task.description || "",
          eta: task.time_estimated || "1 day",
          priority: task.priority || "Medium",
          pr_related_to: task.pr_related_to || "",
          status: task.status || "todo",
        }))
      );

      if (!task || task.error) {
        throw new Error(task.error?.message || "Failed to save tasks");
      }

      //   }

      return {
        status: "success and saved",
        plan_id: plan.id,
        // plan_id: parsed, // Assuming repo is unique for plan_id
      };
          // eslint-disable-next-line @typescript-eslint/no-explicit-any
    } catch (err: any) {
      console.error("❌ Plan generation failed:", err);
      return {
        status: "error",
        message: err.message,
      };
    }
  }
);
```

The workflow within `generatePlan` is as follows:

1.  **Event Reception**: The function receives the `issue2action/plan.requested` event, containing the selected GitHub issues and user information.
2.  **Input Validation**: Zod is used to rigorously validate the incoming event data, ensuring it conforms to the expected schema.
3.  **Issue Formatting**: The raw GitHub issues data is formatted into a structured text input suitable for the AI model's prompt.
4.  **AI Call**: The `plannerNetwork.run(plannerInput)` call dispatches the formatted prompt to the configured AI agent (Google Gemini) for processing.
5.  **Output Processing**: The AI's response, expected to be a JSON string, is extracted, cleaned (removing markdown code block delimiters), and parsed into a JavaScript object.
6.  **Database Persistence**: The generated plan details (title, description, estimated days, PR suggestions, selected issues) are inserted into the `plans` table in Supabase. Subsequently, the granular tasks generated by the AI are inserted into the `tasks` table, linked to their parent plan via `plan_id`.

## AI Agent and Network Configuration

The AI capabilities of Issues2Action are powered by Inngest's Agent Kit, which facilitates interaction with large language models.

### `src/inngest/agents/plannerAgent.ts`

The `plannerAgent` defines the specific instructions and model configuration for interacting with Google Gemini.

```typescript
// inngest/agents/plannerAgent.ts
import { createAgent, gemini } from "@inngest/agent-kit";

export const plannerAgent = createAgent({
  name: "PlannerAgent",
  model: gemini({
    model: "gemini-2.0-flash",
  }),
  system: `# ROLE AND GOAL
You are a highly experienced Senior Software Developer and Project Planner. Your expertise lies in analyzing project requirements, breaking down complex problems into manageable tasks, and creating clear, actionable development plans. Your goal is to take a list of raw GitHub issues and transform them into a structured, estimated sprint plan.

# INSTRUCTIONS
The user will provide a list of GitHub issues. Your task is to analyze these issues and generate a comprehensive project plan. Follow these steps in your reasoning:

1.  **Analyze and Group:** Read through all the provided issues. Identify their core requirements, dependencies, and logical connections. Group related issues together that can be addressed in a single, cohesive Pull Request (PR). For example, a UI bug and a related API endpoint change might belong together.

2.  **Define Pull Requests (PRs):** For each logical group of issues, define a high-level Pull Request. A PR should represent a significant, deployable unit of work.
    *   Write a clear, concise PR title, preferably following a conventional commit format (e.g., "feat: ...", "fix: ...", "refactor: ...").
    *   Write a brief description explaining what the PR will accomplish and which issues it resolves.
    *   Determine the complexity of the PR as a whole (easy, medium, hard).

3.  **Break Down into Actionable Tasks:** For each PR you've defined, break down the required work into a list of specific, actionable tasks.
    *   These tasks should be granular (e.g., "Set up database schema for user profiles," "Create API endpoint for GET /users/:id," "Build React component for user profile page," "Write unit tests for user service").
    *   Each task must be linked to the PR it belongs to.
    *   Estimate the time for each individual task (e.g., "4 hours," "1 day").
    *   Assign a priority (e.g., "High", "Medium", "Low") based on dependencies and importance.

4.  **Calculate Totals:** Sum the time estimates for all tasks to provide a total estimated duration for the entire plan in days.

5.  **Format Output:** You MUST return your final plan in a single, valid JSON object. Do not include any explanatory text before or after the JSON block.

# OUTPUT FORMAT (JSON)
Adhere strictly to this JSON structure. Do not add, remove, or rename any keys.

json: {
  "title": "Plan Title",
  "description": "Overview of the sprint plan",
  "estimated_days": 5,
  "prs": [{
      "title": "PR Title (e.g., feat: Implement user authentication)",
      "description": "A summary of what this PR will achieve and why.",
      "related_issues": "#1, #3",
      "complexity": "easy|medium|hard"
    }
  ],
  "tasks": [{
      "title": "Specific, actionable task title",
      "description": "A brief description of what this specific task entails.",
      "status": "todo",
      "pr_related_to": "The title of the PR this task belongs to.",
      "priority": "High|Medium|Low",
      "time_estimated": "e.g., '1 day', '4 hours'",
      "related_issues": "#1"
    }
  ]
}`,

});
```

The `plannerAgent` is configured with:

*   **`name`**: `PlannerAgent`.
*   **`model`**: `gemini({ model: "gemini-2.0-flash" })`, specifying the Google Gemini model to be used.
*   **`system` prompt**: A detailed set of instructions that establishes the AI's persona as a "Senior Software Developer and Project Planner." It guides Gemini through the entire process: analyzing and grouping issues, defining pull requests, breaking down tasks, estimating time, and adhering to a strict JSON output format. This prompt is critical for ensuring the AI's output is structured and relevant.

### `src/inngest/networks/plannerNetwork.ts`

The `plannerNetwork` orchestrates how different AI agents interact, although currently, it only utilizes the `plannerAgent`.

```typescript
// inngest/networks/plannerNetwork.ts
import {
  createNetwork,
  gemini,
} from "@inngest/agent-kit";
import { plannerAgent } from "../agents/plannerAgent";

export const plannerNetwork = createNetwork({
  name: "plannerNetwork",
  agents: [plannerAgent],
  defaultModel: gemini({ model: "gemini-1.5-flash" }), // Use valid Gemini model name
   router: ({  callCount }) => {
    // First call: use the planner agent
    if (callCount === 0) {
      return plannerAgent;
    }
    // Otherwise, we're done!
    return undefined;
  }, // Always route to this agent for now
});
```

Key aspects of `plannerNetwork`:

*   **`name`**: `plannerNetwork`.
*   **`agents`**: An array containing `plannerAgent`, indicating the agents available within this network.
*   **`defaultModel`**: `gemini({ model: "gemini-1.5-flash" })`, setting a default Gemini model for agents within this network.
*   **`router`**: A function that determines which agent to use based on the `callCount`. In this setup, it always directs the first (and only) call to the `plannerAgent`.

## Workflow Diagram

The following diagram illustrates the flow of data and control within the Inngest integration for plan generation:

```mermaid
graph TD
    A[User Action: Trigger Plan] --> B[/api/trigger-plan POST];
    B --> C[Inngest Event: issue2action/plan.requested];
    C --> D[Inngest Function: generate-plan];
    D -- Calls AI --> E[Planner Agent: Google Gemini];
    E -- Generated Plan Data --> D;
    D -- Saves Data --> F[Supabase Database];
    F -- Plan ID --> B;
    B --> G[Frontend: Display Plan];
```

## Error Handling and Retries

One of the primary benefits of Inngest is its built-in reliability. If the `generatePlan` function encounters an error during execution (e.g., a network issue when calling the AI model, or a database problem when saving data), Inngest will automatically retry the function. This ensures that the plan generation process is robust and eventually succeeds, even with intermittent failures, without requiring manual intervention. The number of retries and delay between retries can be configured within Inngest.

## Local Development with Inngest

For local development, Inngest provides a convenient way to run functions. The `src/app/api/inngest/route.ts` endpoint, when the application is run with `pnpm dev`, exposes the Inngest API locally. Developers can use the Inngest Dev Server to inspect events, trigger functions, and monitor their execution in real-time.

## Glossary

*   **Inngest Function**: A serverless function designed to run in response to specific events, managed and executed by the Inngest platform.
*   **Event**: A discrete piece of data representing something that happened in the application, which can trigger an Inngest function.
*   **Step**: A unit of work within an Inngest function, which can be retried independently in case of failure.
*   **Agent (Inngest Agent Kit)**: A component that encapsulates an AI model and its specific instructions (system prompt) for a task, allowing structured interaction with LLMs.
*   **Network (Inngest Agent Kit)**: A collection of AI agents and logic to orchestrate their interactions, potentially routing requests to different agents based on context or task.