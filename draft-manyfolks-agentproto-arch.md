---
title: "Architecture for AI Agent Communications on the Internet"
abbrev: "AgentProto Arch"
category: info

docname: draft-manyfolks-agentproto-arch-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Applications and Real-Time"
workgroup: "Agent Communication Protocols"
keyword:
 - AI
 - Agent Protocols
 - Agentic
venue:
  group: "Agent Communication Protocols"
  type: "Working Group"
  mail: "agentproto@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/agentproto"
  github: "jdrosen/draft-rosenberg-agentproto-requirements"

author:
  -
    fullname: "Jonathan Rosenberg"
    organization: jdrosen.net
    email: "jdrosen@jdrosen.net"
  -
    ins: Z. Sarker
    name: Zaheduzzaman Sarker
    organization: Nokia
    email: zaheduzzaman.sarker@nokia.com
  -
    fullname: Tirumaleswar Reddy
    organization: Nokia
    email: k.tirumaleswar_reddy@nokia.com
  -
    name: Kehan Yao
    organization: China Mobile
    email: yaokehan@chinamobile.com
  -
    name: Dapeng Liu
    organization: Alibaba
    email: max.ldp@alibaba-inc.com
  -
    name: Suresh Krishnan
    organization: Cisco
    email: suresh.krishnan@gmail.com

  -
    name: Hesham Moussa
    organization: Huawei Canada
    email: hesham.moussa@huawei.com

  -
    name: Arashmid Akhavain
    organization: Huawei Canada
    email: arashmid.akhavain@huawei.com

normative:

informative:

  A2A:
    title: "Agent2Agent Protocol Specification"
    author:
      - org: Google
    target: https://a2a-protocol.org/v0.2.5/specification/
    date: 2025
  MCP:
    title: "Model Context Protocol"
    author:
      - org: Anthropic
    target: https://modelcontextprotocol.io/specification
    date: 2024

  anthropic-context-def:
    title: "Effective Context Engineering for AI Agents"
    author:
      - org: Anthropic
    target: https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
    date: 2025

  OTEL:
    title: "OpenTelemetry Specification"
    author:
      - org: OpenTelemetry
    target: https://opentelemetry.io/docs/specs/otel/
    date: 2024

  W3C-TRACE-CONTEXT:
    title: "Trace Context"
    author:
      - org: W3C
    target: https://www.w3.org/TR/trace-context/
    date: 2021


  RFC3261:

  I-D.rosenberg-aiproto-framework:

  I-D.agentic-ai-usecases-requirements:

  I-D.rosenberg-aiproto-a2t:

  RFC8693:

  RFC9420:

  RFC9457:

  RFC3550:

  I-D.ietf-wimse-aims:

  I-D.ietf-wimse-workload-creds:

  I-D.ietf-oauth-identity-chaining:

  I-D.ietf-oauth-transaction-tokens:


--- abstract

This document defines the terminology and architecture for AI agent communications protocols over the Internet. It provides the foundational architectural elements for the Agent Communications Protocol (ACP) - also known as agentproto - a new protocol to be developed in the IETF. ACP enables communication between user agent clients and AI agents, between AI Agents and other AI Agents, or between AI Agents and tools. All three of these interaction patterns - and the many use cases therein - require a session-like protocol which handles lifecycle management, including creation, modification, deletion and so on - along with the exchange of input and output. These session-like associations can be extremely long lived - running for hours or even days - and span multiple IP hosts used by both the principal and by the agent. They can also be highly intermittent with asynchronous responses. All of these mean a new type of protocol is needed.



--- middle

# Introduction {#intro}

The widespread usage of AI Agents on the Internet has introduced new forms of networked communications. User agent clients connect to AI agents running elsewhere, AI agents communicate with other AI agents, and AI agents communicate with tools. All three of these interaction patterns - and the many use cases therein - require a session-like protocol which handles lifecycle management, including creation, modification, deletion and so on - along with the exchange of input and output. These session-like associations can be extremely long lived - running for hours or even days - and span multiple IP hosts used by both the principal and by the agent. They can also be highly intermittent with asynchronous responses. All of these mean a new type of protocol is needed.

These differ from the type of sessions created by the Session Initiation Protocol (SIP) [RFC3261], which are shorter lived and work between a single IP host for each participant.

This document introduces concepts, terminology, reference architecture and protocol functional blocks for ACP, which manages agentic dialogs. An agentic dialog is defined as a session between two parties - a principal whose role is to provide input to, and receive output from, an agent - and the agent, which is running a process which has properties which are agentic in nature. The agentic properties that are relevant here are (1) conversational continuity, and (2) driven by natural language in each direction. These concepts are discussed in more detail in this document.

This document breaks ACP down into three functional blocks - agentic dialog management, authorization and delegation, and identity management. As a session-like protocol, ACP rides on top of transport protocols. This document identifies requirements of these transport protocols to aid in their selection.

The use cases and requirements that drive this architecture are described in
{{I-D.agentic-ai-usecases-requirements}} and {{I-D.rosenberg-aiproto-framework}}. The wire formats and protocol elements of the agent communication protocol are outside the scope of this document. This document describes the functional
decomposition of the reference architecture.

MCP {{MCP}} and A2A {{A2A}} are application-layer protocols
maintained by the Linux Foundation. They use IETF protocols such as HTTP,
OAuth 2.0, and TLS. MCP addresses agent-to-tool interactions, and A2A
addresses agent-to-agent interactions. The agent communication protocol in
this architecture is intended to be usable by these protocols through
well-defined extension points, not to replace them.

# Terminology {#terminology}


AI Agent:
: A software system that uses AI models to complete a task on behalf of a
  principal - which can be a user or another AI agent.

Principal:
: An entity whose role is to provide input to, and receive output from, an agent.
The principal can be a human user (as in the user agent to AI agent case noted above), but the principal can also be an AI agent - as in the A2A case.

Original Principal:
: The user, organization, or workload whose authority started a chain of delegation. Every agentic dialog in the chain acts on its behalf. No hop replaces or removes it. It may be identified by a pseudonym that only the issuer of the chain can resolve.

User:
: A human being who plays the role of the principal. In this document, the word "user" always implies a human being.


Agent:
: An entity whose role is to receive input from a principal, use it to augment its context, and based on an intelligent processing of that context, generate output to be returned to the principal. Typically, an agent is an AI Agent, but ACP doesn't preclude a human from playing that role. For this reason, the ACP protocol uses the term "agent" instead of "AI Agent".

Task:
: A unit of work submitted by a principal to an agent, typically expressed through the input provided to the agent which describes the task to be done. In some agentic dialogs, the task may evolve throughout its lifetime. In other agent dialogs, such as that used for communications between an AI agent and a tool, there may be just one. In other agentic dialogs, there is no real notion of task - it's just a conversation. An agentic dialog may therefore contain zero or more tasks.


Context:
: Context is central to the concept of AI Agents. There are many definitions on the Internet. Anthropic defines it as "the set of tokens included when sampling from a large-language model (LLM)." {{anthropic-context-def}}. The goal of ACP is to exchange the input from the principal to allow the agent to manage context, and the output from inference of that context. The context itself is invisible to ACP.

LLM Context:
: Same as context. We used the adjective "LLM" in front of context to help differentiate LLM context from dialog context.

Agentic Dialog:
: An association between two parties - a principal whose role is to provide input to, and receive output from, an agent - and the agent, which is running a process which has properties which are agentic in nature and result in the maintenance of LLM context. The agentic properties that are relevant here are (1) conversational continuity, and (2) driven by natural language in each direction. An agentic dialog is associated with the LLM context it builds. ACP doesn't define how the agent maintains the LLM context; it merely allows for the establishment of an agentic dialog and exchange of data which allows the agent to do so.

Input:
: Information provided by the principal, which is used to drive the operation of the agent. In simplest terms, this is the stuff that the principal types or speaks to the AI agent, e.g., "I want to book a trip to Maui" or "That sounds like a good idea but what is the weather like that time of year?".

