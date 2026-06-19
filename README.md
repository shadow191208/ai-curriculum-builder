# AI Curriculum Builder

Generate complete educational content from curriculum topics using AI.

AI Curriculum Builder is an internal content generation engine that transforms curriculum structures into complete learning materials, including lessons, summaries, flashcards, quizzes, and PDFs.

---

## Why This Project Exists

Building an educational platform requires hundreds of lessons.

Writing them manually is expensive and time-consuming.

This project automates the content creation process through AI while keeping human review in the workflow.

---

## Core Idea

Input:

```text
Grade 12

Subject: Mathematics

Chapter: Oxyz

Lesson: Plane Equation
```

Output:

```text
lesson.md

summary.md

flashcards.json

quiz.json

lesson.pdf
```

One lesson becomes a complete learning package.

---

## Features

### Lesson Generation

Generate educational lessons from curriculum topics.

Outputs:

* Definitions
* Concepts
* Examples
* Notes
* Exercises

---

### Summary Generator

Generate:

* Key points
* Important formulas
* Common mistakes
* Revision notes

---

### Flashcard Generator

Generate:

```json
{
  "question": "What is a normal vector?",
  "answer": "A vector perpendicular to a plane."
}
```

---

### Quiz Generator

Generate:

* Easy questions
* Medium questions
* Hard questions

Automatic answer key included.

---

### PDF Export

Convert lessons into:

```text
lesson.pdf
```

For web publishing and offline learning.

---

## Content Pipeline

```text
Curriculum Topic

↓

Lesson Generator

↓

AI Review

↓

Human Review

↓

Publish

↓

Generate Summary

↓

Generate Flashcards

↓

Generate Quiz

↓

Export PDF
```

---

## Tech Stack

Python

FastAPI

Gemini API

Markdown

PostgreSQL

ReportLab

---

## Folder Structure

```text
ai-curriculum-builder

├── curriculum
├── generators
├── reviewers
├── exporters
├── prompts
├── outputs
└── tests
```

---

## Roadmap

### V1

* Generate lesson.md
* Generate summary.md
* Generate flashcards.json
* Generate quiz.json

### V2

* PDF export
* AI review system

### V3

* Mindmap generation
* Learning objectives generation

### V4

* Batch generation
* Full subject generation

---

## Copyright Notice

This project should not be used to:

* Copy VietJack content
* Copy Loigiaihay content
* Copy Hocmai content
* Republish paid educational materials

Recommended usage:

* Official curriculum topics
* Self-written materials
* AI-generated educational content

---

## Long-Term Vision

Build an AI-powered educational content factory capable of generating complete learning resources from curriculum structures.
