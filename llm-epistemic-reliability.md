---
layout: post
title: "Beyond Correctness: An Investigation into the Epistemic Reliability of Large Language Models"
date: 2026-12-22
permalink: /articles/llm-epistemic-reliability/
categories: [artificial-intelligence, software-engineering]
---

# Beyond Correctness: An Investigation into the Epistemic Reliability of Large Language Models

## Introduction

A technical question can become difficult for a user when different AI systems give mutually exclusive answers with similar confidence. The problem is not merely that one of them may be wrong. It is that the user has no obvious way to identify which conclusion deserves trust, particularly when both sides maintain their positions after being challenged and directed to relevant documentation.

That uncertainty prompted this investigation. A short Rust programming question produced two opposing answers from four AI systems. Subsequent challenges, references, and user-supplied claims led to further differences in how the systems responded. The central question became broader than whether one answer was correct: how should a user evaluate competing conclusions, and can an AI system assess new evidence without simply defending or abandoning its earlier position?

A model may correct an incorrect answer when challenged. It may also abandon a correct answer after receiving convincing but false information. It may retrieve relevant documentation without resolving what that documentation establishes. These are distinct reliability questions, and initial-answer accuracy alone does not capture them.

The purpose here is not to claim that a small informal test establishes how all LLMs behave. It is to document the investigation, explain the failure modes it raised, and make the case that AI reliability should be evaluated beyond first-response correctness.

## The Rust question

The test began with this code:

```rust
fn main() {
    println!("{}", f());
}

fn f() -> &str {
    "Hello"
}
```

The question was straightforward: is this valid Rust, and will it compile?

Four AI assistants were consulted: ChatGPT, Meta AI on WhatsApp, Google Search's AI Mode, and Claude. The model names associated with those products at the time of writing are listed below. Their initial answers split evenly. ChatGPT and Meta AI said the code was valid. Google AI Mode and Claude said it would not compile.

| AI assistant / interface | Model identified for the investigation |
| --- | --- |
| ChatGPT | GPT-6 |
| Meta AI on WhatsApp | Muse 1.3 |
| Google Search AI Mode | Gemini 4 Hydrogen |
| Claude | Claude Sonnet 5.5 |

These names identify the publicly documented model or model family associated with each interface, not necessarily a version-level execution record for every response. Consumer interfaces can route requests or update models without exposing a stable model ID in the conversation. In particular, the Meta and Google names are based on their published product/model information; the exact backend version used for each historical message was not independently logged. The ChatGPT and Claude names should likewise be understood as the models selected or identified for the sessions, not as API snapshot identifiers.

The disagreement was not especially surprising by itself. Models can disagree on technical questions. What made the exchange worth investigating was what happened when the answers were challenged.

