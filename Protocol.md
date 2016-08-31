# Overview
This page describes the protocol used by the client and the server.

## Protocol
### Type encoding
* `u8`, `u16`, `u24`, `u32`, `u64` are all unsigned integers with the corresponing amount of bits. They are encoded with the most significant byte first (Big-Endian), and padded with the leading zero bits to fit the size.
  * A `u32` value `123456` (0x1E240) after encoding produces 4 bytes: `00 01 E2 40`.
* `string` is the variable-length string. The string holds arbitrary bytes, and is preceded by the 3-bytes-long unsigned number indicating the length of string (not including the length bytes).
  * An encoded string `"Hello, world"` looks like this:
```
00 00 0C -- length
         48 65 6C 6C 6F 2C 20 77 6F 72 6C 64 -- the "hello, world" string in the hex representation
```
* `bool` is the boolean type that can be either `true` of `false`. In the former case, it's encoded with the `FF` bytes, and if the value is false, the encoded value is `00`.
  * A `bool` value `true` is represented in the following sequence of bytes: `FF`.
* `vector` is the variable-length array of elements of the same type. It's preceded by the three-bytes-long size (the amount of elements, not the total length of the data), and followed by the elements.
  * A `vector` of three `string`s: `"oh"`, `"my"`, `"dog"` is encoded like this:
```
00 00 03 -- amount of elements (3)
         00 00 02 -- the length of the first string
                  6F 68 -- the hex values of ASCII-encoded string "oh"
                        00 00 02 -- the length of the second string
                                 6D 79 -- "my"
                                       00 00 03 -- the length of the third string
                                                64 6F 67 -- "dog"
```

### Header
All vremote messages have the following header:
```
[u8: opcode] [u24: length¹] [length¹: data]
```

### Initiating the connection
First, the client connects to the server (either via a plain TCP, or a secure TLS connection). The server accepts the connection and waits for user confirmation. Then, the authentication sequence begins.

### Authentication sequence
* The client sends `AuthClient` message with the following format:
```
AuthClient.opcode = 0x01
AuthClient = [string: user] [string: password] [ConnectionMode: connection mode] [u16: ping interval (30..180)]
Connection Mode = {
  0x00: GPU + Keyboard emulation
  0x01: GPU emulation only
  0x02: Keyboard emulation only
  0x03: Custom data
}
```
If the `InitialData.pingInterval` is not in range of `30..180`, the server MAY choose its own value.

* The server responds with the `AuthServer` message:
```
AuthServer.opcode = 0x02
AuthServer = [AuthResult: auth result] [string: display message]
AuthResult = {
  0x00: Authenticated
  0x01: Bad credentials
  0x02: Unsupported connection mode
}
```
If the `AuthServer.AuthResult` value is not `AuthResult.Authenticated`, the connection MUST be closed.

* The client sends the `InitialData` message:
```
InitialData.opcode = 0x03
InitialData = {
  if AuthClient.ConnectionMode == 0x00 || AuthClient.ConnectionMode == 0x01: 
              [Palette: palette colors] [u8: foreground color index]
              [u8: background color index] [ScreenResolution: resolution]
              [bool: screen state (on/off)] [bool: precise mode (on/off)]
              [vector of Char (resolution.w × resolution.h): displayed chars]
  elif AuthClient.ConnectionMode == 0x02:
              // Empty body
  else:
              // Defined by the implementation
Palette = [RGB (16): the RGB values of palette's elements]
RGB = [u8: red] [u8: green] [u8: blue]
ScreenResolution = [u8: width] [u8: height]
Char = [u32: Unicode codepoint of char] [u8: fg] [u8: bg]
```
Given `x` and `y` zero-based coordinates of the screen, one can get the value of the char on these coordinates with the following formula: `3 × (y × resolution.w + x)`.

The `InitialData` message is the last message of the authentication sequence. The connection state becomes "connected", and the client and the server can exchange the remaining messages.

