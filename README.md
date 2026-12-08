# OS Section

Operating Systems practical section scripts in Python covering threads, synchronization primitives, and deadlock behavior.

## Scripts Overview
- **`Threading.py`**: Demonstrates concurrent execution of two named threads with a simulated delay (`time.sleep(2)`).
- **`Deadlock.py`**: Demonstrates lock usage (`threading.Lock`) across two threads competing for shared resources.
- **`Semaphore.py`**: Demonstrates limiting concurrent access to 5 threads at a time using `threading.Semaphore(5)`.

## How to Run
```bash
python Threading.py
python Deadlock.py
python Semaphore.py
