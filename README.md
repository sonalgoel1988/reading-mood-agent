
# Reading Mood Agent

### AI-Powered Personalised Book Recommendation System

## Project Overview

Reading Mood Agent is an AI-powered automation system that recommends books based on a reader's mood, emotional preferences and desired reading experience.

The AI agent interprets natural-language inputs, searches a curated book database and generates personalised recommendations with matching explanations and a best overall book match.

The results are automatically stored in Google Sheets and delivered to the user through email.

## Key Features

- Natural-language reading preference analysis
- Database-grounded book recommendations
- Personalised explanations for each recommendation
- Best overall book match identification
- Structured AI response processing
- Automated result storage and email delivery

## Technology Stack

| Tool | Purpose |
|---|---|
| Google Forms | User input collection |
| Google Sheets | Book database and result storage |
| Make.com | Workflow automation |
| Make AI Agent | Intelligent recommendation generation |
| JSON, Iterator & Text Aggregator | Structured data processing |
| Gmail | Automated email delivery |

## System Architecture

The system follows an automated workflow integrating user input, AI intelligence, database retrieval, structured data processing and output delivery.
[View System Architecture Diagram (PDF)](screenshots/architecture-diagram.pdf)

## How It Works

1. The user describes their reading mood through Google Forms.
2. Google Sheets triggers the Make.com workflow.
3. The AI Agent analyses preferences and searches the connected book database.
4. JSON Parser structures the AI-generated response.
5. Iterator and Text Aggregator process and format individual recommendations.
6. Google Sheets stores the final results.
7. Gmail delivers personalised recommendations to the user.
   ![Make.com Workflow](screenshots/make-workflow.png)

## Sample Results

For a reading request involving age-gap romance, the agent recommended:

- The Homemaker — Jewel E. Ann
- The Naked Fisherman — Jewel E. Ann

**Best Overall Match:** The Homemaker

The agent explained each recommendation and acknowledged differences between the requested emotional intensity and the available books rather than forcing unsuitable matches.

![Sample AI Recommendation Output](screenshots/form-response-2.png)

[View All Project Screenshots](screenshots/)

## Skills Demonstrated

- AI agent configuration and prompt engineering
- External database integration
- Structured JSON processing
- Dynamic data mapping
- Iteration and text aggregation
- End-to-end workflow automation
- Workflow testing and troubleshooting

## Project Status

Functional prototype — implemented and tested.



