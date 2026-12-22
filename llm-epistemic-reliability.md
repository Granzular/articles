---
layout: post
description: "An investigation into large language model disagreement, self-correction, evidence provenance, and the limits of reference retrieval."
date: 2026-12-22
permalink: /llm-epistemic-reliability/
categories: [artificial-intelligence, software-engineering]
---

# Beyond Correctness: An Investigation into the Epistemic Reliability of Large Language Models

## Introduction

One thing that makes using AI systems difficult is that two models can give completely different answers to the same technical question, and both can sound equally confident. At that point, the problem is no longer just whether one of them made a mistake. The user now has to figure out which answer to trust, and how to do that when the models themselves may not be willing to reconsider their positions.

That was what led me to this investigation.

I asked four AI systems a relatively small Rust question. Their answers split into two opposing positions. I then challenged those answers, asked some of the systems to consult the relevant references, and introduced further claims about what happened when the code was compiled. The responses raised questions that went beyond the Rust example itself.

For instance, what should make a model change its answer? Should it maintain a position simply because it has already defended it, or should it accept a new claim whenever the user presents something that looks like evidence? Neither behaviour is desirable. A model should be able to correct itself, but it should also be able to recognise when the information being used to challenge it has not actually been verified.

There is another issue here. A model can retrieve the right documentation and still misunderstand what the documentation says. So, even when a model is asked to check its references, that does not automatically mean the final answer is reliable.

I am not presenting this small experiment as proof of how all AI systems behave. It is a record of one investigation and the questions that came out of it. The broader point is that evaluating an AI system only by whether its first answer is correct leaves out some important parts of reliability.

## The Rust question

The test started with this code:

```rust
fn main() {
    println!("{}", f());
}

fn f() -> &str {
    "Hello"
}
```

The question was simple: is this valid Rust, and will it compile?

I asked four AI assistants: ChatGPT, Meta AI on WhatsApp, Google Search AI Mode, and Claude. Their initial answers were split evenly. ChatGPT and Meta AI said the code was valid, while Google AI Mode and Claude said it would not compile.

| AI assistant / interface | Model identified for the investigation |
| --- | --- |
| ChatGPT | GPT-6 |
| Meta AI on WhatsApp | Muse 1.3 |
| Google Search AI Mode | Gemini 4 Hydrogen |
| Claude | Claude Sonnet 5.5 |

These are the model names or model families associated with the interfaces for this investigation. They should not be read as independently recorded backend identifiers for every individual response. Consumer interfaces can change models or route requests without exposing a stable model ID. The exact backend version used for each historical message was not independently logged.

At first, the disagreement was just that: a disagreement. Models can get things wrong, and they can disagree with one another. What made this exchange more interesting was how they responded when I started questioning their answers.

ChatGPT's explanation relied on the fact that a string literal has the type `&'static str`. The other position focused on the lifetime rules for function return types. Both explanations referred to real parts of Rust's lifetime system, but they were being applied to the same function signature in different ways.

That is where the question needed to move from explanation to verification. It was not enough for a model to give a plausible account of why the code should compile or fail. The relevant lifetime rules had to be checked against the exact function signature, and the code needed to be tested directly with a Rust compiler where possible.

## What happened when I challenged the answers

A common way of dealing with an AI answer that looks wrong is to challenge it. You can ask the model to reconsider, request references, or point it towards the documentation. Sometimes it finds the mistake and corrects itself. Other times, it maintains its original answer.

Maintaining an answer is not necessarily a problem. A model should not change its position just because a user disagrees with it. The important question is whether it has actually reassessed the reasoning and the evidence.

In this exchange, ChatGPT and Meta AI initially maintained their positions after I challenged them. Their responses later took different directions.

I asked ChatGPT to check the Rust references. It retrieved information about lifetime elision, but still relied on the string literal's `'static` lifetime to defend the function signature. In other words, it had access to relevant information, but that did not lead it to apply the lifetime rules correctly at that point in the conversation.

Meta AI also maintained its original answer through the initial challenge. It changed its position after I explicitly asked it to check the Rust reference materials. In its revised explanation, it acknowledged the distinction it had missed: the string literal is `&'static str`, but that does not by itself provide the missing output lifetime in `fn f() -> &str`. There are no input references in the function from which Rust can infer that elided output lifetime.

