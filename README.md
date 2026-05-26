# debian-cd-i386-trixie-forky-sid

Debian 32-bit x86 (i386) CD image family — all three active ports in one repo.

## Structure

| Directory | Source repo | Debian target | Upstream branch |
|-----------|-------------|---------------|-----------------|
| `trixie/` | [debian-cd-i386-trixie](https://github.com/Interested-Deving-1896/debian-cd-i386-trixie) | Trixie (stable)    | `buildd/trixie` |
| `forky/`  | [debian-cd-i386-forky](https://github.com/Interested-Deving-1896/debian-cd-i386-forky)   | Forky (testing)    | `buildd/forky`  |
| `sid/`    | [debian-cd-i386-sid](https://github.com/Interested-Deving-1896/debian-cd-i386-sid)       | Sid (experimental) | `master`        |

## Purpose

Unified workspace for porting and maintaining i386 CD image support across
the Debian release pipeline. Changes flow alongside the kernel bundle:

```
sid/ (experimental) → forky/ (testing) → trixie/ (stable backport)
```

## Upstream

All three targets track [salsa.debian.org/images-team/debian-cd](https://salsa.debian.org/images-team/debian-cd).
Original i386 work by [piernov](https://github.com/piernov/debian-cd-i386).
