# Advanced AI-assisted Development

[AI-Assisted Coding Path](https://app.pluralsight.com/learning-paths/4ccabe1e-91ee-45eb-95a0-6224e0f35bdd)  

[Advanced AI-assisted Development - Michael Perry](https://app.pluralsight.com/ilx/video-courses/advanced-ai-assisted-development/course-overview)

1. Managing Context
2. Build Agents
3. Orchestrationg Workflows and processes
4. Automating the software development lifecycle

# Summary

- The role of the development team shifts from writing code to maintaining software factories
- Transition from using AI as a software contributor to leading a AI-assisted development team
- Focus on techniques and NOT tools, because the tools evolve too rapidly

---

##  [Chain Agents Together](https://app.pluralsight.com/ilx/video-courses/abc09662-ba46-4266-9dd1-40ebc4d4d67b/2d6afe5e-c214-4e75-879a-7eda69af2794/60867d3a-5536-459f-b7bb-5157d878b459)  

In this flow agents are chained one after the other. However, one of the most important 
and useful consideration here is that a `Unit Tests Agent (UTA)` can be used 
to `control and limit` the amount of code that is generated at each iteration.
The `UTA` guarantees that only the code that is sufficient to pass a `human-readable test`
is written, therefore avoiding or at least limiting the possibility of `AI slop`.

1. Loose high-level textual description by a human being
2. The User Story Agent (USA) generates a User Story according to the business and teams rules 
3. The Specification Agent (SA) generates a specification such as a Entity Relational Data File from the US according to the technical rules
4. The EF-A-EG (Entity Framework Agent for Entities Genertation)
5. `Unit Tests Agent (UTA)`: this is a gate as the AI chain will write just enough code to make the test pass!
6. What about a `Integration Tests Agent (ITA)`

---

## [Define an Agent -Demo](https://app.pluralsight.com/ilx/video-courses/abc09662-ba46-4266-9dd1-40ebc4d4d67b/2d6afe5e-c214-4e75-879a-7eda69af2794/ae140518-0f59-48a6-85f6-8cbde1992fb9)  

---

## Design Custom Agents and Modes

[What is an Agent?](https://app.pluralsight.com/ilx/video-courses/abc09662-ba46-4266-9dd1-40ebc4d4d67b/2d6afe5e-c214-4e75-879a-7eda69af2794/2e4e1600-29f5-4a6e-81eb-1c49e385ccb4)  

- an agent is instructions with access to tools, such as RAG and MCP servers
- an agent is the Unit Of Work for an AI-based solution
- each agent runs in its own isolated session, so that context can be controlled
- agents will be chained to form a pipeline

## Agents that you normally need

> Planning role 

1. An agent to write User Stories - the focus of this agent is the business problem
2. An agent to write technical specifications from those User Stories- the focus of this agent is the technical solution

> Testing role 

1. An agent to write Unit Test
2. An agent to write Integration Test

> Coding role 

Separate specific coding functions into separate specialized agents, 
some specific to the the technology stack of choice.
These agents may also depend on the team's preference and cunture
and may need to change over time to keep up with the changing needs
of the team and the project.

The Agent should be designed by or with the co-operation of the people who have the strongest expertise in the specific technical area.

> Taste and Discernment CANNOT be taught to an Agent!
> Taste trumps technical knowledge; taste is opinion informed by experience 
> Discernment is the ability to tell two solution apart and figure out which is the bast for a case; it is expertise built by practice

1. Agent to design EF entities
2. Agent to design Databses migrations
3. Agent to design Services
4. Agent to design APIs
5. Agent to design state management
6. Agent to design UI components within a selected UI framework
7. etc..

---

# Context Management

## Managing Context

[Context Management Strategy](https://app.pluralsight.com/ilx/video-courses/abc09662-ba46-4266-9dd1-40ebc4d4d67b/2d9bf3ce-1c64-4138-a466-6b8672c5b1a0/7c515fdf-24a9-4f09-a783-825938fdb5e7)  

- context is valuable and limited; it must be managed well
- keep the comntext narrow and controlled

| Goal | Technique |
| ----------------------------- | ---------------------------- |
| Ensure complete information   | Fill the bucket              |
| Prevent incorrect information | Avoid context poisoning      |
| Use specific information      | Inject focused documentation |
| Constrain to team decisions   | Record project culture       |

---

# [Record project culture](https://app.pluralsight.com/ilx/video-courses/abc09662-ba46-4266-9dd1-40ebc4d4d67b/2d9bf3ce-1c64-4138-a466-6b8672c5b1a0/964d7f2d-cb21-48c2-8467-04ec12dbba76)  

- create a rulebook document that records cases and decisions that are in accordance to the team's rules and standards
- create this document iteratively with the use of the AI
- the rulebook document must be periodically reviewed as they may change over time
- the rulebook document can be at the teams's level or the project level, the latter is best as it applies to a team working on a project
- the rulebook document represents project-specific constraints in most cases 

---

# [Inject focused documentation](https://app.pluralsight.com/ilx/video-courses/abc09662-ba46-4266-9dd1-40ebc4d4d67b/2d9bf3ce-1c64-4138-a466-6b8672c5b1a0/fd546f9a-b7ef-46ad-ae6c-de6fe26daa45)  

- bring foccussed documentation into teh context for better results
- use MCP Server for documentation such as `context7` to reach out to the most up-to-date docs
- in the prompt, skill, etc. make sure the MCP server is flagged

Otherwise LLMs may return out-of-date suggestions based on their knowledge at teh cut-off date.

---

# [Avoid Context Poisoning](https://app.pluralsight.com/ilx/video-courses/abc09662-ba46-4266-9dd1-40ebc4d4d67b/2d9bf3ce-1c64-4138-a466-6b8672c5b1a0/6e5f0d6e-84ce-41fc-9750-d44cbf3f6108)  

Prevent incorect information from enetring the cotext.

In the context:

- give specifics details 
- give specifics guidance
- start a new session with erroneous information removed or with a clean summary from the old session
- the best option is always to start from scratch

---

# [Fill the bucket](https://app.pluralsight.com/ilx/video-courses/abc09662-ba46-4266-9dd1-40ebc4d4d67b/2d9bf3ce-1c64-4138-a466-6b8672c5b1a0/73951fd7-c8f0-4510-ac3a-10b679a8ea04)  

## Iterate between AK mode and PLAN mode

- select ask mode
- use the LLM to fill the bucket, i..e. exploring a prarticular problem with the code base / architecture
- ask the model to provide implementation options to solve a particular problem
- after reviewing the options select one and ask the agent to produce a step-by-step summary implementation plan
- start a NEW session to clear the context
- swicth to plan mode
- crete an implementatin plan fom the step-by-step summary implementation plan
- switch backl to ask mode to REVIEW the implementation plan
- REVIEW the steps of the implementation plan
- ask specific questions

##

---
