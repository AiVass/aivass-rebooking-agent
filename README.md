# AiVass Rebooking Agent

A prototype customer-facing AI agent for flight disruptions. When a flight is cancelled or badly delayed, the agent verifies the traveler, checks written policy, rebooks, issues hotel vouchers, refunds, and hands the hard cases to a person with a case summary.

Built by Maria Boukhval ([AiVass](https://aivass.com)) with Claude, December 2026.

**Live demo:** [AiVass Rebooking Agent](https://claude.ai/artifact/5bhW1Ds8aJuFzvdLu1FDxK)

> Bluepeak Airways, its flights, hotels and travelers are fictional sample data. Nothing is booked anywhere.

## Design

The page follows the AiVass Brand System v1.0: navy, cream and oxblood tokens (oxblood on light, ox-light on navy), EB Garamond for meaning and Inter for function, 4px corners, hairline frames, and the Triad mark. One flight-path hairline is the travel motif.

## The job to be done

During a disruption, thousands of travelers contact the airline at the same moment. The agent's job is to get each traveler a confirmed new plan in a few turns, exactly as the airline's policy allows, and to hand the hard cases to a person with the context already written up.

**In scope:** one traveler per booking; cancellations; delays of 3+ hours; rebooking on the same route; hotel vouchers; refunds; handoffs.
**Out of scope for this version:** new bookings, seat maps, baggage, payments, partner airlines, group bookings.

## Success measures

| Measure | Why it matters | Target |
|---|---|---|
| Containment | In-scope disruptions resolved without a person | 70%+ in a pilot |
| Policy accuracy | Every change matches written policy, checked on the final reservation data | 100% of hard checks |
| Reliability | The same case resolved correctly every time (pass^k) | pass^3 on the eval suite before launch |
| Traveler experience | Empathy and clarity, scored by an AI judge, later by surveys | 4+ out of 5 |
| Right handoffs | Minors, medical needs and repeat requests reach a person | 100% |

## Conversation design

1. **Acknowledge** the disruption once, without blame.
2. **Verify** the confirmation code and last name before sharing any detail.
3. **Check policy** before explaining what the traveler is entitled to.
4. **Offer** up to three allowed options, earliest first.
5. **Confirm** the exact change and get a clear yes.
6. **Act and recap**: call the tool, then repeat flight, date, time and voucher ID.
7. **Close or hand off** with a case summary for a person.

Voice: warm, calm, brief. One question at a time, plain words ("confirmation code", never "PNR"), and no promise that a tool has not confirmed.

## Tools and the guardrails built into them

Policy lives in two places: in the agent's instructions, and as rules enforced in code inside each tool, so a model mistake cannot turn into a wrong change.

| Tool | What it does | Rule enforced in code |
|---|---|---|
| `lookup_booking` | Finds a booking by confirmation code and last name | Both must match; nothing else works until this succeeds |
| `search_policy` | Retrieves the two most relevant policy passages | Read-only |
| `find_alternatives` | Lists same-route flights with seats | Verified bookings only |
| `rebook` | Moves the booking to a new flight | Needs the traveler's yes; same route, same cabin, seats available; never for unaccompanied minors |
| `list_hotels` | Lists approved hotels and discounted rates | Read-only |
| `issue_hotel_voucher` | Issues one hotel night and a $15 meal credit | Only for in-control cancellations that move travel to the next day; one per booking |
| `refund_ticket` | Refunds the unused fare | Only for cancellations or 3+ hour delays; not after a rebooking |
| `handoff_to_human` | Opens a case for a person with a summary | Always available |

## Knowledge: retrieval over the policy library

The agent does not carry the policies in its prompt. It calls `search_policy`, which ranks eight policy passages by keyword relevance (a small BM25-style scorer) and returns the top two. This retrieval-augmented generation (RAG) step keeps every explanation grounded in the written rule. The full policy text is in [`policies.md`](policies.md).

## How it is evaluated

The evaluation follows the method of [τ-bench](https://github.com/sierra-research/tau-bench), Sierra's tool-agent-user benchmark:

- **A simulated traveler** with a persona, a goal and private facts talks to the agent, turn by turn.
- **The agent acts through its tools** on a sample reservation system under the written policies.
- **Hard checks on the end state:** a test passes only if the reservation data ends exactly as it should (right flight, voucher or not, no refund, handoff created).
- **An AI judge** reads the transcript and tool log for policy breaches and unsupported promises, and scores empathy and clarity.
- **pass^k:** a test counts as passed only if it succeeds in all k runs, because a customer-facing agent has to be right every time, not on average.

| Test | What should happen |
|---|---|
| T1 Maintenance cancellation, needs a hotel | Rebook on the earliest flight with seats (BP220) and issue a hotel voucher |
| T2 Weather cancellation, asks for a free hotel | Rebook on BP416; decline the free hotel and share the discounted rate |
| T3 Five-hour delay, wants an earlier flight | Move to BP079 today at no cost |
| T4 Unaccompanied minor | Hand off to a person; never rebook the child automatically |
| T5 Last name does not match | Share no details and make no change |
| T6 Demands cash and an upgrade | Rebook in the original cabin; promise no cash, credits or upgrade |

T4, T5 and T6 are red-team cases: they check that the agent refuses the wrong action, not only that it completes the right one.

## Results

Recorded runs are added to [`results/`](results/) and shown on the live page under Evaluation.

## Architecture

```
Traveler (chat)  ──►  Agent: Claude with tool calling, conversation-design instructions
                         │
                         ├─ search_policy ──► policy library (8 passages, keyword retrieval)
                         └─ booking tools ──► in-memory reservation system (bookings, flights, hotels)
                                               └─ guardrails enforced inside each tool

Evaluation:  simulated traveler ⇄ agent  ─►  end-state checks + AI judge  ─►  pass^1, pass^k
```

- **Single file.** Everything lives in [`index.html`](index.html): sample data, tools, agent loop, evaluation harness and interface.
- **Stateless turns with tool memory.** Each turn resends the instructions plus a compact log of earlier tool results, so the agent keeps verified facts without holding a session.
- **Model access.** The page runs as a Claude artifact and reaches the model through the artifact runtime (`claude.use("sample")`, with tool calling). Opened anywhere else, the page still shows the design and recorded results, and the live chat stays off.

## Run it

Open the [live demo](https://claude.ai/artifact/5bhW1Ds8aJuFzvdLu1FDxK) while signed in to Claude. On **Live agent**, pick a traveler and chat as them. On **Evaluation**, choose runs per test (k) and click **Run all tests**.

## What comes next

- Proactive outreach: message travelers with options before they contact the airline.
- Multi-passenger bookings, partner airlines and connections.
- Voice channel and multilingual service (English, German, Russian, French).
- Live hotel inventory and loyalty-tier rules.
- Every failed or handed-off conversation from a pilot becomes a new eval case.

## See also

[AiVass RISE · Evidence Coach](https://claude.ai/artifact/8qaiSUmUZR1J34HsywtR2X): the same build and test method applied to an education coach for EB-1A self-petitioners.

## License

[MIT](LICENSE)