Output:
: The information produced by the agent which are meant to be conveyed to the principal. There are three distinct forms of output - response, information, and progress.

Response Output:
: This is the portion of the output which is meant to be shown to the user, and is what the user needs to know to decide their next input. For example, "I've booked that trip for you. Do you need a car too?". The output can of course constitute any modality.

Information Output:
: This is the portion of the output which helps the principal understand what the agent has done, but is not necessarily required for them to compose their input. This includes tool call summaries, reasoning, sub-agent invocations, and so on. Information output is content that the agent used to build its local context but is not necessary for the principal to know.

Progress:
: This is the portion of the output that provides updates on work to the principal. This includes token counts, time elapsed, usage progress, and so on. Progress output is informational in nature, like information output, but it has the important distinction that it is not data the agent used to build its LLM context. As a result, it is almost always generated by the agent harness and not the LLM itself.


Dialog Context:
: Dialog context refers to the state maintained by, and exchanged via, the ACP protocol. Each agentic dialog is associated 1-1 with an instance of dialog context. The dialog context is the set of information that is required for the operation of the protocol itself. It includes protocol identifiers (such as the Agentic Dialog Identifier (ADID)), lifecycle state, the identity of the principal, typed relationships to other dialogs, identities of the principals in any delegation chain, the URI for the agent, supported modalities, start time, and correlation metadata for the log, such as the identifiers and positions of log entries. It may also include commitments to the log, such as hashes, that let participants check that they hold the same log without exchanging its content. The dialog context does not include the content of the log, and is distinct from LLM context.

Log:
: The append-only sequence of input from the principal and output (response, information and progress) from the agent. The log includes data across all modalities, including real-time voice and video, along with text, images and structured data. Its content is application state held by the participants. The protocol carries the content without interpreting it, and keeps the metadata of each entry in the dialog context.

Agentic Dialog Identifier (ADID):
: An identifier which identifies an agentic dialog and the context associated with it. This identifier survives network interruption or change.


Modality:
: A category of data exchanged in an agentic dialog, such as text, audio, image, video or structured data.

Progress Signaling:
: The act of providing progress output from the agent to the principal.


Administrative Domain:
: A set of entities, such as agents, tools, and principals, that are
subject to a common authorization policy and a common authority.

Agent Identity:
: Identity information associated with an AI agent, distinct from the
  identity of the user on whose behalf it acts, and used for
  authentication, authorization, and accountability.


Delegation:
: The act of an AI agent requesting another AI agent to execute a task on
  its behalf.

Typed Relationship:
: A directed association between agentic dialogs, recorded by a participant, that identifies how they relate. A typed relationship identifies the ADIDs of the related dialogs and a relationship type, and may include the identity of the party on whose behalf the delegating dialog acts. It is correlation metadata and does not itself confer authorization or prove that a delegation occurred.

Tool:
: A service invoked by an AI agent to retrieve data or perform operations.
  A tool is not necessarily an AI agent. However, in some cases a tool can be session-oriented in nature.

Trust Boundary:
: A boundary between administrative domains.

Linked Dialog:
: An agentic dialog that a participant opens because of another agentic dialog, such as for delegation or at a trust boundary. It has its own ADID and dialog context. The participant that opens it records a typed relationship to the dialog that caused it.

Intermediary:
: An entity that forwards ACP messages between a client and a server without taking part in the agentic dialog, such as a relay or proxy. An intermediary preserves the ADID and does not create agentic dialogs.

Mediator:
: A participant that joins agentic dialogs on either side of it, such as a gateway that translates between protocols or a gateway at a trust boundary. A mediator is a principal in one agentic dialog and an agent in another, and opens linked dialogs.

Message:
: A discrete unit of communication exchanged between the principal and agent






# Interaction Pattern

ACP targets three distinct interaction patterns:

~~~
+-------------+
| User /      |
| Principal   |
+------+------+
 (ACP) |
       v
+-------------+        +--------+
|  Agent (A)  |------->|  Tool  |
+------+------+ (ACP,  +--------+
  (ACP)|         other)
       V
+-------------+        +--------+
|  Agent (B)  |------->|  Tool  |
+------+------+ (ACP,  +--------+
                 other)
~~~

## User Agent to AI Agent

