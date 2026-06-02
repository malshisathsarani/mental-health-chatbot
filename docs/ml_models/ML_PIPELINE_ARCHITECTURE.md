# ML Pipeline Architecture (Refactored)
## Research-Grade ML Infrastructure for Mental Health Chatbot

**Version**: 2.0 (Refactored)
**Date**: 2026-06-02

---

## 🎯 **Architecture Overview**

### **Previous Architecture (BEFORE)**
```
Service Layer → Direct Model Calls (❌ Not scalable)
```

### **New Architecture (AFTER)**
```
Service Layer
      ↓
ML Pipeline Manager (NEW)
      ↓
Model Router / Registry
      ↓
Individual ML Models
```

---

## 📊 **Complete Architecture Diagram**

```
┌─────────────────────────────────────────────────────────────────┐
│                     SERVICE LAYER                               │
│  (ChatService, VoiceService, CrisisService)                     │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ↓
┌─────────────────────────────────────────────────────────────────┐
│              ML PIPELINE MANAGER (Orchestrator)                 │
│  - Accept input (text/audio/multimodal)                         │
│  - Decide which models to invoke                                │
│  - Coordinate model execution                                   │
│  - Aggregate results                                            │
└────────────┬───────────────────────────┬────────────────────────┘
             │                           │
             ↓                           ↓
┌────────────────────────┐    ┌─────────────────────────┐
│   INFERENCE ROUTER     │    │    MODEL REGISTRY       │
│  - Route to models     │←───│  - Register models      │
│  - Handle strategies   │    │  - Lazy loading         │
│  - Multi-modal fusion  │    │  - Version control      │
└────────┬───────────────┘    └─────────────────────────┘
         │
         ├────────────────┬────────────────┬──────────────┐
         ↓                ↓                ↓              ↓
┌────────────────┐ ┌──────────────┐ ┌────────────┐ ┌──────────────┐
│ TEXT EMOTION   │ │ SPEECH       │ │ CRISIS     │ │ BIAS         │
│ MODEL          │ │ EMOTION      │ │ DETECTION  │ │ DETECTION    │
│                │ │ MODEL        │ │ MODEL      │ │ MODEL        │
└────────────────┘ └──────────────┘ └────────────┘ └──────────────┘
         │                ↓                ↓              ↓
         └────────────────┴────────────────┴──────────────┘
                         │
                         ↓
               ┌─────────────────────┐
               │ RESULT AGGREGATOR   │
               │ (Post-processing)   │
               └──────────┬──────────┘
                          │
                          ↓
               ┌─────────────────────┐
               │  UNIFIED RESPONSE   │
               └─────────────────────┘
```

---

## 📁 **New Folder Structure**

