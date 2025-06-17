# Lesson 1: Introduction to Parallel Programming

## 1.1 What is Parallel Programming?

* **Definition:** **Parallel programming** is a programming paradigm where multiple computations are executed ** simultaneously**. The primary goal is to speed up computation by dividing a large problem into smaller sub-problems that can be solved concurrently.
* **Contrast with Concurrency:**
    * **Concurrency:** Deals with managing multiple tasks that *appear* to run at the same time, often by interleaving their execution on a single core (e.g., multitasking on an old single-core CPU). It's about **managing** multiple things at once.
    * **Parallelism:** Deals with **actually** running multiple tasks at the same time, usually on multiple CPU cores. It's about **doing** multiple things at once.
* **Why is it important today?**
    * **Multi-core Processors:** Modern CPUs feature multiple cores, but traditional sequential programs can only utilize one. Parallel programming allows you to fully utilize all available cores.
    * **Performance:** Drastically reduce execution time for computationally intensive tasks.
    * **Responsiveness:** Keep user interfaces responsive while background tasks are running, preventing "freezing."
    * **Scalability:** Design applications that can scale effectively with increasing hardware resources.

## 1.2 Types of Parallelism:

* **Task Parallelism:** Different, independent tasks (operations) run in parallel.
    * **Example:** Processing images in one thread while performing database queries in another.
* **Data Parallelism:** The same operation is applied to different pieces of data in parallel.
    * **Example:** Applying a filter to millions of pixels in an image, where each pixel (or block of pixels) is processed by a different thread.

## 1.3 Challenges of Parallel Programming:

While powerful, parallel programming introduces significant complexities:

* **Race Conditions:** Occur when multiple threads try to access and modify the same shared resource concurrently, and the final outcome depends on the non-deterministic order of execution. This leads to unpredictable and incorrect results.
* **Deadlocks:** A situation where two or more threads are blocked indefinitely, each waiting for the other to release a resource that it needs.
* **Starvation:** A thread is repeatedly denied access to a shared resource, even though it's available, because other threads continually acquire it.
* **Synchronization Overhead:** The cost (in terms of performance) associated with coordinating between threads (e.g., using locks or other synchronization mechanisms).
* **Debugging Complexity:** Debugging parallel programs is inherently harder due to their non-deterministic behavior and the difficulty in reproducing specific execution orders.

## 1.4 A Quick Look at Threads (Conceptual)

* A **thread** is the smallest unit of execution that can be scheduled by an operating system.
* A **process** can contain multiple threads. All threads within the same process share the same memory space and resources.
* In modern C# parallel programming, we often use higher-level abstractions like **Tasks** (which we'll cover soon) rather than directly managing raw `Thread` objects. However, understanding the underlying concept of threads is crucial.

---

### [Next: Lesson 2: Async/Await Fundamentals](Lesson-2-Async-Await)