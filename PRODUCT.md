# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Open decision. The user did not select a stack for the interface.

## Users

Developers who give their coding agents access to databases during development.

## Product Purpose

db-mcp is an MCP server that gives agents access to multiple database servers. The user controls what each agent can read and write.

## Positioning

An agent cannot read database content by default. Access starts only after the user decides on the fields across all tables. For sensitive fields, the agent gets masked values or random generated data instead of the real values.

## Capabilities and Constraints

- db-mcp connects agents to multiple database servers.
- The user decides on the read permissions and the write permissions.
- The user decides which fields are sensitive in a database.
- For each sensitive field, db-mcp masks the value or generates random data in its place.
- By default, an agent has no permission to read database content. This stays until the user decides on the fields across all tables.

Open decisions:

- The user interface: a web app, a landing page or docs, or no interface. The platform `web` is the default value until this decision.
- The supported database engines.
- Whether an agent can read the schema before the user decides on the fields.

## Evidence on Hand

None. The project has no product code, demo, or testimonial. Do not invent them.

## Product Principles

- Deny by default: no decision means no access to content.
- The user decides on permissions and sensitive fields. The agent does not.
- Real values of sensitive fields do not reach the agent.
