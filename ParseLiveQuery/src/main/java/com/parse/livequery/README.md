# com.parse.livequery

This directory owns the LiveQuery wire protocol for the library, namely the connect handshake, the subscribe and unsubscribe operation family, the `requestId` correlation map, event dispatch, and the WebSocket transport abstraction.

## Owned Files

- `ParseLiveQueryClient.java` public interface plus `Factory` overloads.
- `ParseLiveQueryClientImpl.java` protocol state machine, reconnect scheduling, dispatch.
- `ParseLiveQueryClock.java` injectable clock and scheduler.
- `Subscription.java` requestId, frozen query state, callback lists.
- `SubscriptionHandling.java` handler interface plus `Event` enum.
- `ClientOperation.java` with `ConnectClientOperation.java`, `SubscribeClientOperation.java`, `UnsubscribeClientOperation.java` for wire encoding.
- `WebSocketClient.java`, `WebSocketClientFactory.java`, `OkHttp3SocketClientFactory.java` for the transport port and its OkHttp3 adapter.
- `ParseLiveQueryClientCallbacks.java` and `LiveQueryException.java`.

## Invariants

1. requestId is the only wire correlation key and the subscription map key.
2. No subscribe is sent before the server `connected` message.
3. `objectId` is always force-injected into `fields`.
4. Callback lists are `CopyOnWriteArrayList` so concurrent register and dispatch are safe.
5. All current-time reads go through the injectable clock and never a direct date constructor.
6. The session token is forwarded in payloads and never logged.
7. `didUnsubscribe` fires only on explicit `unregister()`, never on socket close.
8. The subscription map stays thread-safe and `close` on the socket client is synchronized.

## Risks

- `ParseLiveQueryClientImpl.subscribe` and `disconnect` plus `OkHttp3SocketClientFactory.open`, `send` and `close` are the god nodes. Reconnect and send paths are the upstream merge-conflict surface where `TestReconnectBackoff` and `TestAdversarialFixes` must be re-run after any merge.
- Must wait for server `connected` before sending subscribes (race fix).
- `SubscribeClientOperation` must always include `objectId` in `fields` or events drop silently.
- `sessionToken` is sensitive — never log it; send-path logs mask it as `***`.
- Global server errors (no `requestId`) still reach `dispatchServerError`.
- Reconnect retries forever with capped backoff plus clock jitter unless the user disconnects.

## Pointer Comment Status

- The one-line sibling-docs pointer is deferred and recorded in `ADR-009` in `./DECISIONS.md`.