```
backend/app/ml/
│
├── pipeline/                      # NEW: ML Pipeline Layer
│   ├── core/
│   │   ├── __init__.py
│   │   ├── ml_pipeline_manager.py       # Main orchestrator
│   │   └── pipeline_config.py           # Configuration dataclasses
│   │
│   ├── registry/
│   │   ├── __init__.py
│   │   ├── model_registry.py            # Central model registry
│   │   └── model_loader.py              # Lazy loading utilities
│   │
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── inference_router.py          # Route to appropriate models
│   │   ├── text_router.py               # Text-specific routing
│   │   ├── audio_router.py              # Audio-specific routing
│   │   └── multimodal_router.py         # Multi-modal routing
│   │
│   ├── orchestration/
│   │   ├── __init__.py
│   │   ├── execution_strategy.py        # Sequential/Parallel execution
│   │   └── model_coordinator.py         # Coordinate multi-model calls
│   │
│   └── postprocessing/
│       ├── __init__.py
│       ├── result_aggregator.py         # Combine model outputs
│       └── response_builder.py          # Build final response
│
├── model_interfaces/              # NEW: Abstract interfaces
│   ├── __init__.py
│   ├── base_model.py                    # Abstract base class
│   ├── text_model_interface.py          # Text model interface
│   ├── audio_model_interface.py         # Audio model interface
│   └── crisis_model_interface.py        # Crisis model interface
│
├── pipeline_configs/              # NEW: Configuration files
│   ├── __init__.py
│   ├── text_pipeline_config.yaml        # Text pipeline settings
│   ├── audio_pipeline_config.yaml       # Audio pipeline settings
│   └── multimodal_config.yaml           # Multi-modal settings
│
├── multimodal_fusion/             # NEW: Fusion strategies
│   ├── __init__.py
│   ├── fusion_strategies.py             # Early/Late fusion
│   ├── feature_combiner.py              # Combine text + audio features
│   └── decision_fusion.py               # Combine model decisions
│
├── rag/                           # NEW: Future RAG support (NOT IMPLEMENTED YET)
│   ├── retrieval/
│   │   ├── __init__.py
│   │   ├── retriever_interface.py       # Abstract retriever
│   │   └── context_retriever.py         # (Placeholder)
│   │
│   ├── embeddings/
│   │   ├── __init__.py
│   │   ├── embedding_model.py           # (Placeholder)
│   │   └── embedding_cache.py           # (Placeholder)
│   │
│   ├── vector_store/
│   │   ├── __init__.py
│   │   ├── vector_db_interface.py       # Abstract vector DB
│   │   ├── faiss_store.py               # (Placeholder)
│   │   └── pinecone_store.py            # (Placeholder)
│   │
│   └── prompts/
│       ├── __init__.py
│       └── prompt_templates.py          # (Placeholder)
│
├── text_emotion/                  # EXISTING: Text emotion models
├── speech_emotion/                # EXISTING: Speech emotion models
├── crisis_detection/              # EXISTING: Crisis detection
├── bias_detection/                # EXISTING: Bias detection
├── shared/                        # EXISTING: Shared utilities
├── training/                      # EXISTING: Model training
├── pretrained_models/             # EXISTING: Saved models
└── evaluation/                    # EXISTING: Model evaluation
```

---

## 🔧 **Component Responsibilities**

### **1. ML Pipeline Manager** (`ml/pipeline/core/ml_pipeline_manager.py`)

**Role**: Main orchestrator for all ML inference requests

**Responsibilities**:
- Accept input from service layer (text, audio, or both)
- Determine which models need to be called
- Coordinate execution (sequential or parallel)
- Aggregate results from multiple models
- Return unified response to service layer

**Key Methods**:
```python
class MLPipelineManager:
    def process_text(self, text: str, user_context: dict) -> MLResponse
    def process_audio(self, audio_features: np.ndarray, user_context: dict) -> MLResponse
    def process_multimodal(self, text: str, audio_features: np.ndarray, user_context: dict) -> MLResponse
    def get_crisis_assessment(self, input_data: dict) -> CrisisResponse
```

**Input**:
- Text input (str)
- Audio features (numpy array or file path)
- User context (metadata, history, preferences)

**Output**:
- Unified MLResponse object containing:
  - Emotion predictions (text/audio)
  - Crisis risk score
  - Bias detection results
  - Confidence scores
  - Recommendations

---

### **2. Model Registry** (`ml/pipeline/registry/model_registry.py`)

**Role**: Central registry for all ML models

**Responsibilities**:
- Register all available models
- Lazy loading (models loaded only when needed)
- Model versioning and swapping
- Health checks for models
- Singleton pattern (one instance across app)

**Key Features**:
```python
class ModelRegistry:
    def register_model(self, model_id: str, model_class: Type[BaseModel], config: dict)
    def get_model(self, model_id: str) -> BaseModel
    def list_models(self) -> List[str]
    def reload_model(self, model_id: str)
    def check_health(self, model_id: str) -> bool
```

**Registered Models**:
- `text_emotion_v1`: Text emotion classifier
- `speech_emotion_v1`: Speech emotion recognizer
- `crisis_detection_v1`: Crisis risk scorer
- `bias_detector_v1`: Bias detection module
- (Future) `rag_retriever_v1`: RAG retrieval system