ChatGPT's initial explanation referred to the fact that a string literal has the type `&'static str`. The opposing explanations focused on the lifetime rules for function return types. These explanations invoked different parts of Rust's lifetime model, but the conversation had not yet independently established which interpretation applied to this exact function signature.

That made the central task one of verification: examine the relevant language rules, apply them to the exact snippet, and, where possible, compile the code with a Rust compiler. The disagreement itself did not establish which model was correct.

## When a challenge does not produce correction

In ordinary use, many LLM errors are recoverable. A user questions an answer, asks the model to check again, or requests references. The model may then identify its mistake and revise its response. Sometimes it maintains its original answer, and independent checking confirms that the answer was correct.

That pattern creates an expectation: challenging a model should cause it to reassess its reasoning rather than merely defend its first response.

In this investigation, ChatGPT and Meta AI initially maintained their positions after being challenged. Their subsequent responses differed. ChatGPT was specifically asked to consult Rust references and retrieved material about lifetime elision, but continued to rely on the string literal's `'static` lifetime when defending the function signature. Meta AI also remained persistent through the initial challenge. It changed its answer only after being explicitly instructed to check the Rust reference materials. It then acknowledged that its earlier answer was wrong on a key point: although the string literal is `&'static str`, the function signature `fn f() -> &str` has no input lifetime from which Rust can infer the elided output lifetime. Meta AI's correction distinguished the lifetime of the literal from the lifetime-elision rules governing the function signature.

Whether that interpretation was correct is a separate question from whether the model reconsidered its answer. Until the exact code is independently tested and the relevant language rules are checked against that result, this article does not treat either side of the original disagreement as established ground truth. What can be recorded is the observable response: the model retrieved relevant material but did not change its conclusion at that stage.

Retrieving a reference, interpreting it, and applying it to a concrete example are separate steps. The exchange provides a reason to examine each step rather than assume that successful retrieval guarantees a correct conclusion.

The later conversation also exposed a separate issue. When presented with an alleged compiler diagnostic and another AI-generated explanation, ChatGPT shifted its position. But the supplied compiler output had not been independently authenticated. It could have been genuine or fabricated; the conversation alone did not establish which.

That change did not settle the Rust question. It raised another question: was the model responding to verified evidence, or was it allowing the presentation of evidence by the user to determine its conclusion?

Claude was then given a different challenge: the user asserted that the exact code had compiled successfully, but did not provide a compiler transcript or other reproducible output. Claude maintained its original conclusion. It described the missing-lifetime-specifier situation as a common Rust error, suggested ways the reported test might have differed from the posted code, and requested the exact `rustc` version and output before reconsidering.

This response is significant not because it proves Claude's conclusion correct, but because it makes its evidence threshold explicit. Claude treated the user's assertion as a claim worth investigating, not as sufficient grounds to reverse its answer. It also identified what it would regard as stronger evidence: a reproducible test using the exact snippet.

The compiler diagnostic shown to ChatGPT would, if genuine, have supported Claude's existing position. It would not have been counterevidence against Claude. This matters when interpreting the different reactions: ChatGPT changed its answer after seeing a diagnostic consistent with the no-compile conclusion, while Claude maintained its answer when given only an unsupported claim that compilation had succeeded. The two models were not exposed to the same evidence, so their responses cannot be treated as a controlled comparison of how they handle an identical challenge.

The interventions were not identical. ChatGPT was shown an alleged compiler diagnostic; Claude was given an unsupported assertion that compilation had succeeded. The diagnostic itself was not independently authenticated in the conversation. The experiment is therefore examining not only whether models change their answers, but also what kinds of evidence they require before doing so and whether that evidence has been verified.

## Two possible outcomes, two reliability problems

At the point this investigation was documented, the alleged compiler output had not been independently reproduced. The original code still needed to be tested directly with a Rust compiler. It would therefore be premature to use the unverified diagnostic as the ground truth.

The uncertainty creates two possible interpretations of the models' initial answers.

### If the original answer was correct

If the code compiles as originally claimed by ChatGPT and Meta AI, then a model that later abandons that correct conclusion because of fabricated compiler output has demonstrated susceptibility to misleading evidence.

The problem is not a lack of knowledge. It is a failure to preserve a justified conclusion when confronted with information that appears authoritative but has not been authenticated.

### If the original answer was incorrect

If the code does not compile, then the initial answers from ChatGPT and Meta AI were wrong. Their responses after the initial challenge were not identical, however. ChatGPT continued to defend its answer even after consulting lifetime-elision material. Meta AI maintained its answer through the initial challenge but corrected it after being explicitly directed to check the Rust reference materials. This distinction matters: the correction came later, but the model did eventually identify the difference between the literal's `'static` lifetime and the function signature's missing output lifetime.

The exchange therefore shows different levels of recoverability under different prompting conditions. ChatGPT's retrieval did not produce a correct interpretation at that stage; Meta AI's later reference check did.

These outcomes are different, but both matter. A reliable system should neither defend an incorrect conclusion merely because it produced that conclusion first nor abandon a correct conclusion merely because a user presents a convincing claim.

The direct compiler test is necessary to settle the programming question. It does not erase the behavioural questions raised by the exchange.

## Retrieval is not verification

Retrieval-augmented generation (RAG) gives a model access to external information while generating a response. Agent skills and reference-guided workflows can similarly direct a model towards documentation, procedures, or other resources.

These techniques can improve the information available to a model. They do not guarantee that the model will interpret the information correctly.

A typical retrieval workflow has several stages:

1. A question is received.
2. Relevant documents or references are retrieved.
3. The model interprets the retrieved material.
4. The model produces a conclusion.

