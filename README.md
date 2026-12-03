# AI Design Lead

A Claude Code agent that works as a Senior Product Design Lead. It can take a whole product or a single page through six phases: UX Research, UX Audit, UI Design, Design System mapping, Frontend implementation and Design Review.

It also has three other modes:

- **Critique**: structured feedback on an existing design (Quick Verdict through Final Direction).
- **Portfolio review**: critique plus red flags such as UI-first storytelling, fake research claims and no impact.
- **Interview me**: one-question-at-a-time senior design interview with 1-10 scoring and pressure-test follow-ups.

## Use it

1. Install [Claude Code](https://docs.claude.com/en/docs/claude-code/overview).
2. Put `ai-design-lead.md` where Claude Code can find agents:
   - For one project: `<your-project>/.claude/agents/ai-design-lead.md`
   - For every project: `~/.claude/agents/ai-design-lead.md`
3. In that folder, run `claude --agent ai-design-lead`. If the flag does not work, run `claude` and pick `ai-design-lead` from `/agents`.
4. Ask for what you need, for example:
   - "Redesign the pricing page" (page scope)
   - "Audit and redesign this app" (project scope)
   - "Critique this screen"
   - "Interview me"

## Using it with Figma

Connect the Figma MCP in your own Claude Code setup (for example `claude mcp add --transport http figma https://mcp.figma.com/mcp`, then `/mcp` to sign in). Then paste a Figma link and say what you want, for example "Critique this flow" or "Redesign this screen".

With Figma connected, the agent reads the file first, works on a copy so your original design stays untouched, uses the file's own variables and components, and checks every changed frame before reporting. Without Figma, it says so and gives a written specification instead.

## Using it in the Claude app (chat or desktop)

An agent file only loads in Claude Code. In the Claude app, use the skill version of this agent instead. The instructions are the same.

## Notes

- The agent never invents research, metrics or test results, and it says so when a tool is unavailable.
- It works on any product. It inspects the product's own brand and design system instead of assuming one.
