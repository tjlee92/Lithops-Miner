# Lithops Miner

A CPU miner for Hoosat (HTN), for Windows and Linux. One program, one command line: your pool and your wallet.

Download the latest release for your system from the [Releases](../../releases) page.

## Requirements

* A 64-bit x86 processor. AVX2 is strongly recommended. AVX-512 is used automatically where the processor has it.
* Windows 10 or later, or Linux with glibc 2.30 or later.
* A Hoosat pool reachable over plain TCP (Stratum). Encrypted (SSL) pool connections are not supported.

Nothing else needs to be installed.

## Quick start

**With the start script**

| System | Steps |
|---|---|
| Windows | Extract the zip, edit `start.bat` (pool and wallet), save it, then double-click it |
| Linux | `tar -xzf lithops-0.4.0-linux-x64.tar.gz`, edit `start.sh` (pool and wallet), then run `./start.sh` |

**From a terminal**

```
lithops -o POOL_HOST:PORT -w hoosat:YOUR_WALLET --worker rig1
```

In PowerShell, start the program as `.\lithops.exe`; on Linux as `./lithops`. Press **Ctrl+C** to stop.

`-o` and `-w` (or `-u`) are always required. `lithops --help` lists every option.

By default the miner uses all logical CPUs but one. `--cpu-threads N` changes the number.

## Developer fee

Lithops Miner has a **developer fee of 1.5 %**, mined automatically on the pool you are connected to. The miner states the fee when it starts.

## Benchmark sharing

By default, the miner shares a benchmark so the public figures on `lithops-benchmark.joonet.my` and `htn-dl.foztor.net` come from real machines. It sends **one** report to each, 30 seconds after mining starts, and then nothing more until the next start.

**What is sent to `lithops-benchmark.joonet.my`**

- **Hashrate** — the average of seconds 5 to 30
- **CPU model**
- **Threads** — the number of mining threads, and of logical processors
- **Miner details** — the miner's name (`lithops`) and version, the kernel in use (`avx2` or `avx512`) and the operating system
- **A random installation ID** (see below)

**What is not sent:** your wallet, worker name, pool or IP address. (A network provider in front of the site sees the connection, as with any website.)

**The installation ID**

The first time it reports, the miner creates a random ID and keeps it in a small file (`%APPDATA%\lithops\install_id` on Windows, `~/.config/lithops/install_id` on Linux). It exists only so the same installation is not counted twice on the benchmark page. It is just random characters: it is not derived from your hardware, wallet, worker name or pool, and holds no information about you or your machine. Delete the file at any time to get a new one.

That site lists each installation's own figure as one row (processor model, kernel, threads, hashrate, miner name and version, and how many days ago it last reported). It never publishes IDs, operating system or exact times.

**What is sent to `htn-dl.foztor.net`**

This is a separate benchmark site, not run by us. It gets the CPU model with the number of mining threads, the miner's name and version, the same average hashrate and a second ID made from the installation ID. It **stores the IP address** the report came from, and keeps the best hashrate for each ID and miner version. Your wallet, worker name and pool are not sent to it.

Turn it off with `--no-report` (or `--no-benchmark`) or by setting `LITHOPS_NO_REPORT=1`. Then the miner makes no connection to either site and creates no file.

## Measured performance

| Processor | Grade | Threads | Hashrate | Per thread | Version |
|---|---|---|---|---|---|
| AMD EPYC 9754 | Server | 490 | 182.79 MH/s | 373.04 kH/s | 0.4.0 |
| AMD EPYC 9K84 | Server | 367 | 180.19 MH/s | 490.97 kH/s | 0.4.0 |
| AMD EPYC 9654 | Server | 254 | 124.60 MH/s | 490.56 kH/s | 0.4.0 |
| AMD EPYC 9B14 | Server | 183 | 75.18 MH/s | 410.82 kH/s | 0.3.0 |
| AMD Ryzen 9 9950X | Consumer | 29 | 31.85 MH/s | 1098.16 kH/s | 0.4.0 |
| AMD Ryzen 9 9950X3D | Consumer | 30 | 27.44 MH/s | 914.70 kH/s | 0.3.0 |
| AMD Ryzen 9 7950X | Consumer | 30 | 23.90 MH/s | 796.68 kH/s | 0.4.0 |
| AMD Ryzen 9 9900X | Consumer | 23 | 19.64 MH/s | 853.70 kH/s | 0.4.0 |
| AMD Ryzen 9 7900X | Consumer | 22 | 15.30 MH/s | 695.40 kH/s | 0.4.0 |
| AMD Ryzen 7 PRO 9755X3D | Consumer | 15 | 14.23 MH/s | 948.60 kH/s | 0.3.0 |
| Intel Xeon Platinum 8163 | Server | 91 | 14.05 MH/s | 154.35 kH/s | 0.4.0 |
| Intel Core 7 Ultra 270K Plus | Consumer | 22 | 10.62 MH/s | 482.91 kH/s | 0.3.0 |
| AMD Ryzen 9 3950X | Consumer | 29 | 9.93 MH/s | 342.53 kH/s | 0.4.0 |
| AMD Ryzen 7 5700X | Consumer | 15 | 6.74 MH/s | 449.27 kH/s | 0.4.0 |

Your results will differ with processor, memory, cooling and other programs running.

Mining keeps the processor under full load. Watch your temperatures and make sure cooling is adequate.

## Documentation

* [Command-line reference](docs/command-line.md): options, pools and failover
* [Mining Hoosat](docs/hoohash.md): threads, processors, self-test
* [Reading the screen](docs/dashboard.md): panel and log messages
* [Troubleshooting](docs/troubleshooting.md)
