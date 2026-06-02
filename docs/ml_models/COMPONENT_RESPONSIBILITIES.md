# ML Pipeline Component Responsibilities
## Detailed Breakdown of Each Component

---

## 📋 **Table of Contents**

1. [ML Pipeline Manager](#1-ml-pipeline-manager)
2. [Model Registry](#2-model-registry)
3. [Inference Router](#3-inference-router)
4. [Execution Strategy](#4-execution-strategy)
5. [Result Aggregator](#5-result-aggregator)
6. [Model Interfaces](#6-model-interfaces)
7. [Multimodal Fusion](#7-multimodal-fusion)
8. [Pipeline Configuration](#8-pipeline-configuration)
9. [RAG Components (Future)](#9-rag-components-future)

---

## 1. ML Pipeline Manager

**Location**: `backend/app/ml/pipeline/core/ml_pipeline_manager.py`

### **Purpose**
Main orchestrator for all ML inference requests. Single entry point for the service layer.

### **Responsibilities**

✅ **Accept Input from Service Layer**
- Receive text, audio, or multimodal inputs
- Accept user context and metadata
- Validate input format

✅ **Determine Pipeline Type**
- Detect if input is text-only, audio-only, or multimodal
- Select appropriate pipeline configuration
- Load pipeline settings from YAML

✅ **Orchestrate Model Execution**
- Delegate to Inference Router for model selection
- Coordinate with Execution Strategy for running models
- Handle errors and fallbacks

✅ **Aggregate Results**
- Collect outputs from all models
- Delegate to Result Aggregator for combining outputs
- Build final response

✅ **Return Unified Response**
- Format response for service layer
- Include metadata (execution time, models used)
- Log inference for monitoring

### **Key Methods**

```python
class MLPipelineManager:
    async def process_text(
        self,
        text: str,
        context: dict
    ) -> MLResponse:
        """Process text-only input"""

    async def process_audio(
        self,
        audio_features: np.ndarray,
        context: dict
    ) -> MLResponse:
        """Process audio-only input"""

    async def process_multimodal(
        self,
        text: str,
        audio_features: np.ndarray,
        context: dict
    ) -> MLResponse:
        """Process text + audio (multimodal)"""

    async def get_crisis_assessment(
        self,
        input_data: dict
    ) -> CrisisResponse:
        """Get crisis risk assessment only"""
```

### **Input Schema**

```python
{
    "text": str,                    # Optional (for text/multimodal)
    "audio_features": np.ndarray,   # Optional (for audio/multimodal)
    "context": {
        "user_id": int,
        "conversation_history": list,
        "user_metadata": dict,
        "enable_rag": bool           # Future: enable RAG
    }
}
```

### **Output Schema**

```python
class MLResponse:
    emotion: str                     # Primary detected emotion
    emotion_confidence: float        # Confidence (0-1)
    crisis_level: str                # none/low/medium/high/critical
    crisis_score: float              # Risk score (0-100)
    bias_detected: bool              # Bias detection result
    immediate_action_required: bool  # Trigger crisis protocol
    recommendations: List[str]       # Action recommendations
    support_resources: List[dict]    # Helplines, resources
    metadata: dict                   # Execution metadata
```

### **What It Does NOT Do**

❌ Does NOT directly call ML models
❌ Does NOT implement model logic
❌ Does NOT save to database (service layer responsibility)
❌ Does NOT send notifications (service layer responsibility)

---

## 2. Model Registry

**Location**: `backend/app/ml/pipeline/registry/model_registry.py`

### **Purpose**
Central registry for all ML models. Manages model lifecycle and lazy loading.

### **Responsibilities**

✅ **Register Models**
- Maintain catalog of all available models
- Store model metadata (ID, class, config, version)
- Support multiple versions of same model

✅ **Lazy Loading**
- Register models at startup WITHOUT loading weights
- Load model weights only when first requested
- Cache loaded models in memory

✅ **Model Lifecycle Management**
- Load models on-demand
- Unload models to free memory
- Reload models after updates
- Health checks for model availability

✅ **Version Control**
- Support multiple model versions (v1, v2, etc.)
- Easy model swapping for A/B testing
- Rollback to previous versions

### **Key Methods**

```python
class ModelRegistry:
    def register_model(
        self,
        model_id: str,
        model_class: Type[BaseModel],
        config: dict
    ):
        """Register a model (without loading)"""

    def get_model(
        self,
        model_id: str
    ) -> BaseModel:
        """Get model (lazy load if needed)"""

    def list_models(self) -> List[str]:
        """List all registered models"""

    def reload_model(
        self,
        model_id: str
    ):
        """Force reload model from disk"""

    def unload_model(
        self,
        model_id: str
    ):
        """Unload model from memory"""

    def check_health(
        self,
        model_id: str
    ) -> bool:
        """Check if model is healthy"""

    def get_model_info(
        self,
        model_id: str
    ) -> dict:
        """Get model metadata"""
```

### **Registry Structure**

```python
{
    "text_emotion_v1": {
        "model_class": TextEmotionModel,
        "config": {
            "model_path": "ml/pretrained_models/text_emotion.pkl",
            "version": "1.0"
        },
        "loaded": False,          # Not loaded yet
        "instance": None          # Will be populated on first use
    },

    "speech_emotion_v1": {
        "model_class": SpeechEmotionModel,
        "config": {...},
        "loaded": False,
        "instance": None
    }
}
```

### **Lazy Loading Flow**

```python
# Startup: Register models (fast)
registry.register_model("text_emotion_v1", TextEmotionModel, config)
# Memory usage: LOW (model weights NOT loaded)

# First request: Load model (slow)
model = registry.get_model("text_emotion_v1")
# → Instantiates TextEmotionModel
# → Loads weights from disk
# → Caches in memory
# → Returns model instance
# Time: ~2-5 seconds

# Subsequent requests: From cache (fast)
model = registry.get_model("text_emotion_v1")
# → Returns cached instance
# Time: ~1 millisecond
```

### **Singleton Pattern**

```python
# Only ONE instance of ModelRegistry exists
# Shared across entire application

registry = ModelRegistry.get_instance()
```

---

## 3. Inference Router

**Location**: `backend/app/ml/pipeline/routers/inference_router.py`

### **Purpose**
Route inference requests to appropriate models based on input type.

### **Responsibilities**

✅ **Analyze Input Type**
- Detect if input is text, audio, or multimodal
- Check for special cases (crisis-only, emotion-only)

✅ **Select Models**
- Determine which models should be invoked
- Return list of model IDs

✅ **Support Multiple Routing Strategies**
- Text-only: text_emotion + crisis + bias
- Audio-only: speech_emotion + crisis + bias
- Multimodal: text_emotion + speech_emotion + fusion + crisis + bias

✅ **Handle Conditional Routing**
- Skip certain models based on context
- Example: Skip bias detection if disabled in settings

### **Key Methods**

```python
class InferenceRouter:
    def route(
        self,
        input_data: PipelineInput
    ) -> List[str]:
        """
        Returns list of model IDs to invoke
        """

    def route_text(
        self,
        text: str,
        context: dict
    ) -> List[str]:
        """Route for text-only input"""

    def route_audio(
        self,
        audio_features: np.ndarray,
        context: dict
    ) -> List[str]:
        """Route for audio-only input"""

    def route_multimodal(
        self,
        text: str,
        audio_features: np.ndarray,
        context: dict
    ) -> List[str]:
        """Route for multimodal input"""
```

### **Routing Logic Examples**

**Text-Only Input**:
```python
def route_text(self, text, context):
    models = []

    # Always include text emotion
    models.append("text_emotion_v1")

    # Always include crisis detection
    models.append("crisis_detection_v1")

    # Include bias detection if enabled
    if context.get("enable_bias_check", True):
        models.append("bias_detector_v1")

    # Include RAG if enabled (future)
    if context.get("enable_rag", False):
        models.append("rag_retriever_v1")

    return models
```

**Multimodal Input**:
```python
def route_multimodal(self, text, audio_features, context):
    models = []

    # Text and audio emotion models
    models.append("text_emotion_v1")
    models.append("speech_emotion_v1")

    # Fusion layer
    models.append("multimodal_fusion_v1")

    # Crisis detection (uses fused result)
    models.append("crisis_detection_v1")

    # Bias detection
    models.append("bias_detector_v1")

    return models
```

### **Specialized Routers**

- **TextRouter**: Handles text-only pipelines
- **AudioRouter**: Handles audio-only pipelines
- **MultimodalRouter**: Handles multimodal pipelines

---

## 4. Execution Strategy

**Location**: `backend/app/ml/pipeline/orchestration/execution_strategy.py`

### **Purpose**
Determine HOW models should be executed (sequentially or in parallel).

### **Responsibilities**

✅ **Execute Models**
- Run selected models
- Handle async execution
- Manage timeouts

✅ **Support Multiple Strategies**
- **Sequential**: Models run one after another
- **Parallel**: Models run simultaneously
- **Hybrid**: Mix of sequential and parallel

✅ **Error Handling**
- Catch model failures
- Implement retries
- Return partial results if some models fail

### **Execution Strategies**

### **1. Sequential Execution**

```python
class SequentialStrategy(ExecutionStrategy):
    async def execute(self, models, input_data):
        results = []
        context = input_data

        for model in models:
            try:
                result = await model.predict(context)
                results.append(result)
                # Pass output to next model
                context = {**context, **result}
            except Exception as e:
                results.append({"error": str(e)})

        return results
```

**Use Cases**:
- When output of one model feeds into next
- Example: text_emotion → crisis_detection (uses emotion)

**Diagram**:
```
Model 1 → Model 2 → Model 3
  ↓        ↓        ↓
Result 1  Result 2  Result 3
```

---

### **2. Parallel Execution**

```python
class ParallelStrategy(ExecutionStrategy):
    async def execute(self, models, input_data):
        tasks = [model.predict(input_data) for model in models]
        results = await asyncio.gather(*tasks, return_exceptions=True)
        return results
```

**Use Cases**:
- Models are independent
- Faster inference
- Example: text_emotion || speech_emotion || bias_detection

**Diagram**:
```
       ┌─ Model 1 ─┐
Input ─┼─ Model 2 ─┼─ Results
       └─ Model 3 ─┘
    (all run simultaneously)
```

**Performance Gain**: ~50% faster than sequential

---

### **3. Hybrid Execution**

```python
class HybridStrategy(ExecutionStrategy):
    async def execute(self, models, input_data):
        # Phase 1: Parallel
        phase1_models = [models[0], models[1]]
        phase1_results = await self.parallel_execute(phase1_models, input_data)

        # Phase 2: Sequential (using phase 1 results)
        phase2_models = [models[2]]
        phase2_input = {**input_data, **phase1_results}
        phase2_results = await self.sequential_execute(phase2_models, phase2_input)

        return {**phase1_results, **phase2_results}
```

**Use Cases**:
- Multimodal pipelines
- Example: (text_emotion || speech_emotion) → fusion → crisis_detection

**Diagram**:
```
       ┌─ Text Emotion ─┐
Input ─┤                 ├─ Fusion ─ Crisis Detection ─ Result
       └─ Speech Emotion─┘
    (parallel)           (sequential)
```

---

## 5. Result Aggregator

**Location**: `backend/app/ml/pipeline/postprocessing/result_aggregator.py`

### **Purpose**
Combine outputs from multiple models into a unified response.

### **Responsibilities**

✅ **Collect Results**
- Gather outputs from all models
- Handle missing results (if model failed)

✅ **Resolve Conflicts**
- Different models may predict different emotions
- Apply fusion logic to resolve

✅ **Calculate Weighted Scores**
- Combine confidence scores
- Weight models based on reliability

✅ **Apply Business Rules**
- Trigger crisis protocol if risk_score >= 50
- Override emotion if crisis detected

✅ **Build Final Response**
- Create structured MLResponse object
- Add recommendations
- Include metadata

### **Key Methods**

```python
class ResultAggregator:
    def aggregate(
        self,
        model_results: Dict[str, ModelResult]
    ) -> MLResponse:
        """Combine all model results"""

    def fuse_emotions(
        self,
        text_emotion: EmotionResult,
        speech_emotion: EmotionResult
    ) -> EmotionResult:
        """Combine text and speech emotions"""

    def calculate_final_crisis_score(
        self,
        text_score: float,
        speech_score: float
    ) -> float:
        """Combine crisis scores"""

    def generate_recommendations(
        self,
        crisis_level: str,
        emotion: str
    ) -> List[str]:
        """Generate action recommendations"""
```

### **Aggregation Logic**

**Example: Multimodal Emotion Fusion**

```python
def fuse_emotions(self, text_result, speech_result):
    # Text: "anxiety" (confidence: 0.85)
    # Speech: "fear" (confidence: 0.92)

    # Strategy: Weighted average by confidence
    text_weight = 0.4
    speech_weight = 0.6  # Higher confidence → higher weight

    # Since "fear" has higher confidence, use it
    final_emotion = "fear"
    final_confidence = (0.85 * 0.4) + (0.92 * 0.6) = 0.89

    return EmotionResult(
        emotion="fear",
        confidence=0.89
    )
```

**Example: Crisis Score Calculation**

```python
def calculate_final_crisis_score(self, model_results):
    text_score = model_results["text_emotion_v1"].crisis_score
    audio_score = model_results["speech_emotion_v1"].crisis_score
    crisis_score = model_results["crisis_detection_v1"].crisis_score

    # Weighted combination
    final_score = (
        text_score * 0.3 +
        audio_score * 0.3 +
        crisis_score * 0.4
    )

    # Determine level
    if final_score >= 90:
        level = "critical"
    elif final_score >= 70:
        level = "high"
    elif final_score >= 50:
        level = "medium"
    else:
        level = "low"

    return final_score, level
```

---

## 6. Model Interfaces

**Location**: `backend/app/ml/model_interfaces/base_model.py`

### **Purpose**
Define consistent interface for all ML models.

### **Responsibilities**

✅ **Enforce Standard API**
- All models must implement `predict()` method
- Consistent input/output format
- Standardized error handling

✅ **Enable Model Swapping**
- Easy to replace one model with another
- Support for A/B testing

✅ **Support Testing**
- Easy to create mock models for testing
- Dependency injection

### **Base Model Interface**

```python
from abc import ABC, abstractmethod

class BaseModel(ABC):
    def __init__(self, config: dict):
        self.config = config
        self.model = None
        self.version = config.get("version", "1.0")

    @abstractmethod
    def load(self):
        """Load model weights from disk"""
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
        """Check if model is loaded"""
        return self.model is not None
```

### **Concrete Implementations**

**Text Emotion Model**:
```python
class TextEmotionModel(BaseModel):
    def load(self):
        self.model = joblib.load(self.config["model_path"])
        self.tokenizer = self._load_tokenizer()

    async def predict(self, input_data: dict) -> ModelResult:
        text = input_data["text"]

        # Preprocess
        tokens = self.tokenizer.encode(text)

        # Predict
        probabilities = self.model.predict_proba([tokens])[0]

        # Get top emotion
        emotion_idx = np.argmax(probabilities)
        emotion = self.emotion_labels[emotion_idx]
        confidence = probabilities[emotion_idx]

        return ModelResult(
            emotion=emotion,
            confidence=confidence,
            probabilities=dict(zip(self.emotion_labels, probabilities))
        )

    def get_info(self):
        return {
            "model_id": "text_emotion_v1",
            "version": self.version,
            "type": "text_emotion",
            "loaded": self.is_loaded()
        }
```

---

## 7. Multimodal Fusion

**Location**: `backend/app/ml/multimodal_fusion/fusion_strategies.py`

### **Purpose**
Combine text and audio predictions for multimodal input.

### **Responsibilities**

✅ **Fuse Predictions**
- Combine text emotion and speech emotion
- Resolve conflicts

✅ **Support Multiple Fusion Strategies**
- **Late Fusion**: Combine final predictions
- **Early Fusion**: Combine features before prediction
- **Hybrid Fusion**: Weighted combination

### **Fusion Strategies**

**1. Late Fusion (Decision-Level)**

```python
class LateFusion:
    def fuse(self, text_result, audio_result):
        # Weighted average based on confidence
        text_conf = text_result.confidence
        audio_conf = audio_result.confidence

        total_conf = text_conf + audio_conf
        text_weight = text_conf / total_conf
        audio_weight = audio_conf / total_conf

        # If emotions are same, boost confidence
        if text_result.emotion == audio_result.emotion:
            final_emotion = text_result.emotion
            final_confidence = max(text_conf, audio_conf) * 1.1
        else:
            # Use higher confidence prediction
            if text_conf > audio_conf:
                final_emotion = text_result.emotion
                final_confidence = text_conf
            else:
                final_emotion = audio_result.emotion
                final_confidence = audio_conf

        return EmotionResult(
            emotion=final_emotion,
            confidence=min(final_confidence, 1.0)
        )
```

**2. Early Fusion (Feature-Level)**

```python
class EarlyFusion:
    def fuse(self, text_features, audio_features):
        # Concatenate features
        combined_features = np.concatenate([text_features, audio_features])

        # Single model processes combined features
        prediction = self.fusion_model.predict(combined_features)

        return prediction
```

---

## 8. Pipeline Configuration

**Location**: `backend/app/ml/pipeline_configs/`

### **Purpose**
Centralized configuration for all pipelines.

### **Configuration Files**

**`text_pipeline_config.yaml`**:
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
  timeout: 5.0
  retry: 2

postprocessing:
  aggregation_strategy: "weighted_average"
  confidence_threshold: 0.7
```

---

## 9. RAG Components (Future)

**Location**: `backend/app/ml/rag/`

### **Components (Placeholders)**

**1. Retriever Interface**:
```python
class BaseRetriever(ABC):
    @abstractmethod
    async def retrieve(self, query: str, top_k: int) -> List[Document]:
        """Retrieve relevant documents"""
        pass
```

**2. Vector Store Interface**:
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

**3. Embedding Model**:
```python
class EmbeddingModel:
    def encode(self, text: str) -> np.ndarray:
        """Convert text to vector"""
        pass
```

---

## 📊 **Summary Table**

| Component | File | Responsibility |
|-----------|------|----------------|
| ML Pipeline Manager | `ml/pipeline/core/ml_pipeline_manager.py` | Main orchestrator, single entry point |
| Model Registry | `ml/pipeline/registry/model_registry.py` | Model lifecycle, lazy loading |
| Inference Router | `ml/pipeline/routers/inference_router.py` | Route to appropriate models |
| Execution Strategy | `ml/pipeline/orchestration/execution_strategy.py` | Sequential/parallel execution |
| Result Aggregator | `ml/pipeline/postprocessing/result_aggregator.py` | Combine model outputs |
| Base Model | `ml/model_interfaces/base_model.py` | Abstract model interface |
| Multimodal Fusion | `ml/multimodal_fusion/fusion_strategies.py` | Combine text + audio |
| Pipeline Config | `ml/pipeline_configs/*.yaml` | Configuration files |

---

**END OF COMPONENT RESPONSIBILITIES DOCUMENTATION**
