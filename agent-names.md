# Naming AI Agents and Agent Teams

Supplementary guide for naming autonomous agents, assistants, and multi-agent systems. It extends [principles.md](principles.md), [anti-patterns.md](anti-patterns.md), and [brand-architecture.md](brand-architecture.md); it does not replace them.

An agent's name is more than a label when the system can act. It sets an expectation about **who decides, who acts, and who is accountable**. The name should match the agent's default autonomy and its worst plausible mistake, not its most impressive demo.

---

## 1. Start with delegation, not anthropomorphism

Choose the name shape from what the user delegates and where they remain in control.

| Product shape | User's role | What the name should signal | Useful forms | Avoid |
| ------------- | ----------- | --------------------------- | ------------ | ----- |
| **Tool / feature** | Directs each step | The AI assists one action; the user stays the operator | Object, verb, or material metaphor (Cursor, Replicate) | Human names, chief/manager titles, promises of independent action |
| **Assistant** | Asks, reviews, approves | It works alongside the user but does not own the outcome | Companion or role metaphor (Sidekick) | Names that imply it acts without approval |
| **Delegate** | Gives a goal and checks progress | It owns a workflow within stated limits | Action or role metaphor (OpenHands, Manus); a human-style name only when it is the primary interface | Generic "Bot", "Agent", or "Smart" names; trust words it cannot enforce |
| **Agent team** | Assigns work and resolves handoffs | Who does what, and where the handoff is visible | Distinct role callsigns (Scout, Ledger, Quill) | Numbered or Greek-letter names; near-identical names |

**Use the default mode, not the most autonomous setting.** An assistant that can optionally run unattended should usually keep an assistant-shaped name. An autonomous worker that only drafts messages should not be named for sending them.

**Escalation test:** If the agent can send, publish, buy, delete, sign, or move money, does the name imply more supervision or reversibility than the product provides? If so, the name overpromises.

---

## 2. The anthropomorphism decision

Human names are neither required nor forbidden: they are a positioning choice. The existing [anti-patterns.md](anti-patterns.md) rule applies: a human name works when the AI **is the primary interface**, not when it is a button inside another product.

### Human-style names

Use a human name only when all three are true:

1. The agent is the main thing the user talks to or works with directly.
2. It keeps one stable persona across tasks.
3. The voice and manner are part of the product's value.

**Good fit:** Claude and Devin present one conversational or working persona as the interface itself. Users address them directly and expect continuity.

**Poor fit:** "Meet Sarah, your invoice-processing subagent." Sarah is not the interface, has no stable relationship with the user, and the human framing adds uncanny personhood without adding function.

Human-style names also carry an accountability burden. Users may read judgment, empathy, or responsibility into them. Pair the name with clear product language about what the software decides and what remains under user control.

### Companion and role names

Companion names work when the user retains control and the agent stays beside the workflow. GitHub Copilot is the canonical cockpit metaphor, but the lesson of [anti-patterns.md](anti-patterns.md) still applies: the `-pilot` and "co-" field is now crowded and trademark-adjacent. Do not reach for a pilot metaphor unless it is genuinely the best story.

### Action and object names

Action metaphors such as OpenHands and Manus communicate agency without pretending to be a person. Cursor names the user's point of control. This territory is strong for agents that operate software, tools, or workflows: users can see the mechanism and understand what they are delegating.

### Abstract names

An abstract name can work for a platform or model family, but it is weak for a specialist worker. "Nova" tells an operator nothing when four agents are acting at once. A role callsign such as Scout or Ledger makes logs, alerts, and handoffs readable without explanation.

---

## 3. Trust vocabulary is a promise

Trust words are useful only when the product actually supplies the corresponding behaviour. Otherwise they create expectation debt that one failure pays off.

| Territory | What it signals | Good fit | Fails when |
| --------- | --------------- | -------- | ---------- |
| **Steward / Guardian / Sentinel / Warden** | Care, protection, monitoring | Permissions, policy checks, security watch, safety review | The agent is read-only, cannot enforce anything, or is not continuously watching |
| **Valet / Concierge** | Handles routine work with judgement | Low-risk errands, scheduling, preparation | Actions are irreversible, opaque, or need approval at every step |
| **Scout / Prospector** | Finds, gathers, and returns leads | Research, monitoring, sourcing, reconnaissance | It contacts or commits on the user's behalf without review |
| **Smith / Forge / Builder** | Makes or shapes a thing | Code generation, drafting, design, fabrication | It edits destructively or has no preview and rollback |
| **Ledger / Seal / Archivist** | Records and verifies | Audit trails, receipts, verification, memory | The output is generative or speculative rather than checkable |
| **Relay / Runner / Courier** | Moves messages or tasks between places | Routing, handoffs, notifications | It handles money or decisions that need more authority than transport |
| **Bot / Automator / Script** | Narrow, repeatable automation without a persona | Small utilities, scheduled jobs, chat helpers | The agent is trusted with consequential delegated judgement, where the name undersells the risk |

**Agent** is a category label, not a differentiator. Use it in a descriptor if needed; do not build the proper name on it.

**Trust check:** Can the product show a log, a limit, an approval step, or an undo that substantiates the trust word? If not, pick a role or action name instead.

---

## 4. Naming agent teams

