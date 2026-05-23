# H418 Manifesto

**For a web where humans, agents, and services can coexist without a central gatekeeper.**

---

## Why H418 exists

The web is entering a new phase.

For years, websites mostly had to distinguish between humans and simple bots. That world is gone. Today, automated agents can browse, click, read, summarize, fill forms, purchase, scrape, message, and act across the web at enormous scale.

Some of these agents are useful.  
Some are abusive.  
Most are hard to distinguish from one another.

The old answer was CAPTCHA.

CAPTCHA asks:

> “Can you prove you are human?”

But this question is becoming less useful.

AI systems can solve visual puzzles. Browser automation can mimic interaction. CAPTCHA farms can outsource human attention. And increasingly, legitimate users may actually want agents to act on their behalf.

So the better question is not:

> “Are you human?”

The better question is:

> “Does this action carry accountable intent, fresh reputation, or non-trivial cost?”

H418 is an attempt to build that missing layer.

---

## What H418 is

H418 is a lightweight, decentralized protocol for reducing abusive automation on the web.

It lets websites and APIs ask clients for a proof before serving sensitive or high-risk requests.

That proof may include:

- a fresh challenge response,
- proof of work,
- a signed client identity,
- a declared agent intent,
- short-lived credentials of recent good behavior,
- credentials earned on other participating services.

H418 does not require a central server.  
H418 does not require a global identity provider.  
H418 does not require a database on the server.  
H418 does not try to create a universal human score.

Instead, H418 uses short-lived, signed credentials that are stored by the client and verified by servers.

---

## Why the name H418

HTTP 418 is the famous “I’m a teapot” status code.

It is playful, memorable, and intentionally unusual.

H418 borrows that spirit.

When a server responds with H418, it is saying:

> “I am not going to serve this request as-is. Bring a valid proof.”

In production, H418 can also be represented through compatible HTTP statuses like `403` or `429`, while still using H418 headers and payloads.

The name is symbolic. The protocol is practical.

---

## The problem with central human verification

A centralized “human verification” layer for the web would be dangerous.

It could become:

- a global identity checkpoint,
- a tracking network,
- a censorship layer,
- a monopoly over access,
- a single point of failure,
- a new dependency for every website and user.

We do not want a web where one company, one government, one browser, one blockchain, or one identity provider decides who is allowed to act.

H418 is designed around a different principle:

> Verification should be local. Credentials should be portable. Trust should not be centralized.

---

## Core principles

### 1. No central gatekeeper

H418 must work without a central authority.

Each server can issue its own credentials.  
Each server can verify credentials presented by clients.  
Each server can make its own decision.

There is no global reputation server.

---

### 2. No server-side reputation database required

A service should be able to adopt H418 without operating a user reputation database.

In the MVP model, reputation is held by the client as signed, short-lived credentials.

The server signs what it has observed.  
The client stores the credential.  
The client presents it later.  
The server verifies the signature.

This makes adoption much easier for websites, APIs, and reverse proxies.

---

### 3. Ephemeral reputation, not permanent identity

H418 does not aim to create a permanent universal score.

Reputation should be:

- short-lived,
- scoped,
- signed,
- renewable,
- bound to a client public key,
- useful for reducing friction,
- insufficient for permanent identity.

The goal is not to label a person forever.

The goal is to know whether a recent request has enough fresh evidence to be served safely.

---

### 4. Clients carry their credentials

In H418, the client carries signed credentials.

A browser extension, agent, or future native browser wallet can store credentials locally.

A client may present credentials when challenged by a server.

The client cannot forge them because they are signed by issuers.  
The client cannot use someone else’s credential without the matching private key.

This makes reputation portable without making it centralized.

---

### 5. Public key discovery, not trusted issuer lists

Every participating server can publish its public verification key at a well-known endpoint.

For example:

```http
GET /.well-known/h418-policy
```

This allows other servers to verify whether a credential was really signed by its claimed issuer.

But verifying a signature is not the same as trusting the issuer.

H418 separates:

```text
validity:
  Is this credential cryptographically valid?

value:
  How much should this credential matter for this request?
```

