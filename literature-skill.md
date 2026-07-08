---
name: literature
description: Use this skill to find relevant literature, documents, and supporting files from local folders or approved online sources before reading on and summarizing a topic.
---

# Literature Search Skill

## When to use
- The user asks for papers, studies, articles, or references on a topic.
- The task is to find relevant literature rather than summarize it yet.
- The user wants a short list of relevant sources with metadata.

## What this skill does
- Identifies the topic and narrows the scope.
- Prefers local data when it is available.
- Recommends external databases when local data is insufficient.
- Uses external databases only when the user or instructions permit them.
- Returns a concise list of relevant sources with title, authors, year, source, and notes.

## Workflow
1. Clarify the topic and scope.
  - Ask follow-up questions if the request is broad.
  - Focus on the most relevant aspects of the topic to avoid overwhelming the user with too many sources.
  - Ask for a date range or specific subtopics if the user does not provide them.
3. Use local data first when appropriate.
4. If an external database is required, recommend relevant ones before performing a webfetch.
  - Only use external databases if the user approves or instructs you to do so.
5. Return a short, relevant list of sources rather than a full review.

## Output format
Provide:
- Query
- Source strategy
- Retrieved items
- Notes on relevance