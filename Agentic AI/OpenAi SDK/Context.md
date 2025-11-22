Perfect — you’re looking at the **Context** section of the [OpenAI Agents JS SDK](https://openai.github.io/openai-agents-js/guides/agents/) guide, which describes how to _pass external state or dependencies_ into your agent so it can use them intelligently during execution. Let’s break it down in depth, since this part is subtle but powerful.

---

### 🧩 What “Context” Means Here

When you create an `Agent` in the OpenAI Agents SDK, you can parameterize it with **context and output types** like this:

```ts
const agent = new Agent<TContext, TOutput>(...)
```

Here:

- `TContext` is your **context object type** (think: the “world” the agent lives in).
    
- `TOutput` is what the agent returns (e.g., a string, JSON object, etc.).
    

So `context` is basically a **dependency injection container** — a structured object that holds:

- Runtime data (like `userId`, permissions, or configs),
    
- References to helper functions (like `fetchPurchases()`),
    
- Anything you want your agent or tools to access _during execution_.
    

It gets passed automatically into every stage of the agent’s lifecycle — tools, guardrails, handoffs, and more.

---

### ⚙️ How Context is Injected

When you call the `run()` function to execute an agent, you can pass in a context object:

```ts
const result = await run(agent, "Find me a new pair of running shoes", {
  context: { uid: 'abc', isProUser: true, fetchPurchases: async () => [] },
});
```

That `context` object is then made available everywhere inside that agent’s workflow — including:

- The `instructions` (if they’re dynamic functions),
    
- Every tool’s `execute()` function,
    
- Guardrails,
    
- Handoffs,
    
- And other lifecycle events.
    

Essentially, the context is **the shared state of the world** for one agent run.

---

### 🧠 Example Breakdown

From the doc:

```ts
interface Purchase {
  id: string;
  uid: string;
  deliveryStatus: string;
}

interface UserContext {
  uid: string;
  isProUser: boolean;
  fetchPurchases(): Promise<Purchase[]>;
}

const agent = new Agent<UserContext>({
  name: 'Personal shopper',
  instructions: 'Recommend products the user will love.',
});
```

Then when running:

```ts
const result = await run(agent, "Find me a new pair of running shoes", {
  context: {
    uid: 'abc',
    isProUser: true,
    fetchPurchases: async () => []
  },
});
```

Here’s what’s happening:

- You **typed your agent** with a `UserContext`.
    
- You provided that context when running the agent.
    
- Inside your tools or dynamic instructions, you can now safely access:
    
    ```ts
    runContext.context.uid
    runContext.context.fetchPurchases()
    ```
    
    — because the SDK ensures that the `context` flows everywhere the agent might need it.
    

---

### 🧰 Why It’s Important

Without context, agents would be “stateless” black boxes that only see a user’s message.  
With context, you can:

- Inject session data (like user preferences, DB connections, or active workspace),
    
- Avoid storing global state or hardcoding dependencies,
    
- Make agents reusable and testable,
    
- Enable multi-agent orchestration (each agent can receive the same or different context).
    

This mirrors how dependency injection works in backend frameworks (e.g., Spring, NestJS, etc.).

---

### 🪄 Real Example: Context with Tools

Say you have a database function you want your agent to call:

```ts
const getUserData = tool({
  name: "get_user_data",
  description: "Fetch user data from DB",
  parameters: z.object({ uid: z.string() }),
  async execute({ uid }, context) {
    return await context.db.query("SELECT * FROM users WHERE id = $1", [uid]);
  }
});
```

Notice the `context` argument in the tool’s `execute` — it’s _exactly_ the object you passed when calling `run(agent, ..., { context })`.

That means your tools don’t need to hardcode credentials or connections — they receive them cleanly via context injection.

---

### TL;DR Summary

|Concept|Description|
|---|---|
|**Context**|A structured object containing runtime data and shared dependencies for an agent.|
|**Type Parameter**|Defined as `Agent<TContext, TOutput>` so TypeScript knows what’s inside.|
|**Where It’s Used**|Passed to `run()`, automatically available to tools, guardrails, handoffs, etc.|
|**Analogy**|Like dependency injection in backend systems — provides access to state and services.|
|**Benefit**|Clean, reusable, testable, and composable agent design.|

---
Alright — let’s take the idea of _context_ beyond the toy “user + purchases” example and show how it looks in a **real backend scenario** with a database, cache, and even multi-agent orchestration.

---

### 1. Setting up: a real-world Context type

Let’s say you’re building an AI support assistant.  
Each request should have access to:

- A **database connection** (e.g. Prisma, Postgres client)
    
- A **Redis cache**
    
- **User metadata** (from auth middleware)
    
- A **logger** (so tools and agents can log internally)
    

Here’s what that might look like:

```ts
// context.ts
import type { PrismaClient } from '@prisma/client';
import type { Redis } from 'ioredis';
import type { Logger } from 'pino';

export interface SupportContext {
  db: PrismaClient;
  cache: Redis;
  user: { id: string; role: 'admin' | 'customer' };
  logger: Logger;
}
```

This `SupportContext` becomes the injected dependency object for every agent run.

---

### 2. Creating an agent that uses context

```ts
import { Agent, tool } from '@openai/agents';
import { z } from 'zod';
import type { SupportContext } from './context';

const lookupUser = tool({
  name: 'lookup_user',
  description: 'Get user info from DB or cache',
  parameters: z.object({ userId: z.string() }),
  async execute({ userId }, context: SupportContext) {
    // check cache first
    const cached = await context.cache.get(`user:${userId}`);
    if (cached) return JSON.parse(cached);

    // fallback to DB
    const user = await context.db.user.findUnique({ where: { id: userId } });
    if (user) await context.cache.set(`user:${userId}`, JSON.stringify(user));

    // log access
    context.logger.info(`Fetched user ${userId}`);
    return user ?? { error: 'User not found' };
  },
});

export const supportAgent = new Agent<SupportContext>({
  name: 'Support Assistant',
  instructions: 'Help customers by resolving account issues politely.',
  tools: [lookupUser],
});
```

Here you can see:

- The **tool** receives both its `parameters` and the `context`.
    
- The **context** carries runtime services (db, cache, logger).
    
- No global imports or side effects — this makes agents safe to reuse.
    

---

### 3. Running the agent with real injected context

```ts
import { run } from '@openai/agents';
import { supportAgent } from './support-agent';
import prisma from './prisma';
import redis from './redis';
import logger from './logger';

const result = await run(supportAgent, 'Find info about user 123', {
  context: {
    db: prisma,
    cache: redis,
    user: { id: 'admin-001', role: 'admin' },
    logger,
  },
});
```

Now every tool, guardrail, and subagent within that run will see the same context object.

---

### 4. Extending this into a multi-agent setup

If you’re orchestrating multiple agents, the same context type can be shared so that agents can coordinate safely.

```ts
const billingAgent = new Agent<SupportContext>({
  name: 'Billing Specialist',
  instructions: 'Handle billing inquiries.',
  tools: [lookupUser],
});

const triageAgent = new Agent<SupportContext>({
  name: 'Triage Agent',
  instructions: `
Identify if the user's problem is billing or account-related.
If billing, hand off to the billing agent.
Otherwise, use the support agent.`,
  handoffs: [billingAgent, supportAgent],
});
```

When you run `triageAgent`, the SDK forwards the **same context** to whichever sub-agent or tool executes.  
That’s dependency injection for your whole agent network.

---

### 5. Why this matters

This pattern:

- Centralizes runtime dependencies (no hidden globals).
    
- Makes testing trivial (mock the `context` object).
    
- Allows you to manage **scoped state** — per request, per user, or per session.
    
- Enables hierarchical multi-agent systems that share infrastructure.
    

---

### 1. Why mocking context matters

Agents often depend on external systems:

- Database (`context.db`)
    
- Cache (`context.cache`)
    
- API clients (`context.http`)
    

You don’t want your tests to touch those.  
Instead, you can supply **mock versions** of the context — plain JavaScript objects that simulate the same shape but with fake behavior.

---

### 2. Example: unit-testing the `lookupUser` tool

Let’s reuse the earlier example where a tool fetched users from DB or cache.

#### The tool

```ts
const lookupUser = tool({
  name: 'lookup_user',
  description: 'Get user info from DB or cache',
  parameters: z.object({ userId: z.string() }),
  async execute({ userId }, context: SupportContext) {
    const cached = await context.cache.get(`user:${userId}`);
    if (cached) return JSON.parse(cached);
    const user = await context.db.user.findUnique({ where: { id: userId } });
    if (user) await context.cache.set(`user:${userId}`, JSON.stringify(user));
    return user ?? { error: 'User not found' };
  },
});
```

#### The test

Using a typical Jest (or Vitest) setup:

```ts
import { run } from '@openai/agents';
import { supportAgent } from '../src/support-agent'; // the one with lookupUser

describe('lookup_user tool', () => {
  it('fetches user from cache when available', async () => {
    const fakeCache = {
      get: vi.fn().mockResolvedValue(JSON.stringify({ id: '123', name: 'Testy' })),
      set: vi.fn(),
    };
    const fakeDb = {
      user: { findUnique: vi.fn() },
    };

    const result = await run(supportAgent, 'lookup_user 123', {
      context: {
        db: fakeDb,
        cache: fakeCache,
        user: { id: 'admin', role: 'admin' },
        logger: { info: vi.fn() },
      },
    });

    expect(fakeCache.get).toHaveBeenCalledWith('user:123');
    expect(fakeDb.user.findUnique).not.toHaveBeenCalled();
    expect(result).toEqual(expect.objectContaining({ id: '123', name: 'Testy' }));
  });

  it('falls back to DB when cache miss occurs', async () => {
    const fakeCache = {
      get: vi.fn().mockResolvedValue(null),
      set: vi.fn(),
    };
    const fakeDb = {
      user: { findUnique: vi.fn().mockResolvedValue({ id: '999', name: 'BackupUser' }) },
    };

    const result = await run(supportAgent, 'lookup_user 999', {
      context: {
        db: fakeDb,
        cache: fakeCache,
        user: { id: 'admin', role: 'admin' },
        logger: { info: vi.fn() },
      },
    });

    expect(fakeDb.user.findUnique).toHaveBeenCalledWith({ where: { id: '999' } });
    expect(fakeCache.set).toHaveBeenCalled();
    expect(result.name).toBe('BackupUser');
  });
});
```

---

### 3. You’re not testing OpenAI models here

Note: unit tests like this don’t actually call the LLM.  
They verify your **tool logic**, **context propagation**, and **integration boundaries**.  
For actual LLM output testing (e.g. structured output correctness), you’d use **snapshot tests** or **mocked completions** with the `mockModel` pattern.

---

### 4. Mocking the LLM itself (optional)

If you want to test the _entire agent pipeline_ without hitting OpenAI:

```ts
import { Agent } from '@openai/agents';

const mockModel = {
  invoke: vi.fn().mockResolvedValue("Mocked model output"),
};

const testAgent = new Agent({
  name: 'mock-test',
  instructions: 'Return mock output',
  model: mockModel,
});

const result = await run(testAgent, 'Say hello', {
  context: { logger: console },
});

expect(result).toBe("Mocked model output");
```

This ensures your agent orchestration logic (e.g. calling `run()`, context flow) is valid without any external API dependency.

---

### 5. Takeaway structure

In tests, you’ll usually follow this pattern:

|Stage|What you do|
|---|---|
|Arrange|Create mock context (fake DB/cache/logger)|
|Act|Run your agent/tool with that context|
|Assert|Verify tool behavior, context propagation, output type|

This separation is clean because **context injection replaces globals**.  
That’s what makes the Agents SDK scalable for large systems — every dependency is explicit.

---

Would you like me to show how to write **integration tests** (multi-agent handoff flow using shared context) next? It’s the next logical level after this.