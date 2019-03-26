# Entities

## CLI
- remote ip communication with broker (enqueue, show)
- start/stop a local broker or worker

## Broker
- remote ip,tarpc communication with worker (job scheduling)
    - assign jobs on requests

## Worker
- receive forwarded msgs from daemon
    - add/remove queue
    - add/remove broker

- remote ip,tarpc communication with broker
    - fetch jobs

# Organization

## Daemon
- local uds communication with CLI
- start/stop broker
- start/stop worker
- forward msgs to broker/worker
