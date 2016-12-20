This information includes templates for developing applications in C/C++ and Python. Client applications subscribe to events — server applications publish events. Applications can act as both clients and servers, and can publish and subscribe to events.

[insert image]

## Interactions between publisher and subscriber applications

### Python templates

| Template | Description |
|----|----|
| Server application | Template for the structure of a server (object owner), including the transaction callback handler for set, create, delete, action operations, and a separate handler for get operations (see [python_server_template.py](https://github.com/amybuck/opx-docs/wiki/python_server_template.py)). |
| Client application | Template for the structure of a client application, including the execution of a get request (see [python_client_application_template.py](https://github.com/amybuck/opx-docs/wiki/python_client_application_template.py)). |
| Event publisher application | Template for the structure of an event publisher (see [python_event_publisher_application.py](https://github.com/amybuck/opx-docs/wiki/python_event_publisher_application.py)). |
| Event subscriber application | Template for the structure of an event subscriber. The application registers for events, and then waits for events in a loop (see [python_event_subscriber_application.py](https://github.com/amybuck/opx-docs/wiki/python_event_subscriber_application.py)).

