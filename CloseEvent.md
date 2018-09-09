[CloseEvent | MDN](https://developer.mozilla.org/en-US/docs/Web/API/CloseEvent)

**`external code : t => int`**

**`external reason : t => string`**

**`external wasClean : t => bool`**


There's also a `code` type variant with a mapping that denote all closure codes:
```
  type code =
    | NormalClosue
    | GoingAway
    | ProtocolError
    | UnsupportedData
    | Empty_
    | NoStatus
    | AbnormalClosure
    | InvalidFramePayload
    | PolicyViolation
    | MessageTooBig
    | MissingExtension
    | InternalError
    | ServiceRestart
    | TryAgainLater
    | BadGateway
    | TLSHandshake
    | CustomCode(int, t)

  let code = ev =>
    switch (code(ev)) {
    | 1000 => NormalClosue
    | 1001 => GoingAway
    | 1002 => ProtocolError
    | 1003 => UnsupportedData
    | 1004 => Empty_
    | 1005 => NoStatus
    | 1006 => AbnormalClosure
    | 1007 => InvalidFramePayload
    | 1008 => PolicyViolation
    | 1009 => MessageTooBig
    | 1010 => MissingExtension
    | 1011 => InternalError
    | 1012 => ServiceRestart
    | 1013 => TryAgainLater
    | 1014 => BadGateway
    | 1015 => TLSHandshake;
    | n => CustomCode(n, ev)
    };
```