# dirwatch

Follows the files of a directory for Foundation programs that wait on many things in one loop,
such as a service that also answers a bus. It uses inotify and never blocks.

- `Files` follows some files of a directory by name, `Directory` all of them.
- `Start` begins and tells whether to look at the files now. A directory that is missing is
  waited for in the one above it, or tried again five seconds later when that cannot be
  watched either.
- `Descriptor` is what to wait on and `Readable` reads it when it is ready; `Deadline` and `Due`
  cover the retry. Each tells whether to look at the files: when a named file is written,
  replaced or removed, when the kernel lost events, or when the directory went away or came
  back.

## Use

```
dependency dirwatch ^0.1.0 registry foundation
```

```foundation
import dirwatch
import linux

fn follow(poller linux.Poller) void {
    var watch = dirwatch.Files("/etc", "passwd group")
    if watch.Start() {
        reload()
    }
    discard poller.Watch(watch.Descriptor(), 1)
    while true {
        const ready = poller.Wait(watch.Deadline()) else {
            return
        }
        const before = watch.Descriptor()
        var look = false
        if ready.TimedOut {
            look = watch.Due()
        } else {
            look = watch.Readable()
        }
        if look {
            reload()
        }
        if watch.Descriptor() != before {
            discard poller.Forget(before)
            discard poller.Watch(watch.Descriptor(), 1)
        }
    }
}
```

## License

MIT OR Apache-2.0.