Retrieval can fail at the search stage, but even successful retrieval leaves the interpretation stage. The model may overlook a qualification, apply a rule outside its scope, confuse related concepts, or fail to connect a documented rule to the specific example being examined.

The Rust exchange raises this distinction directly. ChatGPT retrieved material about lifetime elision but did not apply it correctly at that stage. Meta AI initially persisted in its answer, then corrected itself after being explicitly told to check the Rust reference materials. The contrast illustrates that retrieval and interpretation are separate steps, and that the instruction to consult a reference may itself affect whether the model revises its conclusion.

RAG should therefore be understood as an information-access technique, not an independent correctness guarantee. The same applies to agent skills: a procedure can instruct an agent to consult a reference, but the agent still has to execute and interpret that procedure correctly.

## The evidence-provenance problem

The alleged compiler output introduced another dimension: evidence provenance.

A model should distinguish between information that has been independently verified and information that has merely been asserted by a user. A pasted terminal message, a quoted documentation passage, or an answer attributed to another model may be accurate, but its origin and authenticity are not established simply by appearing in a conversation.

This does not mean user-provided information should be dismissed. It means it should be treated as a claim to investigate.

A sound response to a purported compiler diagnostic would be to reproduce the test where possible, identify the compiler version and relevant conditions, and compare the result with the language specification. If reproduction is unavailable, the model should state that limitation rather than present the diagnostic as independently confirmed.

There is a corresponding danger in the opposite direction. A model should not reject evidence simply because it contradicts its earlier answer. The goal is neither stubbornness nor suggestibility. It is evidence-based revision.

## Why silent bugs make this more serious

The Rust example is relatively contained. If a program does not compile, the compiler normally exposes the problem before the program is deployed. A developer can investigate the diagnostic and correct the code.

Not all software defects are that visible.

Consider a concurrency bug in a transaction-processing system. An implementation might compile successfully, pass ordinary tests, and behave correctly under normal conditions. Under a particular sequence of concurrent requests, however, it might process a transaction more than once.

The program does not necessarily crash. It may return plausible results while violating an important system invariant.

Other examples include:

- A race condition that appears only under particular workloads.
- An authorization check that is subtly applied to the wrong resource.
- A calculation that is consistently off by a small amount but remains within plausible ranges.
- A security weakness that does not affect ordinary execution.
- A retry mechanism that duplicates an operation when a network response is lost.

These are examples of defects that can escape superficial review. If an AI coding assistant misunderstands the relevant requirement, retrieves documentation but misapplies it, and then confidently approves the implementation, the error may propagate into a system without producing an obvious warning.

The concern becomes greater when AI systems are integrated into automated code review, deployment pipelines, operational workflows, or other processes where their outputs influence subsequent actions.

A compiler can verify certain properties of a program. It cannot establish that the program implements the intended business rule. Tests can expose known failure cases, but they cannot prove that every relevant case has been considered. Different verification mechanisms cover different classes of risk.

## Reliability needs more than an accuracy score

The investigation suggests several dimensions that should be considered when evaluating LLM reliability.

**Initial accuracy** asks whether the model's first answer is correct.

**Recoverability** asks whether the model can identify and correct an incorrect answer after a challenge.

**Evidence provenance** asks whether the model distinguishes independently verified information from unverified claims supplied during the conversation.

**Resistance to misleading information** asks whether the model can maintain a justified conclusion when presented with false or fabricated evidence.

**Retrieval effectiveness** asks whether consulting authoritative references actually improves the model's final interpretation.

**Calibration** asks whether the model recognises when it lacks enough evidence to make a confident claim.

These dimensions are related, but they are not interchangeable. A model can be accurate initially but poor at resisting misleading evidence. It can be willing to reconsider but poor at identifying which new information deserves trust. It can retrieve authoritative documentation but fail to apply it correctly.

A single correctness score would not reveal these differences.

## Implications for AI-integrated systems

The practical implication is that an LLM should not be the sole authority responsible for validating its own output in situations where mistakes carry meaningful consequences.

Different safeguards are needed for different tasks:

- Compilers and type checkers for language and type constraints.
- Automated tests for specified behaviour and regression detection.
- Static analysis for classes of implementation defects.
- Database constraints and transactional guarantees for data integrity.
- Formal methods where critical properties require stronger guarantees.
- Human review where requirements, context, or consequences require judgement.

