## API

### Broker <- CLI (IP, UDS)
- start
- stop
- create-queue
- delete-queue
- enqueue
- show

**all require response**


### Broker <- Worker (IP)
- JobUpdate (Failed, Completed, ..)
- Heartbeat
- JobRequest (with available resources)

**JobRequest requires response**

### Broker -> Worker (IP)
- NewJob (encourage Worker to JobRequest)

**does not require response**
