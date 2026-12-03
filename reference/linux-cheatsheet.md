# Linux cheat sheet

Commands and flags I've actually used, in my own words. Add to it as I go.

## ps

- `ps -e` lists every process, not just mine
- `-o user,pid,pmem,pcpu,comm` picks the columns
- `--sort=-pcpu` sorts by CPU, highest first (the minus means descending)
- `-C name1,name2` selects processes by command name
- `-N` flips the whole selection. Don't combine it with `-e`
- `%CPU` is a lifetime average (CPU time / time the process has existed), not what it's doing right now
- `%MEM` is a snapshot of the memory the process holds / total RAM
- `tty` of `?` means the process has no terminal
- `head -n 6` shows 5 processes because the header counts as a line

Top CPU processes without `ps` and `head` showing up:

```bash
ps -o user,pid,pmem,pcpu,comm --sort=-pcpu -C "head,ps" -N | head -n 6
```

Top memory processes:

```bash
ps -eo user,pid,pmem,pcpu,comm --sort=-pmem | head -n 6
```

## man pages

- `/word` searches forward, `n` goes to the next match, `N` goes back
- `?word` searches backward
- `&pattern` shows only the lines that match
- `-i` ignores case in searches
- `q` quits

## vim survival

- `i` insert mode, `Esc` to leave it
- `:wq` save and quit, `:q!` quit without saving
- `dd` deletes a line, `/word` searches

## ssh

- `sshd -T` shows the config sshd is actually using
- `sshd -t` only checks the syntax
- sshd reads `/etc/ssh/sshd_config.d/*.conf` and the first value it finds wins
- on Ubuntu the service is `ssh`, not `sshd`

## Connection failures

- timed out = nothing answered
- refused = something answered, nothing is listening on that port
- denied = reached the service, but it rejected me
- `curl -v URL` shows each stage: DNS, connect, TLS, HTTP
- `nc -vz -w 5 host 443` checks a port (`-w` needs a number)

## File permissions

- Linux: `stat -c '%a %U %n' file` shows the octal permissions, owner and name
- Mac: `stat -f '%Lp %Su %N' file` does the same (BSD and GNU stat use different flags)
- `~/.ssh` should be 700, private keys and `authorized_keys` 600, `.pub` files 644

## Shell on the Mac

- zsh remembers where it found each command. After installing or upgrading something, run `hash -r` so it looks again
- `/bin/bash` is Apple's old 3.2. Homebrew's newer bash is `/opt/homebrew/bin/bash`
