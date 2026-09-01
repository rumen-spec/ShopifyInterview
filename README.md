**README: Package Locker Pickup System**

A retailer wants a simple in-memory system to manage smart parcel lockers at a pickup location.

**Requirements:**
- Lockers come in sizes: `SMALL`, `MEDIUM`, `LARGE`
- Each package has a size requirement, and must be assigned to a locker of that size or larger (assign the smallest fitting available locker)
- When a package is assigned to a locker, generate a unique pickup code for the customer
- A customer can retrieve their package by presenting the correct pickup code, which frees the locker for reuse
- If no locker of sufficient size is available, the assignment should fail clearly
- Keep it simple: no persistence, no external APIs, in-memory only
- Primary concern: correctness (a locker should never be double-assigned, and a pickup code should only work once)

Design the classes and core operations. Ambiguities are intentional, ask whatever you need before you start coding.
