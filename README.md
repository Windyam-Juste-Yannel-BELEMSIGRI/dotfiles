# dotfiles

My Sway setup for Debian 13 (trixie), built for data engineering and SOC work. Same look as [windows-geek-theme](https://github.com/Windyam-Juste-Yannel-BELEMSIGRI/windows-geek-theme).

- Official Debian repos only. No PPA, no global `pip`, no `curl | bash`.
- Idempotent install, `--dry-run` everywhere, automatic backups, one-script rollback.
- Each top-level folder is a GNU stow package (target `$HOME`), except `system/` and `docs/`.

## Install

```bash
git clone https://github.com/Windyam-Juste-Yannel-BELEMSIGRI/dotfiles ~/dotfiles && cd ~/dotfiles
./install.sh --dry-run          # show what would change
./install.sh                    # packages + config (asks for sudo)
./install.sh --with-soc-tools   # + nmap, tcpdump, psql, pipx, gh
```

Remove: `./uninstall.sh`. Roll back system changes: `./rollback.sh status`.

## Work tools

| Tool | What it does |
|---|---|
| `ioc` | Pivot on an IP, domain, URL, hash, CVE or ATT&CK technique |
| `casenote` | Timestamped (UTC) investigation log in Markdown |
| `dq` | Quick profile of a CSV or JSON file: types, nulls, duplicates |
| `workmode` | Opens the SOC, data or study workspace layout |

Full guide (in French): [docs/GUIDE.md](docs/GUIDE.md). Install report: [docs/RAPPORT.md](docs/RAPPORT.md).

MIT license. Several scripts touch the system: read them and use `--dry-run` first.