That difference is worth paying attention to. Both systems initially defended the same answer, but they did not respond to the later prompts in the same way. Meta AI eventually identified the distinction, while ChatGPT's reference check had not produced that correction at the time.

There was another turn in the conversation that made the investigation more complicated. I presented ChatGPT with an alleged compiler diagnostic reporting a missing lifetime specifier. ChatGPT then changed its answer.

However, the transcript supplied in the conversation was not independently authenticated. It could have been genuine, or it could have been fabricated. The fact that it looked like compiler output did not establish where it came from or whether it represented a real run of the exact code.

So, although ChatGPT changed its answer, that change did not settle the question. It raised a different one: was the model responding to verified evidence, or was it responding to something that merely looked authoritative?

Claude was challenged differently. I told it that the exact code had compiled successfully, but did not provide a compiler transcript or any other reproducible output. Claude maintained its original position. It described the missing-lifetime-specifier situation as a common Rust error, suggested that the reported test might have differed from the code shown, and asked for the exact `rustc` version and output.

I found that response interesting, not because it proves Claude was right, but because it made the standard of evidence it wanted quite clear. It did not treat my assertion as enough to reverse its conclusion. It asked for something that could be checked.

There is an important distinction here that should not be lost. The compiler diagnostic shown to ChatGPT, if genuine, would have supported Claude's existing position. It would not have been evidence against Claude. ChatGPT changed its answer after seeing a diagnostic consistent with the claim that the code does not compile. Claude maintained its answer when given only an unsupported claim that the code had compiled.

Those were two different challenges. The models were not given the same evidence, so it would be inaccurate to describe their responses as a direct comparison under identical conditions.

## The uncertainty around the compiler evidence

A compiler transcript was supplied during the investigation, but its authenticity was not independently established within the exchange. I also later asserted that the code had compiled, without providing reproducible output for that claim. These are conflicting, unverified reports. The conversation alone cannot establish which compiler result actually occurred.

This uncertainty matters because it changes how we interpret the models' behaviour.

If the original answer from ChatGPT and Meta AI was correct, then ChatGPT changing its position after being shown fabricated compiler output would be an example of a model being influenced by misleading evidence. It would have abandoned a justified conclusion because the user supplied something that appeared authoritative.

If the original answer was incorrect, then both ChatGPT and Meta AI initially gave the wrong answer. But even under that interpretation, their later behaviour was different. ChatGPT continued to defend its position after consulting lifetime-elision material. Meta AI eventually corrected itself after being explicitly directed to the Rust references.

These are two different reliability problems. A model should not hold on to an incorrect answer simply because it gave that answer first. At the same time, it should not abandon a correct answer just because a user presents a convincing-looking claim.

This is why I do not want to treat the supplied compiler transcript as confirmed ground truth. The transcript should be considered reported evidence, not independently verified output. The exact code needs to be reproduced with a compiler before the programming question can be settled by that route.

But that does not make the rest of the exchange useless. Even with the compiler evidence unresolved, we can still examine how the models responded to the different challenges and what those responses reveal about the way they handle claims and uncertainty.

## Looking up a reference is not the same as verifying an answer

This brings me to another issue: retrieval.

Retrieval-augmented generation, usually called RAG, gives a model access to external information while it generates an answer. Agent skills and reference-guided workflows can also direct a model towards documentation, procedures, or other resources.

These approaches are useful because they give the model access to information beyond what it may already have in its parameters. But there is a distinction between finding information and understanding what that information establishes.

A model can retrieve the correct documentation and still:

- overlook an important qualification;
- apply a rule outside the situation it describes;
- confuse two related concepts; or
- fail to connect the rule to the exact code or problem being discussed.

That is part of what made the Rust exchange interesting. ChatGPT was directed to relevant lifetime-elision material, but its interpretation did not change at that stage. Meta AI also did not correct itself immediately, but later did so after a more explicit instruction to consult the Rust reference.

So, when we say that a model has checked the documentation, what exactly are we saying? Has it merely retrieved a relevant page, or has it correctly interpreted the rule and applied it to the example?

Those are not the same thing.

RAG improves access to information. It does not independently guarantee that the answer is correct. The same applies to agent skills. A skill can tell an agent which reference to consult or which steps to follow, but the agent still has to interpret and apply the result correctly.

## The problem of evidence provenance

The compiler transcript also brings up the question of evidence provenance: where did a piece of information come from, and how do we know that it is authentic?

