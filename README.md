# Alan Salazar

**AI Engineer at Phoenix Calibration.** I build GenAI systems that check calibration certificates and prepare quotes. Language models read and interpret the documents, fixed rules control the final result, and a person steps in when something is unclear.

I am also in the final year of Intelligent Systems Engineering at UIE in A Coruña, Spain.

[alansalazar.com](https://alansalazar.com) · [LinkedIn](https://linkedin.com/in/alanslzr) · [Email](mailto:alansalazarfg2@gmail.com)

## Systems I built at work

The code is private. The [case studies](https://alansalazar.com/en#work) show the architecture of both systems.

- **Validation Orchestrator** checks a calibration certificate against the customer's requirements, the laboratory's accreditation and the instrument's tolerances. Three engines combine language models with rule-based checks, and fixed rules join their results. Checks that took a specialist a working session now finish in about three minutes, and a reviewer supervises them.
- **Quote Agent** turns a customer request into quote lines for the ERP. To find each item in the catalogue, it first tries exact matches, the equipment model and the customer's history, and uses embeddings and a language model only as the last step. When the match is unclear, it asks an operator.

## Selected projects

### mobai

<a href="https://alansalazar.com/projects/mobai/1"><picture><source media="(min-width: 768px) and (max-width: 1119px)" srcset="assets/mobai.gif" width="210"><img align="right" width="420" src="assets/mobai.gif" alt="mobai answers how to reach Chamartín station in time after four tool calls. It also shows Madrid's bike stations on a map. The interface is in Spanish."></picture></a>

**Ask how to get around Madrid and get one answer, with the source and time of its data.**

The agent reaches transport data only through 16 MCP tools, and OpenTripPlanner calculates the routes instead of the model.

I test it with 57 cases. A local 9B model reaches 96% mean tool precision, but only 12 and 14 cases pass every check in two runs. The hosted models it normally uses are not tested yet.

[Case study](https://alansalazar.com/projects/mobai/1) · [Evaluation](https://github.com/alanslzrr/digital-twin-conversational-mobility#agent-evaluation) · [Code](https://github.com/alanslzrr/digital-twin-conversational-mobility)

<br clear="both">

### LLM Inference Twin

<a href="https://alanslzrr.github.io/llm-inference-twin/"><picture><source media="(min-width: 768px) and (max-width: 1119px) and (prefers-color-scheme: light)" srcset="assets/llm-inference-twin-light.gif" width="210"><source media="(min-width: 768px) and (max-width: 1119px)" srcset="assets/llm-inference-twin-dark.gif" width="210"><source media="(prefers-color-scheme: light)" srcset="assets/llm-inference-twin-light.gif"><img align="right" width="420" src="assets/llm-inference-twin-dark.gif" alt="Two simulated queues with the same requests, drawn in three dimensions. They pile up when the server answers one at a time and stay shorter when it answers four."></picture></a>

**See what a configuration change would do to an LLM service before you restart it.**

It simulates the vLLM scheduler to predict response time, and gives no answer for loads outside its calibrated range.

In the final test, on one laptop and one model, the largest error in P95 time to first token was 10.2% when the load was known. Forecasting from live traffic does not work well enough yet.

[Live demo](https://alanslzrr.github.io/llm-inference-twin/) · [Case study](https://alansalazar.com/projects/llm-inference-twin/1) · [Code](https://github.com/alanslzrr/llm-inference-twin)

<br clear="both">

### FinQA RAG Chatbot

<a href="https://github.com/alanslzrr/finqa-rag-chatbot"><picture><source media="(min-width: 768px) and (max-width: 1119px)" srcset="assets/finqa-rag-chatbot.png" width="210"><img align="right" width="420" src="assets/finqa-rag-chatbot.png" alt="Answer about a 2010 annual report: the assistant searches the filing, uses a calculator and shows how it reaches 11.44%."></picture></a>

**Ask for a figure from an annual report and get the calculation and the pages behind it.**

Search combines BM25 and embeddings over small pieces of text, but the model always reads whole pages, so no table is cut.

The right page is among the first three for 67.1% of 1,147 test questions, against 11.8% in my first version.

[Evaluation](https://github.com/alanslzrr/finqa-rag-chatbot#results) · [Code](https://github.com/alanslzrr/finqa-rag-chatbot)

<br clear="both">

### Hedonix

<a href="https://alanslzrr.github.io/hedonix/"><picture><source media="(min-width: 768px) and (max-width: 1119px) and (prefers-color-scheme: light)" srcset="assets/hedonix-light.gif" width="210"><source media="(min-width: 768px) and (max-width: 1119px)" srcset="assets/hedonix-dark.gif" width="210"><source media="(prefers-color-scheme: light)" srcset="assets/hedonix-light.gif"><img align="right" width="420" src="assets/hedonix-dark.gif" alt="Estimated price of a home, drawn in three dimensions, changing with its size, quality and age. Each part shows how much it raises or lowers the price."></picture></a>

**Describe a home in your own words and see its estimated price, with the reasons behind it.**

A language model fills in a form that the user reviews, but it never sets the price. XGBoost does that, and SHAP explains it.

On 292 sales in Ames, Iowa, kept out of training, the mean absolute error is $12,686 with every field known and $19,806 with only six.

[Live demo of the price model](https://alanslzrr.github.io/hedonix/) · [Case study](https://alansalazar.com/projects/hedonix/1) · [Code](https://github.com/alanslzrr/hedonix)

<br clear="both">

## More work

- [Local Agent Harness](https://github.com/alanslzrr/intelligent-systems-coursework/tree/main/interactive-systems/local-agent-harness): an agent loop written without a framework, running a 2B model on the CPU.
- [Financial Intelligence Lab](https://github.com/alanslzrr/financial-intelligence-lab): monthly portfolio plans in which the language model can only choose among decisions that the rules allow.
- [Niryo Poker Vision](https://github.com/alanslzrr/niryo-poker-vision): a robot arm that reads poker dice, names the hand and sorts them.

**Main tools:** Python, TypeScript, FastAPI, Next.js, PostgreSQL, MCP, Ollama, vLLM, PyTorch, Docker and Google Cloud Run.
