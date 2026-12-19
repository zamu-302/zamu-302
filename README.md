<div align="center">
  <h1>Samuel Admaw (Sam)</h1>

  <p>
    <a href="[https://github.com/zamu-302](https://github.com/zamu-302)">
      <img src="[https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&pause=1200&color=7AA2F7&center=true&vCenter=true&width=680&lines=Systems+Programming+%26+Low-Latency+C%2B%2B20;Storage+Engines+%C2%B7+Lock-Free+Concurrency;Quantitative+Development+%C2%B7+First-Principles+Engineering](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&pause=1200&color=7AA2F7&center=true&vCenter=true&width=680&lines=Systems+Programming+%26+Low-Latency+C%2B%2B20;Storage+Engines+%C2%B7+Lock-Free+Concurrency;Quantitative+Development+%C2%B7+First-Principles+Engineering)" alt="Typing SVG" />
    </a>
  </p>

  <p>
    <a href="[https://github.com/zamu-302](https://github.com/zamu-302)">
      <img src="[https://img.shields.io/badge/GitHub-zamu--302-181717?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/GitHub-zamu--302-181717?style=for-the-badge&logo=github&logoColor=white)" alt="GitHub" />
    </a>
    <a href="[https://codeforces.com/profile/zamuuu](https://codeforces.com/profile/zamuuu)">
      <img src="[https://img.shields.io/badge/Codeforces-zamuuu-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white](https://img.shields.io/badge/Codeforces-zamuuu-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white)" alt="Codeforces" />
    </a>
    <a href="[https://t.me/samkernel](https://t.me/samkernel)">
      <img src="[https://img.shields.io/badge/Devlog-Sam's_Kernel-26A5E4?style=for-the-badge&logo=telegram&logoColor=white](https://img.shields.io/badge/Devlog-Sam's_Kernel-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)" alt="Telegram Devlog" />
    </a>
    <a href="[LinkedIn URL]">
      <img src="[https://img.shields.io/badge/LinkedIn-Samuel_Admaw-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white](https://img.shields.io/badge/LinkedIn-Samuel_Admaw-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)" alt="LinkedIn" />
    </a>
    <a href="mailto:[your-email@example.com]">
      <img src="[https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)" alt="Email" />
    </a>
  </p>
</div>

## `whoami`

```cpp
struct Engineer {
    static constexpr std::string_view name      = "Samuel Admaw Anley";
    static constexpr std::string_view location  = "Addis Ababa, Ethiopia";
    static constexpr std::string_view education = "B.Sc. Computer Science @ Addis Ababa University ('28)";
    static constexpr std::array<std::string_view, 3> focus = {
        "Low-Latency C++20 & CPU Performance Engineering",
        "Storage Engines & Lock-Free Concurrency",
        "Quantitative Development"
    };
    static constexpr std::string_view devlog    = "Sam's Kernel (@samkernel)";
};
```

## Currently Building

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="[https://github.com/zamu-302/GritDB](https://github.com/zamu-302/GritDB)">GritDB — LSM-Tree KV Storage Engine</a></h4>
      <p>
        <img src="[https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white](https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white)" alt="C++20" />
        <img src="[https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)" alt="CMake" />
        <img src="[https://img.shields.io/badge/GoogleTest-4285F4?style=flat-square&logo=google&logoColor=white](https://img.shields.io/badge/GoogleTest-4285F4?style=flat-square&logo=google&logoColor=white)" alt="GoogleTest" />
      </p>
      <p>LevelDB-inspired Log-Structured Merge-tree storage engine built from scratch to explore disk I/O, crash recovery, and on-disk storage formats.</p>
      <ul>
        <li><b>Core:</b> CRC-32C checksums, Varint &amp; fixed-width binary encoding, snapshot-isolated MemTables, block-aligned WAL with <code>WriteBatch</code> atomicity.</li>
        <li><b>Storage:</b> In-memory/POSIX filesystems, SSTable <code>Block</code>, <code>BlockIterator</code>, and <code>TableBuilder</code>, tested &amp; benchmarked with Google Test/Benchmark.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4><a href="[Link to Limit Order Book repo]">Lock-Free Limit Order Book &amp; Replay Engine</a></h4>
      <p>
        <img src="https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++20" />
        <img src="https://img.shields.io/badge/Lock--Free-7AA2F7?style=flat-square" alt="Lock-Free" />
        <img src="https://img.shields.io/badge/perf-FlameGraphs-D946EF?style=flat-square" alt="perf" />
      </p>
      <p>5-stage decoupled market-data and matching pipeline engineered for deterministic CPU-side latency and zero-allocation hot paths.</p>
      <ul>
        <li><b>Pipeline:</b> Replay producer, core-pinned feed handler, cache-line-padded SPSC ring buffers, slab-pooled matching engine (intrusive FIFO lists, flat order-ID lookup), off-path telemetry.</li>
        <li><b>Verification:</b> TSan-verified queues, localhost UDP/TCP replay, <code>rdtscp</code>/<code>CLOCK_MONOTONIC_RAW</code> p50/p99 latency &amp; <code>perf stat</code> counters.</li>
      </ul>
    </td>
  </tr>
</table>

## Tech Stack & Tooling

| Category | Stack |
| :--- | :--- |
| **Languages** | ![C++20](https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square) ![x86 Assembly](https://img.shields.io/badge/x86_Assembly-654FF0?style=flat-square) |
| **Build & CI** | ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white) ![Ninja](https://img.shields.io/badge/Ninja-2F2F2F?style=flat-square) ![GoogleTest](https://img.shields.io/badge/GoogleTest-4285F4?style=flat-square&logo=google&logoColor=white) ![Google Benchmark](https://img.shields.io/badge/Google_Benchmark-4285F4?style=flat-square&logo=google&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |
| **Verification & Profiling** | ![Linux perf](https://img.shields.io/badge/Linux_perf-D946EF?style=flat-square&logo=linux&logoColor=white) ![GDB](https://img.shields.io/badge/GDB-A42E2B?style=flat-square&logo=gnu&logoColor=white) ![Valgrind](https://img.shields.io/badge/Valgrind-3B82F6?style=flat-square) ![ASan / TSan](https://img.shields.io/badge/ASan_%2F_TSan-7AA2F7?style=flat-square&logo=llvm&logoColor=white) |
| **Quant & Scientific** | ![Eigen](https://img.shields.io/badge/Eigen-2E7D32?style=flat-square) ![pybind11](https://img.shields.io/badge/pybind11-3776AB?style=flat-square&logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) |
| **Environment** | ![Ubuntu Linux](https://img.shields.io/badge/Ubuntu_Linux-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![LazyVim](https://img.shields.io/badge/LazyVim-57A143?style=flat-square&logo=neovim&logoColor=white) ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |