# Design Discussion

name: Design Discussion
description: Discuss ideas without proposing a formal RFC
title: "Discussion: <(topic)>"
labels: ["discussion"]
body:

- type: textarea
  id: topic
  attributes:
  label: Topic
  description: What do you want to discuss?
  validations:
  required: true

- type: textarea
  id: context
  attributes:
  label: Context
  description: Why is this important?

- type: textarea
  id: direction
  attributes:
  label: Proposed Direction
  description: What are you thinking so far?
