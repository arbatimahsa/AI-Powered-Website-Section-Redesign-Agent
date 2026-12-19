# AI-Powered Website Section Redesign Agent

An AI-powered agent that transforms existing website sections through natural-language instructions, generating responsive and customizable redesigns while preserving the original website's visual identity.

## Overview

The AI-Powered Website Section Redesign Agent streamlines the process of redesigning website sections by combining Large Language Models (LLMs), website analysis, and iterative AI-driven refinement.

Instead of manually editing HTML and CSS, users can provide an existing website section, describe the desired changes in natural language, and receive a redesigned version with a live preview and reusable code.

The system is designed to understand existing design patterns and maintain visual consistency throughout the redesign process.

## Key Features

- **Website Analysis:** Extracts structural and visual information from existing web pages, including HTML, CSS, and design tokens.
- **Natural-Language Redesign:** Converts user instructions into redesigned website sections.
- **Design-System Awareness:** Uses existing visual patterns, colors, typography, spacing, and layout characteristics to maintain design consistency.
- **Responsive Code Generation:** Generates HTML, CSS, and JavaScript for redesigned sections.
- **Iterative Refinement:** Allows users to improve generated designs through additional natural-language feedback.
- **Version History:** Stores previous design iterations and allows users to revisit earlier versions.
- **User Feedback Integration:** Collects user ratings and comments to help guide subsequent design iterations.
- **Live Preview:** Displays generated designs in an interactive preview, with desktop and mobile viewing modes.
- **WordPress-Ready Output:** Provides code that can be adapted for integration into WordPress pages.
- **LLM Integration:** Supports configurable language models for initial generation and subsequent refinement.
- **Usage and Cost Tracking:** Tracks token consumption and estimated API costs across generation attempts.

## How It Works

The workflow consists of five main stages:

1. **Website Capture:** The system receives website information through a browser-based capture workflow.
2. **Design Analysis:** Existing structure, styles, and design characteristics are analyzed.
3. **AI-Powered Generation:** An LLM interprets the user's instructions and generates the redesigned section.
4. **Preview and Refinement:** Users review the result, provide feedback, and request further modifications.
5. **Version Management:** Generated iterations are stored so users can compare and revisit previous designs.

## High-Level Architecture

```text
Existing Website
       |
       v
Website Snapshot & Design Extraction
       |
       v
Design Context Preparation
       |
       v
LLM-Based Design Generation
       |
       v
HTML / CSS / JavaScript Output
       |
       v
Live Preview
       |
       v
User Feedback & Iterative Refinement
       |
       v
Version History & Feedback Storage
```

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| AI & Language Models | Large Language Models (LLMs) |
| AI Engineering | Prompt Engineering, Context Preparation |
| Backend & Interface | Gradio |
| Frontend | HTML, CSS, JavaScript |
| Data Storage | SQLite |
| Web Technologies | HTML, CSS, JavaScript, WordPress |

## Technical Highlights

- Context-aware generation based on existing website structures and design characteristics.
- Iterative refinement using targeted modifications instead of regenerating the entire section whenever possible.
- Separation of initial generation and feedback-oriented model configurations.
- Version tracking and user feedback storage.
- Token and API cost monitoring to support more efficient LLM usage.

## Project Status

**Prototype / Experimental**

The project has been developed as a functional prototype. Further improvements may include enhanced design evaluation, more advanced agent orchestration, improved code validation, and deployment-oriented infrastructure.

## Repository Scope

This is a public project showcase containing documentation and a high-level overview of the system.

The implementation source code and internal project materials are maintained separately and are not included in this repository.

## Author

**Mahsa Arbati**
