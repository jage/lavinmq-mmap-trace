# mmap-trace

Trace page faults and readahead activity for [LavinMQ](https://lavinmq.com) using bpftrace. Resolves inodes to file paths in real time.

## Requirements

- Linux kernel 5.10+ (requires `filemap:mm_filemap_fault` tracepoint)
- bpftrace
- awk

## Usage

```sh
sudo ./lavinmq-mmap-trace
sudo ./lavinmq-mmap-trace -p PID   # trace specific PID
sudo ./lavinmq-mmap-trace -n        # no color output
```

## Output

```
  TIME       EVENT        OFFSET  FILE
  --------------------------------------------------------------------------------
  18:17:56   fault         4.0MB  14b1ad19bf47c0f11be1f5dfb58fa0e69dcf6eaf/472b9e9612840a10c008078facb381c3c7ae609b/msgs.0000040653
  18:17:56   readahead    68.0KB  14b1ad19bf47c0f11be1f5dfb58fa0e69dcf6eaf/4481cf97adc038b586add5b0222663634e490bb6/prio.005/acks.0000004892
```

- **fault** - a page fault occurred (data read from disk)
- **readahead** - kernel prefetched pages into the page cache
