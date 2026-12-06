# Create Freely Through Natural Expression with Silicon Intelligence

**English** · [简体中文](./THESIS.zh.md) · [Back to profile](./README.md)

> **From personal intent to bottom-up collaboration.**
>
> Most AI products today accelerate old workflows—employees use agents to write slide decks, managers use agents to summarize them. I am building toward a different stack: widening how naturally a person expresses intent to machines, moving perception onto dedicated companion hardware, compiling live agent work into verifiable memory, and using those working sessions to connect independent builders from the bottom up.

---

## The Architecture at a Glance

The projects on my profile are not isolated side experiments. They are working pieces of a four-layer stack, where each layer produces the signal the next one needs:

```text
Layer 1: Full-Duplex Multimodal Interface & Agent Harness
         Voice + dual video (user & screen) → chief-of-staff dispatch & direct session jump
                                    ↓
Layer 2: Decoupled Companion Hardware
         Independent mic & camera → always-available I/O + first-hand episodic capture
                                    ↓
Layer 3: Verifiable Episodic & Session Memory
         Real-world capture + agent transcripts → ablation-checked problems & mechanisms
                                    ↓
Layer 4: Production-Side Matching ("Intelligent Organization")
         Cross-builder session matching → bottom-up division of labor & self-forming teams
```

---

## 1. High-Bandwidth Intent and Visible Delegation

Typing prompts into a chat box is too narrow for real work, and pure-voice chat is still half-blind. Plenty of workflows take ten seconds to demonstrate and ten paragraphs to describe.

The interaction primitive I want is **full-duplex multimodal expression** built on **dual video streams**—one camera watching the user, one watching the screen. Together, they let a foreground model ground human attention directly: when I glance at a panel and say *"handle this first,"* it already knows what *"this"* means. Even better, I can walk through a workflow while explaining my reasoning out loud, and compile that live demonstration into a reusable **SOP** in one click.

**Where I disagree with current voice-agent design:** Most full-duplex systems treat the voice model as an all-in-one black box, hiding background coding or working agents behind spoken summaries. In heavy daily use, hiding execution breaks down fast. A foreground agent should behave like a **chief of staff**—absorbing intent at low latency, dispatching tasks across specialized working agents, and **pulling the exact live session onto the screen on demand** whenever I want to inspect what it tried, see where it stalled, or take over directly.

In practice, this means sweating the **model harness** just as much as the base model: hands-free audiovisual triggering (gaze and face-verified Look-to-Speak), local VAD gating to keep realtime streams clean, low-latency duplex calls, and cross-runtime session routing with context handoff.

*Working prototypes:* **[MyType](https://github.com/duroey/MyType)** is the voice-first macOS workspace I use every day—combining offline/cloud ASR, audiovisual Look-to-Speak, a MiniCPM-o duplex link, and direct voice jump into live Codex, Claude Code, and Antigravity sessions (alongside local VAD gating experiments on `Qwen-Live-Harness`). **[dsh-study-tree](https://github.com/duroey/dsh-study-tree/blob/main/README.en.md)** and my **[agentsview](https://github.com/duroey/agentsview)** fork explore branching session forks and dialogue-first session indexing.

---

## 2. Dedicated Hardware: Decoupling Perception from the Laptop

Living inside a voice agent daily exposes a physical failure mode almost immediately: **sharing the laptop's microphone and camera breaks the moment you join a human voice or video call.** Once a human conversation starts, an agent on the same I/O stack can no longer tell who you are talking to.

That is why a personal agent eventually needs a **physically decoupled endpoint**—a compact desktop or wearable companion with its own camera, microphone, and expressive presence. Driven by realtime generated audio and video, it stays reachable without colliding with the computer's audio stack. Just as important, dedicated hardware closes the sensory gap: it becomes the **first-hand capture layer** for meetings, demos, and real-world moments that never happen inside an IDE.

*Working prototypes:* I built an **ESP32-S3 companion prototype** *(firmware private)*—a camera, microphone, LCD, and touch desk pet streaming live media and host agent state over USB and paired Wi-Fi directly into `MyType`—alongside **[ai-hardware-inspiration](https://github.com/duroey/ai-hardware-inspiration)** for systematically exploring sensor–actuator–carrier form factors.

---

## 3. Verifiable Memory Compiled from Live Work

Standalone note-taking apps fail because manual capture never lasts. Daily agent sessions do not: what you read, debug, argue about, and explicitly correct already flows into your working logs with unusually high signal. Combine those transcripts with first-hand audiovisual capture from hardware, and the personal agent gains real continuity across months and projects.

The hard part here is not vector storage—naive RAG over raw chat logs mostly surfaces noisy keyword overlap. Memory needs to work more like a **compiler**: structuring transcripts into problem episodes and reusable mechanisms, enforcing quotation and time-boundary checks, and running **single-source ablation** to verify that a cross-project connection actually needs both sides before surfacing it.

*Working prototype:* **[Second Brain](projects/second-brain.md)** *(source private)* is a local SQLite session compiler over my Codex and Claude histories, pairing structured extraction and ablation controls with an explicit human feedback loop.

---

## 4. Production-Side Matching: Toward an Intelligent Organization

People do their most original work when they are free to pursue problems they genuinely care about. Yet even with capable agents, **one person still cannot build a rocket alone**—ambitious systems still require division of labor.

Traditional organizations coordinate labor through top-down authority and resource control, scaling execution at the cost of individual initiative. The mobile internet revealed a different lever: recommendation engines unlocked enormous value through **efficient information distribution on the consumption side**—matching public media to the people who wanted to watch it.

In the Agent era, the highest-value signal is no longer public entertainment; it sits inside **people's working Agent sessions**—active bottlenecks, working primitives, and hard-won domain insight.

An **Intelligent Organization** moves efficient distribution to the **production side**:

1. **Let builders work freely** while their ideas, experiments, and blockers accumulate naturally in local agent sessions.
2. **Match complementarity, not vague similarity.** Under explicit privacy boundaries, generalize Layer 3's cross-project compiler across builders—spotting where one person's active bottleneck snaps directly onto a mechanism someone else has already built.
3. **Make the bridge legible and let humans decide.** The system explains why two lines of work interlock and puts the people in a room. Builders themselves decide whether to team up, split ownership, or take a small self-formed prototype group forward with exploratory capital.

---

## Closing the Loop

Follow one concrete thread from end to end: I demonstrate a desktop workflow while talking through my decisions, and the agent compiles a reusable SOP (Layer 1). Grounded by always-available companion hardware (Layer 2), that session also captures what I tried, what I am good at, and where I hit a wall (Layer 3). Once many independent builders work this way, those structured traces make invisible overlap legible (Layer 4)—turning a solo prototype into a real collaboration without waiting for a top-down org chart to invent it first.

---

## Contact

I build by dogfooding my own prototypes daily and following the systems bottlenecks that actually appear in use. If you are working on **full-duplex multimodal models & harnesses**, **personal agent workspaces**, **AI companion hardware**, or **agent-native collaboration**—in a team, a lab, or independently—I'd love to start from a concrete problem.

Email: [duroeyli@gmail.com](mailto:duroeyli@gmail.com)