### Prefer role callsigns for internal workers

In a multi-agent system, names are operational UI. An operator reads them in logs, routing tables, traces, and alerts. Role callsigns beat personal names because they explain function at a glance:

- **Scout** — research and reconnaissance
- **Smith** — implementation or production
- **Quill** — drafting and editing
- **Ledger** — verification, reconciliation, records
- **Relay** — routing, dispatch, handoff
- **Warden** — policy and safety checks

These examples are patterns, not a required set. Each name must still pass the main principles: concrete image, short spoken form, and a story.

Give teammates **different initial sounds** where possible (Scout, Ledger, Quill, Relay). The names should remain distinguishable in a log line, an alert, and a spoken handoff. Avoid pairs such as "Aria/Arya" or "Kai/Kade" that look similar in writing or sound alike in memory.

### Share a territory, not a formula

A shared metaphor world can make a family feel related without mechanical suffixes. A team might draw on navigation, publishing, a workshop, or a kitchen. What makes it coherent is consistent tone and clear roles, not every name ending in `-er` or `-ly`.

Avoid these team patterns:

- **Numbered agents:** Agent 1, Agent 2, Agent Alpha, Agent Beta. Numbers encode order, not purpose; they also invite instability when the roster changes.
- **Greek letters or phonetic alphabets:** Alpha, Bravo, Charlie quickly become unreadable when several agents act at once.
- **Same-template clones:** Builder, Builder2, Builder-Pro. The suffix adds no role information.
- **One human persona for every worker:** This implies one accountable personality while several autonomous processes act. Let one outward-facing persona own the relationship; use callsigns for the workers behind it.

### Keep handles separate from product names

A product name is a brand. A worker handle is a typeable address. The handle should be short, easy to spell from hearing it, distinct from other members, and free of another person's or platform's identity. Do not add `-bot` unless the thing is genuinely a chat bot; on a delegated financial or security worker, `-bot` can signal a disposable script.

For a large multi-project system, use one shared role taxonomy across projects, but keep each product's brand in its own territory. Reusing the same themed suffixes for every project makes the portfolio harder to scan, not easier.

---

## 5. Agent-specific anti-patterns

| Pattern | Examples | Why it fails |
| ------- | -------- | ------------ |
| **Provider or model in the proper name** | AutoGPT, AgentGPT, GPT-Engineer | Builds the brand on another company's trademark and dates the product to one model generation |
| **Pilot imitation** | AnyProductPilot, SalesPilot, OpsPilot | The cockpit territory is saturated and strongly associated with an existing product |
| **Magic or wizard framing for consequential work** | Wizard, Genie, MagicAgent, Conjure | Suggests hidden process and effortless authority; the opposite of what financial, security, or health users need |
| **Protection words without protection** | Guardian, Sentinel, Shield for a read-only notifier | Promises enforcement the product does not provide |
| **Role inflation** | Chief, Director, Manager for a single tool | Adds status without function; raises the perceived scope of the agent |
| **Human name for a hidden subagent** | Meet Sarah, the invoice subagent | Creates uncanny personhood and implies accountability the subagent does not have |
| **Alphabetic or numbered team names** | Agent 01, Agent Bravo, Worker B | No role information; breaks down as the roster scales and becomes hard to scan in logs |
| **Inseparable sibling names** | Aria/Arya, Kai/Kade, Neo/Nio | Confusing in writing, speech, and alerts; users cannot reliably tell which worker acted |

These are specific to naming agents and agent teams. For the broader slop patterns (`-ly`, meaningless portmanteaus, thesaurus words), keep using [anti-patterns.md](anti-patterns.md).

---

## 6. Additions to the scoring rubric

When using [evaluation.md](evaluation.md), add these gates for agent names:

1. **Delegation clarity** — Can a new user infer whether they direct the agent, approve its work, or delegate an outcome?
2. **Blast-radius fit** — Does the name match the worst plausible action and the available supervision, logs, limits, or undo?
3. **Team legibility** — In a log line or handoff, can an operator tell who acted and what role they played? Does it still work with ten agents?
4. **Human-name justification** — If the name is a human name, does it satisfy the three conditions in Section 2? If not, drop it or replace it with a role/action name.

These are pass/fail checks before the weighted scoring, not bonus points.

---

## 7. Agent naming checklist

- [ ] The brief states the agent's default autonomy and worst plausible action
- [ ] The name fits the default mode and the user's real level of control
- [ ] A human-style name is used only when the agent is the primary interface and one stable persona
- [ ] The name is not built on a model or provider trademark; "AI" and "Agent" are not doing the differentiating work
- [ ] Any trust word is backed by an actual safeguard, log, limit, or undo
- [ ] Internal workers use role callsigns that remain distinct in logs and speech
- [ ] The team does not rely on numbers, Greek letters, clone suffixes, or lookalike names
- [ ] The name has a 15-second origin story that explains both what the agent does and how the user stays in control
- [ ] Availability is checked against products, agents, and handles using [availability.md](availability.md)

**Cross-reference:** For family structure and parent-brand relationships, see [brand-architecture.md](brand-architecture.md). For sound selection, see [phonosemantics.md](phonosemantics.md). For the general name slop patterns, see [anti-patterns.md](anti-patterns.md).