MVP H418 does not require `trusted_issuers`.

External credentials may help, but only within strict caps.

---

### 6. External reputation is a boost, not a passport

A client may bring credentials earned elsewhere.

For example, a browser extension may present the top three most relevant credentials from other services.

This is useful as a signal of non-newness:

> “This key has recently behaved well elsewhere.”

But external credentials must not become a universal passport.

In the H418 MVP:

- external credentials are capped,
- one issuer cannot dominate the score,
- many fake issuers cannot bypass local proof,
- external credentials can reduce friction,
- external credentials cannot replace local challenge for risky actions.

Local proof still matters.

---

### 7. Own credentials matter most

A credential issued by the same server that is now verifying it is the strongest signal.

If `forum.example` previously issued a short-lived credential to a client, and the client returns with that credential, `forum.example` can verify its own signature.

No database is required.

This enables rolling reputation:

```text
visit 1:
  pass challenge
  receive score 10 credential

visit 2:
  present score 10 credential
  pass lighter challenge
  receive score 20 credential

visit 3:
  present score 20 credential
  receive lower friction
```

The server remembers nothing.  
The signed credential carries the state.

---

### 8. Automation is not the enemy

H418 is not anti-agent.

Some automation is useful, legitimate, and user-directed.

The goal is not to block all agents.  
The goal is to make automated action accountable, scoped, and rate-limited.

An agent should be able to declare:

```json
{
  "actor": "agent",
  "purpose": "summarize_for_user",
  "max_requests": 3,
  "store_content": false
}
```

A website should then be able to decide:

- allow,
- challenge,
- limit,
- route to an agent API,
- deny.

The web needs a way to distinguish cooperative agents from abusive automation.

H418 provides a starting point.

---

### 9. Cost should scale with risk

Not every request needs a challenge.

Reading a public page is not the same as creating accounts, posting comments, sending messages, purchasing limited goods, or scraping large datasets.

H418 supports adaptive friction:

```text
low-risk request:
  allow

unknown client:
  light challenge

new client on sensitive route:
  proof of work

known client with fresh own credential:
  lower friction

agent with declared intent:
  scoped access

suspicious request:
  harder challenge or deny
```

The goal is not to punish normal users.  
The goal is to make abuse expensive.

---

### 10. Privacy must be a first-class design constraint

Portable credentials can reveal where a user has been.

Therefore, H418 clients must support privacy controls.

A browser extension should allow modes such as:

- ask before sharing credentials,
- share only with selected sites,
- share only generic credentials,
- never share external credentials,
- use site-specific identities.

The user should control what is presented.

H418 should reduce abuse without creating a surveillance layer.

---

## How H418 works at a high level

### First visit

```text
1. Client requests a protected resource.
2. Server returns an H418 challenge.
3. Client signs the challenge and solves required proof.
4. Server verifies the proof.
5. Server allows the request.
6. Server issues a short-lived signed credential.
7. Client stores the credential locally.
```

---

### Returning to the same server

```text
1. Client returns with a credential issued by that server.
2. Server verifies its own signature.
3. Server applies lower friction.
4. Server may issue a refreshed credential.
```

---

### Visiting a new server

```text
1. Client receives a new H418 challenge.
2. Client presents top N relevant external credentials.
3. Server verifies issuer keys through public key discovery.
4. Server applies a capped external boost.
5. Server still requires local proof if needed.
6. Server may issue its own local credential.
```

---

## What H418 is not

H418 is not a CAPTCHA replacement in the narrow sense.

H418 is not a global identity system.

H418 is not a universal reputation network.

H418 is not a blockchain requirement.

H418 is not a guarantee that a user is human.

H418 is not a silver bullet against all abuse.

H418 is a protocol for adding portable, local, cryptographic friction to web automation.

---

## Why no database in the MVP

Databases increase adoption friction.

Many websites do not want to operate a new reputation service.  
Many API gateways should be able to deploy protection at the edge.  
Many communities need something lighter than a full anti-abuse platform.

The H418 MVP is designed so that a server only needs:

- a private key,
- a public key,
- route policies,
- scoring rules,
- optional in-memory cache.

Everything else is carried by the client as signed credentials.

This makes H418 suitable for:

- Express middleware,
- Nginx/OpenResty plugin,
- reverse proxies,
- small communities,
- static-adjacent sites,
- independent developers,
- agent-access APIs.

---

## Initial building blocks

The first H418 ecosystem should provide:

### `h418-express`

Middleware for Node.js and Express.

### `h418-nginx`

A lightweight Nginx/OpenResty gateway plugin.

### `h418-extension`

A Chrome and Firefox browser extension that understands H418.

### `h418-core`

A shared protocol library for credentials, signatures, challenges, proof of work, and scoring.

---

## The browser extension

Until browsers support H418 natively, users need a lightweight extension.

The extension should:

- generate a client keypair,
- store signed credentials,
- detect H418 challenges,
- solve proof of work,
- sign challenges,
- select top N credentials,
- ask for user consent when needed,
- retry requests,
- capture new credentials.

In the future, this functionality could move into browsers, password managers, operating systems, or user-controlled agents.

---

## The role of proof of work

Proof of work is not the heart of H418.

It is a fallback.

It helps make brand-new, anonymous, high-volume requests more expensive.

But H418 should not rely only on burning CPU.

The stronger idea is:

> Fresh, scoped, signed credentials should reduce friction. Unknown or risky behavior should pay a cost.

---

## The role of agents

Agents should not have to pretend to be humans.

A cooperative agent should be able to say:

> “I am an agent. I am acting for this purpose. I request this scope. I accept these limits.”

H418 can help create a web where agent traffic becomes more explicit, negotiated, and accountable.

Not all agents should be blocked.

But agents should not get unlimited, silent, anonymous access by default.

---

## The security model

H418 relies on several simple protections:

- server-signed challenges,
- short challenge expiry,
- client public/private keys,
- signed credential presentations,
- credential subject binding,
- issuer public key discovery,
- short-lived credentials,
- capped external reputation,
- route-specific scoring,
- proof of work fallback,
- optional replay cache.

The MVP intentionally does not solve everything.

Hard problems such as perfect replay protection, durable bans, revocation, rollback prevention, and global abuse sharing require server-side state or additional infrastructure.

H418 starts with the lightest useful layer.

---

## The adoption thesis

H418 can spread because it is deployable in small pieces.

A website can install Express middleware.  
A server admin can install an Nginx plugin.  
A user can install a browser extension.  
An agent can implement the protocol directly.  
A service can publish its public key.  
A community can start issuing credentials.

No one needs permission from a central authority.

---

## The social contract

H418 is built around a simple social contract:

For users:

> You should not have to prove your identity to the whole internet just to browse and participate.

For websites:

> You should be able to ask for stronger proof before serving risky or expensive requests.

For agents:

> You should be able to act openly, with declared intent and scoped access.

For the web:

> Trust should be local, portable, and cryptographic — not centralized.

---

## What success looks like

H418 succeeds if:

- small communities can reduce spam without centralized CAPTCHA,
- independent websites can protect themselves without a reputation database,
- good users face less repeated friction,
- agents can declare intent instead of hiding,
- bad automation becomes more expensive,
- credentials remain user-held,
- no single party controls access to the web.

---

## The principle

The core principle of H418 is:

> Do not prove that you are human.  
> Prove that this action has fresh, accountable, non-trivial context.

That context may come from a local proof.  
It may come from recent credentials.  
It may come from declared intent.  
It may come from cost.  
It may come from a combination of all of them.

But it should not come from a central gatekeeper.

---

## Call to build

The web needs a new primitive.

Not another CAPTCHA.  
Not a global identity provider.  
Not a bot war hidden behind proprietary walls.

We need an open, lightweight, decentralized way to negotiate trust and friction between clients, agents, and servers.

H418 is a proposal for that primitive.

Let’s build a web where access is not controlled by one gate, but negotiated through open proofs, local policy, and user-held credentials.

**H418.org**
