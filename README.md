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

Checks calibration certificates before they are approved, against customer requirements, the laboratory's accredited scope and the manufacturer's tolerances. Technicians fix errors while the job is still fresh, and reviewers decide with the evidence in front of them. [Presentation](https://alansalazar.com/projects/validation-orchestrator/1)<br>
`Python` `Node.js` `Next.js` `TypeScript` `PostgreSQL` `MCP` `Google Cloud Run`

---

### Quoting tool

Turns customer messages, PDFs, photos and spreadsheets into priced quotes in the ERP. It finds the right calibration service for each instrument, and the sales team works from a web app or a chat assistant. [Presentation](https://alansalazar.com/projects/quote-agent/1)<br>
`Python` `FastAPI` `Next.js` `TypeScript` `PostgreSQL` `MCP` `Google Cloud Run`

## Selected projects

### LLM Inference Twin

<p align="center">
  <a href="https://alanslzrr.github.io/llm-inference-twin/"><picture><source media="(prefers-color-scheme: light)" srcset="assets/llm-inference-twin-queue-light.gif"><img width="600" src="assets/llm-inference-twin-queue-dark.gif" alt="Live simulator with two servers and the same requests. The queue piles up when the server answers one at a time and stays short when it answers four, so the twin recommends the change."></picture></a>
</p>

**See how a configuration change will affect an LLM service before restarting it.**

A digital twin reproduces the vLLM scheduler step by step, compares both configurations on the same traffic and recommends the faster one. With real Azure traces, its predictions of P95 time to first token stayed within 10.2% of the measured value. The simulator also runs live in the browser.

`Python` `vLLM` `MLX` `FastAPI` `Next.js` `TypeScript` `Prometheus` `SQLite` `three.js`

[Live demo](https://alanslzrr.github.io/llm-inference-twin/) · [Presentation](https://alansalazar.com/projects/llm-inference-twin/1) · [Code](https://github.com/alanslzrr/llm-inference-twin)

---

### mobai

<p align="center">
  <a href="https://alansalazar.com/projects/mobai/1"><img width="600" src="assets/mobai-journey.webp" alt="Map of Madrid's bike stations with the availability of one of them, followed by a conversation about catching a train at Chamartín: the agent calls four tools and answers with 22 minutes to spare. The interface is in Spanish."></a>
</p>

**Plan a journey around Madrid in one conversation, with official transport data behind every answer.**

The agent combines routes, departures, alerts, weather, bikes and parking through 16 MCP tools over official sources. A PostGIS model of the city keeps 24 hours of history, OpenTripPlanner calculates the routes, and a dashboard shows the same data on a map.

`TypeScript` `Next.js` `eve` `MCP` `PostgreSQL` `PostGIS` `OpenTripPlanner` `Docker`

[Presentation](https://alansalazar.com/projects/mobai/1) · [Code](https://github.com/alanslzrr/digital-twin-conversational-mobility)

---

### Hedonix

<p align="center">
  <a href="https://alanslzrr.github.io/hedonix/"><picture><source media="(prefers-color-scheme: light)" srcset="assets/hedonix-price-light.gif"><img width="600" src="assets/hedonix-price-dark.gif" alt="Live price model with a home drawn in three dimensions. Its size, quality, age and garage change with the sliders, and each part shows how much it raises or lowers the price."></picture></a>
</p>

**Describe a home in your own words and get its price, with what each part adds or takes away.**

A language model fills in the form, the user reviews it and XGBoost sets the price. SHAP explains every estimate, and missing details are completed from similar homes. With 23 details, the median error is 6.1% on 292 sales the model had never seen.

`Python` `XGBoost` `SHAP` `scikit-learn` `FastAPI` `Next.js` `TypeScript` `PostgreSQL` `Ollama` `three.js`

[Live demo](https://alanslzrr.github.io/hedonix/) · [Presentation](https://alansalazar.com/projects/hedonix/1) · [Code](https://github.com/alanslzrr/hedonix)

---

### iRobot Create 3 Navigation

<p align="center">
  <a href="https://alansalazar.com/projects/robot-create-3/1"><picture><source media="(prefers-color-scheme: light)" srcset="assets/create3-avoidance-light.webp"><img width="600" src="assets/create3-avoidance-dark.webp" alt="Simulation of the controller in three dimensions. The robot detects a cylinder next to its path, curves around it and reaches the goal, while a chart shows the detections and the repulsion."></picture></a>
</p>

**Name a destination and the robot drives there, steering around obstacles.**

**The goal attracts, obstacles repel.** The potential-field algorithm uses only the robot's own sensors: seven infrared readings become a force that pushes it away from each obstacle, and wheel odometry keeps it heading for the goal. Dijkstra plans the route over a map of the building, and voice commands reach the robot through MCP tools. On an 11.7 m circuit, seven of nine logged runs passed every waypoint and ended within 10.4 cm of the final goal.

`Python` `iRobot Create 3 SDK` `Bluetooth LE` `MCP` `FastAPI` `WebSockets` `NumPy` `pandas`

[Presentation](https://alansalazar.com/projects/robot-create-3/1) · [Paper](https://github.com/alanslzrr/create3-potential-field-navigation/blob/main/docs/paper_en.pdf) · [Code](https://github.com/alanslzrr/create3-potential-field-navigation)

---

### FinQA RAG Chatbot

<p align="center">
  <a href="https://github.com/alanslzrr/finqa-rag-chatbot"><img width="600" src="assets/finqa-answer.png" alt="The assistant answers a question about a 2010 annual report with the calculation, 11.44%, and opens the cited page next to the conversation."></a>
</p>

**Ask for a figure from an annual report and get the calculation with the page it comes from.**

Hybrid search combines BM25 and embeddings over 2,789 pages, and the model always reads complete pages, so tables stay whole. A calculator tool does the arithmetic. For a given company, the right page is in the top three for 90.6% of 1,147 test questions, and everything runs on a local model.

`Python` `PyTorch` `sentence-transformers` `BM25` `Ollama` `Chainlit` `Pydantic`

[Results](https://github.com/alanslzrr/finqa-rag-chatbot#results) · [Code](https://github.com/alanslzrr/finqa-rag-chatbot)

---

### Niryo Poker Vision

<p align="center">
  <a href="https://alansalazar.com/projects/niryo-poker-vision/1"><img width="600" src="assets/niryo-poker-dice.webp" alt="Camera view with five poker dice detected and their faces read, followed by the robot arm picking them up one by one and grouping them."></a>
</p>

**A robot arm that reads poker dice, names the hand and sorts them.**

OpenCV finds the workspace and the dice, and a compact neural network reads each face in about 0.3 ms. The arm looks at the workspace again before every pick, so each grip uses a fresh position. The project is published as a tutorial on [Niryo Academy](https://academy.niryo.com/mod/data/view.php?d=7&rid=72), the learning platform of the robot's maker.

`Python` `OpenCV` `PyTorch` `ONNX Runtime` `PyNiryo` `NumPy`

[Presentation](https://alansalazar.com/projects/niryo-poker-vision/1) · [Niryo Academy](https://academy.niryo.com/mod/data/view.php?d=7&rid=72) · [Code](https://github.com/alanslzrr/niryo-poker-vision)

---

## More work

- [Financial Intelligence Lab](https://github.com/alanslzrr/financial-intelligence-lab): monthly portfolio plans from news, forecasts and momentum, with a constraint solver that keeps every portfolio within its limits. [Presentation](https://alansalazar.com/projects/financial-intelligence-lab/1) `PyTorch` `FinBERT` `OR-Tools` `FastAPI` `Next.js`
- [Local Agent Harness](https://github.com/alanslzrr/intelligent-systems-coursework/tree/main/interactive-systems/local-agent-harness): an agent loop written from scratch that lets a 2B model manage your notes on a laptop CPU. `Python` `llama.cpp` `Docker`
