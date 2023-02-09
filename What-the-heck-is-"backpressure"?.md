In WHATWG Streams, `highWaterMark` controls how many chunks be in the queue. `desiredSize` returns `highWaterMark - queueSize`, and thus if the queue is higher than HWM then:

* For ReadableStream, the pull callback won't be called until the queue gets smaller by `read()`. `HWM=0` means a pull will only happen after a corresponding read request, with no buffer within the stream.
* For WritableStream, `.ready` Promise won't resolve until the queue gets smaller by write callbacks consuming the queue. `HWM=0` means piping will never happen.