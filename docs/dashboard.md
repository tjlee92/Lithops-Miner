# Reading the screen

In a Windows console, the miner shows a statistics panel at the top and a scrolling log below it. Make the window at least 105 characters wide to see the whole panel. On Linux the miner prints plain lines, with the panel repeated every 30 seconds.

## Panel

| Field | Meaning |
|---|---|
| Title bar | Version, algorithm and uptime |
| Pool / Worker / Status | Current pool, worker name, `online` or `offline` |
| Diff | Share difficulty set by the pool |
| Jobs / Job | Jobs received per second, and the job count for this session |
| Shares | Accepted / stale / rejected, and the percentage accepted |
| Last | Time since the last accepted share |
| Power | On Linux, total power across devices that report it; otherwise `n/a` |

The processor has one row:

| Column | Meaning |
|---|---|
| Hashrate MH/s | Current rate, 1-hour average and 24-hour average. In a shorter session, an average covers the time since the start |
| Shares (Acc, Stl, Rej) | Totals for the whole session |
| Sensors | On Linux, temperature and clock speed are read from the system automatically. Power is `n/a` unless the `zenpower` module is loaded (AMD only; not installed by the miner). On Windows, sensors show `n/a`; use a separate monitoring program |

Shares counted on the panel are yours: those mined for the developer fee are not included.

## Scrolling the log

| Key | Action |
|---|---|
| Up / Down, mouse wheel | Scroll |
| Page Up / Page Down | Scroll a page |
| Home | Go to the oldest line |
| End | Return to the newest line and follow it |
| Ctrl+C | Stop the miner |

## Plain output

When output is redirected to a file, or `LITHOPS_PLAIN` is set, the full-screen layout is turned off. The log is printed as normal lines, with the panel repeated every 30 seconds.

## Log messages

| Message | Meaning |
|---|---|
| `developer fee 1.5 % ...` | Shown once at start-up |
| `connected to ...` | The pool connection is established |
| `authorized as worker ...` | The pool accepted the login |
| `Received N jobs ...` | Summary of new work since the last summary |
| `[CPU] Block found !` | A solution was found and is being sent to the pool |
| `Solution verified & accepted !` | The pool accepted it |
| `Solution STALE (...)` | It arrived after the job had expired |
| `Solution REJECTED (...)` | The pool refused it; the reason is shown |
| `9 blocks in a row were not accepted` | The miner moves to your next pool, or stays if you gave only one |

In these messages, "block found" and "blocks found so far" refer to solutions sent to the pool. Most of them are pool shares, not blocks on the network.
