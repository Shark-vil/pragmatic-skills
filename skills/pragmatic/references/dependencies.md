# Dependencies and external assets

- Prefer existing accepted dependencies, official sources, maintained libraries, pinned versions and compatible licenses. Popularity alone is not proof of trust. Avoid unnecessary elevated installers and opaque executables.
- For ordinary trusted packages, use routine provenance, version, compatibility, license and relevant advisory checks as needed. Do not perform full source, network or transitive-dependency audits without concrete risk indicators. Do not re-audit unchanged accepted dependencies without new evidence.
- For unfamiliar or questionable artifacts, inspect the exact version and risk-relevant install hooks, binaries, dependencies, network destinations, filesystem/subprocess/credential access, obfuscation or persistence. Investigate only as far as necessary for a reasoned trust decision; documented network activity is not inherently suspicious.
- If trust cannot reasonably be established, do not execute or integrate; use a suitable vetted alternative within scope or report the blocker. Review is not proof of absolute safety.
- Check asset origin, usage/distribution rights, compatibility and external references as applicable. Disable automatic execution of untrusted scripts in downloaded Blender files.

Example: A pinned NuGet dependency needs no fresh supply-chain audit for a local bug fix; an unknown installer fetching executable code warrants review before execution.