**Lazy Loading Example**:
```python
# Model NOT loaded until first use
registry.register_model("text_emotion_v1", TextEmotionModel, config)

# Model loaded on first get_model() call
model = registry.get_model("text_emotion_v1")  # Loads here
```

---

### **3. Inference Router** (`ml/pipeline/routers/inference_router.py`)

**Role**: Route inference requests to appropriate models

**Responsibilities**:
- Analyze input type (text, audio, multimodal)
- Select appropriate models based on input
- Support routing strategies:
  - **Text-only**: Route to text_emotion + crisis_detection
  - **Audio-only**: Route to speech_emotion + crisis_detection
  - **Multimodal**: Route to all models + fusion layer
- Handle model fallbacks if primary model fails

**Routing Logic**:
```python
class InferenceRouter:
    def route(self, input_data: PipelineInput) -> List[str]:
        """
        Returns list of model IDs to invoke
        """
        if input_data.has_text and not input_data.has_audio:
            return ["text_emotion_v1", "crisis_detection_v1", "bias_detector_v1"]

        elif input_data.has_audio and not input_data.has_text:
            return ["speech_emotion_v1", "crisis_detection_v1", "bias_detector_v1"]

        elif input_data.has_text and input_data.has_audio:
            return [
                "text_emotion_v1",
                "speech_emotion_v1",
                "multimodal_fusion_v1",
                "crisis_detection_v1",
                "bias_detector_v1"
            ]
```

**Specialized Routers**:
- `TextRouter`: Handles text-only pipelines
- `AudioRouter`: Handles audio-only pipelines
- `MultimodalRouter`: Handles text + audio fusion

---

### **4. Execution Strategy** (`ml/pipeline/orchestration/execution_strategy.py`)

**Role**: Determine HOW models should be executed

**Strategies**:

1. **Sequential Execution**:
   - Models run one after another
   - Output of one model can feed into next
   - Example: text_emotion → crisis_detection

2. **Parallel Execution**:
   - Models run simultaneously (async)
   - Faster inference
   - Example: text_emotion || speech_emotion

3. **Hybrid Execution**:
   - Some models run in parallel, others sequential
   - Example: (text_emotion || speech_emotion) → fusion → crisis_detection

**Implementation**:
```python
class ExecutionStrategy(ABC):
    @abstractmethod
    async def execute(self, models: List[BaseModel], input_data: dict) -> List[ModelResult]:
        pass

class ParallelStrategy(ExecutionStrategy):
    async def execute(self, models, input_data):
        tasks = [model.predict(input_data) for model in models]
        return await asyncio.gather(*tasks)

class SequentialStrategy(ExecutionStrategy):
    async def execute(self, models, input_data):
        results = []
        context = input_data
        for model in models:
            result = await model.predict(context)
            results.append(result)
            context = {**context, **result}  # Pass output to next model
        return results
```

---

### **5. Result Aggregator** (`ml/pipeline/postprocessing/result_aggregator.py`)

**Role**: Combine outputs from multiple models into unified response

**Responsibilities**:
- Collect results from all invoked models
- Resolve conflicts (e.g., different emotion predictions)
- Calculate weighted scores
- Apply business rules
- Build final structured response

**Aggregation Logic**:
```python
class ResultAggregator:
    def aggregate(self, model_results: Dict[str, ModelResult]) -> MLResponse:
        """
        Combine results from multiple models
        """
        # Extract individual results
        text_emotion = model_results.get("text_emotion_v1")
        speech_emotion = model_results.get("speech_emotion_v1")
        crisis_score = model_results.get("crisis_detection_v1")
        bias_check = model_results.get("bias_detector_v1")

        # Fusion logic (if multimodal)
        if text_emotion and speech_emotion:
            final_emotion = self._fuse_emotions(text_emotion, speech_emotion)
        else:
            final_emotion = text_emotion or speech_emotion

        # Build response
        return MLResponse(
            emotion=final_emotion.emotion,
            confidence=final_emotion.confidence,
            crisis_level=crisis_score.level,
            crisis_score=crisis_score.score,
            bias_detected=bias_check.bias_detected,
            recommendations=self._generate_recommendations(crisis_score),
            metadata=self._build_metadata(model_results)
        )
```