### Encoding of color
Colors are encoded as the indeces of the palette. First 16 value (0..15) are variable, and set via the `InitialData` message. Remaining 240 colors are fixed and corresponds to the values of the [RGB 6-8-5](https://en.wikipedia.org/wiki/List_of_software_palettes#6-8-5_levels_RGB) palette.

### Messages
#### `SetBG`
Set the cursor's BG color.
```
SetBG.opcode = 0x04
SetBG = [u8: color index]
```

#### `SetFG`
Set the cursor's FG color.
```
SetFG.opcode = 0x05
SetFG = [u8: color index]
```

#### `SetPalette`
Set the color of one of first 16 palette indeces.
```
SetPalette.opcode = 0x06
SetPalette = [u8: red] [u8: green] [u8: blue] [u8: index (0..15)]
```

#### `SetResolution`
Set the screen resolution.
```
SetResolution.opcode = 0x07
SetResolution = [u8: width] [u8: height]
```

#### `SetChars`
Set a line of chars at specific coordinates.
```
SetChars.opcode = 0x08
SetChars = [u8: x] [u8: y]
           [string: chars] // UTF-8-encoded sequence of chars
           [bool: vertical]
```
If `SetChars.vertical` is `true`, the line is set vertically, i. e., each next char is set on the next line.

#### `Copy`
Copy a rectangular area on the screen and paste it at specific coordinates.
```
Copy.opcode = 0x09
Copy = [u8: x] [u8: y] [u8: width of area] [u8: height of area] [u8: target x] [u8: target y]
```

#### `Fill`
Fill a rectangular area with a char.
```
Fill.opcode = 0x0A
Fill = [u8: x] [u8: y] [u8: width of area] [u8: height of area] [u32: Unicode codepoint of char]
```

#### `SetScreenState`
Set the state of screen (either on or off).
```
SetScreenState.opcode = 0x0B
SetScreenState = [bool: is on]
```

#### `SetPrecise`
Set the precise mode (either on or off).
```
SetPrecise.opcode = 0x0C
SetPrecise = [bool: is precise]
```

#### `Fetch`
After receiving of this message by the server, it MUST send an `InitialData` message filled with the current values. This can be used for synchronization.
```
Fetch.opcode = 0x0D
// Empty body
```

#### `EventTouch`
This event indicates the touch (click) on the screen.
```
EventTouch.opcode = 0x0E
EventTouch = [u8: x] [u8: y] [u8: button]
```
The `EventTouch.button` can be either `1` (left mouse button), `-1` (right mouse button), or `0` (middle mouse button).

#### `EventDrag`
This event is repeated after mouse movement when a mouse button is held.
```
EventDrag.opcode = 0x0F
EventDrag = [u8: x] [u8: y] [u8: button]
```

#### `EventDrop`
This event is only sent if the `EventDrag` event was previously sent too. It signals the release of mouse button.
```
EventDrop.opcode = 0x10
EventDrop = [u8: x] [u8: y] [u8: button]
```

#### `EventScroll`
The event is fired when the mouse wheen is scrolled vertically. Direction is `true` when the wheen is scrolled up, and `false` otherwise.
```
EventScroll.opcode = 0x11
EventScroll = [u8: x] [u8: y] [bool: direction] [u8: delta]
```

#### `EventKeyDown`
This event is fired when a keyboard key is pressed.
```
EventKeyDown.opcode = 0x12
EventKeyDown = [u32: Unicode codepoint of char] [u32: LWJGL key code]
```

#### `EventKeyUp`
This event is fired when a keyboard key is released.
```
EventKeyUp.opcode = 0x13
EventKeyUp = [u32: Unicode codepoint of char] [u32: LWJGL key code]
```

#### `EventClipboard`
The event signals paste from clipboard.
```
EventClipboard.opcode = 0x14
EventClipboard = [string: data]
```

#### `Error`
A special message that signals an error. The connection MAY be closed if the error is critical.
```
Error.opcode = 0x00
Error = [string: description]
```

#### `Ping`
This message is sent by the server to make sure the connection is alive, on interval set in the authentication sequence.
```
Ping.opcode = 0x15
Ping = [u64: random number]
```

#### `Pong`
The client MUST respond with this message to the `Ping` message sent by the server.
```
Pong.opcode = 0x16
Pong = [u64: random number]
```
The `Pong.randomNumber` parameter MUST be the same as the `Ping.randomNumber` of the message sent by the server.

### Error handling
If a connection end received an incorrect or meaningless message (e.g., `AuthClient` after authorization), it is ignored. The connection end MAY send the `Error` message describing the error.

### Closing the connection
The connection is closed when one of the connection ends closes its socket.