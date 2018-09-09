[Websocket | MDN](https://developer.mozilla.org/en-US/docs/Web/API/MessageEvent)

**`external make: string => t('msg)`**

Once created, you can operate on native Js objects in such way:

```ocaml
let ws = Websocket.make("ws://locahost/ws");

let onOpen = _ => {
 (*
  set callback:
  ws##onmessage #= handler; 
  *)
};

ws##onopen #= onOpen;

```

However, the interface exposes these publicly accessible methods:

**`let send = t('msg) => 'msg => unit`**;

**`let close = (~code=Js.Undefined.t(string), ~reason=Js.Undefined.t(string), t('msg)) => unit`**

**`let onOpen = t('msg) => (MessageEvent.t => unit) => unit`**

**`let onError = t('msg) => (MessageEvent.t => unit) => unit`**

**`let onClose = t('msg) => (CloseEvent.t => unit) => unit`**

**`let onMessage = t('msg) => (MessageEvent.t => unit) => unit`**

**`let setBinaryType = t('msg) => binaryType => string`**

Their use is demonstrated in the [example](https://github.com/graforlock/bs-websocket/tree/master/example/Web.re) section.

There's the [main type](https://github.com/graforlock/bs-websocket/blob/master/src/WebsocketClient.re#L69) that matches the Web API.