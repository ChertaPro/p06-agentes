# Phase 1 — Distributed prototype with Ray (15%)

## Purpose

Ray Core is used as a temporary middleware scaffold so you can understand the application problem before spending most of your effort constructing infrastructure.

Tasks, actors, object references, resource scheduling, concurrency, and runtime failure behavior may make the first version much shorter than the later native implementation. That difference is intentional.

The question is not only:

> Can Ray solve this?

It is also:

> What did Ray have to do for this apparently simple application code to work across processes or machines?

## Required Phase 1 artifacts

### 1. Working Ray prototype

The prototype must implement the minimum functional contract for the selected topic and demonstrate genuine distributed execution over multiple workers/processes where the domain allows it.

### 2. Architecture diagram

The diagram must show your logical application components and the important Ray/runtime components on which those components depend.

### 3. Behavioral/API contract

Define the externally visible operations and important outcomes without encoding Ray-specific internals into the contract.

For example, clients should depend on concepts such as:

- submit job
- query job
- store object
- read object
- send message
- search documents

rather than concepts such as:

- call actor named X
- read ObjectRef Y

unless those concepts are genuinely part of the problem domain.

### 4. Middleware dependency map

For every important distributed requirement, identify what currently provides it.

A typical map may look like:

| Requirement | Phase 1 mechanism | Question for the native redesign |
|---|---|---|
| remote execution | Ray task | What explicit worker protocol is needed? |
| stateful worker | Ray actor | Which process owns the state and how is it recovered? |
| scheduling | Ray runtime | Does this application need dynamic scheduling at all? |
| remote result | ObjectRef | Is a job ID + result store sufficient? |
| membership | Ray runtime | Registry, static bootstrap, gossip, DHT, coordinator? |
| retry | Ray/runtime policy | What are the operation’s real retry semantics? |
| resource assignment | Ray logical resources | Which resource constraints matter to this domain? |
| monitoring | Ray/runtime observability | What evidence must the native design expose? |

### 5. Initial experiment

Phase 1 must include at least one controlled failure, concurrency, or workload experiment. The purpose is to reveal runtime behavior before you remove the runtime.

Useful examples include worker crash, slow task, concurrent submissions, lost/failed work, or saturation.

## Phase 1 exit gate

Before crossing the Ray boundary, you must be able to answer:

- What problem does my application solve?
- What externally visible behavior must survive the redesign?
- Which behavior currently comes from my code?
- Which behavior currently comes from Ray?
- Which failure semantics did I observe rather than assume?

The behavioral contract is then frozen unless a later change is explicitly justified.

## Ray removal boundary

After Phase 1, Ray is prohibited as a runtime dependency for the final-project implementation.

Ray may still be cited in the report or used as an architectural comparison. It may not silently return through another component that delegates the core distributed behavior back to Ray.

The goal is not to reproduce all of Ray.

Ask:

> Which distributed capabilities does this particular application actually need?

A specialized native solution will normally implement far fewer capabilities than a general-purpose distributed runtime. That is a feature of the exercise, not a deficiency.