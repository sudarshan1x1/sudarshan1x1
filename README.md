# Hi, I'm Sudarshan

AI/ML engineer in Bengaluru, India, with 3 years building LLM applications: RAG systems, evaluation harnesses and AI interview platforms for recruitment. I'm now working one layer down, on how models are served and why they slow down under load.

## Featured work

### [efficient-inference](https://github.com/sudarshan1x1/efficient-inference): LLM serving under concurrent load
An async load-testing and profiling framework for vLLM, with 10 experiments on one T4 GPU at 1 to 100 concurrent users. Headline results were repeated across 3 runs, and all code, configs and raw data are public.
- Continuous batching on an optimized engine gave **22.6x** the throughput of a naive Hugging Face server at 100 users.
- A KV cache too small for the load cost only 12% throughput but made steady-state first-token latency about **6x** worse (6.2 ± 0.7 over 3 runs).
- A simple bandwidth model (4.6 ms + 4.1 ms per GB of weights per token) predicted the speed of the 4-bit quantized model.
- On the T4, Triton-generated attention ran **24-59x** slower than PyTorch's kernel because its default tiles exceed the GPU's 64 KB of shared memory per block.
- [Read the report (PDF)](https://github.com/sudarshan1x1/efficient-inference/blob/main/docs/efficient-inference-report.pdf)

### AI screening interview platform
Adaptive technical interviews with RAG-based retrieval, rubric-based scoring and fairness monitoring.
- Automated grading harness that scores answers against structured rubrics across multiple competencies (1-4 scale).
- Python, FastAPI, PostgreSQL + pgvector, React, WebSockets, Claude API, Sentence-Transformers.

## Publication
- [Social Distancing Monitoring for Real-Time Deep Learning Framework](https://doi.org/10.1007/978-981-99-7633-1_5). In *Advances in Communication and Applications*, Lecture Notes in Electrical Engineering, vol. 1105, Springer, 2024. Co-author; computer vision.

## Stack
- **ML and LLMs:** PyTorch, Hugging Face Transformers, vLLM, Sentence-Transformers, QLoRA fine-tuning, RAG, hybrid vector search, cross-encoder re-ranking, RAGAS evaluation
- **Backend and data:** Python, FastAPI, PostgreSQL + pgvector, WebSockets, Docker, Azure
- **Frontend:** React

## Reach me
- LinkedIn: [linkedin.com/in/sudarshan1x1](https://www.linkedin.com/in/sudarshan1x1/)
- Email: [sdrxhan@gmail.com](mailto:sdrxhan@gmail.com)
