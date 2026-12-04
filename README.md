# BloomAgent

**BloomAgent: LLM-Driven Multi-Agent Computerized Adaptive Testing Grounded in Bloom’s Taxonomy**

![Code release](https://img.shields.io/badge/Code-Coming%20Soon-blue)

## Overview

BloomAgent is an LLM-driven multi-agent framework for computerized adaptive testing (CAT) grounded in Bloom's taxonomy. It aims to maintain competitive response prediction while collecting structured, interpretable diagnostic evidence within a limited testing budget.

## Framework

<p align="center">
  <img src="assets/fig_framework.png" width="95%" alt="Overview of BloomAgent">
</p>

<p align="center">
  <em>Overview of the BloomAgent framework.</em>
</p>

BloomAgent consists of three closely connected components:

- **Cognitive Grid:** Represents learner states in the Knowledge × Bloom space by integrating concept-specific knowledge mastery and Bloom-level proficiency.
- **Diagnosis Agent:** Combines MIRT with soft DINA to update learner states and generates item-level and stage-level reflections.
- **Selection Agent:** Uses a hierarchical Plan–Execute strategy to coordinate information gain, Bloom-level diversity, knowledge coverage, and item exposure control.

Together, these components produce a Cognitive Grid and an auditable Evidence Trace to support subsequent diagnostic interpretation.

## Code Availability

The complete implementation is currently being organized and prepared for public release. The source code, documentation, and instructions for reproducing the experiments will be made available in this repository soon.

Thank you for your interest in BloomAgent. Stay tuned for updates!
