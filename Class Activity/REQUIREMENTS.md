# Assignment Gamma requirements

Source: [Assignment Gamma.pdf](Assignment%20Gamma.pdf), AI4015, Fall 2026. Locations use the assignment's printed page numbers unless noted.

| ID | Source location | Requirement | Result and evidence |
| --- | --- | --- | --- |
| S1 | p. 1, header and Instructions | Submission deadline is 13 December 2026. Check submission requirements after each question. | **PASS**. Checked both pages and the closing instructions. The three local deliverables match the question-specific formats. The repository owner handles submission and push. |
| S2 | pp. 1–2, header and CLO labels | Three questions carry 100 total marks. Q1 is mapped to CLO #3. Q2 and Q3 are mapped to CLO #4. | **PASS**. Verified the labels against both assignment pages. The handout gives no per-question points or additional rubric. |
| Q1 | p. 1, Question no 1 | Combine all class activity problems and submit solutions. | **PASS**. [Worked solutions](01-worked-solutions.ipynb) covers 19 distinct exercises from all five activity source PDFs and cross-references duplicate labels. The notebook was rendered to Markdown and checked against the source cases and the executable results. |
| Q2 | p. 1, Question no 2 | Develop code for each activity and submit notebooks. | **PASS**. [Activity code](02-activity-code.ipynb) ran all 20 Python cells with saved outputs and passing assertions. It reproduces the printed TrafficMind.AI JSON and the numerical examples used by the included activities. |
| Q3a | p. 2, Q3 opening paragraphs | Design an agentic Local Market Monitoring System for shops using LangChain or LangGraph. Monitor continuously according to the table. | **PASS**. [Market monitor](03-market-monitor.ipynb) uses a LangGraph state graph and processes all 18 events from an iterable, in arrival order, across two shop threads. |
| Q3b | p. 2, Q3 table, first row | Monitor shop sales and inventory. Use multiple intelligent agents. | **PASS**. Five specialist nodes report structured findings. Event 4 displays the inventory case, and the notebook uses sales as an input to conversion and demand. |
| Q3c | p. 2, Q3 table, second row | Monitor customer behaviour and satisfaction. Include advanced retrieval-augmented generation. | **PASS**. The customer agent evaluates visitor conversion and ratings. Events 10 and 15 exercise customer findings. Word and character retrieval, rank fusion and metadata reranking feed the local selector. Retrieval and citation accuracy are measured. |
| Q3d | p. 2, Q3 table, third row | Monitor security threats and fraud. Include open-source LLMs. | **PASS**. Events 6 and 8 exercise fraud and after-hours access. The notebook executes constrained inference using the Apache-2.0 SmolLM2-135M-Instruct model through a local llama.cpp server. |
| Q3e | p. 2, Q3 table, fourth row | Monitor supply chain disruptions. Include memory and tool usage. | **PASS**. Events 5 and 9 exercise delay alerts. Tests verify four retained snapshots per shop and checkpoint isolation. Demand projection and policy lookup execute as LangChain tools. |
| Q3f | p. 2, Q3 table, fifth row | Monitor price fluctuations. Include inter-agent communication. | **PASS**. Event 7 compares current price with the shop's prior median. The demand node reads the supply node's finding for event 9 through shared LangGraph state. |
| Q3g | p. 2, Q3 table, sixth row | Forecast product demand and support real-time decision making. | **PASS**. Event 11 returns a 35-unit forecast and a cited review. The replay emits a decision per event and records end-to-end processing latency. |
| Q3h | p. 2, Q3 closing instruction | Provide the complete workflow, implement it in the notebook, measure performance and compare results. | **PASS**. The notebook describes the stages from ingestion to checkpoint. It compares incident precision, recall, F1, next-period MAE and latency on the same stream, and reports retrieval and citation results. The local-model fallback is exercised separately. |
| F1 | pp. 1–2, all questions | Submit notebooks for Q2 and Q3. Q1 has no prescribed format. The assignment specifies no filenames, naming conventions, signatures, language versions, additional library restrictions, I/O schema, sample I/O, submission portal or other submission mechanics. | **PASS**. Validated three Jupyter files. The README states the chosen filenames and versions, setup, entry points and benchmark output. |
| U1 | User instructions, steps 1–6 | Preserve provided PDFs, match source exercise labels, solve only practice material within the quiz PDFs, include the checklist and root README, and provide unexecuted manual Git commands. | **PASS**. All six source hashes match the initial inventory. Only pp. 4–7 of the mixed Quiz 2 PDF contributed exercises. Repository setup and publishing are performed manually by the repository owner. The root README links to all three notebooks. |

## Assumptions

- The supplied PDFs define the activity set. Include standalone class activities and explicitly labeled class problems. Exclude the Quiz 2 section in PDF pages 1–3 of the mixed file. Cross-reference duplicate prompts under their source labels. The practice files retain their local numbering where it resets.
- The workspace supplied a folder named Class Activity Files and the assignment PDF at the root. The requested layout puts all six original PDFs together under Class Activity. Their bytes are preserved.
- Q1 uses one combined worked-solutions notebook. Q2 uses one runnable activity notebook, and Q3 uses one market-monitor notebook. Python and Jupyter are implementation choices because the handout leaves the language and tooling open.
- The traffic interchange exercise chooses later percepts where the source invites them, fills in congestion threshold boundaries, and models independent approaches. The Good Morning solution follows the worked example's square-root scaling and also gives the result for the denominator printed in the question.
- LoRA memory uses decimal GB and compares the specified storage terms. Unspecified common allocations stay symbolic. For TrafficMind.AI, the notebook implements the numerical example and validates the proposed scoring procedure with a synthetic fixture. The source supplies training specifications and an illustrative call rather than the described datasets or model checkpoint.
- The BLEU-2 transcription uses a shared final token, accidents, following the source's matching final bigram. For airport retries, counts are reported both conditional on the stage being reached and adjusted for stages skipped after terminal failure.
- The market assignment supplies no city feed, model, benchmark or performance target. The notebook uses a synthetic event replay, separately annotated incidents, a local open-weight model, fixed-threshold and last-observation baselines, and in-memory history per shop. Continuous monitoring means the graph processes each incoming record as it arrives and returns a decision before consuming the next record.

## Source file SHA-256

| PDF | SHA-256 |
| --- | --- |
| AAIClass Activity1.4_Fall_2026 Final Content.pdf | 83c3b3c75f85d887a4cbbde0b0ff0e4ed2579514250e986cbde1b68caa858482 |
| Agentic AI practice Problems Final Content.pdf | e26d294e2e54f70a90f09ae88133354cb7b44860ea5b978a48ce8ec347f376ef |
| Assignment Gamma.pdf | 20fd907b2e18e9b8083c88de6f36ea197633ac8682dca5a4eb0662c639279f58 |
| CamScanner 09-12-2026 20.30.pdf | 08d40844ef9883b9b6d76ad481b69ad25a9384b73affe4bf314dab5177ab9364 |
| Problem on Agents and Attention.pdf | ec5d7aeaba3e80b42ac011a763bebd131fac838bb7508f96278716e5f305a749 |
| Quiz no 2 solution and Other problems.pdf | 70835c7bb14e346897e43ce1b6585e5dcd426278b63c9a9a9eb954c852df8205 |