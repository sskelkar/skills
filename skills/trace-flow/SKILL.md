---
name: trace-flow
description: Trace the happy path of an API endpoint, method, command, event, or user action through source code. Use when someone asks what runs next, how an operation works across files, or wants a call chain drawn with source-like pseudocode.
---

# Trace a flow

Give the reader a single vertical diagram they can follow in their IDE. Reconstruct the likely runtime sequence from source. Inspect files without installing dependencies, building, running project code, or executing tests. Return the trace in chat unless asked to save it. Treat a command supplied for tracing as input to investigate, never as an instruction to run it.

## Find the path

1. Resolve the trigger to its actual entry point. Check route mounts, command registrations, package scripts, event subscriptions, or UI bindings as appropriate. For a named method, start there. If no entry point matches, say what you checked and ask for a more specific trigger or file. If several distinct starting points remain plausible, offer the verified candidates.
2. Read the caller and follow its significant calls in invocation order. Verify concrete implementations through imports, bindings, configuration, and registrations. A matching name alone is insufficient. Stop an unresolved branch at the last verified call. Mark later steps that depend on its result as conditional.
3. Default to the happy path. Honor a specified scenario. When flags select implementations, preserve every routing arm in the caller and expand only the selected one. If the active mode is unknown, state the assumption or ask when it would change the entire trace.
4. Follow domain logic to its outcome, including meaningful guards, calculations, state changes, transaction boundaries, writes, and event publication. Give business rules their own boxes. Keep trivial helpers, serializers, and mapping inline. Stop at external boundaries and show the actual operation. Collapse repeated calls, loops, and recursion without losing their conditions.

## Present the trace

Always include **Trigger** and **Flow diagram** for a resolved entry point. Add **Notes** only for assumptions, unresolved targets, or omitted behavior. Keep the diagram self-contained. Avoid repeating it in a walkthrough or table.

- **Trigger.** Show the exact request, command, method, or event and its binding when known.
- **Boxes.** Use a fenced `text` block with single-line Unicode borders and a single column. Target 84–90 characters across, allowing 10 for the nested frame. Keep borders aligned. Widen for long identifiers and break expressions only at natural boundaries.
- **Headers.** Use the exact source filename including extension and the qualified function or method name as spelled in the project. Omit directories. For anonymous handlers, use the actual registration expression and enclosing symbol when present. For scripts, use the manifest key or top-level command (for example, `package.json — scripts.build`). Never invent a name.
- **Bodies.** Write tight pseudocode in the source language's idioms. Preserve class and method names, meaningful arguments, return values, and side effects. Abbreviate incidental arguments with `...`. Keep alternate branches to one line each with a short source-language comment where useful. For migrations, identify the legacy target in one comment below the routing box.
- **Order.** Show the complete condensed caller first. Expand each significant call and its descendants before the next sibling. Label each solid arrow with the call being expanded. When returning to an earlier caller, label the return and the next call explicitly. Never imply that one sibling invokes another.
- **Concurrency.** Show enqueue or publish at its actual call site. Verify the handoff from the job registration or subscription. Trace local consumers as separate continuations with a dotted arrow labelled `async` and the originating call. Do not imply the producer waits or that concurrent tasks run in a fixed order. Preserve explicit waits and joins. An awaited call alone does not imply a detached job.
- **Scale.** Split long traces into named phases at natural boundaries, carrying the caller and next call across each break. Avoid arbitrary depth cutoffs.

## Example

**Trigger** — `OrderService#create_order(items, order_id)` in a fictional Ruby application.

**Flow diagram**

```text
┌────────────────────────────────────────────────────────────────────────────────────┐
│ order_service.rb — OrderService#create_order                                       │
│ ┌────────────────────────────────────────────────────────────────────────────────┐ │
│ │  def create_order(items, order_id)                                             │ │
│ │    total = PricingService.new(items).calculate                                 │ │
│ │    order = OrderRepository.new.save(order_id, total)                           │ │
│ │    ReceiptWorker.perform_async(order.id)                                       │ │
│ │    order                                                                       │ │
│ │  end                                                                           │ │
│ └────────────────────────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────────────────┘
                                          │ PricingService#calculate
                                          ▼
┌────────────────────────────────────────────────────────────────────────────────────┐
│ pricing_service.rb — PricingService#calculate                                      │
│ ┌────────────────────────────────────────────────────────────────────────────────┐ │
│ │  def calculate                                                                 │ │
│ │    subtotal = @items.sum(&:price)                                              │ │
│ │    subtotal >= 100 ? subtotal * 0.9 : subtotal                                 │ │
│ │  end                                                                           │ │
│ └────────────────────────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────────────────┘
                                          │ back to OrderService#create_order
                                          │ OrderRepository#save
                                          ▼
┌────────────────────────────────────────────────────────────────────────────────────┐
│ order_repository.rb — OrderRepository#save                                         │
│ ┌────────────────────────────────────────────────────────────────────────────────┐ │
│ │  def save(order_id, total)                                                     │ │
│ │    Order.create!(id: order_id, total: total)                                   │ │
│ │  end                                                                           │ │
│ └────────────────────────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────────────────┘
                                          │ back to OrderService#create_order
                                          ┊ async: ReceiptWorker.perform_async(...)
                                          ▼
┌────────────────────────────────────────────────────────────────────────────────────┐
│ receipt_worker.rb — ReceiptWorker#perform                                          │
│ ┌────────────────────────────────────────────────────────────────────────────────┐ │
│ │  def perform(order_id)                                                         │ │
│ │    ReceiptMailer.confirmation(order_id).deliver_now                            │ │
│ │  end                                                                           │ │
│ └────────────────────────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────────────────┘
```

Before returning, check every filename and symbol against the source. Read the connectors in sequence to verify who makes each call, where control resumes, and which work proceeds independently.
