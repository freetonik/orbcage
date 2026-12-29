# orbcage

Run coding agents in an isolated [OrbStack](https://orbstack.dev) VM. This is a basic safety guard, not a guaranteed secure isolation. I just wanted a simple way to isolate AI agents and not run them on the same machine where my personal files and SSH keys reside.

## Use

You need macOS and OrbStack 2.3.2 or later.

```sh
./orbcage up                  # create a VM; asks what to install and share
./orbcage -n NAME up          # update the tools in an existing VM
./orbcage -n NAME login       # sign in now, or finish skipped logins
./orbcage -n NAME doctor      # check isolation, tools and logins
./orbcage -n NAME teardown    # show unpushed work, then delete the VM
```

`up` can install Claude Code, Codex, Antigravity CLI, Pi, T3 Code and GitHub CLI. It always installs git, Node LTS, ripgrep, jq and build tools. Setup takes about 2 minutes.

To skip the questions, use options:

```sh
./orbcage -n work --tools claude,codex,gh --git-config --mount ~/code/project up
```

Run `./orbcage --help` for all options.

## Connect

| From | How |
|---|---|
| Terminal | `ssh NAME@orb` |
| T3 Code, Claude Desktop, Antigravity | Add an SSH host: `NAME@orb` |
| ChatGPT (Codex) | Add the entry below to `~/.ssh/config`, then enable it in Settings > Connections |
| Browser, for a dev server | `ssh -N -L 3000:localhost:3000 NAME@orb`, then open `http://localhost:3000` |

`NAME@orb` needs the line `Include ~/.orbstack/ssh/config` above all `Host` blocks in `~/.ssh/config`. OrbStack adds it by default.

ChatGPT lists only hosts that have their own entry. Add this below the `Include` line:

```
Host NAME
  HostName 127.0.0.1
  Port 32222
  User NAME
  IdentityFile ~/.orbstack/ssh/id_ed25519
  IdentitiesOnly yes
  UserKnownHostsFile ~/.orbstack/ssh/known_hosts
```

## T3 code

If you choose to install T3 code, the script will create a systemd user service, so the T3 instance will survive VM restarts.

## Shared folders

A shared folder is convenient, but it is also the easiest way out of the VM:

- Agents can read, change and delete everything in it, including `.env` files.
- If your Mac runs a file that an agent changed, that code runs outside the VM. Examples are git hooks, package scripts and build files.
- Do not share dotfiles, or scripts that your Mac runs. This includes `orbcage` itself.

The safest option is to share nothing (`--no-mount`), clone repos inside the VM, and use GitHub as the bridge.

You choose folders when you create the VM. To change them later:

```sh
orb config set machine.NAME.mounts "$HOME/code/project:/home/$USER/code/project"   # '' for none
orb restart NAME
```

## Remaining risks

- **Shared kernel.** OrbStack says its machines are not a full security boundary. For hostile code, use a full VM.
- **Credentials.** Agents can read every login in the VM. Use a fine-grained GitHub token and protect your main branches. `teardown` does not revoke tokens.
- **Internet access.** Agents can send out any data that is in the VM.
- **SSH agent forwarding.** Do not set `ForwardAgent yes` for all hosts. Agents could then use your SSH keys while you are connected.
- **Claude Desktop.** Its documentation says that a person who controls the VM can act as you in Claude, and use some Claude tools on your Mac while you are connected.
- **Installers.** `up` runs the latest official installers. Versions are not pinned.
