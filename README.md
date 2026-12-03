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
| Linux | `tar -xzf lithops-0.3.0-linux-x64.tar.gz`, edit `start.sh` (pool and wallet), then run `./start.sh` |

**From a terminal**

```
lithops -o POOL_HOST:PORT -w hoosat:YOUR_WALLET --worker rig1
```

In PowerShell, start the program as `.\lithops.exe`; on Linux as `./lithops`. Press **Ctrl+C** to stop.

`-o` and `-w` (or `-u`) are always required. `lithops --help` lists every option.

By default the miner uses all logical CPUs but one. `--cpu-threads N` changes the number.

## Developer fee

Lithops Miner has a **developer fee of 1.5 %**, mined automatically on the pool you are connected to. The miner states the fee when it starts.

## Measured performance

| Processor | Grade | Threads | Hashrate | Per thread |
|---|---|---|---|---|
| AMD EPYC 9654 | Server | 254 | 114.93 MH/s | 452.48 kH/s |
| AMD EPYC 9B14 | Server | 183 | 75.18 MH/s | 410.82 kH/s |
| AMD Ryzen 9 9950X3D | Consumer | 30 | 27.44 MH/s | 914.70 kH/s |
| AMD Ryzen 9 9900X | Consumer | 23 | 19.26 MH/s | 837.35 kH/s |
| AMD Ryzen 7 PRO 9755X3D | Consumer | 15 | 14.23 MH/s | 948.60 kH/s |
| Intel Xeon Platinum 8163 | Server | 91 | 11.04 MH/s | 121.36 kH/s |
| Intel Core 7 Ultra 270K Plus | Consumer | 22 | 10.62 MH/s | 482.91 kH/s |
| AMD Ryzen 7 5700X | Consumer | 15 | 6.34 MH/s | 422.67 kH/s |

Your results will differ with processor, memory, cooling and other programs running.

Mining keeps the processor under full load. Watch your temperatures and make sure cooling is adequate.

## Documentation

* [Command-line reference](docs/command-line.md): options, pools and failover
* [Mining Hoosat](docs/hoohash.md): threads, processors, self-test
* [Reading the screen](docs/dashboard.md): panel and log messages
* [Troubleshooting](docs/troubleshooting.md)
