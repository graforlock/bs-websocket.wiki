[Websocket | MDN](https://developer.mozilla.org/en-US/docs/Web/API/MessageEvent)

**`external make: string => t('msg)`**

Additionally, these are public convenience methods that Websocket interface exposes:

**`let send = t('msg) => 'msg => unit`**;

**`let close = (~code=Js.Undefined.t(string), ~reason=Js.Undefined.t(string), t('msg)) => unit`**

**`let onOpen = t('msg) => (MessageEvent.t => unit) => unit`**

**`let onError = t('msg) => (MessageEvent.t => unit) => unit`**

**`let onClose = t('msg) => (CloseEvent.t => unit) => unit`**

**`let onMessage = t('msg) => (MessageEvent.t => unit) => unit`**

**`let setBinaryType = t('msg) => binaryType => string`**

There's the [main type](https://github.com/graforlock/bs-websocket/blob/master/src/WebsocketClient.re#L69) that matches the Web API.