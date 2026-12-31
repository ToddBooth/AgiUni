# AgiUni Tutor · Bilingual AI for Docker and Kubernetes

I built a tutor for my two-day cloud-native development course. Students can ask in English or Swedish, paste a Dockerfile or Kubernetes manifest, and check the tutor’s explanation against the original lab instructions.

Adding sample answers to the search query put the expected document first on **17 of 17** offline questions, up from 14 of 17.

[**Explore the AgiUni platform map and tutor design in Claude**](https://claude.ai/artifact/2q9B5Rc15DNVrFVRGD1EWf)

To try the tutor, choose **Open the agent chat website** in the platform map. Use sample code without credentials or personal data.

## Cloud services and vendors

**9 cloud services across 2 vendors · Google Cloud (8) and OpenAI (1).** Google Cloud hosts the tutor and manages access. The private agent calls OpenAI directly to generate answers and rank candidate passages.

| Vendor | Count | Services |
|---|---:|---|
| Google Cloud | 8 | Cloud Run, Gemini Enterprise, IAM, Secret Manager, Firestore, Cloud Build, Artifact Registry, Cloud Logging |
| OpenAI | 1 | Responses API |

The website and private agent are two deployments of Cloud Run, counted once. This inventory covers the tutor and excludes the retired course platform and student lab environments.

## Try a Swedish question

> Hur bedöms aktivitet 6?

The student is asking how Activity 6 is assessed. The English rubric ranked second when I searched with the question alone. Adding the sample answer’s terms *pod*, *deployment* and *service* moved the rubric to first place.

## How I made citations checkable

1. The private agent drafts an answer using the course material.
2. BM25 searches 205 passages using terms from the question and answer. A model ranks up to 20 candidates and selects line ranges.
3. Python validates the passage IDs and line numbers, then copies up to three excerpts directly from the course files. Students can compare the advice with the source.

I added tests for malformed model output, including fractional IDs and Boolean line numbers. If reranking fails, the tutor can show the answer without citations.

| Expected document found | Question alone | Question and sample answer |
|---|---:|---:|
| First result | 14 of 17 | 17 of 17 |
| Top 3 | 16 of 17 | 17 of 17 |
| Top 20 | 17 of 17 | 17 of 17 |

Both methods found every target in the top 20. The improvement was in ranking. This test used sample answers and measured retrieval before model reranking. It did not grade the tutor’s answers.

## Keeping a classroom within budget

The public chat service calls a private Agent2Agent service registered in Gemini Enterprise. Both services run on Google Cloud Run in Stockholm. OpenAI generates the answers. The web service reserves the maximum cost of each answer before starting it and records spending in Firestore.

I simulated **five students asking at once with budget for two answers**. Only two requests reached the simulated agent. I also tested what happens when a student disconnects mid-answer.

An earlier release passed 18 read-only checks against the live services. The December 2026 local suite passed **224 Python tests and 34 widget tests**. I tested a reply cut short while the student was typing another question. The widget preserved the new draft, discarded the partial answer and kept the failed turn out of the next request. The deployment checks also scan frontend sources and the compiled widget for credentials.

