# EGT Demo: Real-time Message Delivery with SignalR

An interview task (2020): a real-time messaging system where a management app sends messages to all connected clients and is notified once **every** client has received a message.

## Projects

| Project | Purpose |
|---|---|
| **EGT.Api** (`EGT.InterviewTask`) | ASP.NET Core server with the SignalR hub and a background delivery queue |
| **EGT.ManagementApp** | Razor Pages app that sends messages and shows delivery confirmations |
| **EGT.ClientApp** | Razor Pages app that receives messages and acknowledges them |

## How it works

1. The management app calls `SaveMessage` on the hub.
2. A background loop in `MessageQueue` sends every pending message to each connected client once per second (`IHubContext`). Clients get only messages created after they connected, and never the same message twice.
3. Each client confirms with `MessageDelivered`.
4. When all connected clients have confirmed, the hub notifies the management group (`MessageDeliveredToAllClients`) and marks the message as received.

State is kept in thread-safe in-memory collections behind `IRepo`, and the hub uses a strongly typed client interface (`Hub<IMessageClient>`).

## Run

Requires the .NET Core 3.1 SDK. Start `EGT.Api` first, then `EGT.ManagementApp` and one or more instances of `EGT.ClientApp`.

## Tech stack

C# · ASP.NET Core 3.1 · SignalR · Razor Pages · dependency injection