---

### **6. Multimodal Fusion** (`ml/multimodal_fusion/fusion_strategies.py`)

**Role**: Combine text + audio predictions

**Fusion Strategies**:

1. **Late Fusion (Decision-level)**:
   - Each modality makes independent prediction
   - Combine final decisions
   - Example: Average emotion scores from text and audio

2. **Early Fusion (Feature-level)**:
   - Combine features before prediction
   - Single model processes combined features
   - Example: Concatenate text embeddings + audio MFCCs

3. **Hybrid Fusion**:
   - Weighted combination based on confidence
   - Example: If audio confidence > 0.9, weight audio 70%

**Implementation**:
```python
class LateFusion:
    def fuse(self, text_result: EmotionResult, audio_result: EmotionResult) -> EmotionResult:
        """
        Average predictions from text and audio
        """
        combined_emotion = self._weighted_average(
            text_result.emotion,
            audio_result.emotion,
            text_result.confidence,
            audio_result.confidence
        )
        return combined_emotion
```

---

### **7. Model Interfaces** (`ml/model_interfaces/base_model.py`)

**Role**: Abstract base class for all models

**Purpose**:
- Enforce consistent API across all models
- Enable easy model swapping
- Support mock models for testing

**Base Interface**:
```python
from abc import ABC, abstractmethod

class BaseModel(ABC):
    def __init__(self, config: dict):
        self.config = config
        self.model = None

    @abstractmethod
    def load(self):
        """Load model weights"""
        pass

    @abstractmethod
    async def predict(self, input_data: dict) -> ModelResult:
        """Run inference"""
        pass

    @abstractmethod
    def get_info(self) -> dict:
        """Return model metadata"""
        pass

    def is_loaded(self) -> bool:
        return self.model is not None
```

**Concrete Implementations**:
- `TextEmotionModel(BaseModel)`
- `SpeechEmotionModel(BaseModel)`
- `CrisisDetectionModel(BaseModel)`
- `BiasDetectionModel(BaseModel)`

---

## 🔄 **Refactored Data Flow**

### **Example: Text Message Processing**

#### **BEFORE (Old Architecture)**
```
ChatService → TextEmotionModel.predict()
           → CrisisDetectionModel.predict()
           → BiasDetectionModel.predict()
           → Manually aggregate results
```
**Problems**:
- ❌ Service layer has ML logic
- ❌ Hard to add new models
- ❌ No central configuration
- ❌ Difficult to test

---

#### **AFTER (New Architecture)**
```
[1] ChatService.process_message(text)
        ↓
[2] MLPipelineManager.process_text(text, context)
        ↓
[3] InferenceRouter.route(input)
        → Returns: ["text_emotion_v1", "crisis_detection_v1", "bias_detector_v1"]
        ↓
[4] ModelRegistry.get_model("text_emotion_v1")  # Lazy load if needed
    ModelRegistry.get_model("crisis_detection_v1")
    ModelRegistry.get_model("bias_detector_v1")
        ↓
[5] ExecutionStrategy.execute(models, input)
        → Runs models in PARALLEL (async)
        ↓
        ├─ TextEmotionModel.predict(text)      → {emotion: "sadness", confidence: 0.92}
        ├─ CrisisDetectionModel.predict(text)  → {risk_score: 85, level: "high"}
        └─ BiasDetectionModel.predict(text)    → {bias_detected: False}
        ↓
[6] ResultAggregator.aggregate(results)
        ↓
        {
            "emotion": "sadness",
            "confidence": 0.92,
            "crisis_level": "high",
            "crisis_score": 85,
            "bias_detected": False,
            "recommendations": ["contact_helpline", "breathing_exercise"]
        }
        ↓
[7] Return to ChatService
        ↓
[8] ChatService saves to database + sends response to user
```

