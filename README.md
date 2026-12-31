# Trizon

15, self-taught, Android and Linux. Mostly writing Kotlin and C++ right now, still learning C, Rust, C++, and native audio.

[![Sui release](https://img.shields.io/github/v/release/ActuallyTrizon/Sui?style=flat-square&label=Sui&color=7F52FF)](https://github.com/ActuallyTrizon/Sui/releases)
[![ToolDroid release](https://img.shields.io/github/v/release/ActuallyTrizon/ToolDroid?style=flat-square&label=ToolDroid&color=3776AB)](https://github.com/ActuallyTrizon/ToolDroid/releases)
[![GitHub followers](https://img.shields.io/github/followers/ActuallyTrizon?style=flat-square&label=Followers&color=24292F)](https://github.com/ActuallyTrizon?tab=followers)

## Repos

| Repo | What it is | Stack | Status |
| :--- | :--- | :--- | :--- |
| [Sui](https://github.com/ActuallyTrizon/Sui) | Rootless, offline Android voice recorder and player. No network permission. | Kotlin, C++, CMake | v0.2.3, MIT |
| [Mibby](https://github.com/ActuallyTrizon/Mibby) | Material 3 volume booster for Android with a foreground audio engine. | Kotlin | Active, no release yet |
| [ToolDroid](https://github.com/ActuallyTrizon/ToolDroid) | Termux script for Android battery and thermal metrics. Optional Shizuku (`rish`). | Python, Shell | v2.0 |
| [Paths](https://github.com/ActuallyTrizon/Paths) | Short beginner guides with the same starter loop in 8 languages. | C, C++, Rust, Java, Python, JS, Lua, HTML | Static notes |
| [zstd-jni-dh](https://github.com/ActuallyTrizon/zstd-jni-dh) | Fork of `luben/zstd-jni` with upstream sync and nightly CI builds. | C, C++, Java, Shell | Fork, nightly |

Main focus is **Sui** and **Mibby**. The rest are side tools or forks.

## Sui recording pipeline

From `recording_pipeline.h` and `dsp_chain.cpp` (48 kHz mono, 480-sample frames):

```mermaid
flowchart LR
    A[Oboe input callback] --> B[Lock-free ring buffer]
    B --> C[DSP thread]
    subgraph D[480-sample frame @ 48 kHz]
        direction LR
        D1[WebRTC HPF / AEC3] --> D2[RNNoise]
        D2 --> D3[Smooth VAD gate]
        D3 --> D4[WebRTC AGC2]
    end
    C --> D
    D --> E[Writer thread]
    E --> F[Ogg/Opus or WAV16/24]
```

The audio callback skips allocation, locking, JNI, and disk I/O. File writes live on the writer thread.

## Code across non-fork repos

GitHub API language bytes across `Sui`, `Mibby`, `ToolDroid`, and `Paths` (excluding the `zstd-jni-dh` fork):

```mermaid
pie showData
    title Non-fork repos (KB)
    "Kotlin (60.1%)" : 288
    "C++ (31.0%)" : 148
    "CMake (3.9%)" : 19
    "Python (2.5%)" : 12
    "Other in Paths (1.6%)" : 8
    "Shell (0.8%)" : 4
```

## Working on

- Low-level audio, memory management, and lock-free threading.
- Getting better at C and Rust, moving further into C++.
- Keeping Android apps rootless and local-first where possible.
