<div align="center">

# ⚙️ Operating Systems Laboratory

### 23CS4PCOPS · B.M.S. College of Engineering

*Scheduling, synchronization, deadlock, memory, file and disk algorithms simulated in C*

![Language](https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c&logoColor=white)
![Programs](https://img.shields.io/badge/Programs-33-purple?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**Priyanshu Sharan** · 1WA24CS223 · 4th Semester · Department of CSE

</div>

---

📄 **[View the complete Lab Record (PDF)](record.pdf)**

---

## 👨‍🎓 Student & Course Information

<div align="center">

| Student | Details | Course | Details |
|---|---|---|---|
| **Name** | Priyanshu Sharan | **Course Title** | Operating Systems |
| **USN** | 1WA24CS223 | **Course Code** | 23CS4PCOPS |
| **Department** | Computer Science and Engineering | **Faculty** | Dr. Seema Patil |
| **Institution** | B.M.S. College of Engineering | **Term** | Feb 2026 to June 2026 |

</div>

---

## 📚 Programs

<div align="center">

|  | Topic | Programs |
|:-:|---|---|
| ⏱️ | [**CPU scheduling**](cpu-scheduling) | [First come first served](cpu-scheduling/first-come-first-served-scheduling.c)<br>[Multilevel queue](cpu-scheduling/multilevel-queue-scheduling.c)<br>[Priority non preemptive](cpu-scheduling/priority-scheduling-non-preemptive.c)<br>[Priority preemptive](cpu-scheduling/priority-scheduling-preemptive.c)<br>[Round robin](cpu-scheduling/round-robin-scheduling.c)<br>[Shortest job first non preemptive](cpu-scheduling/shortest-job-first-non-preemptive-scheduling.c)<br>[Shortest job first preemptive](cpu-scheduling/shortest-job-first-preemptive-scheduling.c) |
| ⏰ | [**Real-time scheduling**](real-time-scheduling) | [Earliest deadline first](real-time-scheduling/earliest-deadline-first-scheduling.c)<br>[Proportional lottery](real-time-scheduling/proportional-lottery-scheduling.c)<br>[Rate monotonic](real-time-scheduling/rate-monotonic-scheduling.c) |
| 🔄 | [**Process synchronization**](synchronization) | [Dining philosophers](synchronization/dining-philosophers-problem.c)<br>[Producer consumer](synchronization/producer-consumer-problem.c) |
| 🔒 | [**Deadlock handling**](deadlock) | [Banker's algorithm](deadlock/bankers-algorithm.c)<br>[Deadlock detection](deadlock/deadlock-detection-algorithm.c) |
| 🧩 | [**Memory allocation**](memory-allocation) | [Best fit](memory-allocation/best-fit-memory-allocation.c)<br>[First fit](memory-allocation/first-fit-memory-allocation.c)<br>[Worst fit](memory-allocation/worst-fit-memory-allocation.c) |
| 📄 | [**Page replacement**](page-replacement) | [FIFO](page-replacement/fifo-page-replacement.c)<br>[LRU](page-replacement/lru-page-replacement.c)<br>[Optimal](page-replacement/optimal-page-replacement.c) |
| 💾 | [**File allocation**](file-allocation) | [Indexed](file-allocation/indexed-file-allocation.c)<br>[Linked](file-allocation/linked-file-allocation.c)<br>[Sequential](file-allocation/sequential-file-allocation.c) |
| 🗂️ | [**File organization**](file-organization) | [Hierarchical directory](file-organization/hierarchical-directory.c)<br>[Single level directory](file-organization/single-level-directory.c)<br>[Two level directory](file-organization/two-level-directory.c) |
| 💿 | [**Disk scheduling**](disk-scheduling) | [C-LOOK](disk-scheduling/c-look-disk-scheduling.c)<br>[FCFS](disk-scheduling/fcfs-disk-scheduling.c)<br>[SCAN](disk-scheduling/scan-disk-scheduling.c)<br>[SSTF](disk-scheduling/sstf-disk-scheduling.c) |
| ✏️ | [**Practice programs**](practice) | [Check duplicates in array](practice/check-duplicates-in-array.c)<br>[Find smallest element in array](practice/find-smallest-element-in-array.c)<br>[Linear and binary search](practice/linear-and-binary-search.c) |

</div>

---

## 🚀 Getting Started

```bash
git clone https://github.com/priyanshusharan-cmd/operating-system.git
cd operating-system

gcc cpu-scheduling/round-robin-scheduling.c -o round-robin
./round-robin
```

On Windows, run `round-robin.exe` instead. The producer-consumer program defines its own `wait()` and `signal()`, which clash with system functions on macOS, so compile that one on Linux or Windows.

---

<div align="center">

⭐ If you found this repository useful, consider giving it a star!

Released under the [MIT License](LICENSE)

</div>
