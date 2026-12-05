# surroundead-mods

Docs and install guides for SurrounDead (Steam app 1645820, UE 5.6.1) mods. One directory per mod, named after the mod. Third-party mods are documented, not vendored: no mod source, game files, UE4SS binaries or release archives in the repo.

Target: SurrounDead v0.8.0, UE4SS 4.0.0. Linux (Proton) and Windows install steps live in `README.md`. No symlink workflow.

Every mod is one row in `README.md`: link, install path, notes. Keep it minimal, no per-mod folders. Update the row in the same change whenever behavior, dependencies or config change.

NEVER launch or restart the game yourself. Only when the user says so.

Commit messages: subject only, prefixed with the mod in brackets, e.g. `[SDCoop] fix client spawn`. Non-mod changes use `[scripts]` or `[repo]`.

## Communication

- Always answer super concisely.
- Never assume anything. When instructions are unclear, ask before acting.
