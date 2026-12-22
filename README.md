# Discord CV2 Designer

A focused design and implementation skill for polished, technically valid Discord Components V2 messages and modals using the current Discord API and `discord.js`.

The package helps an AI agent design interface hierarchy, choose appropriate components, produce version-aware implementation examples, and review payloads and interaction behavior. It is an agent skill—not a standalone bot, hosted service, or npm package.

## Capabilities

- Design new Components V2 messages and modals, and help choose between V2 and legacy message patterns when appropriate.
- Turn product goals into clear layouts with intentional grouping, concise copy, accessible labels, and useful controls.
- Generate and review JavaScript implementation examples using documented `discord.js` builders where available.
- Validate component types, allowed placement and nesting, required fields, identifiers, counts, text constraints, message flags, attachments, and interaction acknowledgement patterns.
- Review interaction flows such as buttons, selects, modals, state handling, authorization checks, stale controls, and failure states.
- Identify API/library version gaps instead of assuming that a Discord API feature has a builder in every installed `discord.js` release.
- Apply practical visual and accessibility checks, including information hierarchy, mobile-width readability, and avoidance of decorative or redundant components.

This skill focuses on Components V2 interface work. It is not intended for unrelated general-purpose Discord bot development.

## Installation

### Import as an agent skill

1. Download [`discord-cv2-designer.skill`](./discord-cv2-designer.skill) from this repository.
2. In an agent platform that supports skill bundles, use its skill-import or upload feature to add the `.skill` file.
3. Enable the skill for the agent that will design or review Discord interfaces.

The bundle contains `SKILL.md`, reference guides, and illustrative JavaScript examples. Keep the files together when importing or extracting it so the relative `references/` and `examples/` folders remain available.

### Extract the bundle locally

If you want to inspect or use the files in a repository-based skill loader, clone this repository and extract the bundle:

```bash
git clone https://github.com/Wazseic/discord-cv2-designer.git
cd discord-cv2-designer
mkdir -p skill
unzip discord-cv2-designer.skill -d skill
```

Configure your skill loader to use `skill/SKILL.md` and retain the adjacent `skill/references/` and `skill/examples/` directories. Exact import steps depend on the agent platform.

### Use the code examples in a bot project

The examples are illustrative snippets, not a complete bot application. To adapt one, work in your existing JavaScript bot project and install/use the `discord.js` version that project supports. For example:

```bash
npm install discord.js
```

Check the exact Node.js requirement and API/builder signatures for the version installed in your project. This skill does not pin a `discord.js` or Node.js version.

## Usage

After importing and enabling the skill, ask your agent for a concrete design, implementation, review, or troubleshooting task. For example:

- “Design a compact Components V2 service-status message with a clear refresh action.”
- “Create a Components V2 modal flow for collecting a support request; include validation and interaction handling.”
- “Review this component payload for API constraints and compatibility with my installed `discord.js` version.”
- “Improve this interface for mobile-width readability and explain the changes.”

For implementation requests, provide the relevant project context—especially the installed `discord.js` version, the desired user action, and any constraints. The skill is instructed to verify current official documentation for version-sensitive behavior and to call out unverified support rather than inventing APIs.

## Supported environments

- **Agent host:** Any assistant or agent platform that can load a skill bundle containing `SKILL.md` and its supporting files. Import and activation steps are platform-specific.
- **Discord interface scope:** Discord Components V2 message and modal design, implementation, validation, and review. The skill can also help assess whether a legacy message pattern is more appropriate.
- **Implementation examples:** JavaScript with `discord.js`. Builder availability and method signatures depend on the exact installed release; verify against that release's documentation.
- **Operating system:** No OS-specific restriction is declared by this skill. The runtime requirements for executing adapted examples are determined by the selected `discord.js` version and the user's bot project.

The Discord API, the `discord.js` library, and client rollout are separate compatibility layers. A component documented by Discord may not yet have a stable builder in a particular library version.

## Package contents

- `SKILL.md` — operating principles, workflow, scope, and output expectations.
- `references/` — component reference and constraints, interaction design, layout guidance, media and attachment notes, builder support, validation steps, and anti-patterns.
- `examples/` — small illustrative Components V2 implementations.

## Official references

- [Discord Components Overview](https://docs.discord.com/developers/components/overview.md)
- [Discord Component Reference](https://docs.discord.com/developers/components/reference.md)
- [Using Message Components](https://docs.discord.com/developers/components/using-message-components.md)
- [Using Modal Components](https://docs.discord.com/developers/components/using-modal-components.md)
- [Receiving and Responding to Interactions](https://docs.discord.com/developers/interactions/receiving-and-responding.md)
- [discord.js documentation](https://discord.js.org/docs/packages/discord.js/stable)
- [@discordjs/builders documentation](https://discord.js.org/docs/packages/builders/stable)
