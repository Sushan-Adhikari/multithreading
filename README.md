# Threads and sockets in Python

Small programs from November and December 2023, when I learned about threads. The comments explain each step. They use only Python's own library, so there is nothing to install.

| File | What it shows |
|---|---|
| `multithreading_1.py` | starting two threads and waiting for them |
| `multithreading_2.py` | a thread that works while the program waits for the user |
| `synchronization_locking.py` | a lock, so that two threads do not change one number at the same time |
| `synchronization_semaphore.py` | at most five threads at once |
| `Events.py` | a thread that waits for a signal |
| `Queues.py` | sharing work through a queue |
| `Daemon Threads.py` | a background thread that reads `text.txt` again and again |
| `sockets_server.py`, `sockets_client.py` | a server that greets everybody who connects |

```sh
git clone https://github.com/Sushan-Adhikari/multithreading
cd multithreading
python3 synchronization_locking.py
```

For the last pair, start `sockets_server.py` first and `sockets_client.py` in a second terminal.

What I built with it next: [Socket-begin](https://github.com/Sushan-Adhikari/Socket-begin), [simple_chat_app](https://github.com/Sushan-Adhikari/simple_chat_app), [GUI-Chat-App](https://github.com/Sushan-Adhikari/GUI-Chat-App).
