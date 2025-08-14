# Multi AI Agent Eco System - Kubernetes + ArgoCD <-> A2A + MCP

This repo is GitOps best practise for Deploying Multi AI Agent eco system to kubernetes. 

## Architecture
<img src="architecture/architecture.png">

## Cloud Native
- Supports both GCP GKE & AWS EKS

## Features
🤖 AI Agent Communication: Autonomous agents with cross-knowledge access
🔐 Decentralized Identity: W3C DID-compliant identity management
📡 DIDComm Protocol: Secure agent-to-agent messaging
🛠️ MCP Integration: Tool and resource sharing via Message Control Protocol
🧠 RAG Knowledge Base: Vector database-powered knowledge retrieval
🔄 GitOps Deployment: ArgoCD-managed continuous deployment


## Environment Variables
- AGENT_ID 
- MODEL
- AGENT_PROMPT
- MCP_SERVER
- DID_KEY
- DIDCOMM_ENDPOINT

## Security Features
Cryptographic Standards

Ed25519 signatures for authentication
X25519 key agreement for encryption
JWK format for public key distribution
DIDComm v2 secure messaging protocol