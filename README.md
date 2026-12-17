# Human Interface Computing

A living research collection on humane, malleable, expressive, and AI-assisted computing: how people understand, explore, shape, and inhabit their tools.

**Research focus:** Direct manipulation, discoverable interaction, tools for thought, malleable systems and contextual assistance.

## Purpose

A living research collection about how people interact with computers, express ideas, discover functionality and shape their own tools. Many seemingly new ideas have substantial histories. The goal is to understand those histories, learn from working systems and their limitations, and discover opportunities rather than assume everything needs to be reinvented.

This collection is curated and summarized with AI in collaboration with the user. It is a starting point for independent exploration, including with another AI. Original sources remain authoritative. Descriptions below are preliminary research notes, not a completed literature review; links and current availability have not all been independently checked.

## Intelligence augmentation and human–computer collaboration

- Douglas C. Engelbart, [Augmenting Human Intellect: A Conceptual Framework](https://www.dougengelbart.org/content/view/138/) (October 1962): foundational research on the integrated human-plus-augmentation system, including artifacts, language, methodology and training (II-A). Section II-C-5, especially Flexibility in the Executive Role, discusses flexible representation, trials and branches; Section IV recommends using early improvements to enable further improvements. Study how these ideas inform interactive tools, nonlinear thought and user-directed AI.
- [Clief Notes](https://www.skool.com/cliefnotes/about): contemporary practitioner community describing file-based AI environments, reusable prompts and computing fundamentals. Investigate concrete examples of model-independent workflows alongside ICM Architect; the public description was reviewed, not the lessons or effectiveness claims.

Research question: Does improving representations, methods and interaction enable better human comprehension and decisions at the same model capability? Compare task outcomes, recovery, learning effort and user control, not just automated throughput. These are research leads, not adopted requirements.

## Humane interaction and interface design

- Jef Raskin, [The Humane Interface](https://en.wikipedia.org/wiki/The_Humane_Interface) (2000), and Archy: habit formation, cognitive friction, modes, monotony of design and document-centered interaction. Investigate the trade-off between one method per atomic task and accessible alternative inputs.
- [Laws of UX](https://lawsofux.com/) — Jon Yablonski: interaction psychology and practical heuristics.
- Jakob Nielsen, [Ten Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/): recognition rather than recall, feedback, consistency, recovery and user control.
- John M. Carroll and Mary Beth Rosson, Paradox of the Active User (1987): users prioritize accomplishing tasks over learning software.
- Christopher Alexander et al., A Pattern Language (1977): inhabitable environments and composable spatial patterns; investigate transfer to interfaces rather than assume equivalence.
- [Material Design 3](https://m3.material.io/) and [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/): design conventions and visual systems. Distinguish documentation from an actual composition environment.

## Computing as a medium for thought

- [Dynamicland](https://dynamicland.org/) and [CDG Research Agenda (2014)](https://dynamicland.org/2014/CDG_Research_Agenda.pdf): computing as an expressive, communal and explorable medium.
- Bret Victor, [Media for Thinking the Unthinkable](https://worrydream.com/MediaForThinkingTheUnthinkable/): interactive representations for reasoning.
- Bret Victor, [Up and Down the Ladder of Abstraction](https://worrydream.com/LadderOfAbstraction/), including Tools & Implementation: move between concrete examples, properties, structure and abstraction; explore parameters and linked representations.
- [Observable](https://observablehq.com/) and [Grist](https://www.getgrist.com/): reactive computation and alternative representations of data.

## Malleable software and direct manipulation

- [Glamorous Toolkit](https://gtoolkit.com/): moldable development, contextual views and inspectors. Prioritize its practical video demonstrations.
- [Ink & Switch](https://www.inkandswitch.com/): research into local-first and malleable software.
- Smalltalk, [Squeak](https://squeak.org/), [Self](https://selflanguage.org/) and [Lively.next](https://lively-next.org/): live, inspectable and modifiable environments.
- HyperCard and [TiddlyWiki](https://tiddlywiki.com/): user-composable documents and interactive information environments.
- [Node-RED](https://nodered.org/), [Godot](https://godotengine.org/), [Penpot](https://penpot.app/), GrapesJS and Storybook: investigate visual composition, property inspection and live component examples. Distinguish their intended audiences and actual usability.

## Structured writing, publishing and inspection

- [Obsidian Properties](https://obsidian.md/help/properties) and [Bases](https://obsidian.md/help/bases), [Logseq properties](https://github.com/logseq/docs/blob/master/pages/Properties.md), [Org-mode](https://orgmode.org/org.html): human-readable structure and alternative views.
- [Quarto](https://quarto.org/docs/), [Astro Content Collections](https://docs.astro.build/en/guides/content-collections/) and Hugo: declarative publishing and metadata.
- [JSON Forms](https://jsonforms.io/docs/), [React JSON Schema Form](https://github.com/rjsf-team/react-jsonschema-form), [Decap CMS](https://decapcms.org/docs/widgets/): schema-driven property editors.
- [yaml](https://eemeli.org/yaml/) and [ruamel.yaml](https://yaml.dev/doc/ruamel.yaml/): round-trip editing candidates.

## Contextual AI and discovery

- [MCP](https://modelcontextprotocol.io/), skills and [IntelliSense](https://code.visualstudio.com/docs/editing/intellisense): capability and procedure discovery.
- Mixed-initiative interaction, just-in-time learning, cognitive apprenticeship, unknown unknowns, privacy/security by design: research leads for surfacing relevant considerations without requiring users to ask.
- [Contextual Discovery and Consideration Architecture](https://github.com/KRMRGold/MetaModules/blob/main/modules/contextual-discovery-and-consideration.md): project-derived proposal, not independent prior art.

## Video games as prior art for human-interface computing

Video games as a field are established examples of interactive computer environments. Study the ways well-designed games teach through participation, use coherent rules and controls, make state visible through immediate feedback, preserve spatial context and give people room to experiment, choose different paths and recover from mistakes where appropriate. Game interfaces, sandboxes, editors, settings and level design offer practical precedents for discoverability, direct manipulation, agency and progressive introduction of complexity in general-purpose software. Investigate how these patterns transfer to tools for thought and productive applications, while preserving the user's goals rather than optimizing engagement. Not every game implements these principles well.

### Game design documentation as a design method

- Stone Librande, [*One-Page Designs* (GDC 2010), video](https://www.gamedeveloper.com/design/video-one-page-designs), [speaker's original slide deck](https://stonetronix.com/gdc-2010/), and [the specific design-bible slide, page 4 of the PDF](https://minh.la/wp-content/uploads/2020/08/One-Page-Designs.pdf#page=4). The linked slide matches the screenshot supplied by the user. It outlines typical categories of a game specification; the broader talk contrasts large documents with compact visual explanations of system relationships. Study both the coverage checklist and the one-page approach rather than treating a large design document as necessary for every project.
- The [GDC 2009 Game Design Workshop handout](https://media.gdcvault.com/gdc09/slides/Handout.pdf) introduces the mechanics–dynamics–aesthetics framework: connect designed rules to emergent behavior and the player's resulting experience. This also provides a useful hypothesis for analyzing software interaction.

### Adaptable design-document template (game or software)

Use the following questions as an original working outline inspired by the referenced talk. Answer relevant questions, explicitly mark inapplicable ones, and include concrete examples, diagrams or mockups where they clarify relationships. Start with the smallest useful specification.

| Design area | Game questions | Equivalent software questions |
|---|---|---|
| Behavior and mechanics | What does the player repeatedly do? What are the rules, entities, interactions, state, simulation, AI or multiplayer behavior where applicable? | What can the user accomplish? What are the core objects, actions, rules, state transitions, automation and collaboration requirements? |
| Interaction and interface | How does the player navigate, control and understand the game? What screens, prompts, inputs and feedback are needed? | What are the user journeys, navigation, layouts, controls, accessibility, errors and recovery behavior? |
| Visual expression | How should the world feel? What visual assets, animations and effects support the experience? | What visual identity, reusable components, assets, motion and visual hierarchy communicate behavior? |
| Audio and feedback | What sounds or music convey actions, events, atmosphere or changes in state? | What audio, visual or haptic confirmations, alerts and feedback are appropriate, including a silent option where useful? |
| Meaning and context | What is the setting, motivation, cast, narrative or dialogue if applicable? | Who uses the tool, why, in what context, and what vocabulary or content makes it understandable? |
| Progression and structure | How are environments, objectives, challenges and new elements introduced? What maps, flows, or scenarios show their connections? | How do workflows, screens, data, features and onboarding fit together? What dependencies and progressively introduced capabilities need to be described? |

Add cross-cutting acceptance criteria: what must work, how failures are handled, what must be saved or restored, constraints, performance and compatibility where relevant. For each significant decision, identify a representative example and the observation or test that would establish success.

**AI-assisted development hypothesis:** A sufficiently concrete design answers many of the questions needed to create an initial game or software prototype. AI can help elicit missing decisions, turn examples into requirements, generate diagrams and original assets or code where appropriate, and implement and test iterations. A completed outline is a useful implementation brief, not proof of a finished game or functioning application. Preserve human creative direction, verify behavior in actual use and keep the living design synchronized with implementation. Use brief one-page diagrams for individual mechanics and relationships instead of forcing every detail into one oversized document.

## Spatial context and explorable history

Investigate history as an explorable dimension: undo, snapshots, branching, side-by-side revisions, comparison and recombination. Git is one possible history source, not necessarily the architecture. Further leads include Emacs Dired/dired-subtree and Miller columns for contextual navigation.

## Emerging design questions (user/project interpretations)

- Can users learn an environment by pursuing intentions rather than reading manuals?
- Can documentation itself be a working, editable example?
- Can interaction be consistent while expression remains diverse? Semantic monotony, common interaction grammar and orthogonality are proposals to explore, not claims about Raskin's terminology.
- Can people move between text, structured properties, visual representations and direct manipulation without losing context?
- Can AI discover capabilities and relevant considerations while preserving consent, inspectability and user control?
- Can software be functional and aesthetically coherent without hiding its purpose behind novelty or complexity?

## Research method

For each reference, progressively record the original source, date, problem, central ideas, concrete demonstrations or working examples, strengths, limitations, criticisms, relationships and open questions. Prefer demonstrations that show actual workflows before abstract explanations. Distinguish observed behavior, author claims, AI interpretation and project proposals. Do not infer usability from a polished website or a manifesto. Preserve disagreements and unsuccessful experiments as useful evidence.

## Scope

This is an independent research repository, not a software implementation project or a required instruction module. The research can inform [DVA](https://github.com/KRMRGold/DVA), [SMH-Tree](https://github.com/KRMRGold/SMH-Tree), [F-2](https://github.com/KRMRGold/F-2-File-Finder), [UniAppInspector](https://github.com/KRMRGold/UniAppInspector), and [MetaModules](https://github.com/KRMRGold/MetaModules), without being owned by any of them.

Contributions to the research should update the README rather than create versioned copies; Git history retains earlier revisions.

## License and authorship

This collection is curated through human-directed, AI-assisted research. The [CC BY 4.0 license](LICENSE) applies only to original contributions to the extent they are copyrightable and the relevant rights are held by the project author. Referenced third-party works retain their respective rights and licenses.
