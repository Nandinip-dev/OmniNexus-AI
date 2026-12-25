# System Architecture

OmniNexus AI uses OmniRoute as its centralized AI gateway.

## Main Components

1. React frontend
2. FastAPI backend
3. OmniRoute gateway
4. External AI providers
5. PostgreSQL database

## Request Flow

User -> React -> FastAPI -> OmniRoute -> AI Provider

AI Provider -> OmniRoute -> FastAPI -> React -> User