In this interaction pattern, a human user (which we'll just refer to as a user) is sitting in front of a desktop application, mobile application, or web application providing a user interface for engaging with an AI agent. The AI agent runs elsewhere - on a server - different from the user agent. In this pattern, the user agent is really a "thin client" of sorts -  passing information from the user to the AI Agent, and passing information from the AI Agent to the user. This communications protocol would pass user messages, AI agent responses, meta-data like token usage, sub-agent spawns and completions, and so on. If the AI agent supports voice input and spoken output, the communications protocol would pass real-time voice information back and forth as well.  Basically - all of the information needed to render the UI.

If the user agent is a thick desktop application, the communications protocol is from the user's desktop to the AI agent on the server. In a mobile app, it is from their mobile app to the AI agent on the server. If the user agent is a web application, it is most likely from the web server to the server on which the AI agent is running.

This interaction pattern is different from how desktop AI agents like Claude work today. Those have the AI agent running co-resident with the user interface. There is communications with a server elsewhere, but it takes the form of model invocation and tool invocation.

When the vendor of the AI agent is the same as the vendor of the user agent, there is not necessarily a need for standardized protocols between them. However, standardized protocols can be helpful in cases when the user agent is an embedded device made by a different vendor than the one making AI agents. For example, consider a case where a user has a smart speaker (similar to Amazon Alexa). However, the smart speaker is made by one vendor (say, Bose, who makes such devices), and the desire is to allow the smart speaker to connect with AI agents made by many vendors - Anthropic, OpenAI, Google, or even B2B AI agents. In this kind of case, when the cardinality of AI agent vendors is high, there is a strong need for a standardized protocol here.

## AI Agent to a Session Oriented Tool

In this interaction pattern, an AI agent is running somewhere - a user's desktop, or perhaps on a server. The AI agent wishes to invoke a tool. However, this tool is not just a simple one that performs a request/response transaction. Examples of a simple input and output tool would be a traditional REST API, or a tool that is exposed through the A2T (Agent to Tool) protocol [I-D.rosenberg-aiproto-a2t]. These are transactional, stateless API calls. There is no session - nothing long lived.

However, there are cases where the tool itself is session oriented. The primary example is the Model Context Protocol (MCP) which is session oriented. The tool might also be agentic in nature - taking structured data as input, providing it ultimately as output, but requiring interaction with the user back and forth in order to fulfill the request.

## AI Agent to AI Agent

In this interaction pattern, two AI agents are running in different places. Perhaps they are made by different vendors but running in the same domain. An example might be an enterprise running AI agents from a CRM vendor, which communicate with AI agents made by a provisioning system vendor. They may be in different domains. Or they may be distinct agents made by the same vendor, split up into separate agents on different servers for reasons of scale or isolation.

This is the core interaction pattern for A2A {A2A}.



# Core Concept: Agentic Dialog

When we look at all of the interaction patterns, there is a common theme which runs through all of them - the notion of a long-lived association between two entities, with a growing context window as the interaction progresses, with a defined start and eventual finish. That's a mouthful, so we propose a specific name for this - an agentic dialog.

An agentic dialog is defined as an association between two parties - a principal whose role is to provide input to, and receive output from, an agent - and the agent, which is running a process which has properties which are agentic in nature. The agentic properties that are relevant here are (1) conversational continuity, and (2) driven by natural language in each direction.

A dialog may involve zero or more tasks. A task is not a protocol object that must exist for every dialog; it is a descriptive unit of work that may be explicit, evolving, or absent.

The principal can be a human user (as in the user agent to AI agent case noted above), but the principal can also be an AI agent - as in the A2A case. The agent is typically an AI Agent, but it could be another human,  with that human being receiving the input and providing output. In this way, the term "agent" defined here refers strictly to the role in the protocol, which can be fulfilled by a human agent, an AI agent, or even traditional software. Indeed, in the A2T case, the agent might be a piece of software which supports only a small amount of conversational capability.

The agentic dialog is facilitated by a protocol, which runs between a client (acting on behalf of the principal) and a server (acting on behalf of the agent). These distinctions are important, because the protocol needs to communicate information which is sometimes relevant only to the client (such as an identifier for the agentic dialog), and sometimes information relevant only to the principal - such as the text that is communicated. This layering is similar to how other Internet protocols operate, e.g, email - which has distinct concepts of envelope (meant for the mail agent) and the body (relevant for the recipient).

The pairwise agentic dialog is the baseline model used throughout this document. Unless otherwise stated, the definitions, architectural properties, and functional decomposition described herein apply to this model. These descriptions do not preclude optional support for shared multi-party dialogs, as discussed in {{multi-party}}.

## Definitional Properties

An agentic dialog is distinct from typical protocol sessions - like a SIP dialog -  because of two key properties.

### Conversational Continuity

Conversational continuity means that, as far as the principal is concerned, the output generated by the agent appears as if any output has propertly taken into account all of the prior inputs and outputs shared between them. Typically, this is accomplished through LLM context that is built on the agent. The agent initializes its LLM context at the start of the dialog - perhaps even reusing a prior LLM context - and as the dialog progresses, the LLM context evolves as the principal provides input, and the LLM performs inference. The LLM context may be compacted if it gets too long, but the compaction serves the primary purpose of preserving continuity - retaining what is important so that, to the principal, it is almost as if there was no compaction or loss of information.

The LLM context is used by the agent to determine how to satisfy the needs of the principal as specified via input. Those needs may evolve over time.

As such, each agentic dialog is associated with the LLM context which it feeds, and is fed by. The protocol has no constraints on how an agent associates the agentic dialog with LLM context. Indeed, an agent could decide to reuse LLM context across agentic dialogs, at its discretion.


### Driven by Natural Language

In an agentic dialog, the input from the principal to the agent, and output from the agent back to the principal, contain natural language, in written, audio, video, or image form, or even structured data. We use the term "natural language" pretty loosely here. If a user is talking to an AI agent to modify an image, the user might send the image they want modified. This image is a form of "natural language" in our definition. The notion here is that it is processed according to a human or human-like understanding of why the image is being sent. The same is true for structured data - for example a piece of software. The agent may generate a Java file, and send it back to the principal. The information being shared is structured - it is source code - but it is understood as code for a specific purpose based on the context of the conversation.

This means that a protocol for managing agentic dialogs needs to be able to convey these various forms of content in both directions.

## Additional Properties

Agentic dialogs have other properties which are impactful on the protocol.

### It has a Start

Perhaps obvious but worth stating. The agentic dialog has a start. This start is the point at which the dialog context and LLM context are both initialized. The LLM context may not be initialized as empty; the agent might use the identity of the principal to add personalization. Or, it may be a coding agent which reads an agents.md file to initialize what it is doing. It might read system instructions. For the agent to behave properly, it needs to be told that a particular agentic dialog is starting. The log is, however, initialized as empty.

### It may be Long Lived

The agentic dialog may last a really long time. By "last" we mean that the dialog context which is its defining property, may continue to exist and be accessible by the principal for long periods of time.

One example is an agentic dialog between a principal and agent that is used for a therapy session. A human user is connected to a client on their desktop; the server is running an AI agent which acts as a virtual therapist. The agentic dialog continues for months.

### Input can be Intermittent

The input from the principal can be intermittent. As an example, consider a user that is using a coding agent, and they have a period of activity where they are typing at it and getting responses, and then they head to bed at some point. The user comes back in the morning to continue the agentic dialog.

In this case, if the user's the client was on their desktop, and the agent was an AI agent on a server in a cloud somewhere, there is no user input (and potentially no AI Agent output) throughout the entire evening, and no data transmitted from the users' home network towards the Internet through the evening.

This means the protocol needs to account for alternating periods of activity and quiesence. And, because the agentic dialog can be long-lived, the actual IP host which is acting as the client or the server might change over the lifecycle of the agentic dialog.

### Output can be Delayed

The output from the agent could arrive a long time after the input has been sent. Anyone who has used a coding agent is familiar with this - it can sometimes take many minutes before the first response is returned.

### It Might or Might Not End

Agentic dialogs can have a formal end, in which case it is not possible for the principal to contribute further to it. If an agentic dialog ends but is actually resumable, it hasnt really ended. Since the agent takes ownership for continued maintenance of both the dialog and LLM context, it needs the ability to declare that it is no longer supporting this context, and ending the dialog. Similarly, a principal should be able to say "I'm done" giving permission for the agent to immediately delete the context associated with the agentic dialog.

### Output can be Asynchronous

In early chatbots, each user input created a single user output, resulting in a simple turn-by-turn model of a conversation.

Modern AI Agents can invoke tools that include background activities. As a result, a single principal input might generate any number of agent outputs, and some of those outputs can come seconds, minutes, or even hours after the initial input.

This complicates the protocol significantly. If the agent needs to generate a response, and that response comes long after the request which triggered it, the server cannot assume the client is still running on the same IP host. Historically, IP protocols have solved for these use cases with webhooks, requiring the client to run its own HTTP server.

### Agents are Identified by a URI

When a principal establishes an agentic dialog with an agent, it is attempting to do so to a particular agent, identified by a URI. The usage of a URI allows an administrative domain to have as many agents as it likes. One can imagine a vendor having different agents with different personas - a contact center AI agent which handles sales vs. support, or a virtual knowledge worker from Salesforce that handles accounting vs. one that handles legal issues. Different agents may be distinct through differing LLM model, instructions, prompts, guardrails and other aspects of the harness which define its behavior. How they differ is up to implementations and not defined by ACP.

When the principal connects to the agent through its client to initiate an agentic dialog, the client provides the URI of the agent it is connecting to. How the principal obtained that URI is outside the scope of the protocol, and could come through provisioning, hyperlinks, or discovery techniques.


### Client vs Principal and Server vs. Agent

There is a distinction between the principal and the client. The principal exists outside of the protocol; the role of the protocol is to collect input from the principal, and to provide output back to the principal. In traditional protocols we'd use the word "user" to represent the human driving the protocol, and not "principal". However, that terminology doesn't work here because the principal can be an AI agent which is not a human being. The word "principal" is agnostic to whether it is a human being or an AI Agent. The software element - and it is a piece of traditional software implementing ACP - is called the client.

In the same way, the "agent" exists outside of the protocol as well. It is an AI agent, though it could be a human being. The server is the piece of software - also traditional software - which implements ACP and is responsible for funneling information to and from the AI Agent.

This distinction is important because it helps us understand how to properly layer the system.


### ACP Manages Dialog Context - not LLM Context {#dialog-context-holder}

The ACP protocol is not directly transmitting LLM context. The naive way to think about LLM context is that it is just a growing log that concatenates each piece of input sent from principal to agent, and each output from agent to principal. If that were true, there would be no distinction between the dialog context and LLM context. But, this is not the case.

Firstly, the LLM context is usually initialized with system instructions, which are never seen by the principal and never need to be seen by them. These are never transmitted on the wire by ACP, and do not form part of the dialog context. Similarly, if an agent loads a skill, the skill details are added to the context. However, those details are not transmitted over the wire by ACP, nor are they added to the dialog context. The dialog context would just indicate that the skill was loaded. Indeed, skills might be considered proprietary and it is an explicit goal of the vendor of the agent to not send them to anyone who uses the agent!

What ACP does exchange, is input and output. Input is information the principal wishes to send to the agent, and output is information the agent wishes to send to the principal. The input and output are appended to form the log. The dialog context records the metadata of each log entry, not its content.

ACP doesn't define how the agent evolves the LLM context based on the input, nor does it define how the output from the agent is funnelled into ACP. This means that ACP is seeing just the "on-the-wire" exchange, and that exchange is stored in the log. The dialog context is associated 1-1 with the agentic dialog. However, the mapping of an agentic dialog to the LLM context is a matter of local implementation.

The distinction between LLM context and dialog context also aligns with the distinction between server and agent. The LLM context is a core property of the agent, NOT of the server, whereas the dialog context is a property of the protocol endpoints, and not of the agent behind them. Which endpoint holds the authoritative copy of the dialog context is a role in the protocol. It is typically the server, but it can be the client, for example when the principal's and agent's interests differ and the principal does not want the agent's side to be the only record. In ACP,  we are conveying information to and from the agent on the server, but the LLM context lives with the agent. The protocol will concern itself with technical conveyance issues necessary to make sure both client and server have an aligned view of the dialog context. But, how that dialog context is related to the LLM context is a matter of local implementation.

### Log Content is Opaque to ACP

The actual text, image, or video that form the input and output that build up the log are not actually processed by ACP. To ACP, they are opaque. ACP only cares about the meta-data of each log entry - identifiers, timestamps, and so on - in order to support exchange, synchronization, recovery and rehydration. A good analogy is the RTP protocol [RFC3550], which doesn't care about the payloads it conveys - it just conveys them. The actual content matters to the agent - and more specifically - the LLM - which runs inference on it to comprehend and respond. ACP just wants to move the data around.


### Output Isnt Just the Response

The output has three distinct elements:

* Responses: This is the output of the agent which needs to be rendered to the principal for them to make a decision on what to do next. Examples include text responses, like "I've booked that trip for you, do you need a car?", images - such as a photo of a hotel or a rendered image from an image-generation agent, real-time voice - used by live agents that interact with principals over real-time voice, common in contact center applications for example, real-time video - an emerging output modality used by agents that are represented by talking-heads, able to move their mouths, make facial expressions and so on. Of course, it also includes structured data - for example a JSON object or HTML page.

* Information: This is the output of the agent which is useful for the principal to know, and is used by the agent as part of its LLM context - but is not necessarily essential for the principal to observe in order to determine their next input. Examples of this include tool calls, sub-agent invocations, and reasoning.

* Progress: Whereas information output is generated by the LLM and fed back into the agents internal context, progress is data generated by the harness and is useful to understand status. This includes token counts, turn durations, and costs.

It is important to note that a piece of output in the dialog context is not necessarily exactly the same as what the agent adds to LLM context. For example, the agent may apply obfuscation to sensitive tool call results. Or, it may simplify the tool call output to facilitate comprehension by the principal, by omitting unimportant fields (a trace ID for example).



# Network Architecture Diagram {#network-arch}

From these properties, we can draw a network architecture diagram which describes the entities between which ACP works.

~~~
{::include arch.md}
~~~

The principal accesses the agent through one or more distinct clients over the lifetime of a specific agentic dialog. The notion of "distinct" here is that they can reside on different IP hosts. As noted in the examples above, in an A2A use case, the client might be on a virtual compute node A with a specific IP today, and then tomorrow the principal (an AI agent in this case) resumes the dialog from a different virtual compute node B with a different IP.

In the same way, a particular named agent - and any instance of an agentic dialog created with that agent - can be accessed through a multiplicity of distinct servers - each of which is on a distinct host.

ACP, as an on-the-wire protocol, runs over an IP network between the clients and servers.

The ACP protocol is fundamentally two-party - it is between a principal and an agent. More complex topologies are supported by cascading together multiple independent agentic dialogs. For example, a user might connect to a an agent for banking, and that agent connects to a second agent for a mortgage quote. In this case, there are two distinct agentic dialogs, two independent instances of ACP. They are correlated through delegated identities, the typed relationships each agent records between the dialogs it takes part in, and the correlation mechanisms described in this document. Within an administrative domain, the chain of ADIDs may be passed from one dialog to the next. Across a trust boundary, it stays in the domain where it originated ({{trust-boundaries}}).

The clients and servers exist on IP hosts. The agent in the picture is conceptual in nature, and is not an IP host. It might be a human, but most often is an AI agent composed of a harness and LLM, building and using context fed by the input received from the server.


# Functional Decomposition

We can think about the ACP protocol as have three core building blocks.

~~~
+----------------------------------------------------------------+
|                Agent Communication Protocol                    |
|                                                                |
| +------------------+ +------------------+ +------------------+ |
| | Agentic Dialog   | | Authorization    | | Identity         | |
| | Management       | | and Delegation   | | Management       | |
| |                  | |                  | |                  | |
| | - Identifier     | | - Delegation     | | - Roles          | |
| | - Lifecycle      | | - Authorization  | | - Principal      | |
| | - Exchange       | | - Decision point | |   identity       | |
| | - Recovery       | |                  | | - Credential     | |
| |                  | |                  | |   reference      | |
| +--------+---------+ +---------+--------+ +---------+--------+ |
|                         Dialog Context                         |
+----------------------------------------------------------------+
                                |
                                v
+----------------------------------------------------------------+
|                          Transport                             |
|  - Multiplexed Streams                                         |
|  - Per-stream Semantics                                        |
|  - Connection continuity (Connection ID, TLS resumption)       |
|  - Protocols: HTTP, QUIC, WebTransport, WebRTC, MoQT           |
+----------------------------------------------------------------+
                                 |
                                 v
+----------------------------------------------------------------+
|                       Security                                 |
|  - Channel Protection                                          |
|  - Mutual Authentication                                       |
|  - Protocol: TLS 1.3, WIT/WPT                                  |
+----------------------------------------------------------------+
~~~

## Agentic Dialog Management {#dialog}

Agentic dialog management is the central role of the protocol.

Its role is to identify an agentic dialog, to provide lifecycle management for it, to exchange input and output that form the log, and to allow the agentic dialog to continue through the failure of clients, servers and network throughout its lifecycle. It can work within a single trust domain, or across trust domains.

It is the building block that allows a dialog context to remain recognizable over multiple hops, over time,
and across transport connections.

### Agentic Dialog Identifier and Correlation {#dialog-id}

Every agentic dialog is required to have an agentic dialog identifier (ADID). The identifier is required to:

- correlate all messages that belong to the agentic dialog, in each direction
- survive the loss or replacement of a transport connection, so that the
  agentic dialog is not tied to a TCP connection, QUIC connection, or TLS
  association;
- be usable by an entity to link to distinct agentic dialogs, where one is triggered based on the other - for example, in sub-agent delegation.


The dialog identifier should be a UUID, unique in space and time, and unguessable. Knowledge of an ADID provides no information whatsoever about the agentic dialog. Knowledge of the ADID is also insufficient for a client to connect to the server and access the agentic dialog in any way - the client must also authenticate itself, and be authorized for such access.

The ADID provides a persistent reference to the agentic dialog and its associated Dialog Context instance. The Dialog Context, including its identity, correlation, and delegation metadata, is maintained independently of individual transport connections and server instances to support dialog continuity and recovery. The mechanisms for storing, locating, and recovering Dialog Context are implementation-specific. Knowledge of an ADID does not imply authorization to access or modify the associated Dialog Context.


### Typed Dialog Relationships {#relationships}

Independently maintained agentic dialogs may be correlated for different purposes. A typed relationship is a directed association between distinct dialogs, identified by their respective ADIDs and labeled with a relationship type. Such relationships may be maintained as part of the Dialog Context metadata and selectively disclosed.

The ADID-Delegation-Chain described in {{delegation}} represents one form of typed correlation, expressing a sequence of delegated-from relationships. The immediate relationship associates a delegated dialog with the dialog from which the delegation originated, while the associated principal identity and authorization semantics remain as defined in the delegation mechanism.

Other potential relationship types include:

- continuation-of: the dialog continues the work of the referenced dialog, for example after a handoff, or carries updates on its outcome after it ended. It does not by itself assert termination of the referenced dialog.
- replaces: the dialog supersedes the referenced dialog in fulfilling a particular purpose. It is needed only where the referenced dialog cannot continue, since a dialog that survives the failure or replacement of a participant keeps its ADID ({{evolution}}).
- aggregated-from: the dialog combines results from several referenced dialogs. It is delegation from more than one parent. The dialog acts under the authority of each parent separately, and authority from different parents is not combined.

Each relationship type is required to state whether lifecycle events follow it. Cancellation, termination, and revocation of a dialog propagate along delegation relationships to the dialogs delegated from it. They do not propagate along continuation-of, so a continuation can outlive the dialog it continues. This distinction is the one that matters for interoperability, so a baseline needs at least one relationship type of each kind.

A typed relationship is correlation metadata. It does not establish authority, prove that a delegation occurred, or grant access to the referenced dialog. Authority continues to be established by credentials and the constraints in {{delegation}} and {{delegation-chain}}. Possession of a relationship does not authorize resolution of another dialog's context.

~~~
D1: principal <-> delegating agent       ADID: 167
D2: delegating agent <-> delegated agent ADID: 293

D2 metadata:
  delegated-from: 167
  on-behalf-of: Principal

Potential extension examples (asserted independently):
  continuation-of: 167
  replaces: 167
  aggregated-from: 167, 168
~~~
The additional relationship types are illustrative and are not required for initial ACP interoperability.

### Lifecycle

ACP needs to perform lifecycle management, covering:

* Initiation: beginning a new agentic dialog

* Termination: ending an agentic dialog such that it cannot be resumed

* Suspension: Pausing input or output, so that there no longer remains any active transport level connection for exchaging that input or output. Suspension could be time based, or explicitly triggered.

* Resumption: Resuming input or output, requiring (if needed) creation or modification of transport connections to convey the input or output. Resumption also requires protocol agreement on whether the client needs to replay prior input, or whether the server had already processed it.

* Cancellation: cancellation of prior input


Agent interactions are often long-lived, interruption-prone, and delegated across multiple hops. Each agentic dialog is required to have an ADID that survives network interruption or change. If a transport connection is interrupted, an agent uses the ADID to re-associate the existing agentic dialog with the newly formed connection, instead of initiating a new agentic dialog. Of course, proper authentication is also required - knowledge of the ADID is insufficient for the newly formed connection to be associated to the agentic dialog.

Similarly, an agent performing delegation uses the ADID to correlate the agentic dialog it terminates, with the one it initiates.

Agentic Dialogs are defined above any transport protocol connection (TCP connection, QUIC connection) or TLS association. QUIC Connection ID and TLS resumption provide connection-level continuity; they preserve transport and cryptographic state, not agentic dialog state.

### Exchange

ACP allows the principal, through the ACP client, to provide input to the agent, delivered via a server.

The input constitutes many modalities, including voice, video, text (i.e., chat), images, and structured data. These modalities encompass both real-time (video and voice), and non-real-time (text, images, and structured data). In the case of A2A for example, the input might be a piece of text which describes the task to perform - a request to recognize an image, along with the image to recognize.

ACP allows the principal to contribute input at any time, and the agent to provide output at any time.

Output, like input, can contain all modalities. If a principal is providing input via real-time voice, the output might be real-time voice too. However, it can also include progress signaling, such as tool calls or skill loading, to be rendered on a UI.

Not all agents and principals can handle all modalities. For this reason, ACP requires traditional negotiation capabilities, allowing them to be exchanged at the beginning of the agentic dialog.

### Recovery {#recovery}

As noted in {{network-arch}}, ACP needs to handle the fact that the agentic dialog can work even when the client and the server move between IP hosts through the lifetime of the dialog.

Similarly, ACP needs to provide recovery in case any of these hosts should fail during the agentic dialog. This can happen during the exchange of real-time media (e.g., a server fails while receiving the user's voice input), or during the transmission of non-real-time input (the client sends a text message, and the server failed while processing it, but before completion of that processing).

ACP also needs to provide rehydration. If a new client instance starts up in the middle of the dialog, it may need to hydrate any input or output which had been sent or received but not yet made it to any local databases used for storage. Each protocol binding is required either to support rehydration or to state that it does not.

Recovery needs to handle two cases differently.

In a planned move, the server signals that the client should re-attach elsewhere, much like an HTTP/2 GOAWAY. The client resumes the agentic dialog on a new connection with the same ADID, authenticates again, and follows the normal resumption rules. A planned move of the endpoint that holds the authoritative dialog context ({{dialog-context-holder}}) is a hand-off of that role, not a new agentic dialog ({{evolution}}).

After an interruption, the client and server first resynchronize the dialog context, because its state may have changed while they were disconnected. They then establish the outcome of each request that was in flight before deciding whether to resend it. This is possible only if a receiver records that it has taken responsibility for a request before it starts to act on it, and keeps that record for as long as the agentic dialog can resume. A receiver that fails after acting on a request then never reports the request as not received. Taking responsibility for a request does not mean the request has completed.

Requests carry identifiers that let a receiver detect a repeat. A repeated request with the same identifier is not processed again. A request that reuses an identifier for a different operation is refused. If the authoritative endpoint is unreachable, the others suspend actions that depend on unconfirmed state changes, and do not create a new agentic dialog solely because a path or an intermediary failed.


### Dialog Evolution {#evolution}

An agentic dialog can change who takes part in it, and which endpoint holds the authoritative dialog context ({{dialog-context-holder}}), while it runs. The ADID is kept whenever the dialog context survives the change. A new agentic dialog is used only to delegate or isolate work, for work that continues after the dialog has ended, or where the dialog cannot survive the change. The kinds of change, and their effect on the ADID, are:

- An endpoint moves to a new connection or host, in a planned move or after an interruption ({{recovery}}): the ADID is kept.
- A new instance of the same participant takes over, for example after a restart or when the principal moves to another device: the ADID is kept.
- The role of holding the authoritative dialog context moves to another endpoint: the ADID is kept.
- A participant is replaced by a different one, for example a failed mediator by another mediator, or an automated agent by a human agent: the ADID is kept where the replacement continues from the established dialog context. Otherwise the replacement opens a new agentic dialog with a "replaces" relationship ({{relationships}}).
- Work is delegated, or isolated from the dialog: a new linked dialog ({{delegation}}).
- Work continues after the dialog has ended: a new agentic dialog with a "continuation-of" relationship.
- Further participants join, or leave while the dialog continues: only where shared multi-party dialogs are supported ({{multi-party}}).
- The dialog ends: it is terminated, and the ADID is not reused.

The following apply to every change that keeps the ADID:

- Authority does not move with a role. A new instance or a replacement authenticates itself and presents its own authority. As for resumption, knowing the ADID or holding a copy of the dialog context confers none.
- A replacement continues the dialog only if the party that delegated to the participant it replaces has authorized it. A new instance of the same participant continues it only if that participant is still entitled to the work in the dialog, because its assignment can change while its credentials remain valid. The participant that accepts the change checks which case applies.
- A new instance or a replacement receives earlier input or output only after it has been established that it may receive it.
- The other participants learn of the change: which participant now takes part, and that the earlier one no longer does. Authority held only by the earlier participant ends when it leaves.
- Requests in flight at the time of the change follow {{recovery}}: their outcome is established before any of them is sent again.

A participant that takes part in two dialogs, such as a mediator, changes each of them separately, and resuming one does not establish continuity in the other. For each dialog on the far side, its replacement either resumes the dialog, keeping its ADID and re-establishing the authorized correlation to it, or opens a new linked dialog with a "replaces" relationship. The participants on the near side learn which. A dialog that the replacement is not authorized to continue is terminated, and the termination propagates as for cancellation ({{cancellation}}).

Each change is a lifecycle event of the agentic dialog and is recorded in its dialog context. These rules apply to the pairwise baseline, and do not depend on how the multi-party OPEN ISSUE in {{multi-party}} is resolved.

### Structured Error and Progress Signaling {#error-signaling}

ACP is required to carry more than the final output of the agent in each turn. It is required to also convey incremental output, progress updates, checkpoint states, cancellation states, and structured errors usable by an orchestrating peer. Error signaling is required to distinguish transport failure from application failure, authorization failure, policy rejection, timeout, validation failure, and interoperability problems. Progress and liveness notifications are required to be representable independently of final completion so that a peer can tell whether an agent is active, blocked on external input, or waiting in a recoverable state. It is required to ensure that terminal error or cancellation signals are not silently lost if an ordinary data stream fails.

Errors are required to say precisely what could not be established, so that the sender can decide what to do next. In particular, error signaling is required to distinguish:

- a request that failed, a request that was accepted but could not finish, and a request that never ran;
- an authorization decision that could not be determined, such as when the status of a credential cannot be checked, from an authorization that was refused;
- a scope violation, in which the sender holds a valid credential but the request exceeds the authority delegated to it, from other authorization failures;
- a translation failure at a mediator ({{mediators}}), on the request or on the response.

Failures are reported at the layer where they occur. The transport reports transport failures, ACP reports failures of the agentic dialog, and the application protocol, such as MCP or A2A, reports failures of its own operations. Protocol bindings map ACP errors onto their carrier, for example onto problem details {{RFC9457}} for HTTP. An error does not reveal policy details beyond what the sender needs to act.

An agentic dialog can also end normally without the outcome a participant wanted, such as a request that was declined or deferred. That is a result of the agentic dialog, not an error, and the protocol is required to let it be stated as such.

### Cancellation and Interruption {#cancellation}

Agent execution may be interrupted by user/principal action, policy enforcement, higher-priority work, loss of authorization, or dependent-subtask failure. The protocol is required to define explicit application-layer cancellation and interruption signaling, rather than rely on connection teardown at transport protocol layer. Cancellation is required to identify the affected scope, including a single invocation, delegated subtree, or entire agentic dialog. Receiving agents are required to treat cancellation as idempotent and report one of the following outcomes:

- the work stopped before completing;
- the work had already completed;
- the work stopped, and some but not all of its actions were rolled back;
- the work stopped, but an action it took could not be rolled back;
- it cannot yet be determined whether the work, or work it delegated, stopped.

The last outcome lets an intermediate agent whose next hop has gone silent answer honestly instead of guessing. An agent that cannot reverse an action may also describe what it offers in its place, such as a refund.

In multi-hop deployments, interruption semantics are required to propagate predictably so that dependent subtasks do not continue after withdrawal of the parent task. An agent that propagates a cancellation to the linked dialogs it opened reports the least favorable outcome among its own and those it received. A linked dialog that does not answer in time counts as "cannot yet be determined". The originator of a cancellation therefore learns whether it took effect along the whole chain, or that this could not be established. An operation that was undone is reported differently from one that never ran.

### Intermediaries and Mediators {#mediators}

Intermediaries and mediators both sit between a principal and an agent, but they play different roles.

An intermediary, such as a relay or proxy, forwards ACP messages and is not a participant. It is required to preserve the ADID and the lifecycle state it forwards. It does not create an agentic dialog, and its failure does not change the agentic dialog. The client and server continue through another path.

A mediator is a participant, such as a gateway that translates between ACP and another protocol, or a gateway at a trust boundary ({{trust-boundaries}}). It has the following responsibilities:

- A mediator keeps a mapping between the ADID and any identifiers used on the other side, such as an A2A context or an MCP session. Where the other protocol has an extension point, the mediator carries the ADID in it.
- When a mediator cannot translate a request or response, it reports a translation failure to the sender. It does not silently open an unrelated agentic dialog instead.
- A mediator forwards signed objects, such as authorization requests and approvals, without modification. It translates only what the other protocol requires, so that the receiver can verify the original signer.
- A mediator propagates cancellation, termination, and revocation to the linked dialogs it opened, and reports their outcomes back ({{cancellation}}).

A failed mediator can be replaced. The replacement deals with the agentic dialog on each side of it separately ({{evolution}}). Where a dialog survives, the replacement continues it from the established dialog context, keeping the same ADID, subject to authentication and authorization. Where it cannot survive, the replacement opens a new one and records a "replaces" relationship to the old one ({{relationships}}).

Policy may require that a named mediator was validated. The protocol may carry a reference to evidence of that validation. A missing reference is a limit on what the receiver can conclude, not proof that no validation occurred.


## Delegation {#delegation}

Delegation is one of the two main ways that ACP can support complex topologies involving multiple AI Agents.

Delegation is an act between participants, not a property of a
transport connection. The architecture distinguishes three roles:

- the principal, such as a user or an organization, whose authority is
  originally exercised;
- the delegating agent, which requests another agent to execute a task;
- the delegated agent, which executes the task.

In multi-hop delegation, an agent can be the delegated agent for one hop and
the delegating agent for the next. A delegating agent can re-delegate authority
derived from the original principal. A delegation can be revoked or terminated
independently of the agentic dialog in which it was used.

In delegated use cases, there are two distinct agentic dialogs, each with a distinct dialog context and a distinct ADID. The first is between the principal and the delegating agent, and the second between the delegating agent and the delegated agent. We refer to the second of these as the delegated dialog context. The delegated dialog context has two additional pieces of meta-data - the ADID of the first dialog context, and the identity of the principal in the first context. The delegating agent is responsible for communicating these over ACP, subject to {{trust-boundaries}}. Conceptually, it looks like this:

~~~

Principal --------------> Delegating Agent --------------> Delegated Agent
              ADID:167                         ADID:293
                                               ADID-Delegation-Chain: 167
                                               Delegated-From: Principal

~~~

ADID 167 refers to the agentic dialog between the principal and delegating agent. There is a separate agentic dialog, with ADID 293, between the delegating agent and the delegated agent. However, when the second agentic dialog is formed, the delegating agent provides the chain of prior ADIDs. In this case, there is just one - 167 - which refers to the agentic dialog which triggered it. The delegating agent also conveys the identity of the principal on whose behalf they are operating, in this case it is the original principal.

The original principal is the same at every hop. In a longer chain, Delegated-From still names the original principal, and no hop replaces or removes it. The identity of the original principal comes from the delegation credential, not from a value the delegating agent asserts, so a delegated agent can verify it. The immediate delegator, the agent that opened the delegated dialog, is identified separately through its own credentials. An agent that acts under authority granted to it directly, such as a service calling a payment processor under its own contract, is not delegating. It is the original principal of any chain it starts, and it does not pass on the authority of the principal it serves.

The ADID-Delegation-Chain represents a specific form of typed dialog correlation, as described in {{relationships}}.

ACP uses minimal chains. No trace identifier is required at every hop. Each agent retains the relationships between the dialogs it takes part in, which is enough for cancellation, termination, and revocation to reach every dialog below it, and for an auditor to rebuild the chain afterwards by joining each hop's records. Conveying a relationship to the next hop and retaining it are separate choices.

The constraints in {{intent-execution}} and {{delegation-chain}} apply: the
authority passed at each hop is limited to the delegated task and is not
broadened along the chain.

### Trust Boundaries {#trust-boundaries}

When delegation crosses a trust boundary, the participant at the edge of the originating domain opens a linked dialog with its own ADID and dialog context. The ADID of the originating dialog, and the credentials used in it, stay in the originating domain. Authority crosses the boundary through credentials issued for the other domain, such as by identity chaining {{I-D.ietf-oauth-identity-chaining}} or by a delegation chain in which each delegator signs the hop it grants.

~~~
          dialog D1                          dialog D2
Requester ---------> Edge participant ------------------> Agent or tool
(Domain A)           (Domain A)        |                  (Domain B)
                     keeps D2 -> D1    | trust boundary
~~~

The following apply:

- The ADID-Delegation-Chain crosses a trust boundary only by agreement between the two domains. Without such an agreement, the edge participant omits it, or includes only the entries the other domain may learn.
- The edge participant retains the typed relationship between the two dialogs. Cancellation, termination, and revocation in the originating dialog propagate to the linked dialog through that retained relationship, even though the other domain does not learn of it.
- A participant that has not received a relationship cannot conclude that none exists. A missing relationship means "cannot determine". Such a participant relies on the delegation credential for checks that would otherwise use the chain of ADIDs, such as detecting a delegation loop.
- The delegation credential presented in the linked dialog is bound to that dialog, so that it cannot be replayed in another.
- Two domains may instead agree to share one agentic dialog across the boundary.

## Multi-party Interaction {#multi-party}

Multi-party Interactions are ones in which - like delegation - there are multiple participants. In delegation topologies, there is no sharing of LLM context between participants. In multi-party interactions however, there is sharing of context between participants. One can think of this like a "conference call" of sorts. Each participant is contributing input to an agent, and the agent is combining the inputs across each participant to generate a single shared LLM context. Similarly, as the LLM generates output, that output is distributed to each participant.

A canonical example of a multiparty interaction is one in which two friends are discussing making a dining reservation by talking to a dining reservation agent. Each is accessing this agent through their own computer, each running their own user agent. Each of them are able to type input to the shared AI Agent. An interaction log might look something like this:

~~~
Alice: Are there any good Thai places open tomorrow?
AI Agent: Yes, Kala Thai and Bangkok Bistro are both open.
Bob: I don't like Bangkok Bistro.
Alice: Me either.
AI Agent: OK, shall I then book Kala Thai for two tomorrow?
~~~

This log would need to be visible to both Alice and Bob on their user agents.

To support this, there needs to be a notion of a shared logical dialog:

~~~

+--------- Shared logical Dialog ----------+
|           +---- ACP ---- Principal 1     |
| Agent 1 --+                              |
|           +---- ACP ---- Principal 2     |
+------------------------------------------+
~~~
{: #fig-multiparty-dialog title="Shared multi-party dialog"}


Participants share this common logical dialog
identity. Participants can join or leave an existing shared logical dialog, obtain
access to authorized dialog context, and exercise scoped management
permissions, subject to applicable authorization policies.

Each participant in the shared logical dialog would typically see all of the input from the other participants (e.g., in the example above, Alice as principal 1 would see Bob's input "I don't like Bangkok Bistro"). However, a shared dialog does not imply direct communication between all
participants or unrestricted visibility into the dialog context. Agent 1 in the picture would act as mediator, deciding what information is seen by each of the two principals.

Support for shared multi-party dialogs is optional. Pairwise dialogs remain the baseline ACP interaction model, and correlated pairwise dialogs remain a valid means of realizing multi-party interaction. The additional mechanisms required to support shared multi-party dialogs, including membership management and the distribution of authorized dialog context, are left to protocol design.

OPEN ISSUE -  Do we want multi-party support? If we do, there are several different architectural approaches for it. One is - introduce the idea that an agentic dialog is foundationally multiparty, with two-party as a simplified sub-case. The alternative is to keep an agentic-dialog as two party, and introduce an additional protocol identifier - a "conference ID" - and associated primitives.

Whichever approach is taken, a two-party baseline should not preclude later multi-party support. Where an agent composes a multi-party interaction from pairwise dialogs, as Agent 1 does above, the other participants depend on it for state that no single pairwise dialog holds. Interoperable composition needs at least a membership list that participants can learn and follow, forwarding of signed content without modification, typed relationships between the pairwise dialogs, and propagation of cancellation and termination to each of them. SIP took the two-party approach and later needed a separate framework and event package for conference state {{?RFC4353}} {{?RFC4575}}.


## Identity Management

Identity Management establishes who the principal of a dialog is, and the principals in an upward delegation chain. It
builds on the agent identity requirements in {{agent-identity}} and on the
Agent Identity Management System model in {{I-D.ietf-wimse-aims}}. The Agent
Communication Protocol does not define identity credentials or authentication
protocols. It defines how those identities are associated with the
agentic dialog and how that association is preserved.

### Identity Roles {#identity-roles}

The architecture keeps the following identities distinct:

- the principal identity, which is the identity of the user or organization on
  whose behalf an agent acts;
- the agent identity, which is the identity of the agent itself and is
  distinct from that of the principal;
- the original principal identity, which is the identity of the party whose authority started a delegation chain, and which stays the same at every hop;
- the immediate delegator identity, which is the identity of the agent that delegated to this hop.


Keeping these identities distinct is required so that the system can
distinguish the principal, the delegating agent, and the delegated agent, and so that accountability can be
assigned to the right entity.


# Security  {#security}

Security for agent communication spans four interdependent concerns: verifiable agent identity, channel protection, binding of authorized intent to agent execution, and delegation chain integrity. The use cases and protocol requirements that motivate this architecture are discussed in {{I-D.agentic-ai-usecases-requirements}}. Some of the mechanisms for satisfying these requirements using existing IETF standards are described in {{I-D.ietf-wimse-aims}}.

## Agent Identity {#agent-identity}

Agent identity encompasses two concerns: a stable unique identifier and cryptographic credentials bound to that identifier.

Every agent is required to be assigned a unique, stable identifier that remains consistent across network reconnections and agentic dialog resumptions. Credentials are required to be bound to the agent's identity. The credential lifecycle, including provisioning, rotation, and revocation, is required to be supported without manual intervention. {{I-D.ietf-wimse-aims}} defines the term Agent Identity Management System (AIMS) as a conceptual model describing the set of functions required to establish, maintain, and evaluate the identity and permissions of an agent workload.

These identity requirements are satisfied by using WIMSE Workload Credentials {{I-D.ietf-wimse-workload-creds}}: a Workload Identity Token (WIT) at the application layer and a Workload Identity Certificate (WIC) at the transport layer. Both bind a public key to the agent's workload identity.

## Channel Protection {#channel-protection}

All agent communication is required to be encrypted and mutually authenticated. This architecture does not define a fallback to cleartext or unauthenticated operation.
Authentication may operate at the transport layer, the application layer, or both. Transport-layer authentication works well when TLS connections are not terminated by intermediary IP hosts. In architectures involving proxies, application-layer authentication is required to maintain identity continuity across TLS termination points. The channel protection mechanism is required to be negotiated during transport connection establishment, with both endpoints authenticating before any message is exchanged.

## Intent-Execution Separation {#intent-execution}

AI agents dynamically generate execution plans and issue sub-requests based on their own reasoning, which may diverge from the scope of the original user authorization. This architecture requires that authorization granted to an agent be limited to the scope of the delegated task, so that an agent cannot use it to authorize actions outside that scope. This depends on delegation mechanics in which an agent acts on behalf of the original user or principal and the authority passed at each hop is narrowed to the delegated task rather than broadened. Standardizing these delegation mechanics for AI agents is an active area of work in the OAuth WG. This document will reference the relevant outcomes as this work matures.

## Delegation Chain Integrity {#delegation-chain}

When one agent delegates a sub-task to another, the receiving agent is authorized only to the extent explicitly permitted by the delegating agent. In multi-hop scenarios, the delegation chain may span several agents before reaching the resource or tool ultimately invoked. At each hop, the receiving party is required to verify that the authority presented was derived from the human or system that originally authorized the task, has not been expanded beyond what was originally granted, and has not been forged or modified in transit. A delegating agent is not permitted to grant authority beyond what the original authorization permits for the delegated task.

Checks made hop by hop show that no hop exceeded the authority of the hop before it. They do not by themselves show that each hop was granted by the agent before it, since an authorization server that issues every hop asserts the chain on their behalf, nor that the original principal set the authority at the root of the chain. Where authority cannot be compared between two hops, the receiving party treats it as broader, not narrower. The mechanisms that provide these properties belong to the OAuth and WIMSE working groups. This draft will be updated with more details as that work progresses.

## Audit and Non-Repudiation {#audit}

Agents act on behalf of users/principals or other agents across multiple hops and
administrative domains. Audit requires that each action be traceable to the
principal that authorized it and the agent that executed it. For Non-repudiation,
this traceability is required to be cryptographically verifiable, so that
no party can later deny its role. The mechanism for recording and
verifying it is outside the scope of this document.

Audit systems, and services that collect, store or present records, are outside the scope of this document. What is in scope is that ACP gives such a system what it needs. None of the following exists for audit alone: each is needed for the protocol's own operation, and an audit system relies on it. ACP is required to have these properties:

- Correlation: every agentic dialog has an ADID, and the typed relationships between dialogs ({{relationships}}) let records made by different participants be joined along a delegation chain. Across a trust boundary, the ADID of the dialog at the boundary is the shared point of correlation, and further identifiers cross only by agreement ({{trust-boundaries}}).
- Attribution: every control message and every log entry can be attributed to the participant that sent it, and a receiver can verify this from public keys, without relying on the account of the hop that delivered it. An approval made by a principal is distinguishable from one made by its agent.
- Ordering: changes to the dialog context are committed in a single order that every participant can refer to, so that records made by different participants describe the same sequence of states.
- History integrity: a participant can detect that the history it holds differs from the history another participant holds, or that it was altered, reordered or truncated afterwards. For example, each dialog context state can carry a hash of the previous state, and each participant can confirm the hash of the state it accepted. The protocol chooses the mechanism.
- Durable verification: what a participant signed remains verifiable after the agentic dialog ends and after the credentials used have expired, given the keys that were valid at the time.
- Selective disclosure: a participant can show that a given entry or approval is part of the record without disclosing the rest of the log.

These properties are what an auditor needs from ACP. How an auditor collects records, how long they are kept, and how much it can recover across organizations are outside the scope of this document.

Many deployments already correlate operations with distributed tracing, such as OpenTelemetry {{OTEL}}. As an informational practice, a participant can record the ADID as an attribute of the spans it emits for work in an agentic dialog, and can carry a W3C Trace Context traceparent {{W3C-TRACE-CONTEXT}} with ACP messages inside its own trust boundary. An observability or audit system can then join ACP records with its traces through the ADID. A trace identifier is a correlation aid only. It is assigned by an operator, and does not show who sent a message, that a record is unaltered, or what authority an agent held; those come from the properties above. ACP does not require a trace identifier at every hop, and a trace identifier crosses a trust boundary only by agreement.


# Transport Aspects {#transport}

Transport for agent-to-agent communication spans several interdependent concerns: agentic dialog continuity across long-running tasks, heterogeneous delivery semantics, explicit agentic dialog and stream correlation, efficient transfer of large data, signaling for priority and cancellation, structured error propagation, and negotiation of modalities and group communication topologies. The use cases and protocol requirements that motivate these transport properties are discussed in {{I-D.agentic-ai-usecases-requirements}}. The transport substrate is not required merely to deliver bytes between endpoints; it is required to preserve the correctness, efficiency, and recoverability of delegated agent execution across administrative domains and under changing network conditions.

## Delivery Semantics {#delivery-semantics}

ACP requires heterogeneous transport semantics rather than a single uniform model.

Agent communication patterns fall into three broad delivery semantic classes, each with distinct transport properties:

Reliable ordered delivery:
: Used for control messages, progress signaling, authorization checkpoints, non-real-time user input, and non-realtime user output. The transport substrate is required to guarantee in-order, lossless delivery for these message classes, and is required to isolate them from other traffic classes to avoid head-of-line blocking.

Low-latency, loss-tolerant delivery:
: Used for real-time audio, video, and high-frequency sensor or telemetry streams. The transport substrate is required to minimize latency for these streams and is not required to guarantee delivery or ordering.

High-throughput reliable delivery:
: Used for bulk transfer of large data between principal and agent. The transport substrate is required to support high-throughput reliable transfer with flow-control isolation from other traffic classes (OPEN ISSUE).

## Message Exchange Patterns {#message-exchange}

Agentic dialogs are not limited to simple request-response exchange. An agent may delegate work asynchronously, receive an acknowledgement before completion, stream partial results, emit progress updates, request additional authorization, and later return a final result or cancellation status. The transport is required to take these patterns explicitly into account, including correlation of messages to the relevant agentic dialog. Multiplexing is required so that multiple delegated tasks or tool invocations can proceed concurrently without unrelated head-of-line blocking. The transport is also required to permit out-of-order completion of concurrent subtasks while preserving per-task ordering for incremental output and terminal states.

## Priority and Scheduling {#priority}

Delegated agent work varies in urgency and consequence. Some exchanges are on the critical path of a user-visible task, while others are background enrichment, speculative reasoning, or deferred synchronization. The protocol is required to signal task priority and delivery urgency so that transport and scheduling layers can differentiate service. Such signaling is required to be advisory and policy-controlled; a sender is not permitted to raise priority beyond the authority or policy of the delegated task. Priority signaling is also required for coordination messages such as authorization responses, cancellation acknowledgements, and error notifications, because delaying them can break an otherwise correct workflow.


# Applicability of Existing IETF Work {#existingworks}
## Reuse As-Is

* TLS 1.3 {{!RFC9846}} provides mutual authentication and channel protection. Agents
  are required to negotiate TLS 1.3 or higher.
* QUIC {{!RFC9000}} and QUIC-TLS {{!RFC9001}} provide multiplexed streams and 0-RTT
  session resumption.
* OAuth 2.0 Token Exchange {{RFC8693}} provides the base token exchange mechanism.
* WIMSE Workload Credentials {{I-D.ietf-wimse-workload-creds}} are reused for agent
  identity; see {{agent-identity}}.

## Profile or Extend

The following existing protocols may require profiling or extension; this list is expected to evolve as new IETF and OAuth WG specifications emerge:

- The OAuth WG is actively discussing how existing and new mechanisms apply to AI agent authorization. {{I-D.ietf-oauth-identity-chaining}} addresses cross-domain authorization, and {{I-D.ietf-oauth-transaction-tokens}} addresses intra-domain token exchange between workloads. This document will track this work and profile the relevant outcomes once the OAuth WG reaches consensus.

- MoQT (Media over QUIC Transport): acts as a unified transport substrate for distributed agent state synchronization and real-time multimodal communications. Work needs to happen to provide a common mapping of request-response and streaming patterns onto the pub/sub model of MoQT in order to enable interoperability across diverse agent ecosystems.


# Security Considerations {#secconsiderations}

AI agents enlarge the attack surface: they act autonomously, delegate across administrative domains, and operate over long-lived dialogs that rely on long-standing delegated authority. This section highlights threats specific to the building blocks in this document; detailed mitigations are expected in the specifications of those building blocks.

Delegated authority is the primary risk. A rogue or compromised agent may attempt to use delegated authority beyond the task it was granted, or to broaden it as it delegates onward. As required in {{intent-execution}} and {{delegation-chain}}, authority granted to an agent is scoped to the delegated task and cannot be broadened along the chain, and the delegation chain is verifiable at each hop so an agent on the chain cannot forge or escalate it.

Knowledge of an ADID, or of a typed relationship that names one, is not authorization. Possessing it grants no access to dialog context and permits no action. It supports correlation only, and only for an authorized party.

Valid credentials do not show that an agent runs on an uncompromised platform. Attestation allows a peer to assess the integrity of the agent's execution environment.

QUIC and TLS 1.3 0-RTT data can be replayed by an attacker (Section 8 of {{RFC9846}}). Messages that trigger non-idempotent actions are not permitted in 0-RTT data.

# Privacy Considerations {#privacy}

The ADID is used to correlate together distinct agentic dialogs, when one of them triggers the next. This means entities which know the ADID could attempt to access dialog contexts they were not privy to. The Agent Communication Protocol is expected to analyze
these risks and specify mitigations, such as limiting the scope and
lifetime of dialog context identifiers.

Agent identity information is sensitive, particularly in multi-domain
deployments. Persistent agent identifiers used across dialogs and domains
enable tracking and correlation of agent activity. Pseudonymous or
temporary identifiers reduce linkability while preserving the ability to
audit and enforce accountability where required.

Because agents exchange rich, potentially sensitive multimodal task context, both message content and metadata require protection. Even with content encrypted, analysis of message sizes, timing, and stream patterns can leak the nature of an agent's tasks; mitigations such as padding may be warranted where that exposure matters.


# IANA Considerations {#iana}

This document has no IANA actions.


--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
