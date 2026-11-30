---
title: Deploying sandboxed, remote agents in Kubernetes
date: 2026-11-30
tags:
  - agentic-engineering
  - kubernetes
  - platform-engineering
  - advent-of-word-2026
---
I have been experimenting with deploying remote coding agents at work - I have a primary use case that I'm using as a proof-of-concept. The idea is simple: every new agent session gets a bunch of files pre-populated in the session and the user can iterate with the coding agent working with the files to build a final thing. The use case is quite restricted and hence perfect to start with.

While reading about how various solutions approach solving the problem of sandboxing and durability in cloud agents, I realised there are two approaches, each solving a unique problem, but these are often described in an overlapping manner.
## Approach 1: Everything in a box - agent-substrate and microVMs
The first idea is to package the agent, its memory and the file system into a box and run it in a restricted environment - often a sandboxed Kubernetes pod or a micro virtual machine. Agent Substrate is a Kubernetes setup which provides sandboxed durable agents by packaging everything into an entity called _actor_. Actors run on kernel-safe isolation provided by gVisor - a Linux-like API that prevents the actor from executing dangerous operations on the host OS. Durability is ensured by snapshotting the filesystem and state to a persistent store like S3.

Firecracker is another sandboxing mechanism which provides hardware-level isolation. Solutions like Docker Sandboxes put the agent and surrounding features like the filesystem and the OS in a container which runs in a microVM, thus isolating the workload and preventing any bad syscalls from the agent.
## Approach 2: Agent/harness decoupled from the sandbox
If you think of most use cases, the harness itself is not dangerous. The risk is introduced when the agent is handed tools like filesystem access and OS syscalls, e.g. `rm` or `exec`. Why not sandbox only this part of the setup? That's the idea of this approach.

You run the agent as a simple prompt agent, e.g. `Agent` with a simple system prompt in `kagent` which runs Pydantic's agent loop. Then you provide sandboxed workspaces for the agent to work with and expose an API that the agent uses to interact with the workspace. This API could be an MCP server or a mapped API through regular RPC.

Agents built on CloudFlare run this way - the agent itself is a durable object and it receives a sandbox computer, which is a throwaway workspace which is secure. Solutions in this approach use microVMs like Firecracker to host only the workspaces instead of the entire agent setup.

