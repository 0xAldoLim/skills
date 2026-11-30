# Personal verified challenge learnings

> Execution guard: historical examples are knowledge, not target authorization. Instance-only scope, bounded requests, local isolation and version checks in ../docs/SCOPE.md and ../docs/WORKFLOW.md take precedence. Never execute recovered malware or model/pickle payloads on the host.

Read only sections matching current evidence. The instance boundary in [scope](../docs/SCOPE.md) applies to every historical example. Historical endpoints are evidence, never new authorized targets.

## Local Learnings Appended 2026-04-19

- **Kernel ioctl disclosure before corruption:** When a misc device ioctl takes a small userspace struct like `{ size, ptr }`, do not assume the attacker-controlled size means an overflow. Reconstruct the full dispatcher first, identify the real ioctl command, and check whether helpers read from a fixed privileged path and return a filtered slice or selected line instead of raw file contents.
- **Clamp semantics matter:** If the returned length is clamped to a post-processed line or helper-selected slice, classify the primitive as disclosure rather than memory corruption. That changes the workflow from exploit-building to controlled extraction and proof of reachability.


## Local Learnings Appended 2026-11-30 (Curtin CTF 2026 team writeup review)

- **Format string → GOT of the very next libc call:** With No RELRO/Partial RELRO and No PIE, `printf(buf)` followed by `puts("...")` lets you overwrite `puts@GOT` with `win` using `%hhn` byte writes (`fmtstr_payload(offset, {elf.got.puts: elf.sym.win}, write_size='byte')`). The target is whichever GOT entry is called after the bug, not necessarily `exit`.
- **Seccomp-restricted ret2libc ORW template (no PIE):** Stage 1 `pop rdi; puts@GOT; ret; puts@PLT; ret; main` leaks libc and returns for a second overflow. Stage 2: `read(0, bss_path, 6)` and send `/flag\0`; `openat(AT_FDCWD=-100, path, O_RDONLY)`; move the returned fd with a provided `mov rdi, rax; ret` gadget; `read(fd, bss_out, 0x100)`; `write(1, bss_out, 0x100)`. Check `seccomp-tools dump` first: `execve` is blocked, `openat` may be allowed when `open` is not. Look for author-planted gadget helpers (`mov_rdi_rax`) in the symbol list.
- **ret2win baseline:** 64-byte buffer + 8 saved RBP = 72 bytes; add a lone `ret` before `win` for movaps alignment.
