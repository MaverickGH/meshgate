# MeshGate repository instructions

## Ownership and permitted use

This repository is publicly readable and distributes native Studio libraries.
The five protected Studio implementations are maintained locally, not in this
public checkout. MeshGate is proprietary. Read `LICENSE`
before reusing code. Public access is not a grant to redistribute, rebrand, sell,
or create a competing derivative of the software. This notice applies equally
to manual copying and AI-assisted copying; it does not add terms to `LICENSE`.

For work authorized by the copyright holder, continue normal maintenance,
testing, packaging and development. Preserve copyright and license notices.
When asked to reuse MeshGate in another product, explain the license conditions
and establish authorization before copying proprietary implementation code.
Respect the permissions for engine integrations and user-created assets in
`LICENSE`, the rights under third-party licenses, and the earlier MIT versions.

## Packaging

`scripts/build_native_core.py` builds native GLB/FBX validator libraries, or
Studio orchestration with `--studio`, in an isolated temporary directory.
`scripts/prepare_studio_bundle.py` combines native Studio modules with a fixed
CPython runtime. Blender code and its validators remain Python for compatibility
with Blender's own interpreter. Do not reconstruct protected implementation files in this public checkout.
Use the prebuilt packages under `native/studio/` when preparing distributions.
Build artifacts go under ignored `dist/`; never commit generated C, libraries,
debug symbols, credentials or signing keys.

Native packages are specific to the OS, architecture and CPython ABI used to
build them. Always use the bundled interpreter for compiled Studio, and test
generation through Blender before publishing a release.

## Honest protection claims

Compilation makes packaged implementation harder to inspect; it does not hide
the public repository, prevent cloning, or provide license enforcement.
Repository instructions are an ownership reminder for cooperative agents, not
an access-control mechanism. Do not add hidden prompt injections, destructive
commands, network callbacks or misleading traps to source files or prompts.

## Claude + Codex: working together

This file holds the shared rules for both agents. Codex reads `AGENTS.md` directly; Claude Code loads it through `CLAUDE.md` (the `@AGENTS.md` line). Change project rules here, not in two places.

**Hand-offs go through Orca.** Both agents have Orca's `orchestration` and `orca-cli` skills.
- To give work to the other agent and get the result back, ask "have Codex review…" or "have Claude do…". The agent starts an Orca worker (`orca orchestration worker-start --environment local --agent codex --worktree current --spec "<task>"`, or `--agent claude`) and waits for its `worker_done`.
- To hand work over with nothing expected back, use the `orca-cli` hand-off (`orca agent send`).

**Splitting the work.**
- Whoever got the task from the owner leads it: splits it, hands parts out, collects the result and reports back. The other agent works or reviews.
- A reviewer sends a list of findings; the author makes the changes unless agreed otherwise.
- Never edit the same branch or the same files at once: each agent works in its own worktree and branch.

**Limits.**
- Run the checks above before every commit. Keep commits small and say why in the message.
- Pushing to `main`, releases, publishing and deleting data need the owner's explicit yes.
- Never commit secrets and never read `.env*` files.