**Benefits**:
- ✅ Service layer stays clean (no ML logic)
- ✅ Easy to add/remove models (just update registry)
- ✅ Centralized configuration
- ✅ Parallel execution for performance
- ✅ Easy to test (mock MLPipelineManager)

---

### **Example: Multimodal Processing (Text + Audio)**

```
[1] VoiceService.analyze_voice(audio_file, transcription)
        ↓
[2] MLPipelineManager.process_multimodal(text=transcription, audio=audio_features)
        ↓
[3] InferenceRouter.route(multimodal_input)
        → Returns: ["text_emotion_v1", "speech_emotion_v1", "multimodal_fusion_v1", "crisis_detection_v1"]
        ↓
[4] ExecutionStrategy: HYBRID
        → PARALLEL: text_emotion || speech_emotion
        → SEQUENTIAL: fusion → crisis_detection
        ↓
[5] Model Execution:
        ├─ (PARALLEL)
        │   ├─ TextEmotionModel.predict(transcription)   → {emotion: "anger", conf: 0.85}
        │   └─ SpeechEmotionModel.predict(audio_features) → {emotion: "fear", conf: 0.90}
        │
        ├─ (FUSION)
        │   └─ MultimodalFusion.fuse(text_result, speech_result)
        │       → {emotion: "fear", conf: 0.88}  # Weighted by confidence
        │
        └─ (SEQUENTIAL)
            └─ CrisisDetectionModel.predict(fused_result + text + audio)
                → {risk_score: 75, level: "medium"}
        ↓
[6] ResultAggregator.aggregate(all_results)
        ↓
[7] Return unified response to VoiceService
```

---

## 🚀 **Future RAG Integration (Placeholder Structure)**

### **RAG Pipeline (NOT IMPLEMENTED - Design Only)**

```
┌─────────────────────────────────────────────────────────────┐
│               ML Pipeline Manager                           │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ↓
                ┌────────────────┐
                │  RAG ENABLED?  │
                └────┬───────────┘
                     │
        ┌────────────┴──────────────┐
        ↓ YES                       ↓ NO
┌───────────────────┐      ┌──────────────────┐
│   RAG PIPELINE    │      │  STANDARD        │
└───────┬───────────┘      │  INFERENCE       │
        │                  └──────────────────┘
        ↓
┌───────────────────┐
│ Embedding Model   │  (Convert input to vector)
└───────┬───────────┘
        ↓
┌───────────────────┐
│ Vector Store      │  (FAISS / Pinecone)
│ - Retrieve top-k  │
│   similar docs    │
└───────┬───────────┘
        ↓
┌───────────────────┐
│ Context Builder   │  (Combine retrieved context)
└───────┬───────────┘
        ↓
┌───────────────────┐
│ Prompt Template   │  (Inject context into prompt)
└───────┬───────────┘
        ↓
┌───────────────────┐
│ LLM / Model       │  (Generate response with context)
└───────┬───────────┘
        ↓
┌───────────────────┐
│ Response Builder  │
└───────────────────┘
```

### **RAG Components (Placeholders)**

**`ml/rag/retrieval/retriever_interface.py`**:
```python
class BaseRetriever(ABC):
    @abstractmethod
    async def retrieve(self, query: str, top_k: int) -> List[Document]:
        """Retrieve top-k relevant documents"""
        pass
```

**`ml/rag/vector_store/vector_db_interface.py`**:
```python
class VectorStore(ABC):
    @abstractmethod
    def add_documents(self, documents: List[Document]):
        """Add documents to vector store"""
        pass

    @abstractmethod
    def search(self, query_vector: np.ndarray, top_k: int) -> List[Document]:
        """Search for similar documents"""
        pass
```

**When to Enable RAG**:
- User asks factual questions about mental health resources
- Need to retrieve therapist recommendations
- Access knowledge base of coping strategies
- Personalized responses based on user history

---

## 📋 **Configuration Management**

### **Pipeline Configuration** (`ml/pipeline_configs/text_pipeline_config.yaml`)

