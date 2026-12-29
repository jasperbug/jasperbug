# Jasper Tsai

**Founder & AI Engineer · Taipei, Taiwan**

I build computer vision and multimodal LLM systems for plastic identification in chemical recycling at **Asper**, where I lead a small international engineering team. I'm also the technical co-founder of **[SoloBeauté](https://www.solobeaute.com)**, a beauty marketplace shipped on iOS, Android, and the web. Earlier, I worked at **GeoVision** on production license plate recognition, facial recognition, and object detection.

## Focus

- **Applied LLM & agent systems:** Structured outputs (OpenAI Responses API, Gemini), Model Context Protocol (MCP) tool servers, and reproducible offline evaluation harnesses.
- **Computer vision & edge AI:** On-device inference on NVIDIA Jetson Orin (ONNX Runtime, TensorRT, Triton) paired with multimodal LLMs.
- **End-to-end engineering:** Taking systems from factory-floor cameras and evaluation pipelines to consumer web and mobile products.

## Featured projects

| Project | Focus | Highlights |
| --- | --- | --- |
| [**solobeaute-mcp-evals**](https://github.com/jasperbug/solobeaute-mcp-evals) | LLM tool-calling & evaluation | OpenAI Responses API assistant that answers only from SoloBeauté's public MCP server (8 allowlisted read-only tools), with a 110-item bilingual eval graded by Structured Outputs and a rate-limited Next.js demo. On the committed live run: 94.5% tool selection accuracy, 84.0% correct refusals on trap items. |
| [**vision-llm-evals**](https://github.com/jasperbug/vision-llm-evals) | Multimodal LLM & CV evaluation | Compares OpenAI (Responses API + Structured Outputs), Gemini, HTTP, and local ONNX models with leakage-safe splits, Wilson & cluster bootstrap intervals, budget caps, and cost/latency reports. Runs offline with a mock provider. |
| [**solobeaute-mcp**](https://github.com/jasperbug/solobeaute-mcp) | MCP server & agent evals | Sanitized open-source version of SoloBeauté's read-only MCP server (8 tools, stdio + Streamable HTTP, Zod validation, rate limiting) with synthetic data, an OpenAI Agents SDK example, and tool-calling evals. |
| [**solobeaute_web**](https://github.com/jasperbug/solobeaute_web) | Production web frontend | Multilingual Next.js 14 frontend for [solobeaute.com](https://www.solobeaute.com) with search, professional profiles, mobile app handoff, and MCP integration. |
| [**YouTubeTranscriber**](https://github.com/jasperbug/YouTubeTranscriber) | Speech & LLM utility | Downloads YouTube audio with `yt-dlp`, transcribes locally with OpenAI Whisper, and uses GPT-4o to produce cleaned transcripts and topic timelines. |

## Patents

Co-inventor of two Taiwan invention patents:

- **I933135** — Plastic identification and sorting
- **I906713** — Liquid-phase pyrolysis of composites

## Tech stack

- **Languages:** Python, TypeScript, JavaScript, Swift, SQL
- **LLMs & Agents:** OpenAI API (Responses API, Structured Outputs, Agents SDK), Gemini API, MCP, offline evaluation
- **CV & Edge AI:** PyTorch, ONNX / ONNX Runtime, TensorRT, Triton, NVIDIA Jetson Orin, Core ML
- **Web & Infrastructure:** Next.js, React, SwiftUI, Flask, PostgreSQL, Docker, GCP Cloud Run, Vercel

## Contact

[LinkedIn](https://www.linkedin.com/in/jasper850903) · [j@aspertw.com](mailto:j@aspertw.com)
