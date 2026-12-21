# @eclipsu

<table>
  <tr>
    <td valign="top" width="50%">
      <img src="github-metrics.svg" alt="GitHub metrics for eclipsu" />
    </td>
    <td valign="top" width="50%">

## Rajeev Shrestha

CS student at Southern Miss in Hattiesburg, MS. I started out building web apps, then a Computer Systems class pulled me down to the layer underneath: CPUs, memory, linkers, and the security bits in between.

My fix for shadow-stack protection in Fedora's `libzstd` was [merged into Fedora](https://src.fedoraproject.org/rpms/zstd/pull-request/10) and ships with zstd 1.6.0.

**Now**

- SWE Intern, AQUAVIEW (Nov 2026 to now)
- Learning Assistant, USM: General Chemistry I/II, Computer Systems
- Undergraduate Research Assistant, EPIC at Ole Miss (Summer 2026)

Open to internships and research.

[shrestharajeev.com.np](https://www.shrestharajeev.com.np/) · [LinkedIn](https://www.linkedin.com/in/shrestharajeev/) · [Résumé](https://www.shrestharajeev.com.np/Resume.pdf) · [Email](mailto:Rajeev.Shrestha@usm.edu)

</td>
  </tr>
</table>

## Projects

<table>
  <tr>
    <td valign="top" width="50%">

### [MIPS datapath](https://github.com/eclipsu/mips-datapath-emu)

<a href="http://mips.shrestharajeev.com.np/"><img src="Images/projects/mips-datapath.png" alt="MIPS datapath emulator stepping through addi in the browser" width="100%" /></a>

A 32-bit MIPS CPU built from scratch that runs in the browser. Step a program through the single-cycle datapath and watch every bus, control signal and register change. 22 instructions. The C++17 core is compiled to WebAssembly and tested with GoogleTest.

`C++17` `WebAssembly` `TypeScript`

[Live demo](http://mips.shrestharajeev.com.np/) · [Repo](https://github.com/eclipsu/mips-datapath-emu)

</td>
    <td valign="top" width="50%">

### [PingMyNest](https://github.com/oscusm/PingMyNest)

<a href="https://pingmynest.lol"><img src="Images/projects/pingmynest.jpg" alt="PingMyNest home page with class search" width="100%" /></a>

Emails USM students the moment a seat opens in a full class. A Go worker pool polls live seat counts, diffs them in Postgres and queues alerts through Redis. 100+ students get alerts.

`Go` `PostgreSQL` `Redis` `Next.js`

[pingmynest.lol](https://pingmynest.lol) · [Repo](https://github.com/oscusm/PingMyNest)

</td>
  </tr>
  <tr>
    <td valign="top" width="50%">

### [MiniDB](https://github.com/eclipsu/minidb)

<a href="https://github.com/eclipsu/minidb"><img src="Images/projects/minidb.png" alt="MiniDB SQL prompt running CREATE, INSERT and SELECT" width="100%" /></a>

A small SQL database written in C++17 with no libraries: tokenizer, parser, executor and a hand-written B-tree. A keyed `WHERE id = k` lookup at 10k rows dropped from about 1,380 µs to 11 µs.

`C++17` `B-tree` `SQL`

[Repo](https://github.com/eclipsu/minidb)

</td>
    <td valign="top" width="50%">

### [Pomopal](https://pomopal.lol)

<a href="https://pomopal.lol"><img src="Images/projects/pomopal.png" alt="Pomopal focus timer" width="100%" /></a>

A study timer that keeps streaks honest across time zones, with live friend presence and leaderboards. 70+ people use it across 4 time zones.

`Next.js` `NestJS` `PostgreSQL` `Socket.IO`

[pomopal.lol](https://pomopal.lol) · [Backend](https://github.com/eclipsu/pomopal-backend)

</td>
  </tr>
</table>

More: [shadow-stack-readiness](https://github.com/eclipsu/shadow-stack-readiness) (scanned 3,485 programs for Intel CET), [tcp2http](https://github.com/eclipsu/tcp2http), [global-studentID](https://github.com/eclipsu/global-studentID), [git-hired](https://github.com/eclipsu/git-hired), [TeetoSathya](https://github.com/eclipsu/TeetoSathya).
