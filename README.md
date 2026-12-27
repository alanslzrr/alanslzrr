<h1 align="center">Alan Salazar</h1>

<p align="center">
  AI Engineer and final-year student of Intelligent Systems Engineering in A Coruña, Spain.<br>
  I build AI products end to end: data, models, evaluation, APIs, interfaces and deployment.
</p>

<p align="center">
  <a href="https://alansalazar.com"><b>Portfolio</b></a> · <a href="https://linkedin.com/in/alanslzr"><b>LinkedIn</b></a>
</p>

## Systems I built at Phoenix Calibration

### Quality audit and management tool

Checks calibration certificates before they are approved, against customer requirements, the laboratory's accredited scope and the manufacturer's tolerances. Technicians fix errors while the job is still fresh, and reviewers decide with the evidence in front of them. [Case study](https://alansalazar.com/projects/validation-orchestrator/1)<br>
`Python` `Node.js` `Next.js` `TypeScript` `PostgreSQL` `MCP` `Google Cloud Run`

### Quoting tool

Turns customer messages, PDFs, photos and spreadsheets into priced quotes in the ERP. It finds the right calibration service for each instrument, and the sales team works from a web app or a chat assistant. [Case study](https://alansalazar.com/projects/quote-agent/1)<br>
`Python` `FastAPI` `Next.js` `TypeScript` `PostgreSQL` `MCP` `Google Cloud Run`

## Selected projects

### mobai

<a href="https://alansalazar.com/projects/mobai/1"><img width="100%" src="assets/mobai.webp" alt="Map of Madrid's bike stations with the availability of one of them, followed by a conversation about catching a train at Chamartín: the agent calls four tools and answers with 22 minutes to spare. The interface is in Spanish."></a>

**Plan a journey around Madrid in one conversation, with official transport data behind every answer.**

The agent combines routes, departures, alerts, weather, bikes and parking through 16 MCP tools over official sources. A PostGIS model of the city keeps 24 hours of history, OpenTripPlanner calculates the routes, and a dashboard shows the same data on a map.

`TypeScript` `Next.js` `eve` `MCP` `PostgreSQL` `PostGIS` `OpenTripPlanner` `Docker`

[Case study](https://alansalazar.com/projects/mobai/1) · [Code](https://github.com/alanslzrr/digital-twin-conversational-mobility)

### LLM Inference Twin

<a href="https://alanslzrr.github.io/llm-inference-twin/"><picture><source media="(prefers-color-scheme: light)" srcset="assets/llm-inference-twin-light.gif"><img width="100%" src="assets/llm-inference-twin-dark.gif" alt="Live simulator with two servers and the same requests. The queue piles up when the server answers one at a time and stays short when it answers four, so the twin recommends the change."></picture></a>

<p>
  <img width="49%" src="assets/llm-inference-twin-flow.png" alt="Application view of a live run: trace, queue, engine and answers. The interface is in Spanish.">
  <img width="49%" src="assets/llm-inference-twin-scenario.png" alt="Scenario simulator of the application, recommending the profile with four sequences. The interface is in Spanish.">
</p>

**See how a configuration change will affect an LLM service before restarting it.**

A digital twin reproduces the vLLM scheduler step by step, compares both configurations on the same traffic and recommends the faster one. With real Azure traces, its predictions of P95 time to first token stayed within 10.2% of the measured value. The simulator also runs live in the browser.

`Python` `vLLM` `MLX` `FastAPI` `Next.js` `TypeScript` `Prometheus` `SQLite` `three.js`

[Live demo](https://alanslzrr.github.io/llm-inference-twin/) · [Case study](https://alansalazar.com/projects/llm-inference-twin/1) · [Code](https://github.com/alanslzrr/llm-inference-twin)

### Hedonix

<a href="https://alanslzrr.github.io/hedonix/"><picture><source media="(prefers-color-scheme: light)" srcset="assets/hedonix-light.gif"><img width="100%" src="assets/hedonix-dark.gif" alt="Live price model with a home drawn in three dimensions. Its size, quality, age and garage change with the sliders, and each part shows how much it raises or lowers the price."></picture></a>

<p>
  <img width="49%" src="assets/hedonix-review.png" alt="A home described in plain language and the fields extracted from it, ready to review.">
  <img width="49%" src="assets/hedonix-estimate.png" alt="Estimated price of $196,850 with the features that moved it most.">
</p>

**Describe a home in your own words and get its price, with what each part adds or takes away.**

A language model fills in the form, the user reviews it and XGBoost sets the price. SHAP explains every estimate, and missing details are completed from similar homes. With 23 details, the median error is 6.1% on 292 sales the model had never seen.

`Python` `XGBoost` `SHAP` `scikit-learn` `FastAPI` `Next.js` `TypeScript` `PostgreSQL` `Ollama` `three.js`

[Live demo](https://alanslzrr.github.io/hedonix/) · [Case study](https://alansalazar.com/projects/hedonix/1) · [Code](https://github.com/alanslzrr/hedonix)

### FinQA RAG Chatbot

<a href="https://github.com/alanslzrr/finqa-rag-chatbot"><img width="100%" src="assets/finqa-rag-chatbot.png" alt="The assistant answers a question about a 2010 annual report with the calculation, 11.44%, and opens the cited page next to the conversation."></a>

**Ask for a figure from an annual report and get the calculation with the page it comes from.**

Hybrid search combines BM25 and embeddings over 2,789 pages, and the model always reads complete pages, so tables stay whole. A calculator tool does the arithmetic. For a given company, the right page is in the top three for 90.6% of 1,147 test questions, and everything runs on a local model.

`Python` `PyTorch` `sentence-transformers` `BM25` `Ollama` `Chainlit` `Pydantic`

[Results](https://github.com/alanslzrr/finqa-rag-chatbot#results) · [Code](https://github.com/alanslzrr/finqa-rag-chatbot)

### Digital twins in the browser

<a href="https://alanslzrr.github.io/intelligent-systems-coursework/turbofan/"><picture><source media="(prefers-color-scheme: light)" srcset="assets/turbofan-light.gif"><img width="100%" src="assets/turbofan-dark.gif" alt="Cutaway of an aircraft engine that wears out flight by flight. The parts that explain the anomaly turn orange, the score crosses the threshold and the status changes to service due."></picture></a>

<p>
  <a href="https://alanslzrr.github.io/intelligent-systems-coursework/air-filter/"><picture><source media="(prefers-color-scheme: light)" srcset="assets/air-filter-light.gif"><img width="49%" src="assets/air-filter-dark.gif" alt="Cutaway of a car's air intake while its filter clogs."></picture></a>
  <a href="https://alanslzrr.github.io/intelligent-systems-coursework/elevator/"><picture><source media="(prefers-color-scheme: light)" srcset="assets/elevator-light.gif"><img width="49%" src="assets/elevator-dark.gif" alt="A recorded elevator trip next to the one predicted by the equations."></picture></a>
</p>

**Watch a machine wear out and see the model warn you in time.**

The turbofan detector learns only from healthy flights and caught all 20 test engines of a NASA dataset, a median of 54 flights before failure and without false alarms. A second twin measures how clogged a car's air filter is from signals the engine already publishes. The third finds the equations of motion of an elevator from a phone recording.

`Python` `scikit-learn` `PyTorch` `ONNX` `Node-RED` `Gaussian processes` `PySINDy` `three.js`

[Turbofan](https://alanslzrr.github.io/intelligent-systems-coursework/turbofan/) · [Air filter](https://alanslzrr.github.io/intelligent-systems-coursework/air-filter/) · [Elevator](https://alanslzrr.github.io/intelligent-systems-coursework/elevator/) · [Code](https://github.com/alanslzrr/intelligent-systems-coursework)

### Niryo Poker Vision

<p>
  <a href="https://github.com/alanslzrr/niryo-poker-vision"><img width="49%" src="assets/niryo-poker-vision.webp" alt="A robot arm picks up poker dice one by one and groups them on its workspace."></a>
  <a href="https://github.com/alanslzrr/niryo-poker-vision"><img width="49%" src="assets/niryo-poker-vision-detection.jpg" alt="Camera view with five dice detected, their faces read and the hand named: two pair, jacks and kings."></a>
</p>

**A robot arm that reads poker dice, names the hand and sorts them.**

OpenCV finds the workspace and the dice, and a compact neural network reads each face in about 0.3 ms. The arm looks at the workspace again before every pick, so each grip uses a fresh position.

`Python` `OpenCV` `PyTorch` `ONNX Runtime` `PyNiryo` `NumPy`

[Code](https://github.com/alanslzrr/niryo-poker-vision)

## More work

- [Financial Intelligence Lab](https://github.com/alanslzrr/financial-intelligence-lab): monthly portfolio plans from news, forecasts and momentum, with a constraint solver that keeps every portfolio within its limits. `PyTorch` `FinBERT` `OR-Tools` `FastAPI` `Next.js`
- [Local Agent Harness](https://github.com/alanslzrr/intelligent-systems-coursework/tree/main/interactive-systems/local-agent-harness): an agent loop written from scratch that lets a 2B model manage your notes on a laptop CPU. `Python` `llama.cpp` `Docker`
