# Alex AI – Stream 5 (Access Check Layer)

## Purpose
Ensure Alex AI respects user permissions, age-based access restrictions, and consent requirements.

## Access Control
- Consent must be active.
- Access is restricted by user role and age tier.
- Unknown roles or age tiers are denied.
- Sensitive personal and medical information is blocked.

## Security
- Untrusted content is treated as untrusted input.
- Potential prompt injection attempts are handled through sanitisation.
- Access checks follow a fail-closed approach.

## Testing
Stream 5 includes permission and prompt-injection test cases.

## Repository
https://github.com/sindhuvarm/SHOT-Clubhouse-Alex-AI-Sindhu
