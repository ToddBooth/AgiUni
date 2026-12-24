# AgiUni Tutor

I built a teaching assistant for the two-day course *Cloud-Native Docker and Kubernetes for Developers with AI Tools*. Students can ask questions in English or Swedish, or submit Dockerfiles, Kubernetes manifests and scripts for review.

[Explore the AgiUni platform map in Claude](https://claude.ai/artifact/2q9B5Rc15DNVrFVRGD1EWf)

## How students check an answer

The tutor answers from the course material, then searches for supporting passages. A model selects line ranges and the service copies up to three excerpts directly from the syllabus and lab instructions.

In an offline test with 17 English and Swedish questions, the expected document ranked first in 14 cases using the question alone and all 17 when I added a sample answer. This test measures retrieval before reranking. Answer quality requires a separate evaluation.

## How the tutor runs

- A public chat website calls a private Agent2Agent (A2A) service registered in Gemini Enterprise. Both services run on Cloud Run in Stockholm.
- Service identities authenticate requests without shared passwords. A daily spending cap applies even when several students ask questions at once.
- OpenAI GPT-6.2 Sol generates the answers. Google Cloud hosts the application and its supporting services.

## Release checks

The documented release passed 200 automated tests (171 Python tests and 29 widget tests) and 18 read-only checks against the live services.

