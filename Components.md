# Entities

## CLI
- remote ip communication with broker (enqueue, show)
- start/stop a local broker or worker

## Broker
- local uds,http communication with CLI (start/stop)
- remote ip,tarpc communication with worker (job scheduling)

## Worker
- local uds,http communication with CLI (start/stop)
- remote ip,tarpc communication with broker

# Organization

## Daemon
- run a broker
- run a worker
- run a broker and worker (local default)