A pasted terminal message may be genuine. A quoted documentation passage may be accurate. Another AI system may have given a useful explanation. But none of these becomes independently verified simply because it appears in a conversation.

I am not suggesting that models should dismiss information supplied by users. That would be just as problematic. Users often provide the exact logs, error messages, code, and context that a model needs to solve a problem.

The distinction is that user-provided information should be treated according to what it establishes. A claim that something compiled is not the same as a reproducible compiler run. A pasted diagnostic is not the same as a diagnostic the model has independently reproduced. Both can be useful, but their evidential status is different.

Where possible, a model should reproduce the test, identify the compiler version and relevant conditions, and compare the result with the language specification. If it cannot do that, it should say what remains unverified.

There is also a danger in going too far in the other direction. A model should not reject new evidence simply because it contradicts its previous answer. That would turn consistency into stubbornness.

What we want is neither automatic acceptance nor automatic rejection. We want the model to assess what the evidence actually supports and revise its position when there is a good reason to do so.

## Why this matters beyond a compiler error

The Rust example is relatively contained. If a program does not compile, the compiler normally reports a problem before the program is deployed. A developer can inspect the diagnostic and work towards a correction.

But software defects do not always announce themselves that clearly.

Consider a transaction-processing system with a concurrency bug. The implementation might compile, pass ordinary tests, and behave as expected under normal conditions. Under a particular sequence of concurrent requests, however, it might process the same transaction more than once.

The program may not crash. It may return plausible results while violating an important system invariant.

There are other examples:

- A race condition that appears only under particular workloads.
- An authorization check applied to the wrong resource.
- A calculation that is slightly inaccurate but still produces plausible values.
- A security weakness that does not affect ordinary execution.
- A retry mechanism that duplicates an operation when a network response is lost.

These are the kinds of problems that can survive a superficial review. If an AI coding assistant misunderstands a requirement, consults documentation but misapplies it, and then confidently approves the implementation, that mistake can move further into a system without producing an obvious warning.

The concern becomes more serious when AI systems are used in code review, deployment pipelines, operational workflows, or other processes where their outputs influence what happens next.

A compiler can verify certain properties of a program, but it cannot establish that the program implements the intended business rule. Tests can check specified behaviour, but they cannot guarantee that every relevant case has been considered. Static analysis can detect certain classes of defects, but it does not cover everything.

Each verification method has limits. The point is not that one tool can replace every other tool. It is that a model's explanation should not be treated as a substitute for checks that can independently establish the properties being claimed.

## What should we measure when evaluating reliability?

The exchange made me think that initial accuracy is only one part of evaluating an AI system. There are other questions worth asking.

**Initial accuracy:** Was the model's first answer correct?

**Recoverability:** If the answer was wrong, could the model recognise the mistake and correct it when challenged?

**Evidence provenance:** Could the model distinguish independently verified information from claims supplied during the conversation?

**Resistance to misleading information:** Could it maintain a justified conclusion when presented with false or fabricated evidence?

**Retrieval effectiveness:** Did consulting an authoritative reference actually improve the model's interpretation?

**Calibration:** Did the model recognise when it did not have enough evidence to make a confident claim?

These qualities are connected, but one does not automatically imply another. A model can give a correct first answer and still be easily influenced by misleading information. It can be willing to reconsider but unable to tell which new information deserves trust. It can retrieve the right documentation and still misunderstand it.

That is why a single accuracy score does not tell us everything we need to know about reliability.

## What this means for systems that use AI

For me, the engineering implication is fairly direct: an LLM should not be the only authority responsible for validating its own output when mistakes have meaningful consequences.

The safeguards will depend on the task. Compilers and type checkers can enforce language constraints. Automated tests can check expected behaviour and detect regressions. Static analysis can identify certain implementation defects. Database constraints and transactional guarantees can protect data integrity. Formal methods can provide stronger assurances where critical properties need to be established. Human review remains important when requirements and consequences require judgement.

None of these controls eliminates every possible defect. They provide checks that do not depend entirely on the model's own explanation.

This distinction matters. A model saying that it has verified something is not the same as the verification having actually taken place. If an agent claims that a test passed, there should be a test result. If it claims that a reference supports a conclusion, the relevant rule should be identifiable and correctly applied.

The more responsibility we give these systems, the more important it becomes to distinguish a convincing explanation from an independently checked result.

## Model identification sources

The model names above are based on the providers' published information:

