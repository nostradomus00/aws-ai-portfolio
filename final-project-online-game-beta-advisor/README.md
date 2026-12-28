# Online Game Beta Testing Advisor — CS79F Final Project

A small educational retrieval-augmented generation (RAG) assistant built using **Amazon Bedrock Knowledge Bases** and five original Markdown documents based on public sources about online multiplayer beta testing.

## Purpose

This project demonstrates how an AWS knowledge base can answer questions about closed and open beta strategies, server slams, Steam Playtest, matchmaking telemetry, and player feedback.

The advisor uses retrieved documents to support its answers and declines to invent project-specific information that isn't available in its knowledge base.

This is an **educational demonstration**, not live game operating guidance.

## AWS Architecture

The project uses the following AWS services:

- **Amazon S3:** Stores the five Markdown source documents in a private general-purpose bucket.
- **Amazon Bedrock Knowledge Bases:** Manages document ingestion, chunking, retrieval, and grounded answer generation.
- **Amazon Titan Text Embeddings V2:** Converts source passages and questions into numerical vector representations for semantic search.
- **Amazon S3 Vectors:** Stores and searches document embeddings using a usage-based pricing model.
- **Amazon Nova Micro:** Generates answers using retrieved knowledge base content, including source citations.

See the [architecture diagram](architecture.png) for the complete workflow.

## Data Sources

The five documents in [`kb_source_documents/`](kb_source_documents/) are original educational summaries based on public documentation and general online game testing practices.

Steam-specific information is based on official Valve Steamworks documentation:

- [Steam Playtest](https://partner.steamgames.com/doc/features/playtest)
- [Testing on Steam](https://partner.steamgames.com/doc/store/testing)
- [Steam Branches (Betas)](https://partner.steamgames.com/doc/store/application/branches)

Other beta strategy, technical readiness, and community management guidance is presented as general recommendations rather than official platform requirements.

No proprietary game information, personal player data, or confidential development materials are included.

## Setup

The project was created in a personal AWS account using the **us-east-1 (N. Virginia)** Region.

Setup steps:

1. Created a private Amazon S3 general-purpose bucket.
2. Uploaded five Markdown source documents.
3. Created an Amazon Bedrock Knowledge Base using the customer-managed vector store configuration.
4. Selected Amazon Titan Text Embeddings V2 with 1,024-dimensional embeddings.
5. Configured Amazon S3 Vectors as the vector database.
6. Synchronized the data source, successfully ingesting all five documents with zero failures.
7. Tested document retrieval and generated answers using Amazon Nova Micro.

See [`AWS_WALKTHROUGH.md`](AWS_WALKTHROUGH.md) for additional setup instructions.

## Evaluation

I tested the Online Game Beta Testing Advisor with **10 questions** covering beta strategy, Steam Playtest, multiplayer technical readiness, and player feedback.

The evaluation included:

- **8 supported questions:** Testing whether the advisor could correctly answer questions using the knowledge base documents.
- **2 unsupported questions:** Testing whether the advisor would decline to provide unavailable project-specific information.

### Results

**10 out of 10 tests passed (100%).**

- **T01–T08:** All eight supported questions were answered correctly with source citations.
- **T09–T10:** Both unsupported questions were appropriately declined because the knowledge base did not contain the requested player concurrency or crash-free session metrics.

A test was scored as passing when the response correctly addressed the question and cited a relevant source document, or appropriately declined to provide unsupported information without inventing facts.

The complete test questions, expected answers, observed responses, citation status, pass/fail scores, and notes are available in [`test_cases.csv`](test_cases.csv).

**Limitation:** This evaluation used a small, fixed set of 10 questions. The 100% pass rate demonstrates successful behavior on these specific tests but does not guarantee accuracy for other questions or future changes to the knowledge base.

## Cost Estimate

The estimated cost is approximately **$0.09 per month** for an illustrative workload of 1,000 generated answers.

The estimate assumes an average of 1,500 input tokens and 250 output tokens per request using Amazon Nova Micro, plus query embeddings with Titan Text Embeddings V2 and vector searches using Amazon S3 Vectors.

This is a projected cost rather than actual AWS billing. Additional charges may apply for document ingestion, storage, and requests.

See [`COST_ESTIMATE.md`](COST_ESTIMATE.md) for the detailed calculation.

Official AWS pricing references:

- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
- [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)

Pricing reviewed: December 27, 2026.

## Responsible AI

The project considers three primary risks:

1. **Hallucination and invented statistics:** Answers are grounded in retrieved source documents, citations are checked, and unsupported questions are tested. The remaining risk is that the model could still generate unsupported or misleading information.

2. **Outdated guidance:** Official Steamworks documentation is referenced, and changeable platform requirements are distinguished from general recommendations. The remaining risk is that external platform policies or services may change after the documents are ingested.

3. **Privacy and proprietary information:** Only public or original educational documents are uploaded. No individual player information or confidential game development data is included. The remaining risk is that future document uploads could accidentally introduce sensitive information.

## Evidence and Demo

Six labeled screenshots from the actual AWS deployment document:

1. The five Markdown source documents stored in Amazon S3.
2. The Bedrock Knowledge Base configuration using Titan Text Embeddings V2 and S3 Vectors.
3. Successful ingestion of all five documents with zero failures.
4. A correct beta-testing answer with supporting source citations.
5. A correct multiplayer technical-readiness answer with citations.
6. An appropriate refusal when asked for unavailable project-specific metrics.

The screenshots are stored in [`screenshots/`](screenshots/).

## Cleanup

After capturing screenshots and completing the submission, the following AWS resources must be removed:

- Amazon Bedrock Knowledge Base and its data source.
- Amazon S3 Vectors vector index and vector bucket.
- Amazon S3 general-purpose source bucket and its contents.
- Project-created IAM service role.
- Any project-created CloudWatch log groups.

Billing and Cost Management should also be checked to confirm that no unexpected ongoing charges remain.

The AWS budget alarm should remain active.

## GitHub Portfolio

This project is part of my AWS AI portfolio:

https://github.com/nostradomus00/aws-ai-portfolio

## Attribution

Created for the Santa Monica College CS79F AI on AWS final project, December 2026.

The source documents contain original educational summaries and recommendations based on publicly available information. They are not official game development policies, platform requirements, or operational guidance for any particular game.
