# AI Agent Research Digest (Front-End)

An automated **AI Agent Research Digest workflow built with n8n** that collects, filters, summarizes, and delivers high-signal updates from the AI agent ecosystem.

The workflow is designed for front-end engineers and AI researchers who want a concise technical digest covering:

* Generative AI architecture
* AI agents and agentic systems
* Front-end AI tooling
* Developer workflows
* UI/UX changes driven by AI
* Research papers and technical publications

## Overview

The workflow runs automatically on weekdays and creates a research digest by combining:

* Hacker News discussions about AI agents
* Recent arXiv research papers
* LLM-powered technical filtering and summarization
* Email delivery of the final digest

## Workflow Architecture

```
Schedule Trigger
        |
        v
Fetch Hacker News
        |
        v
Fetch arXiv Papers
        |
        v
Check Previously Sent Items
        |
        v
Filter + Prepare Research Input
        |
        v
LLM Technical Summarization
        |
        v
Markdown → HTML Conversion
        |
        v
Email Digest Delivery
        |
        v
Store Sent Items (Deduplication)
```

## Features

### Intelligent Source Collection

The workflow collects:

### Hacker News

* Searches AI agent-related discussions
* Filters low-quality items
* Applies:

  * Minimum score threshold
  * Recency filtering
  * Duplicate prevention

### arXiv Research

Tracks recent papers related to:

* AI agents
* LLM agents
* Agentic systems

Filters papers based on publication date and stores previously processed items.

## AI Summarization

The workflow uses an LLM to transform raw research data into a technical digest.

The summarization prompt focuses on:

* Enterprise Gen AI architecture
* Front-end engineering impact
* Developer experience improvements
* Agent-based UI patterns
* New frameworks and models

The output is divided into:

## 🚀 Gen AI Research & Architecture

Technical summaries covering:

* Agent architectures
* AI orchestration frameworks
* Research papers
* Enterprise AI patterns

## 💻 Front-End & Engineering Workflows

Focused on:

* AI-powered development tools
* UI generation
* Agentic interfaces
* Rendering and performance improvements
* Front-end architecture changes

## Requirements

### Software

* n8n (self-hosted or cloud)
* OpenAI API access
* Gmail OAuth credentials (or another email provider)

### n8n Nodes Used

* Schedule Trigger
* HTTP Request
* Data Table
* Code
* LangChain LLM Chain
* OpenAI Chat Model
* Markdown
* Gmail

## Setup

1. Import the workflow JSON into n8n.

2. Configure credentials:

   * OpenAI API credential
   * Email provider credential

3. Create an n8n Data Table:

Example:

```
AI Digest Sent Items
```

Required columns:

| Column      | Type   |
| ----------- | ------ |
| external_id | string |
| title       | string |
| source      | string |
| url         | string |
| sent_at     | string |

4. Update the destination email address.

5. Activate the workflow.

## Configuration

### Schedule

Default:

```
Monday-Friday
08:00
```

### Hacker News Filtering

Current defaults:

```
Minimum points: 5
Maximum age: 3 days
Results: 40
```

### arXiv Filtering

Current defaults:

```
Maximum age: 7 days
Results: 20
```

## Security Notes

Before publishing:

* Remove n8n credential references
* Remove email addresses
* Remove instance metadata
* Replace private IDs with placeholders
* Never commit API keys or OAuth tokens

Recommended:

```
.env
credentials.json
*.secret
```

should be added to `.gitignore`.

## Future Improvements

Possible extensions:

* Add more sources:

  * GitHub Trending
  * Papers With Code
  * Hugging Face Papers
  * AI newsletters

* Add database storage:

  * PostgreSQL
  * Supabase
  * SQLite

* Add ranking:

  * Research impact score
  * Community engagement score
  * Enterprise relevance score

* Add publishing:

  * GitHub Pages digest archive
  * Notion integration
  * Slack/Teams delivery

## License

MIT License

## Author

Created as an experimental AI research automation workflow for exploring the evolution of AI agents and front-end engineering.
