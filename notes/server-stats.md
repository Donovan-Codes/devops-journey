# Server Performance Stats

**Spec:** https://roadmap.sh/projects/server-stats
**Code:** https://github.com/Donovan-Codes/server-stats
**Started:** 10/9/2026 **Finished:**

---

## Goal

A bash script that reports CPU, memory, and disk usage plus the top 5 processes by
CPU and memory, on any Linux server.

## Approach

- Use the `ps` command in order to get both the CPU and memory from a VM. The `-o` flag helps me specify my output and the `--sort` command helps me display in either ascending or descending order for the column of my choosing. Used `head -n 6` to get the top 5 CPU and memory processes since the header counts as a line.

## What broke

- `-e` with `-C` selected everything.
- `ps` and `head` kept appearing as the highests CPU users.

## How I fixed it

`-C "head,ps" -N` without `-e`

## What I learned

- `-N` negates the whole selection
- `tty ?` means no controlling terminal
- `comm` vs `args`
- `--sort=-pcpu` (the minus says in descending order)
- `man` search

## Still fuzzy

- `top` command still unclear to me
- Why `MainThread` has so many processes when I'm remote tunneling from my laptop VS code to my VM. Also MainThread doesn't show any differentiating features so why are there so many different ones and how are they different?

## If I did it again

- Search online for more commands to be more efficient. Did a lot of trial and error which took more time than neeeded.
