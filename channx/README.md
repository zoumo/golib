# channx

A self-adaptive channel with a ring buffer that can act as an unbounded channel.

The channel buffer capacity automatically increases according to excessive input and restores to the original when the buffer is empty.

## Migrating to Channel X

[Channel X](https://github.com/zoumo/channx) is the standalone generic version of this package. It requires Go 1.23.0 or later.

```sh
go get github.com/zoumo/channx
```

Replace the import path and specify the element type. The package name stays `chanx`.

| In golib | In Channel X |
| --- | --- |
| `"github.com/zoumo/golib/channx"` | `"github.com/zoumo/channx"` |
| `chanx.New()` | `chanx.New[string]()` |
| `*chanx.ChannX` | `*chanx.ChannX[string]` |
| `chanx.OutChanSzie(n)` | `chanx.OutChanSize(n)` |
| `chanx.NewSelfAdptiveRingBuffer(2, 0)` | `chanx.NewSelfAdaptiveRingBuffer[string](2, 0)` |

Use `any` to keep mixed values and existing type assertions. With a concrete
type such as `string`, remove type assertions on received values. The old
spellings of both functions remain available in Channel X.

```go
package main

import (
    "fmt"

    "github.com/zoumo/channx"
)

func main() {
    ch := chanx.New[string](chanx.OutChanSize(1))
    ch.In() <- "hello"
    ch.In() <- "world"
    ch.Close()
    for msg := range ch.Out() {
        fmt.Println(msg)
    }
}
```

`In()` and `Out()` still support `select`. Stop all senders before calling
`Close()`. By default, drain `Out()` until it closes. With
`DropClosedBufferData()`, the new `Close()` waits for forwarding to stop.
Values already buffered in `Out()` remain readable.

The sections below describe the original golib package.

## Features

- Self-adaptive channel that grows when needed
- Ring buffer for efficient storage
- Can function as an unbounded channel
- Configurable initial and maximum buffer sizes
- Configurable input/output channel buffer sizes
- Graceful shutdown with optional data retention

## Usage

```go
package main

import (
    "fmt"

    "github.com/zoumo/golib/channx"
)

func main() {
    // Create a new ChannX with default options
    ch := chanx.New()

    // Send values to the channel
    ch.In() <- "hello"
    ch.In() <- "world"

    // Receive values from the channel
    fmt.Println(<-ch.Out())
    fmt.Println(<-ch.Out())

    ch.Close()
}
```

### With Options

```go
ch := chanx.New(
    chanx.InChanSize(100),           // Input channel buffer size
    chanx.OutChanSzie(100),          // Output channel buffer size
    chanx.InitBufferSize(128),       // Initial ring buffer size
    chanx.MaxBufferSize(1024),       // Maximum ring buffer size (0 = unlimited)
    chanx.DropClosedBufferData(),    // Discard pending input and ring values on close
)
```

## API Reference

### `New(opts ...Options) *ChannX`

Creates a new ChannX with the specified options.

### Options Functions

| Function | Description |
|----------|-------------|
| `InChanSize(size int)` | Sets input channel buffer size |
| `OutChanSzie(size int)` | Sets output channel buffer size |
| `InitBufferSize(size int)` | Sets initial ring buffer size |
| `MaxBufferSize(size int)` | Sets maximum ring buffer size (0 = unlimited) |
| `DropClosedBufferData()` | Drops data in ring buffer when Close() is called |

### ChannX Methods

| Method | Description |
|--------|-------------|
| `In() chan<- interface{}` | Returns the input channel |
| `Out() <-chan interface{}` | Returns the output channel |
| `Close()` | Closes the channel gracefully |
