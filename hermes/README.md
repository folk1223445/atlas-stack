# Hermes

This folder contains Atlas-specific Hermes runtime configuration.

## Purpose

Hermes is the agent runtime for Atlas.

Open WebUI provides the chat UI, login, users, and conversation history.
Hermes provides agent reasoning, profiles, skills, memory, subagents, and tool execution.

## Planned Structure

- config/ - Hermes runtime config
- profiles/ - Atlas, Cyber, DevOps, and Report profiles
- skills/ - Atlas skills and procedures
- workspace/ - Dedicated agent workspace
- memory/ - Hermes memory storage
- scripts/ - Setup and helper scripts

## First Goal

Run Hermes standalone before connecting it to Open WebUI.