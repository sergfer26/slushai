# Interfaces

Port definitions (engine side, Python `Protocol` sketches), Swift-side protocols, and the
app ⇄ engine RPC contract. These are design contracts, not implementation; signatures may
be refined in Phase 1, but the boundaries are fixed by the ADRs.

Conventions: all times are seconds on the session time base unless suffixed `_ns`
(host time). Text is UTF-8 NFC. Languages are BCP-47 (`ru`, `es`). Every result that
came from a model carries a `ModelRef`.

```python
@dataclass(frozen=True)
class ModelRef:
    family: str          # "gigachat3.1-lightning", "parakeet-tdt-v3", ...
    revision: str        # upstream commit / file sha256
    quantization: str | None
    runtime: str         # "llama.cpp b8495", "onnxruntime 1.x", ...
    params: Mapping[str, Any]   # temperature, beam, language hint, ...
```

## 1. Engine ports

### LLMPort
```python
class LLMPort(Protocol):
    def info(self) -> ModelRef: ...
    def count_tokens(self, text: str) -> int: ...
    def generate(self, messages: Sequence[Message], *,
                 schema: JsonSchema | None = None,
                 tools: Sequence[ToolSpec] = (),
                 max_tokens: int, temperature: float = 0.2,
                 stop: Sequence[str] = ()) -> Generation: ...
    def stream(self, messages: Sequence[Message], **kw) -> Iterator[Token]: ...
    def load(self) -> None: ...
    def unload(self) -> None: ...
    def footprint_bytes(self) -> int: ...
```
Contract: with `schema`, the returned text parses and validates, or the call raises
`SchemaViolation` (never returns free text). Adapters: `llama-server` (primary).

### ASRPort
```python
class ASRPort(Protocol):
    def info(self) -> ModelRef: ...
    def languages(self) -> Set[str]: ...
    def transcribe(self, audio: AudioRef, *, language: str | None = None,
                   candidates: Sequence[str] = ("ru", "es"),
                   word_timestamps: bool = True) -> Sequence[Segment]: ...
    def transcribe_short(self, pcm16k: bytes, *, language: str | None = None) -> Segment: ...
```
`Segment = (t0, t1, text, language, confidence, words[])`. Contract: timestamps are
monotonic and inside the audio; `language` is always set; empty audio returns no
segments (no hallucinated text). Adapters: Parakeet v3, GigaAM, Whisper turbo.

### OCRPort
```python
class OCRPort(Protocol):
    def info(self) -> ModelRef: ...
    def recognize(self, image: ImageRef, *, languages: Sequence[str]) -> OcrResult: ...
```
`OcrResult = blocks[(kind: paragraph|table|list|line, bbox, text, language?, cells?)]`.
Primary adapter is Apple Vision in the Swift app (result arrives as JSON in the raw
store); the engine-side adapter covers the fallback model.

### TTSPort and StressPort
```python
class StressPort(Protocol):
    def mark(self, text: str, *, language: str = "ru") -> StressedText: ...   # "пис+ать"
class TTSPort(Protocol):
    def info(self) -> ModelRef: ...
    def voices(self, language: str) -> Sequence[Voice]: ...
    def synthesize(self, text: StressedText | str, *, language: str,
                   voice: str | None = None, rate: float = 1.0) -> AudioRef: ...
```
Contract: for Russian, `synthesize` only accepts text that passed through `StressPort`;
`StressedText` records where each stress mark came from (`lexicon | model | user`).

### VADPort
```python
class VADPort(Protocol):
    def segments(self, audio: AudioRef) -> Sequence[tuple[float, float]]: ...
    def stream(self) -> StreamingVAD: ...     # feed(frame) -> speech_prob
```

### LexiconPort
```python
class LexiconPort(Protocol):
    def detect_language(self, text: str) -> str: ...
    def analyse(self, word: str, language: str) -> Sequence[Analysis]: ...
    def paradigm(self, lemma: str, pos: str) -> Paradigm: ...
    def stress(self, lemma_or_form: str) -> Sequence[StressVariant]: ...
    def translations(self, lemma: str, src: str, dst: str) -> Sequence[Translation]: ...
    def aspect_partner(self, verb_lemma: str) -> str | None: ...
```
Every returned field carries `source` (`pymorphy3 | openrussian | kaikki`) and licence.
Ambiguity is returned as multiple analyses, never silently resolved.

