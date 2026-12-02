# JAJARV

The original Jarvis repository.

Jarvis is my personal AI assistant: a voice-driven system that runs on hardware I own and operate. It began as Python voice-command scripts for automating my computer and has grown into a full home-lab platform that can control machines, run builds and ship software on command.

## Capabilities

- **PC control:** opens apps, types, clicks and runs PowerShell on my Windows machine by voice
- **Server operations:** runs commands and builds on a dedicated Linux VM
- **Deployment:** publishes web apps to my own domain, kevtek.dev
- **Remote access:** works from anywhere, by voice call or through smart glasses

## Architecture

- **Compute:** Proxmox cluster on Dell OptiPlex hardware
- **Core:** Ubuntu VM running a custom MCP (Model Context Protocol) server
- **Networking:** MikroTik router, with secure remote access through a Cloudflare Tunnel
- **AI layer:** connected to Claude as a custom connector, with tools for PC control, shell access and app publishing

## Status

Under active development.
