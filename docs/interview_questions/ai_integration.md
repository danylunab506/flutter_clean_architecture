# AI Integration in Mobile Apps

Three categories asked about most often: **chatbots / virtual assistants**, **image / object recognition**, and **personalized recommendations**. Plus the cross-cutting question every interviewer asks: cloud vs on-device.

---

## Basic

**1. What are common use cases for AI in a Flutter app?**

> Three main families:
> - **Chatbots and virtual assistants** — customer support, bookings, onboarding flows, in-app help.
> - **Image / object recognition** — product classification, document scanning, medical or agricultural diagnostics, accessibility (alt-text generation).
> - **Personalized recommendations** — e-commerce upsell, content feeds (films, music), re-engagement push notifications.

---

**2. How would you implement a chatbot in a Flutter app?**

> Two common architectures:
> - **LLM API** — the app sends user messages to OpenAI / Anthropic / similar via `dio` or `http`. The backend is just a thin proxy that adds the API key and rate-limits. Pros: most flexible, best quality. Cons: latency, cost per token, requires moderation.
> - **Intent recognition with Dialogflow / Rasa** — define intents and entities; the SDK matches user input and routes to a structured response. Pros: predictable, cheap, easy to constrain. Cons: rigid; doesn't handle off-script questions.
> Hybrid is common: Dialogflow for known intents (book a table, check order status), LLM fallback for everything else.

---

**3. How would you implement image recognition?**

> Two paths:
> - **Cloud API** — send the image to Google Cloud Vision, AWS Rekognition, or Azure Computer Vision. Get back labels, bounding boxes, OCR. Pros: high accuracy, no model management. Cons: round-trip latency, requires internet, per-call cost, privacy implications.
> - **On-device with TensorFlow Lite** — bundle a `.tflite` model, run inference locally with the `tflite_flutter` package. Pros: offline, low latency, no per-call cost, data never leaves the device. Cons: model size adds to app bundle, lower accuracy than cloud models, harder to update.

---

**4. How would you implement personalized recommendations?**

> The model itself runs on the backend (collaborative filtering, matrix factorization, or a learned embedding model). The Flutter app:
> 1. Sends user behavior signals (clicks, time spent, purchases) to the backend.
> 2. Calls a `/recommendations` endpoint that returns a ranked list of item IDs.
> 3. Renders the list with the same UI as any feed.
> Optional: integrate generative AI for *explanations* — "we suggest this because you liked X" — by passing the recommendation context to an LLM that produces a one-sentence rationale per item.

---

## Intermediate

**5. Cloud vs on-device AI — how do you decide?**

> Decision criteria:
> - **Privacy** — sensitive data (medical, financial, kids) should never leave the device → on-device.
> - **Latency** — real-time use cases (live camera filters, AR) need on-device; sub-150ms round-trips are not realistic over mobile networks.
> - **Connectivity** — must-work-offline use cases → on-device.
> - **Accuracy** — large models (GPT-4-class, large vision transformers) only run in the cloud.
> - **Cost at scale** — high-volume features cost money per call in the cloud; on-device shifts the cost to model engineering and app size.
> - **Update cadence** — cloud lets you ship new model weights instantly; on-device requires an app update or remote model fetch.
> Most production apps mix both — on-device for the fast/private path, cloud for the heavy queries.

---

**6. How do you handle streaming responses from an LLM API?**

> Use Server-Sent Events (SSE) or chunked responses. With `dio`:
> ```dart
> final response = await dio.post(
>   '/v1/chat/completions',
>   data: {..., 'stream': true},
>   options: Options(responseType: ResponseType.stream),
> );
> response.data.stream.listen((chunk) {
>   // parse SSE 'data: {...}' lines, extract delta, update UI
> });
> ```
> The BLoC emits a state per token (or per buffered batch of tokens) so the UI shows the typing animation. Cancel the subscription if the user navigates away or starts a new message.

---

**7. How do you keep API keys for AI providers safe?**

> You don't put them in the app. Embed-and-obfuscate is not security — anyone can extract them. Architecture:
> 1. The Flutter app authenticates the *user* with your backend.
> 2. The backend holds the OpenAI / Anthropic key in its secret manager.
> 3. The app calls *your* `/chat` endpoint; the backend forwards the request to the AI provider with the real key, applies rate limits, logs the call.
> Bonus: the backend can swap providers, A/B test prompts, and apply moderation without an app update.

---

**8. Where would `tflite_flutter` not be the right choice?**

> When the model is too big for the app bundle (>50MB starts to hurt install rates), when you need rapid model iteration (every model change ships with an app update unless you fetch models at runtime), or when the model uses operators not supported by TFLite. Alternatives: ML Kit (Google's prebuilt models for common tasks like text recognition, face detection — no model file needed), Core ML (iOS-specific via platform channels), or a thin cloud endpoint.

---

## Advanced

**9. Walk through an architecture for an AI-powered feature in a Clean Architecture app.**

> Treat the AI provider like any other data source:
> - **Domain layer** — define `AskAssistant` use case with input/output entities. The use case has no idea whether the answer comes from OpenAI, Dialogflow, or a local mock.
> - **Data layer** — `AssistantRepositoryImpl` wraps an `AssistantRemoteDatasource`. The datasource talks to *your backend*, never directly to OpenAI. Stream responses are exposed as `Stream<AssistantToken>`.
> - **Presentation layer** — a BLoC turns the stream into states (`AssistantTyping`, `AssistantMessageReceived`, `AssistantError`). The UI uses `BlocBuilder` for the message bubble and `BlocListener` for haptics or scroll-to-bottom.
> - **DI** — register the datasource as `lazySingleton`, the repository as `lazySingleton`, the BLoC as `factory` — same pattern as every other feature.
> The interview signal here is "AI is a remote dependency, not a special category". Treat it normally and you get testability and the ability to swap providers for free.

---

**10. How do you guard against hallucinations or unsafe content from an LLM?**

> Defense-in-depth:
> - **Prompt-side** — system prompts that constrain scope ("answer only questions about our product"), few-shot examples of refusals.
> - **Retrieval grounding** — RAG (retrieval-augmented generation): pass relevant documents in the prompt so the model has facts to cite, instead of inventing.
> - **Output validation** — for structured outputs, validate against a JSON schema and retry on parse failure. Many providers (OpenAI, Anthropic) support structured outputs natively.
> - **Moderation layer** — run user input and model output through a moderation API (OpenAI Moderation, Perspective API) before showing or sending.
> - **UI affordances** — make it obvious the user is talking to an AI; offer "report this answer"; never present model output as authoritative on legal/medical/financial questions without a human review path.

---

**11. How do you measure quality of an AI feature in production?**

> Two layers:
> - **System metrics** — latency p50/p95/p99, error rate, token count per request, cost per active user. Same observability you have for any other API.
> - **Quality metrics** — implicit (did the user click the answer, did they re-ask the same question, did they thumb-down) and explicit (rating widget). Sample a small percentage of conversations to a human review queue. For RAG, log the retrieved documents alongside the answer so you can debug "why did it answer wrong" without replaying.
> Track quality over time per model version — without this, "GPT-5 is better than GPT-4" is just vibes.