### KnowledgePort, KnowledgeGraphPort, IndexPort
```python
class KnowledgePort(Protocol):                     # the vault
    def get(self, note_id: NoteId) -> Note: ...
    def put(self, note: Note, *, expect_hash: str | None) -> WriteResult: ...  # ok | merged | conflict
    def list(self, kind: NoteKind | None = None) -> Iterator[NoteHeader]: ...
    def changes(self) -> Iterator[ChangeEvent]: ...                            # external edits

class KnowledgeGraphPort(Protocol):                # relationships
    def neighbours(self, note_id: NoteId, *, relation: str | None = None, depth: int = 1) -> Sequence[Edge]: ...
    def path(self, a: NoteId, b: NoteId, max_depth: int = 4) -> Sequence[Edge] | None: ...
    def upsert_edges(self, note_id: NoteId, edges: Sequence[Edge]) -> None: ...

class IndexPort(Protocol):                         # retrieval
    def search_text(self, query: str, *, kinds=(), limit=20) -> Sequence[Hit]: ...
    def search_semantic(self, query: str, *, kinds=(), limit=20) -> Sequence[Hit]: ...
    def reindex(self, note_ids: Iterable[NoteId]) -> None: ...
    def rebuild(self) -> None: ...
```
These three separate creation/storage (Knowledge), relationships (Graph), and retrieval
(Index); presentation is the UI. A future graph back end replaces only
`KnowledgeGraphPort` (ADR 0011).

### RawStorePort, ReviewerPort, Clock
```python
class RawStorePort(Protocol):
    def session(self, session_id: SessionId) -> SessionManifest: ...
    def open(self, ref: BlobRef) -> BinaryIO: ...
    def append_run(self, run: ProcessingRun) -> None: ...
    def add_correction(self, c: Correction) -> None: ...

class ReviewerPort(Protocol):                      # the only port allowed network access
    def preview(self, item: ReviewItem) -> ReviewPayload: ...
    def send(self, payload: ReviewPayload, approval: ApprovalToken) -> Review: ...
```
`send` refuses any payload whose hash does not match an approval token issued by the UI
for that exact payload.

## 2. Swift-side protocols

```swift
protocol AudioCapturePort {
    func start(session: SessionID, config: CaptureConfig) throws
    func pause(); func resume(); func stop() -> SessionManifest
    var events: AsyncStream<CaptureEvent> { get }   // levels, deviceChanged, gap, recovered, error
}
protocol MicrophoneFanOut {
    func attach(_ consumer: MicConsumer); func detach(_ consumer: MicConsumer)
}
protocol WakeWordPort {
    var isEnabled: Bool { get }
    func enable(model: WakeModel, threshold: Float) throws
    func disable()
    var detections: AsyncStream<WakeCandidate> { get }  // score, bufferedAudio, timestamp
}
protocol ScreenshotPort {
    func pickAndCapture() async throws -> Screenshot    // image + window metadata
}
protocol OCRPort {
    func recognize(_ image: CGImage, languages: [String]) async throws -> OCRResult
}
protocol EngineClient {
    func call<R: Decodable>(_ method: String, _ params: Encodable) async throws -> R
    var notifications: AsyncStream<EngineNotification> { get }
}
```

## 3. App ⇄ engine RPC

Transport: JSON-RPC 2.0 over a Unix domain socket in the app's container directory,
file mode 0600. Large data is passed by path into the raw store, never inline. The
engine also sends notifications (job progress, vault changes).

| Method | Direction | Purpose |
|---|---|---|
| `engine.hello` / `engine.status` | app → engine | Version handshake, loaded models, memory |
| `session.stopped` | app → engine | Enqueue the post-session pipeline |
| `session.list` / `session.get` | app → engine | Browse sessions and artefacts |
| `job.list` / `job.cancel` / `job.retry` | app → engine | Pipeline control |
| `job.progress` | engine → app | Notification |
| `dictionary.lookup` | app → engine | FR-D1…D4 |
| `example.generate` | app → engine | FR-D6 |
| `tts.speak` | app → engine | Returns an audio path |
| `voice.verify` | app → engine | Wake-phrase verification on buffered audio |
| `voice.command` | app → engine | Transcribe + intent + answer |
| `knowledge.search` / `knowledge.get` / `knowledge.save` | app → engine | Browser and saving |
| `knowledge.changed` | engine → app | Notification after external edits |
| `ocr.submit` | app → engine | Register a Vision OCR result with a session |
| `reviewer.preview` / `reviewer.send` | app → engine | Optional external review |
| `models.list` / `models.load` / `models.unload` | app → engine | Scheduler control and diagnostics |

Errors use JSON-RPC error objects with a stable `code` namespace per module
(`asr.*`, `llm.schema_violation`, `knowledge.conflict`, `scheduler.busy`, …).

## 4. Contract tests

Every adapter of a port must pass that port's contract suite before it can be selected in
configuration ([test strategy](../05-test-strategy.md)). The suites encode the "Contract"
sentences above.
