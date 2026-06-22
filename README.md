# SSIVR AI Agent

This repository contains configuration artifacts for a healthcare pharmacy self-service IVR AI agent. The agent is designed to help customers authenticate, check prescription refill availability, place refill orders, and check order status.

## Repository Contents

- `openapi.yaml` - OpenAPI 3.0.1 specification for the healthcare patient, authentication, refill, order placement, order status, and Amazon Connect handoff APIs.
- `prompt.txt` - System prompt and operating instructions for the AI customer service agent, including authentication flow, language handling, HIPAA-conscious response rules, formatting requirements, and tool-use guidance.

## API Overview

The OpenAPI specification defines the following operations:

- `searchPatientsByPhoneNumber` - Search patients by 10-digit phone number.
- `authenticateCustomer` - Authenticate a customer before protected account actions.
- `getRefill` - Retrieve available prescription refill information.
- `placeOrder` - Place a prescription refill order.
- `getOrderStatus` - Retrieve prescription order status.
- `sendToConnectFlow` - Send collected data to an AWS Connect flow.

## Agent Behavior

The prompt configures the agent to:

- Support prescription refill inquiries, refill ordering, and order status checks.
- Authenticate customers before sharing protected refill, order, or account details.
- Use runtime session and API values instead of sample values from examples.
- Respond in the customer's detected language when supported by the deployed model.
- Format responses for Amazon Connect and knowledge base citation handling.
- Escalate to a human agent only when required by the defined flow or explicitly requested by the customer.

## Usage Notes

Review and validate both files before deployment to ensure endpoint URLs, authentication requirements, tool schemas, and operational rules match the target AWS Connect and API Gateway environment.

Do not commit real patient data, production credentials, API keys, or protected health information to this repository.
