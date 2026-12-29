# Architecture and limitations

## Three independent examples

1. Internal assistant: check simulated access approval, retrieve a canned support response or route to a human.
2. Registration: validate a fictional email domain and enforce permitted state transitions using synthetic inputs.
3. Customer assistant: recognize a greeting, match a fictional product code, clarify an uncertain request or return an escalation response.

Each JSON file is a two-node n8n workflow: a manual trigger and a Code node running a set of test cases. No channels, databases or AI services are connected.

## Path toward a real integration

A production implementation would need a verified messaging webhook, server-side identity validation, rate limiting, parameterized database queries, retrieval of approved content, a constrained LLM response schema, human handoff and privacy-aware logging. These are design considerations, not features of the included demos.

Keep secrets in n8n credentials or appropriate secret storage; never commit environment values, private exports or customer records. Derive authorization from trusted server-side identity rather than user-provided flags. Test duplicates, failure paths, recovery, access boundaries and real channel delivery before deployment.

## Test interpretation

The sample code was evaluated independently of n8n using synthetic cases (3 + 6 + 5 checks). The results validate the included routing logic only. They do not establish n8n runtime compatibility, live messaging, production security, latency or business impact.
