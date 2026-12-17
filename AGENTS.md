# Git and deployment

Run Git updates from a local checkout or worktree. Never run `git pull` in an
SSH session or use SSH, a remote command, or a script to fetch and integrate
changes in a server checkout. Local Git commands may use an SSH transport to
communicate with a Git remote. Deploy through the project's established
release workflow and use deployment evidence for any Crest status update
that depends on a deployed fix.
