# RFC Proposal

name: RFC Proposal
description: Propose a change to Lexum syntax, semantics, or runtime
title: "RFC: <(short title)>"
labels: ["rfc", "discussion"]
body:

- type: textarea
  id: summary
  attributes:
  label: Summary
  description: What change are you proposing?
  placeholder: Concisely describe the proposal
  validations:
  required: true

- type: textarea
  id: motivation
  attributes:
  label: Motivation
  description: What problem does this solve?
  validations:
  required: true

- type: textarea
  id: design
  attributes:
  label: Proposed Design
  description: Describe the design clearly and precisely
  placeholder: Include syntax, behavior, or runtime changes
  validations:
  required: true

- type: textarea
  id: semantics
  attributes:
  label: Deterministic Semantics
  description: Explain how this behaves deterministically
  placeholder: Same input → same output explanation
  validations:
  required: true

- type: textarea
  id: alternatives
  attributes:
  label: Alternatives Considered
  description: What other approaches were evaluated?

- type: textarea
  id: risks
  attributes:
  label: Risks
  description: What could go wrong?
