# BooklyWorld

**BooklyWorld** is an AI-powered language learning platform designed to help users improve their English through reading books, contextual translation, and intelligent vocabulary learning.

The platform combines book processing, translation, AI-powered learning data generation, and real-time notifications in a distributed backend architecture.

**Learn English through reading.**

---

## Overview

BooklyWorld provides an integrated environment for reading books and learning English vocabulary in context.

Users can upload books, read their content, translate unfamiliar words and sentences, and save new vocabulary for further learning.

The platform goes beyond traditional translation by using AI to generate additional learning information for saved words, including meanings, parts of speech, contextual examples, and synonyms.

The goal is to make language learning more practical and engaging by combining reading, translation, and personalized vocabulary learning in one application.

## Key Features

- **Book Management** — Upload and manage books in supported formats.
- **Online Reading** — Read book content through a web-based reading interface.
- **Contextual Translation** — Translate unfamiliar words and sentences using DeepL.
- **Vocabulary Management** — Save unfamiliar words and organize personal vocabulary.
- **AI-Powered Learning** — Generate word meanings, definitions, examples, and synonyms.
- **Multiple Word Meanings** — Support different meanings and parts of speech for the same word.
- **Real-Time Notifications** — Receive updates about background operations without manually refreshing the application.

## System Architecture

The application follows a distributed, event-driven architecture consisting of independent backend services and a React frontend.

Backend services communicate asynchronously through Azure Service Bus using event-based messaging. This approach decouples services, separates business responsibilities, and allows multiple consumers to process the same event independently.

### Backend Services

#### 1. API Service

The main entry point for frontend communication.

Responsibilities:
- User authentication and authorization.
- Managing user profiles and application data.
- Handling book uploads and reading-related requests.
- Managing personal vocabulary and learning information.
- Exposing REST API endpoints.
- Coordinating application operations through events.

#### 2. Book Processing Service

Responsible for processing uploaded books and preparing their content for reading.

Responsibilities:
- Processing uploaded book files.
- Extracting and parsing book content.
- Supporting different book formats.
- Converting book content into a structured representation.
- Publishing processing events to other services.

#### 3. AI Learning Data Generation Service

Responsible for enriching users' vocabulary with AI-generated learning information.

When a user adds a word to their learning vocabulary, this service generates structured information to support vocabulary acquisition.

Responsibilities:
- Generating word meanings and definitions.
- Identifying parts of speech.
- Generating contextual usage examples.
- Generating synonyms.
- Supporting words with multiple meanings.
- Preparing structured learning data for storage and further use.

The generated information helps users understand not only what a word means, but also how it is used in different contexts.

#### 4. Notification Service

Responsible for delivering real-time notifications to the frontend.

Responsibilities:
- Consuming application events.
- Processing notification requests.
- Maintaining a persistent connection with the frontend.
- Delivering updates about background operations and processing results.

## Frontend

The frontend is built with **React, TypeScript, and Vite**.

It provides the user interface for:
- Uploading and reading books.
- Translating words and sentences.
- Managing personal vocabulary.
- Exploring AI-generated learning information.
- Receiving real-time notifications.

## Event-Driven Communication

Backend services communicate through **Azure Service Bus** using asynchronous event-based messaging.

**MassTransit** is used to integrate messaging into the .NET services.

This architecture provides:

- Loose coupling between services.
- Independent event processing.
- Separation of business responsibilities.
- Support for multiple consumers subscribing to the same events.
- Improved maintainability and extensibility.
- The ability to introduce additional services without tightly coupling them to existing components.

## External Integrations

### DeepL API

The platform integrates with DeepL for initial translations of words and sentences.

DeepL provides translation capabilities, while AI-powered services generate additional vocabulary information for language learning.

### AI Integration

AI integration is used to generate structured learning content for vocabulary items, including meanings, parts of speech, contextual examples, and synonyms.

## Database and Storage

**PostgreSQL** is used as the primary relational database.

**Azure Blob Storage** is used to store uploaded books and processed files.

## Cloud Infrastructure

The application is hosted on **Microsoft Azure** and uses the following services:

| Azure Service | Purpose |
|---|---|
| Azure App Service | Hosting backend applications and services |
| Azure Service Bus | Asynchronous communication between backend services |
| Azure Blob Storage | Book and file storage |
| Azure Key Vault | Secure management of application secrets and configuration |

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | C#, ASP.NET Core, .NET |
| Frontend | React, TypeScript, Vite |
| Database | PostgreSQL |
| Messaging | Azure Service Bus, MassTransit |
| AI Integration | OpenAI API |
| Translation | DeepL API |
| Cloud Platform | Microsoft Azure |
| Application Hosting | Azure App Service |
| File Storage | Azure Blob Storage |
| Secrets Management | Azure Key Vault |
| Testing | Unit Testing, xUnit |
| Architecture | Event-Driven Architecture, Distributed Services |

## Testing

The backend includes unit tests to verify business logic and ensure the reliability of individual application components.

Unit testing helps:
- Validate business logic independently.
- Verify expected application behavior.
- Detect regressions during development.
- Improve maintainability and code quality.
- Reduce the risk of introducing defects when extending existing functionality.

## Project Goals

BooklyWorld aims to make language learning more practical and engaging by combining reading, contextual translation, and AI-powered vocabulary enrichment in one platform.

From a technical perspective, the project demonstrates the implementation of:

- Distributed backend services using .NET.
- Event-driven communication with Azure Service Bus and MassTransit.
- Asynchronous processing and independent service responsibilities.
- AI integration for structured learning data generation.
- Real-time communication between backend and frontend.
- Cloud-based application hosting and infrastructure on Microsoft Azure.
- Unit testing and maintainable application design.

---
