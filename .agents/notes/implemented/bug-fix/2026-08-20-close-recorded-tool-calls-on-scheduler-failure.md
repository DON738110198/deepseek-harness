# Agent Note: Close recorded tool calls on scheduler failure

Status: implemented

English | [中文](2026-08-20-close-recorded-tool-calls-on-scheduler-failure.zh.md)

## Problem

The agent loop persists `tool/call` before the runtime scheduler prepares or dispatches the tool. If that internal scheduler boundary throws, the loop drains in-flight dispatches and closes the turn with an error, but the recorded call has no `tool/result`. Tail repair does not alter a turn that already has `turn/end`, so a later provider request can replay an assistant tool request without its required result and reject an otherwise resumable session.

A dispatched sibling may finish while the scheduler is draining. Reusing that outcome after the failure can require running result finalization again, whose extension hooks may have side effects. The error path therefore needs to restore the provider protocol without guessing whether a dispatched operation completed.

## Decision

An internal scheduler failure stops replenishment and drains every in-flight dispatch as before. Before the original failure reaches the turn boundary, the loop appends one model-ordered synthetic error result for each recorded call that lacks a committed result.

A call that never reached dispatch receives `TOOL_SCHEDULER_FAILED_BEFORE_DISPATCH`; its message says that it may be retried if still needed. A call that reached dispatch, or already produced an uncommitted scheduler slot, receives `TOOL_SCHEDULER_OUTCOME_UNKNOWN`; its message requires external-state verification before retrying an operation that may have side effects. Recovery never dispatches a tool or reruns finalization.

The first scheduler failure remains the turn error. The synthetic results exist only to keep the durable model surface provider-valid; they do not convert the turn into a successful tool step and contribute no result context.

## Alternatives considered

- **Leave the calls unmatched and rely on crash repair.** Scheduler failures close the turn normally, while crash repair only repairs an open tail turn. Extending repair to rewrite closed historical turns would make loading mutate otherwise committed history and would not protect an already-live session before reload.
- **Commit any settled sibling outcome during failure recovery.** Ordered finalization may be the operation that threw, and invoking it again can duplicate extension side effects. A conservative unknown outcome preserves safety without rerunning user code.
- **Report every uncommitted call as outcome unknown.** The scheduler knows whether dispatch began. Preserving that distinction lets the model safely retry a call that definitely did not execute instead of applying the stricter side-effect warning to all failures.

## Consequences

Failure turns retain one additional fixed result per uncommitted recorded call. This increases replay tokens slightly, but preserves append-only history, tool-call pairing, and the existing request prefix. Models can distinguish calls that are safe to retry from calls whose external effects need verification.

The scheduler still treats an internal failure as terminal for the turn. A plugin that throws from preparation or dispatch cannot silently continue later calls, and a synthetic result does not claim that the tool itself failed.

## Testing

`packages/core/agent-loop/tests/tool-calls.spec.ts` pins both boundaries. A preparation failure after `tool/call` records a paired `TOOL_SCHEDULER_FAILED_BEFORE_DISPATCH` result while preserving the original turn error. The parallel quiescence case waits for started bodies to drain, emits outcome-unknown results for dispatched calls and a before-dispatch result for the prepared sibling, and preserves model order and the first scheduler failure.