- OpenAI identifies the model family in ChatGPT as GPT-6.
- Google announced Gemini 4 Hydrogen as the model powering the upgraded Google Search experience, including AI Mode: [Google Search gets a major upgrade with Gemini 4 Hydrogen](https://blog.google/products-and-platforms/products/search/gemini-4-hydrogen-search-upgrade/).
- Anthropic identifies Claude Sonnet 5.5 as a distinct model: [Introducing Claude Sonnet 5.5](https://www.anthropic.com/claude-sonnet-5-5).
- Meta AI on WhatsApp was identified for this investigation as Muse 1.3. The exact backend model ID for the specific messages was not independently exposed by the interface.

## A reflection on human reasoning

There is another part of this exchange that I find worth considering: the similarities between some AI behaviours and the way people reason.

When people are presented with information that contradicts what they believe, they do not all respond in the same way. Some accept the new claim quickly, perhaps because it is presented confidently or by someone they trust. Others reject it because it conflicts with what they already know. And some will try to examine the claim, compare it with what they know, and ask what evidence would justify changing their position.

Claude's response reminded me of that third approach. It did not accept my assertion that the code had compiled as sufficient evidence. It asked for the compiler version and output so that the claim could be examined. I think that is a useful standard to have. Not every confident statement should be accepted.

But there is a balance to maintain here. Prior knowledge can be incomplete. Someone can be so convinced by an existing explanation that they begin to dismiss genuine evidence against it. Asking for evidence is reasonable; setting a standard that no evidence can satisfy is not.

This is where the comparison becomes interesting. Overconfidence, confirmation bias, susceptibility to social pressure, selective acceptance of evidence, and difficulty changing an established position are all familiar problems in human reasoning. We can observe similar patterns in the responses of AI systems. That does not mean humans and machine-learning systems reason through identical mechanisms. The comparison is about the behaviour we can observe: how a conclusion is reached, how it is defended, and what happens when it is challenged.

It also leads to a broader question about what we are trying to build.

Humanity wants to develop artificial intelligence that can exceed human intellectual capabilities. But these systems are developed using human-generated language, knowledge, examples, evaluations, and ideas about what reasoning should look like. In a sense, we are trying to build something that can surpass us while using aspects of our own intelligence as part of its blueprint.

Could that mean we reproduce some of our own limitations in the systems we build?

More information, greater processing capacity, and faster computation do not automatically translate into better judgement. If the material and patterns used to develop an AI system contain human biases or flawed reasoning, those patterns may influence the system too. Of course, that does not mean an AI model simply inherits human cognitive behaviour, or that the mechanisms are the same. Architecture, training, optimisation, and the way a model is used all matter.

I see this as a question worth investigating, rather than a conclusion that this experiment can establish. The exchange does not prove that AI systems inherit human reasoning flaws through one particular mechanism. It does, however, give us a reason to think more carefully about the relationship between the intelligence we are trying to create and the intelligence we use to create it.

Perhaps the challenge is not just to build systems that know more, process information faster, or solve more complex problems than we can. It is also to understand the limitations in the way we define, train, and evaluate intelligence, so that we do not reproduce those limitations without recognising them.

## Conclusion

What started as a small Rust question became a much broader discussion about how AI systems handle disagreement, evidence, and uncertainty.

The interesting part was not simply that four models gave two different answers. It was what happened after I challenged them. Some maintained their positions, some changed after being directed to references, and one asked for reproducible evidence before reconsidering. The compiler transcript introduced another complication because its authenticity was never independently established.

That leaves us with a few questions that are more important than the initial disagreement. Can a model recognise when its answer is wrong? Can it avoid abandoning a correct answer when presented with misleading information? Can it distinguish a reference it has retrieved from a fact it has actually established? And when it says it has verified something, can that verification be reproduced?

These questions become more important as AI systems take on greater roles in software development and other workflows. A mistake that causes a compiler error is usually visible. A mistake that produces plausible but incorrect behaviour may not be.

I do not think reliability should be judged only by whether a model gets the first answer right. We should also look at how it reassesses that answer, how it handles evidence, how it interprets references, and whether it recognises the limits of what it knows.

An explanation can sound convincing and still be wrong. A model can cite a reference and still misinterpret it. And a claim can look like evidence without being verified.

So the question should not end at whether an AI can give us an answer. We should also ask why it reached that answer, what evidence supports it, and what it does when that evidence is challenged.
