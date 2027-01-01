---
author: Thomas Kunnumpurath
title: "I Sell Agent Meshes. Here's Why You Probably Shouldn't Build One Yet."
date: 1/1/2027
category: "Engineering"
headerImage: i-sell-agent-meshes-heres-why-you-probably-shouldnt-build-one-yet.png
layout: blog
---

Part of my job is helping enterprises deploy Solace Agent Mesh. So it usually surprises people when I look at their architecture diagram during a discovery call and tell them to delete six of their eight planned agents.

Yet I keep having the same conversation with smart teams across banking, airlines, and manufacturing. They walk me through a whiteboard full of boxes—a Triage Agent, a Planner Agent, a Lookup Agent, a Policy Agent, a Formatter Agent—wired together as a peer-to-peer multi-agent system. Then I ask three questions: Does one team own all of them? Do they run in the same framework? Do they call the same set of internal APIs? Most of the time, the answer to all three is yes. My advice isn't to buy a mesh. It's to build one agent and wrap those APIs as MCP servers.

## We Already Bought This Mistake in 2016

If this feels familiar, it's because we ran this exact experiment a decade ago with microservices.

From 2008 to 2017, I led messaging middleware at Deutsche Bank, keeping real-time trading systems running across infrastructure handling millions of messages per second. From the middleware seat, you get an unfiltered view of every architectural trend because the operational wreckage lands in your queue. Starting around 2016, I watched teams carve working monoliths into dozens of tiny services before they had any organizational reason to split them.

Turning an in-process method call into a network hop didn't make the trade faster or help the business ship quicker. What changed was the failure mode. A compiler check became a schema mismatch. A clean stack trace became a debugging session across four teams' logs. Retry logic compounded under load. The business paid a permanent tax in latency and operational toil just to own a diagram that looked modern.

Single-agent workflows dressed up as multi-agent systems are the same mistake in newer packaging. The incentives haven't shifted: architects get impressive diagrams, vendors get more nodes and traffic to meter, and engineering teams inherit distributed-systems headaches before proving a single workflow delivers value.

## When a Boundary Actually Earns Its Keep

To be clear, I'm not anti-microservices, and I'm certainly not anti-multi-agent. I learned the difference the practical way.

When I moved to Capital One in 2017 to lead a greenfield team on AWS, we built microservices deliberately—and those boundaries paid off. Our GoLang API layer handled external fintech partner onboarding, where fast iteration and clean integration contracts mattered most. Our Java Spring Boot services enforced real-time credit card controls, where strict regulatory demands and fault isolation left zero room for shortcuts. Those services earned separate deployment units because they had different consumers, runtimes, and blast radii.

The same line shows up when you actually build with today's agent stacks instead of reading slideware. When I examined deploying LangGraph and LangSmith on AWS—evaluating options across EKS, Fargate, and Bedrock AgentCore—the boundary between *internal orchestration* and *distributed agent collaboration* was unmistakable. Inside one app, modeling reasoning steps as typed nodes in a state graph makes complete sense: deterministic routing, shared state, fast local debugging, one pipeline. Turning each node into a networked agent speaking A2A buys almost no capability—just latency, serialization overhead, auth friction, and a harder eval loop.

## Adopt MCP Without Hesitation

Among the teams actually shipping production AI right now, a pragmatic split is taking hold: adopt MCP immediately, and defer A2A until you earn it.

Wrapping internal capabilities as MCP servers is the highest-return integration work available today. Whether it's a legacy ERP lookup, an inventory API, a ticketing workflow, or an observability query, placing it behind an MCP interface forces explicit schemas, clear descriptions, and scoped permissions. You capture that value with a *single* agent on day one. Better still, MCP doesn't lock you into an orchestration framework. Swap your agent runtime six months from now—or split one agent into three later—and every MCP server stays intact.

Here is the progression worth putting in front of your next design review:

```text
Premature (skip this):
  [Triage Agent] <--A2A--> [Lookup Agent] <--A2A--> [Format Agent]
    (same team, repo, and runtime — distributed tax, zero gain)

Start here (highest ROI):
  [Single Orchestrator Agent]
       ├── MCP ──> [Orders API Server]
       ├── MCP ──> [Policy Rules Server]
       └── MCP ──> [Ticketing Server]

Graduate here only when boundaries are real:
  [Team A: Ops Agent] <--A2A / Event Mesh--> [Team B: Finance Agent]
       └── MCP ──> [Ops Tools]                    └── MCP ──> [Ledger Tools]
```

Clean contracts age well. Premature network topologies don't.

## The Three-Boundary Test for A2A

So when have you outgrown a single agent with MCP tools and earned A2A—plus the event mesh underneath? Run your design through three boundary tests. Multi-agent networking makes sense once you answer *yes* to at least one:

1. **A real team boundary.** Different engineering teams own, release, and carry the pager for separate agents. Sharing one repository or deploy cycle slows both sides down.
2. **A framework or runtime boundary.** One capability runs in LangGraph on your cloud stack, another lives inside a SaaS vendor's platform, and a third sits near legacy Java, Go, or edge systems. Flattening them into one process means rewriting working software.
3. **An organizational or trust boundary.** Calls cross business units, regulatory scopes, or company lines requiring independent authentication, granular auditability, and strict failure isolation.

Fail all three tests and you don't have a multi-agent problem. You have a prompt-and-tool design problem wearing distributed-systems clothing. Collapse the boxes into one orchestrator, enforce crisp MCP contracts, measure end-to-end reliability, and ship.

When you *do* cross one of those boundaries, A2A and an event mesh stop being hype and become operational necessities. Dynamic discovery, decoupled routing, guaranteed delivery, and cross-runtime audit trails are genuine distributed-systems problems—the exact ones we built Solace Agent Mesh to solve. The operative word is *when*, not *before*.

## Why "Not Yet" Is the Harder Call

Few vendors tell you to wait. Saying "build the simple thing first" won't expand a contract overnight, and it rarely wins architecture-review theater. Saying "not yet" takes more conviction than drawing ten hexagons on a slide.

Across twenty years of building and running enterprise systems, the teams I respect most aren't the ones that shipped the fanciest topology first. They're the ones that invested in boring, durable boundaries—typed APIs, clean event contracts, and now MCP servers—and waited until real organizational friction demanded another network layer.

Build the single agent that works. Wrap your tools in MCP so they stay portable. Save the agent mesh for the day your organization genuinely outgrows one process. When that day arrives, you'll be glad you earned it.