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
| Linux | `tar -xzf lithops-0.1.0-linux-x64.tar.gz`, edit `start.sh` (pool and wallet), then run `./start.sh` |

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
| AMD EPYC 9B14 | Server | 254 | 59.13 MH/s | 232.80 kH/s |
| AMD EPYC 9654 | Server | 254 | 47.90 MH/s | 188.58 kH/s |
| AMD EPYC 7763 | Server | 244 | 33.85 MH/s | 138.73 kH/s |
| AMD EPYC 7J13 | Server | 244 | 31.28 MH/s | 128.20 kH/s |
| AMD Ryzen 9 7950X | Consumer | 29 | 10.00 MH/s | 344.83 kH/s |
| Intel Xeon Platinum 8163 | Server | 91 | 8.90 MH/s | 97.80 kH/s |
| AMD Ryzen 9 9900X | Consumer | 22 | 8.74 MH/s | 397.27 kH/s |
| Intel Core 7 Ultra 270K Plus | Consumer | 22 | 7.53 MH/s | 342.27 kH/s |
| Intel Core 9 Ultra 285K | Consumer | 22 | 7.36 MH/s | 334.55 kH/s |
| AMD Ryzen 7 PRO 9755X3D | Consumer | 15 | 6.60 MH/s | 440.00 kH/s |
| AMD EPYC 7F52 | Server | 29 | 5.67 MH/s | 195.52 kH/s |
| AMD Ryzen 9 5900X | Consumer | 22 | 5.00 MH/s | 227.27 kH/s |
| AMD Ryzen 9 3900X | Consumer | 23 | 4.30 MH/s | 186.96 kH/s |
| AMD Ryzen 7 5700X | Consumer | 15 | 3.50 MH/s | 233.33 kH/s |
| AMD Threadripper 5975WX | Server | 14 | 2.50 MH/s | 178.57 kH/s |
| AMD Ryzen 5 2600 | Consumer | 11 | 1.40 MH/s | 127.27 kH/s |
| Intel Xeon E2650 V4 | Server | 8 | 1.10 MH/s | 137.50 kH/s |
| AMD Ryzen 5 3500X | Consumer | 3 | 0.44 MH/s | 146.67 kH/s |
| Intel Core i7-7700K | Consumer | 7 | 0.40 MH/s | 57.14 kH/s |

Your results will differ with processor, memory, cooling and other programs running.

Mining keeps the processor under full load. Watch your temperatures and make sure cooling is adequate.

## Documentation

* [Command-line reference](docs/command-line.md): options, pools and failover
* [Mining Hoosat](docs/hoohash.md): threads, processors, self-test
* [Reading the screen](docs/dashboard.md): panel and log messages
* [Troubleshooting](docs/troubleshooting.md)
