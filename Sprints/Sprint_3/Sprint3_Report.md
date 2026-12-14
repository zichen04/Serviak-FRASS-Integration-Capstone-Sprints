# Sprint 3 Report (November 8–December 5, 2026)

**Team:** WSU CptS Capstone Team 14 — Ziang Chen, Meshach Erisca, Tomas Stoker
**Client:** D&D Larix, LLC / Dr. Bill Schlosser

## YouTube Link of Sprint 3 Video

No separate video was required for Sprint 3.

## What's New (User Facing)

We did not finish a new FRASS screen or a complete user workflow this sprint. We worked on the pipeline behind it: preparing Flex Cruiser data for FVS, starting FVS runs from C#, and preparing FVS tree output for Flex Taper. The pieces still need to be connected and tested together before a FRASS user can submit a cruise and view the result.

## Work Summary (Developer Facing)

Tomas added a C# mapper on `main` that reads stand, plot, and tree records from a Flex Cruiser SQLite database and builds FVS `FVS_StandInit` and `FVS_TreeInit` tables. It maps species names, plot size, inventory year, and tree measurements into FVS fields.

Meshach added C# orchestration on `FRASS-OL` to request key files and launch FVS. The implementation still calls R/rFVS underneath for key file generation and execution. It supports a Year Zero key file with zero growth cycles and a configurable cycle count for other runs. We got the FVS run working on the server, which met the main run milestone. The annual and five-year schedule is outlined in comments but is not automated yet.

Ziang worked on the FVS output handoff on `fvs-output-handoff`. The pushed changes add a two-file entry point and clearer checks for FVS case, stand, messages, and missing tree output. This prepares tree values for Flex Taper; it does not yet call Flex Taper or connect to a live FRASS data source.

## Unfinished Work

- **End-to-end workflow:** The mapper, runner, and output handoff are on different branches. We still need to test them together using one real stand and return usable results to FRASS.
- **Run schedule:** The Year Zero path is present, but the planned annual runs for 15 years and five-year runs through year 250 are not implemented as an automated schedule.
- **Variants:** We started variant-related code, including a habitat-type builder and an `IE`/`PN` species dictionary. We still need to select and validate the right variant and its required inputs for each stand. This is tracked in [#16](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/issues/16).
- **Input and output validation:** The field mappings, FVS tree-list output, and tree-ID matching need checks against real Cruiser and FVS databases. Ziang's pushed handoff changes also need review and integration testing.
- **Pure C# execution:** [#15](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/issues/15) is a separate follow-up. Sprint 3 moved orchestration into C#; R/rFVS is still used underneath.

## Completed Issues/User Stories

- [#13 — Run FVS through R in Serviak](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/issues/13) — We achieved the server-side FVS run milestone. The issue was still open and marked *In review* when this report was written; the automated multi-year schedule is listed separately above.

## Incomplete Issues/User Stories

- [#12 — Filter Flex Cruiser data for FVS input](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/issues/12) — Tomas's mapper is committed, but the real-data mapping and integration checks remain.
- [#14 — FVS Year Zero Output Handoff](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/issues/14) — The two-file entry point and stronger checks are pushed on `fvs-output-handoff`. We still need a real FVS output database and FRASS/Flex Taper integration.
- [#16 — Support FVS variant selection and variant-specific inputs](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/issues/16) — Follow-up work created after the sprint for variant choice, required inputs, and validation.
- [#15 — Run FVS through pure C# instead of R](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/issues/15) — This was opened after Sprint 3 and is distinct from the completed C# orchestration work.

## Code Files for Review

- [FrassToFvsMapper.cs](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/blob/c74e862/frass/FRASS.FVS/Services/FrassToFvsMapper.cs) and [VariantDictionary.cs](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/blob/c74e862/frass/FRASS.FVS/Services/VariantDictionary.cs) — Tomas's input mapping on `main`.
- [FVSKeyFile.cs](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/blob/d2d619f/frass/FRASS.FVS/RFVS/FVSKeyFile.cs) and [FVSRunner.cs](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/blob/d2d619f/frass/FRASS.FVS/RFVS/FVSRunner.cs) — Meshach's C# orchestration on `FRASS-OL`.
- [FVSKeyFileBuilder.r](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/blob/d2d619f/frass/FRASS.FVS/RFVS/FVSKeyFileBuilder.r) and [RunFVS.r](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/blob/d2d619f/frass/FRASS.FVS/RFVS/RunFVS.r) — the R/rFVS code still used by the run path.

Ziang's [FvsFlexTaperHandoff.cs](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/blob/6a3d48f/frass/FRASS.FVS/Services/FvsFlexTaperHandoff.cs) and [FvsTreeListReader.cs](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/blob/6a3d48f/frass/FRASS.FVS/Services/FvsTreeListReader.cs) are available on `fvs-output-handoff` for review (commit [`6a3d48f`](https://github.com/zichen04/Serviak-FRASS-Integration-Capstone/commit/6a3d48f)).

## Retrospective Summary

**What went well:** We achieved most of what we set out to do, especially getting the FVS run working on the server and making progress on the input and output parts of the pipeline.

**What did not go well:** Coordination was difficult. Everyone got busy, several people were sick, and we cancelled some meetings. We focused on implementation and did not keep documentation and board updates moving alongside the code.

**What we will change for Sprint 4:** We will check in more regularly, surface blockers earlier, and update the documentation and issues as work happens. We also need to test the stages together with real data, finish variant support and the run schedule, and review the output handoff.
