# AgiUni Tutor

I built a teaching assistant for the two-day course *Cloud-Native Docker and Kubernetes for Developers with AI Tools*. Students can ask questions in English or Swedish, or submit Dockerfiles, Kubernetes manifests and scripts for review.

[Explore the AgiUni platform map in Claude](https://claude.ai/artifact/2q9B5Rc15DNVrFVRGD1EWf)

## How students check an answer

The tutor searches the course syllabus and lab instructions, reranks the relevant passages and quotes up to three sources with line numbers. Students can compare a recommendation with the exact instructions for their lab.

## How the tutor runs

- A public chat website calls a private Agent2Agent (A2A) service registered in Gemini Enterprise. Both services run on Cloud Run in Stockholm.
- Service identities authenticate requests without shared passwords. A daily spending cap applies even when several students ask questions at once.
- OpenAI GPT-6.2 Sol generates the answers. Google Cloud hosts the application and its supporting services.

## Release checks

The documented release passed 200 automated tests (171 Python tests and 29 widget tests) and 18 read-only checks against the live services.

