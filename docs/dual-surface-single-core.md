# Dual Surface / Single Core

FramePrime's current architecture direction is **Dual Surface / Single Core**.

## Surface A — FramePrime GUI

The GUI remains a first-class product for users who do not use external agent environments.

Users can work through FramePrime without an external agent host or MCP connection.

## Surface B — Future Agent Interface

A future agent-facing surface is planned for users who work through external agent environments.

**MCP / Agent Interface status: `FUTURE_NOT_IMPLEMENTED`.**

The architectural direction is that an agent should invoke stable FramePrime capabilities rather than remote-control the website or bypass business rules.

## Shared product rules

The design goal is that the future agent surface would follow the same user ownership, Credit and safety rules as the existing GUI. It is not a separate privileged product. Users retain the ability to review and revise their work.

## HyperFrames / external authoring boundary

HyperFrames participates in designated FramePrime production video-rendering paths. Historical evaluation usage and separate external authoring environments are distinct roles.

An external authoring environment may also exist upstream; this is an allowed workflow, not a requirement for every FramePrime workflow.

## Status

- GUI: active product surface
- Single-core rule: active architecture direction
- MCP / Agent Interface: `FUTURE_NOT_IMPLEMENTED`