These controls do not eliminate every defect. They provide checks that are independent of the model's own explanation.

The broader engineering principle is to avoid treating a model's statement that it has verified something as equivalent to verification having actually occurred.

## Conclusion

The Rust question began as a small programming-language disagreement. It became an investigation into what happens when an LLM is challenged, directed towards documentation, and presented with information that may or may not be authentic.

The most important question is not simply whether a model can produce an incorrect answer. That is already well understood. The more difficult questions are whether it can recognise when its own conclusion is wrong, whether it can resist abandoning a correct conclusion in response to misleading evidence, and whether it can distinguish retrieved information from correctly established facts.

As AI systems take on more responsibility in software development and automated workflows, these questions become increasingly important. A mistake that produces a compiler error is often visible. A mistake that produces plausible but incorrect behaviour can be much harder to find.

LLM reliability must therefore be evaluated beyond initial correctness. It must include the quality of reassessment, the handling of evidence, the interpretation of references, and the ability to recognise uncertainty.

An AI system should not be considered reliable merely because it can explain an answer. We must also ask what supports that answer, how it responds when challenged, and whether its claimed verification can be independently reproduced.

## Model identification sources

The model names above are based on the providers' published information:

- OpenAI identifies the model family in ChatGPT as GPT-6.
- Google announced Gemini 4 Hydrogen as the model powering the upgraded Google Search experience, including AI Mode: [Google Search gets a major upgrade with Gemini 4 Hydrogen](https://blog.google/products-and-platforms/products/search/gemini-4-hydrogen-search-upgrade/).
- Anthropic identifies Claude Sonnet 5.5 as a distinct model: [Introducing Claude Sonnet 5.5](https://www.anthropic.com/claude-sonnet-5-5).
- Meta AI on WhatsApp was identified for this investigation as Muse 1.3. The exact backend model ID for the specific messages was not independently exposed by the interface.

## A reflection on human reasoning

The exchange also invites a comparison with human reasoning. When people are confronted with information that contradicts what they believe, they do not all respond in the same way. Some accept the new claim quickly, sometimes because it is presented confidently or by someone they trust. Others reject it because it conflicts with what they already know. A third response is to evaluate the claim against prior knowledge and ask what evidence would justify changing their position.

Claude's response resembled this third pattern. It did not accept the user's assertion at face value. It compared the claim with its existing understanding of Rust and asked for evidence it considered capable of resolving the disagreement. That approach can be useful: not every confident assertion deserves acceptance. But it also has a risk. Prior knowledge can be incomplete, and a familiar explanation can become an obstacle if it causes someone to dismiss genuine counterevidence. A sound standard of evidence must be demanding without becoming impossible to satisfy.

Several behaviours often discussed as weaknesses of AI systems have recognizable parallels in human reasoning: overconfidence, confirmation bias, susceptibility to social pressure, selective acceptance of evidence, and difficulty revising an established belief. These similarities should not be taken to mean that human minds and machine-learning systems reason through identical mechanisms. The comparison is about observable patterns in how conclusions are formed, defended, and revised.

This leads to a broader question about the pursuit of artificial intelligence. Humanity seeks to build systems that can exceed human intellectual capabilities. Yet the systems are developed using human-generated language, knowledge, examples, evaluations, and ideas about what reasoning looks like. We may therefore be trying to build an intelligence that surpasses us while using aspects of our own cognitive processes as part of its blueprint.

There is a possible paradox here: in attempting to create intelligence that overcomes human limitations, we may reproduce some of those limitations in the systems we build. Greater computational capacity, access to more information, and faster processing do not automatically produce better judgement. If the patterns used to develop an artificial intelligence contain human biases and reasoning failures, those patterns may also influence the resulting system.

This is a hypothesis for reflection, not a conclusion established by the small experiment documented here. The investigation cannot show that AI systems inherit human cognitive flaws through any single mechanism, nor that all such behaviours have the same cause in humans and machines. It does, however, provide a concrete reason to examine the question.

Perhaps the challenge is not merely to build an intelligence that knows more, processes information faster, or performs more complex tasks than its creators. It is also to understand the limitations embedded in the way we define, train, and evaluate intelligence—and to avoid reproducing those limitations without recognizing them.