```yaml
pipeline:
  name: "text_emotion_pipeline"
  version: "1.0"

models:
  - id: "text_emotion_v1"
    type: "text_emotion"
    enabled: true
    weight: 1.0

  - id: "crisis_detection_v1"
    type: "crisis_detection"
    enabled: true
    weight: 1.0

  - id: "bias_detector_v1"
    type: "bias_detection"
    enabled: true
    weight: 0.5

execution:
  strategy: "parallel"
  timeout: 5.0  # seconds
  retry: 2

postprocessing:
  aggregation_strategy: "weighted_average"
  confidence_threshold: 0.7
```

**Loading Config**:
```python
from ml.pipeline.core.pipeline_config import PipelineConfig

config = PipelineConfig.load("ml/pipeline_configs/text_pipeline_config.yaml")
```

---

## 🧪 **Testing Strategy**

### **1. Unit Tests**
- Test each component in isolation
- Mock dependencies

```python
def test_model_registry():
    registry = ModelRegistry()
    registry.register_model("test_model", MockModel, {})
    model = registry.get_model("test_model")
    assert model is not None
```

### **2. Integration Tests**
- Test full pipeline flow
- Use real models (small versions)

```python
async def test_text_pipeline():
    manager = MLPipelineManager()
    result = await manager.process_text("I feel sad", {})
    assert result.emotion in ["sadness", "neutral"]
```

### **3. Performance Tests**
- Test parallel vs sequential execution
- Measure latency
- Load testing

---

## 📊 **Performance Optimizations**

1. **Lazy Loading**: Models loaded only when first used
2. **Async Execution**: Parallel model inference
3. **Caching**: Cache frequent predictions
4. **Batching**: Batch multiple requests
5. **Model Quantization**: Reduce model size (future)

---

## 🔐 **Security Considerations**

1. **Input Validation**: Sanitize all inputs before inference
2. **Rate Limiting**: Prevent abuse of ML endpoints
3. **Model Access Control**: Restrict who can load models
4. **Audit Logging**: Log all ML predictions
5. **Data Privacy**: Ensure no PII leakage in model outputs

---

## 🎓 **Research-Grade Features**

✅ **Modular Architecture**: Easy to experiment with new models
✅ **Reproducibility**: Configuration-driven pipelines
✅ **Extensibility**: Plugin-style model registration
✅ **Scalability**: Async execution, horizontal scaling ready
✅ **Observability**: Detailed logging and metrics
✅ **RAG-Ready**: Prepared for future RAG integration
✅ **Multi-modal Support**: Text + Audio fusion

---

## 📈 **Migration Path (Old → New)**

### **Step 1**: Create Pipeline Infrastructure
- Implement `MLPipelineManager`
- Implement `ModelRegistry`
- Implement `InferenceRouter`

### **Step 2**: Refactor Existing Models
- Make all models inherit from `BaseModel`
- Register models in registry

### **Step 3**: Update Service Layer
```python
# OLD
text_emotion = TextEmotionModel().predict(text)
crisis_score = CrisisDetectionModel().predict(text)

# NEW
result = await ml_pipeline_manager.process_text(text, context)
```

### **Step 4**: Add Tests
- Write tests for each component
- Integration tests for full pipeline

### **Step 5**: Add Monitoring
- Add metrics (latency, errors)
- Add logging

---

## 🎯 **Summary**

### **Key Benefits of New Architecture**

1. **Separation of Concerns**:
   - Service layer focuses on business logic
   - ML Pipeline Manager handles all ML orchestration

2. **Scalability**:
   - Easy to add new models (just register)
   - Parallel execution for performance
   - Ready for microservices (each model can be separate service)

3. **Maintainability**:
   - Centralized configuration
   - Consistent model interface
   - Easy to test

4. **Extensibility**:
   - RAG-ready architecture
   - Support for future models (e.g., multimodal transformers)
   - Plugin-style model registration

5. **Research-Grade**:
   - Reproducible experiments
   - Version control for models
   - Easy to swap models for A/B testing

---

**END OF ML PIPELINE ARCHITECTURE DOCUMENTATION**
