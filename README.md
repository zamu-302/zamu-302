<div align="center">
Samuel Admaw (Sam)
<a href="https://github.com/zamu-302"> <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&pause=1200&color=7AA2F7&center=true&vCenter=true&width=680&lines=Systems+Programming+%26+Low-Latency+C%2B%2B20;Storage+Engines+%C2%B7+Lock-Free+Concurrency;Quantitative+Development+%C2%B7+First-Principles+Engineering" alt="Typing SVG" /> </a>
<p> <a href="https://github.com/zamu-302"> <img src="https://img.shields.io/badge/GitHub-zamu--302-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /> </a> <a href="https://codeforces.com/profile/zamuuu"> <img src="https://img.shields.io/badge/Codeforces-zamuuu-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces" /> </a> <a href="[Telegram Channel URL]"> <img src="https://img.shields.io/badge/Devlog-Sam's_Kernel-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Devlog" /> </a> <a href="[LinkedIn URL]"> <img src="https://img.shields.io/badge/LinkedIn-Samuel_Admaw-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /> </a> <a href="mailto:[your-email@example.com]"> <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /> </a> </p>
</div>
whoami
struct Engineer {
    const char* name      = "Samuel Admaw (Sam)";
    const char* location  = "Addis Ababa, Ethiopia";
    const char* education = "B.Sc. Computer Science @ Addis Ababa University ('28)";
    const char* community = "Africa to Silicon Valley (A2SV) · 350+ LC/CF problems";
    const char* focus[3]  = {
        "Low-Latency C++20 & CPU Performance Engineering",
        "Storage Engines & Lock-Free Concurrency",
        "Quantitative Development"
    };
    const char* devlog    = "Sam's Kernel (Telegram)";
};

Currently Building
<table> <tr> <td width="50%" valign="top"> <h4><a href="[Link to GritDB repo]">GritDB — LSM-Tree KV Storage Engine</a></h4> <p> <img src="https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++20" /> <img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white" alt="CMake" /> <img src="https://img.shields.io/badge/GoogleTest-4285F4?style=flat-square&logo=google&logoColor=white" alt="GoogleTest" /> </p> <p>LevelDB-inspired Log-Structured Merge-tree storage engine built from scratch to explore disk I/O, crash recovery, and on-disk storage formats.</p> <ul> <li><b>Core:</b> CRC-32C checksums, Varint & fixed-width binary encoding, snapshot-isolated MemTables, block-aligned WAL with <code>WriteBatch</code> atomicity.</li> <li><b>Storage:</b> In-memory/POSIX filesystems, SSTable <code>Block</code>, <code>BlockIterator</code>, and <code>TableBuilder</code>, tested & benchmarked with Google Test/Benchmark.</li> </ul> </td> <td width="50%" valign="top"> <h4><a href="[Link to Limit Order Book repo]">Lock-Free Limit Order Book & Replay Engine</a></h4> <p> <img src="https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++20" /> <img src="https://img.shields.io/badge/Lock--Free-7AA2F7?style=flat-square" alt="Lock-Free" /> <img src="https://img.shields.io/badge/perf-FlameGraphs-D946EF?style=flat-square" alt="perf" /> </p> <p>5-stage decoupled market-data and matching pipeline engineered for deterministic CPU-side latency and zero-allocation hot paths.</p> <ul> <li><b>Pipeline:</b> Replay producer, core-pinned feed handler, cache-line-padded SPSC ring buffers, slab-pooled matching engine (intrusive FIFO lists, flat order-ID lookup), off-path telemetry.</li> <li><b>Verification:</b> TSan-verified queues, localhost UDP/TCP replay, <code>rdtscp</code>/<code>CLOCK_MONOTONIC_RAW</code> p50/p99 latency & <code>perf stat</code> counters.</li> </ul> </td> </tr> </table>
Open-Source & GSoC 2027 Preparation: Preparing to contribute to C/C++ systems organizations—currently diving into the Ste||ar Group (HPX) ecosystem: C++26 Senders/Receivers (P2300), parallel algorithms, Tracy profiler integration, and core runtime concurrency.
Tech Stack & Tooling
<div align="center">
Languages
Build, Verification & Profiling
Environment
</div>
GitHub Activity
<div align="center"> <img height="165" src="https://github-readme-stats.vercel.app/api?username=zamu-302&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="Sam's GitHub Stats" /> <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=zamu-302&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" /> </div>
<div align="center"> <img src="https://streak-stats.demolab.com?user=zamu-302&theme=tokyonight&hide_border=true" alt="GitHub Streak" /> </div>
<details> <summary><b>Contribution Graph</b></summary> 
 <div align="center"> <img src="https://github-readme-activity-graph.vercel.app/graph?username=zamu-302&theme=tokyo-night&hide_border=true" alt="Activity Graph" /> </div> </details>