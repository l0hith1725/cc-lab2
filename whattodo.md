# Lab 2 Submission Guide: Monolithic Architecture

Based on the instructions provided in the lab manual, here is the step-by-step checklist of what you need to submit.

## Final Submission Checklist

You need to submit the following 3 items:
1.  **Public GitHub Repository Link**: Containing your modified code.
2.  **Screenshots**: A total of 9 screenshots (SS1 to SS9).
3.  **Short Explanation**: A document explaining the optimizations you performed.

---

## Detailed Breakdown of Screenshots

Make sure your **SRN** is visible in all screenshots (in the UI or terminal).

### Part 2: Use the Application
*   **SS1**: **Events Page Loaded**.
    *   *Action*: Register, Log in, and navigate to `http://localhost:8000/events`.

### Part 3: Observe Monolithic Failure
*   **SS2**: **Monolithic Failure (Crash)**.
    *   *Action*: Navigate to `http://localhost:8000/checkout` to trigger the crash.

### Part 4: Fix the Bug
*   **SS3**: **Checkout Page Recovered**.
    *   *Action*: Fix the bug in `checkout/__init__.py` (comment out line 10), restart server, and revisit `http://localhost:8000/checkout`.

### Part 5 & 6: Optimize Checkout
*   **SS4**: **Locust Test - Checkout (Before Optimization)**.
    *   *Action*: Run Locust on `/checkout` with inefficient logic.
    *   *View*: Split screen showing **Terminal (with SRN)** and **Locust Dashboard**.
*   **SS5**: **Locust Test - Checkout (After Optimization)**.
    *   *Action*: Optimize logic in `checkout/__init__.py`, restart, and re-run Locust.
    *   *View*: Split screen showing **Terminal (with SRN)** and **Locust Dashboard**. Compare results.

### Part 7: Optimize Events & My Events (DIY)
*   **SS6**: **Locust Test - /events (Before Optimization)**.
    *   *Action*: Run `locust -f locust/events_locustfile.py`.
*   **SS7**: **Locust Test - /events (After Optimization)**.
    *   *Action*: Optimize the code for `/events`, restart, and re-run Locust.
*   **SS8**: **Locust Test - /my-events (Before Optimization)**.
    *   *Action*: Run `locust -f locust/myevents_locustfile.py`.
*   **SS9**: **Locust Test - /my-events (After Optimization)**.
    *   *Action*: Optimize the code for `/my-events`, restart, and re-run Locust.

---

## Explanation Document Requirements

For the DIY optimizations (Route 1: `/events` and Route 2: `/my-events`), provide a short explanation answering:
1.  **What was the bottleneck?** (e.g., inefficient loop, sleep statement).
2.  **What change did you make?** (e.g., removed sleep, replaced loop with efficient query).
3.  **Why did the performance improve?**
