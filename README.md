# Smart AI Router: Optimizing Multi-Provider AI Request Scheduling

An optimization-based approach to intelligent AI request allocation using **3D Dynamic Programming and Greedy Algorithms**.

## 📌 Overview

As AI applications increasingly rely on multiple Large Language Model (LLM) providers, efficiently distributing incoming requests becomes an important optimization challenge.

Different providers have different token budgets, resource constraints, and processing capabilities. Assigning requests without considering these limitations can result in inefficient resource utilization, missed deadlines, and reduced overall utility.

**Smart AI Router** explores an optimization-based scheduling framework that intelligently allocates AI requests across multiple LLM providers while maximizing total utility under individual provider capacity constraints.

The research formulates request allocation as a **Multiple-Knapsack Optimization Problem** and investigates the effectiveness of Dynamic Programming compared with Greedy scheduling strategies.

## 🎯 Research Objectives

- Develop an optimization-based framework for allocating AI requests across multiple LLM providers.
- Maximize total scheduling utility while respecting provider-specific token budgets.
- Implement a three-dimensional Dynamic Programming approach to find optimal allocations.
- Compare Dynamic Programming with different Greedy scheduling strategies.
- Evaluate algorithm performance through execution time, resource utilization, and solution quality.
- Investigate the trade-off between optimal allocation and computational efficiency.

## 🧠 Proposed Methodology

The framework considers incoming AI requests and distributes them among three LLM providers:

| Provider | Model |
|---|---|
| Google Gemini | `gemini-2.5-flash` |
| Groq | `llama-3.3-70b-versatile` |
| Cohere | `command-a-plus-05-2026` |

Each request contains relevant scheduling attributes, including:

- Token consumption
- Priority level
- Deadline
- Expected utility

The router evaluates available resources and selects an allocation that maximizes total utility without exceeding provider capacity constraints.

## ⚙️ Optimization Algorithms

### 1. Three-Dimensional Dynamic Programming

The primary optimization approach uses a three-dimensional Multiple-Knapsack Dynamic Programming formulation.

It considers:

- Incoming requests
- Available capacity of Gemini
- Available capacity of Groq
- Available capacity of Cohere

The algorithm evaluates possible allocation decisions and identifies the combination that maximizes total utility.

Each request can be:
- Assigned to Gemini.
- Assigned to Groq.
- Assigned to Cohere.
- Rejected if allocating it is not beneficial or feasible.

The implementation also considers memory and computational limits to prevent excessively large DP instances.

### 2. Greedy Algorithms

Greedy algorithms are implemented as comparison baselines.

The following scheduling strategies are evaluated:

| Strategy | Selection Criteria |
|---|---|
| Utility Density | Utility relative to resource consumption |
| Raw Utility | Highest individual utility |
| Priority First | Highest request priority |
| Earliest Deadline | Requests with the nearest deadlines |

Unlike Dynamic Programming, Greedy algorithms make locally preferred decisions rather than evaluating the complete allocation space.

## 📊 Experimental Evaluation

The research evaluates both approaches across multiple scheduling scenarios.

The experimental evaluation considers:

- Total utility achieved
- Number of successfully allocated requests
- Provider-wise resource allocation
- Execution time
- Optimality gap between Greedy and DP
- Computational scalability

### Reported Experimental Findings

Based on the evaluated experimental scenarios:

| Metric | Observed Result |
|---|---|
| Experimental batches | 40 |
| Requests per batch | 14 |
| DP execution time | 0.62–1.51 ms |
| Mean Greedy optimality gap | 2.27%–17.98% |
| Maximum observed gap | 43.02% |
| Greedy performance | Lower than or equal to DP in evaluated cases |

These findings demonstrate why optimization-based scheduling can be valuable when maximizing resource allocation utility is more important than making locally optimal decisions.

*Note: Experimental results are specific to the tested configurations and should not be interpreted as universal performance guarantees.*

## 🛠️ Technology Stack

- **Python** – Core algorithm implementation
- **NumPy** – Numerical computation and DP optimization
- **Plotly** – Experimental visualization and performance analysis
- **Google Colab** – Development and experimentation
- **Gemini API** – AI model integration
- **Groq API** – AI model integration
- **Cohere API** – AI model integration

## 🔐 Security and Reliability

The framework incorporates additional safeguards for responsible API usage:

- API key protection through secret handling.
- Sensitive information redaction.
- Provider capacity management.
- Circuit breaker mechanisms.
- Retry handling for API failures.
- Token budget reservation.
- Controlled live execution.

Live API execution is disabled by default to prevent unintended API requests.

## 📄 Research Paper

The complete research paper and accompanying academic report are available below:

- [Smart AI Router: IEEE Research Paper (PDF)](Smart_AI_Router_IEEE_Research_Paper_v3.pdf)
- [Design and Analysis of Algorithms (DAA) Report (PDF)](Ishraq%27s%20DAA%20Report.pdf)

## 🔬 Research Contribution

This research investigates the application of classical optimization techniques to modern AI infrastructure.

Its central contribution is the comparison of an exact Dynamic Programming allocation strategy against multiple Greedy heuristics in a multi-provider AI request scheduling environment.

The study highlights the importance of considering global resource constraints rather than relying exclusively on locally attractive scheduling decisions.

## 🚀 Future Work

Potential directions for extending this research include:

- Integrating additional LLM providers.
- Incorporating real-time latency and API pricing.
- Developing adaptive scheduling strategies.
- Evaluating performance under larger request workloads.
- Exploring hybrid optimization approaches.
- Extending the framework to distributed AI inference systems.

## 👨‍💻 Author

**Ishraq Sajid**

BS Artificial Intelligence  
Bahria University, Karachi Campus

GitHub: [@Ishraq225](https://github.com/Ishraq225)

## 📜 License

This repository is intended for academic and research purposes. Please contact the author before reproducing or redistributing the research material.
