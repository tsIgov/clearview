# What the domain model is

The **domain model** is the project's shared understanding of the business it serves. It names the business concepts, defines the words for them, states the rules between them, and says where each responsibility belongs. It's written down so that the user, you and the code mean the same thing by the same word. The code implements the model. The files described in "Where the model lives" below are the model.

A **bounded context** is a boundary inside which one model applies and every term has exactly one meaning. Bigger businesses use one word for different things in different places. To sales, a customer is someone with a deal in progress. To billing, it's an account that owes money. Instead of forcing one definition on both, the domain is split into bounded contexts and each one defines its own terms. A bounded context usually lines up with one part of the code and often with one team. A small project may have only one.

The terms a bounded context defines are its **ubiquitous language**. A term from it means the same thing in conversation, in the canvas and in the code. When the code uses another word for a concept than the canvas does, one of them is wrong.

A **bounded context canvas** describes one bounded context on one page: what it's for, how it's classified, which messages it exchanges with whom, its ubiquitous language, the business decisions it enforces, what it assumes, and what's still open.

An **architecture decision record** (ADR) records one hard-to-reverse decision: what was chosen or rejected, why, and what the alternatives were.

## Where the model lives

The model sits in the repository in one of two layouts.

**One bounded context.** `BOUNDED-CONTEXT.md` at the repository root holds its canvas. ADRs live in `docs/adr/` at the root.

**Several bounded contexts.** Each one's `BOUNDED-CONTEXT.md` sits in the root folder of its code, with a `docs` folder beside it holding its ADRs in `docs/adr/` and possibly other documents. ADRs for decisions that affect more than one bounded context live in `docs/adr/` at the root.

A `BOUNDED-CONTEXT.md` and its `docs` folder always sit together.
