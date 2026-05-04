# Bug Report

name: Bug Report
description: Report incorrect or unexpected behavior in Lexum
title: "Bug: <(short description)>"
labels: ["bug"]
body:

- type: textarea
  id: description
  attributes:
  label: Description
  description: What is the issue?
  validations:
  required: true

- type: textarea
  id: expected
  attributes:
  label: Expected Behavior
  description: What should happen?
  validations:
  required: true

- type: textarea
  id: actual
  attributes:
  label: Actual Behavior
  description: What actually happened?
  validations:
  required: true

- type: textarea
  id: lex_file
  attributes:
  label: .lex File
  description: Provide a minimal reproducible example
  placeholder: Paste relevant .lex content
  validations:
  required: true

- type: textarea
  id: trace
  attributes:
  label: Execution Trace
  description: Output from "lex trace" if available

- type: input
  id: version
  attributes:
  label: Lexum Version
  placeholder: v0.x.x
