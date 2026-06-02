# Simplified MVP ML Architecture
## Clean, Implementable Design for Final Year Project

**Version**: 3.0 (Simplified MVP)
**Date**: 2026-06-02

---

## 🎯 **Why Simplify?**

### **Problems with Previous Architecture (v2.0)**
❌ **41 directories** - Too complex to implement in FYP timeframe
❌ **Over-engineered** - RAG, multimodal fusion, orchestration engines
❌ **Hard to debug** - Too many abstraction layers
❌ **Overkill for MVP** - More suited for production at scale, not academic project

### **Goals of Simplified MVP**
✅ **Easy to implement** - Can build in reasonable timeframe
✅ **Easy to debug** - Simple flow, fewer components
✅ **Still impressive** - Demonstrates clean architecture principles
✅ **Scalable foundation** - Can extend later if needed
✅ **Academic-friendly** - Easy to explain in presentation/report

---

## 📊 **Architecture Comparison**

### **❌ OLD (Over-Engineered - v2.0)**
```
Service Layer
      ↓
ML Pipeline Manager
      ↓
Inference Router (complex routing logic)
      ↓
Execution Strategy (parallel/sequential orchestration)
      ↓
Model Registry
      ↓
Individual Models
      ↓
Multimodal Fusion Layer
      ↓
Result Aggregator
      ↓
Response Builder
      ↓
RAG Pipeline (vector DB, embeddings, retrieval)
```
**Total Components**: 15+ classes, 41 directories

---

### **✅ NEW (Simplified MVP - v3.0)**
```
Service Layer
      ↓
ML Pipeline Manager (SINGLE ORCHESTRATOR)
      ↓
Model Registry (lazy loading)
      ↓
Models (text_emotion, crisis_detection)
      ↓
Direct Response
```
**Total Components**: 4 classes, ~8 directories

---

## 📁 **New Simplified Folder Structure**

```
backend/app/ml/
│
├── pipeline/
│   └── ml_pipeline_manager.py          # SINGLE orchestrator (200-300 lines)
│
├── registry/
│   └── model_registry.py               # Model registry with lazy loading
│
├── models/
│   ├── __init__.py
│   ├── base_model.py                   # Abstract base class
│   ├── text_emotion_model.py           # Text emotion detection
│   └── crisis_detection_model.py       # Crisis risk scoring
│
├── utils/
│   ├── __init__.py
│   ├── text_preprocessing.py           # Text cleaning, tokenization
│   └── response_builder.py             # Build final response
│
├── config/
│   └── model_config.py                 # Model paths and settings
│
└── pretrained_models/
    ├── text_emotion.pkl                # Saved text emotion model
    └── crisis_detector.pkl             # Saved crisis model
```

**Total Directories**: ~8 (down from 41)
**Total Core Files**: ~10 (down from 30+)

---

## 🗂️ **What Was Removed**

### **Removed Completely**
❌ `ml/rag/` - No vector DB, embeddings, retrieval (too complex for MVP)
❌ `ml/multimodal_fusion/` - No audio processing (focus on text only)
❌ `ml/pipeline/routers/` - No routing layer (simple logic in manager)
❌ `ml/pipeline/orchestration/` - No execution strategies (just sequential)
❌ `ml/pipeline/postprocessing/` - No separate aggregator (inline in manager)
❌ `ml/speech_emotion/` - No audio models (text-only MVP)
❌ `ml/bias_detection/` - Can add later if time permits
❌ `ml/model_interfaces/` - Simplified to single base_model.py
❌ `ml/pipeline_configs/` - Use simple Python config file instead

### **Why Remove These?**
- **RAG**: Too complex, requires vector DB setup, embedding models, retrieval logic
- **Multimodal**: Speech processing adds complexity (audio preprocessing, feature extraction)
- **Routers/Orchestration**: Over-engineered for 2 models
- **Bias Detection**: Nice-to-have, not core to crisis detection

---

## 🔧 **Core Components (Simplified)**

### **1. ML Pipeline Manager** (SINGLE FILE)

**Location**: `ml/pipeline/ml_pipeline_manager.py`

**Responsibilities**:
- Accept text input from service layer
- Load models via registry (lazy loading)
- Run models sequentially (text_emotion → crisis_detection)
- Combine results
- Return unified response

**Simplified Logic**:
```python
class MLPipelineManager:
    def __init__(self):
        self.registry = ModelRegistry()
        self._register_models()

    def _register_models(self):
        """Register all models at startup"""
        self.registry.register(
            "text_emotion",
            TextEmotionModel,
            config={"model_path": "ml/pretrained_models/text_emotion.pkl"}
        )
        self.registry.register(
            "crisis_detection",
            CrisisDetectionModel,
            config={"model_path": "ml/pretrained_models/crisis_detector.pkl"}
        )

    async def process_text(self, text: str, user_context: dict = None) -> dict:
        """
        Main entry point for text processing

        Args:
            text: User input text
            user_context: Optional user metadata

        Returns:
            Combined ML response
        """
        # 1. Preprocess text
        cleaned_text = self._preprocess(text)

        # 2. Get emotion detection model
        emotion_model = self.registry.get_model("text_emotion")
        emotion_result = await emotion_model.predict(cleaned_text)

        # 3. Get crisis detection model
        crisis_model = self.registry.get_model("crisis_detection")
        crisis_result = await crisis_model.predict(
            text=cleaned_text,
            emotion=emotion_result["emotion"]  # Pass emotion to crisis model
        )

        # 4. Combine results
        response = self._build_response(emotion_result, crisis_result)

        return response

    def _preprocess(self, text: str) -> str:
        """Simple text preprocessing"""
        from ml.utils.text_preprocessing import clean_text
        return clean_text(text)

    def _build_response(self, emotion_result: dict, crisis_result: dict) -> dict:
        """Combine model outputs into single response"""
        return {
            "emotion": emotion_result["emotion"],
            "emotion_confidence": emotion_result["confidence"],
            "crisis_level": crisis_result["level"],
            "crisis_score": crisis_result["score"],
            "recommendations": self._generate_recommendations(crisis_result),
            "support_resources": self._get_resources(crisis_result["level"])
        }

    def _generate_recommendations(self, crisis_result: dict) -> list:
        """Generate action recommendations based on crisis level"""
        level = crisis_result["level"]

        if level == "critical":
            return [
                "contact_emergency_services",
                "alert_emergency_contacts",
                "show_crisis_helplines"
            ]
        elif level == "high":
            return [
                "alert_emergency_contacts",
                "breathing_exercises",
                "crisis_helplines"
            ]
        elif level == "medium":
            return [
                "breathing_exercises",
                "grounding_techniques",
                "self_care_tips"
            ]
        else:
            return ["continue_conversation"]

    def _get_resources(self, crisis_level: str) -> list:
        """Get support resources based on crisis level"""
        resources = []

        if crisis_level in ["critical", "high"]:
            resources.append({
                "name": "National Suicide Prevention Lifeline",
                "phone": "988",
                "available": "24/7"
            })
            resources.append({
                "name": "Crisis Text Line",
                "text": "HELLO to 741741"
            })

        return resources
```

**Total Lines**: ~150-200 (manageable and readable)

---

### **2. Model Registry**

**Location**: `ml/registry/model_registry.py`

**Responsibilities**:
- Register models at startup
- Lazy load models (load only when needed)
- Cache loaded models

**Simplified Implementation**:
```python
class ModelRegistry:
    """Singleton model registry with lazy loading"""

    _instance = None
    _models = {}
    _loaded_instances = {}

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

    def register(self, model_id: str, model_class, config: dict):
        """Register a model (without loading it)"""
        self._models[model_id] = {
            "class": model_class,
            "config": config
        }

    def get_model(self, model_id: str):
        """Get model instance (lazy load if not cached)"""
        # Return cached instance if available
        if model_id in self._loaded_instances:
            return self._loaded_instances[model_id]

        # Load model on first access
        if model_id not in self._models:
            raise ValueError(f"Model {model_id} not registered")

        model_info = self._models[model_id]
        model_class = model_info["class"]
        config = model_info["config"]

        # Instantiate and load model
        model_instance = model_class(config)
        model_instance.load()

        # Cache for future use
        self._loaded_instances[model_id] = model_instance

        return model_instance
```

**Total Lines**: ~40-50

---

### **3. Base Model Interface**

**Location**: `ml/models/base_model.py`

```python
from abc import ABC, abstractmethod

class BaseModel(ABC):
    """Abstract base class for all ML models"""

    def __init__(self, config: dict):
        self.config = config
        self.model = None

    @abstractmethod
    def load(self):
        """Load model weights from disk"""
        pass

    @abstractmethod
    async def predict(self, **kwargs) -> dict:
        """Run inference and return predictions"""
        pass
```

**Total Lines**: ~15-20

---

### **4. Text Emotion Model**

**Location**: `ml/models/text_emotion_model.py`

```python
import joblib
import numpy as np
from .base_model import BaseModel

class TextEmotionModel(BaseModel):
    """Text emotion detection using pre-trained classifier"""

    EMOTIONS = ["sadness", "joy", "anger", "fear", "neutral"]

    def load(self):
        """Load model and vectorizer"""
        self.model = joblib.load(self.config["model_path"])
        # Assuming model has built-in vectorizer or we load separately
        self.vectorizer = self.model.named_steps.get("vectorizer")

    async def predict(self, text: str) -> dict:
        """
        Predict emotion from text

        Args:
            text: Cleaned text input

        Returns:
            {
                "emotion": str,
                "confidence": float,
                "probabilities": dict
            }
        """
        # Vectorize text
        features = self.vectorizer.transform([text])

        # Predict probabilities
        probabilities = self.model.predict_proba(features)[0]

        # Get top emotion
        top_idx = np.argmax(probabilities)
        emotion = self.EMOTIONS[top_idx]
        confidence = probabilities[top_idx]

        return {
            "emotion": emotion,
            "confidence": float(confidence),
            "probabilities": {
                emotion: float(prob)
                for emotion, prob in zip(self.EMOTIONS, probabilities)
            }
        }
```

**Total Lines**: ~50-60

---

### **5. Crisis Detection Model**

**Location**: `ml/models/crisis_detection_model.py`

```python
import joblib
from .base_model import BaseModel

class CrisisDetectionModel(BaseModel):
    """Crisis detection using keyword-based + ML approach"""

    CRISIS_KEYWORDS = [
        "suicide", "kill myself", "end my life", "hopeless",
        "want to die", "no reason to live", "self-harm"
    ]

    def load(self):
        """Load crisis detection model"""
        self.model = joblib.load(self.config["model_path"])

    async def predict(self, text: str, emotion: str = None) -> dict:
        """
        Predict crisis risk

        Args:
            text: Input text
            emotion: Detected emotion (optional, used as feature)

        Returns:
            {
                "score": float (0-100),
                "level": str (low/medium/high/critical),
                "keywords_detected": list
            }
        """
        # 1. Keyword-based detection
        keywords_found = [kw for kw in self.CRISIS_KEYWORDS if kw in text.lower()]
        keyword_score = min(len(keywords_found) * 20, 50)  # Max 50 from keywords

        # 2. ML model prediction (trained on crisis dataset)
        features = self._extract_features(text, emotion)
        ml_score = self.model.predict_proba([features])[0][1] * 50  # Max 50 from ML

        # 3. Combine scores
        total_score = keyword_score + ml_score

        # 4. Determine risk level
        if total_score >= 80:
            level = "critical"
        elif total_score >= 60:
            level = "high"
        elif total_score >= 40:
            level = "medium"
        else:
            level = "low"

        return {
            "score": float(total_score),
            "level": level,
            "keywords_detected": keywords_found
        }

    def _extract_features(self, text: str, emotion: str) -> list:
        """Extract features for ML model"""
        features = []

        # Text length
        features.append(len(text.split()))

        # Emotion encoding (if provided)
        emotion_map = {"sadness": 1, "fear": 2, "anger": 3, "joy": 0, "neutral": 0}
        features.append(emotion_map.get(emotion, 0))

        # Negation count
        negations = ["no", "not", "never", "nothing", "nobody"]
        features.append(sum(1 for word in text.lower().split() if word in negations))

        return features
```

**Total Lines**: ~80-100

---

## 🔄 **Simplified Data Flow**

### **Complete Flow (Text Message)**

```
┌────────────────────────────────────────────────────────────┐
│  USER INPUT: "I feel hopeless and don't want to live"    │
└────────────────────────────────────────────────────────────┘
                          ↓
┌────────────────────────────────────────────────────────────┐
│  STEP 1: ChatService.process_message()                    │
│  - Save message to database                               │
│  - Call ML Pipeline Manager                               │
└────────────────────────────────────────────────────────────┘
                          ↓
        ml_pipeline.process_text(text, user_context)
                          ↓
┌────────────────────────────────────────────────────────────┐
│  STEP 2: MLPipelineManager.process_text()                 │
│  - Preprocess text (clean, lowercase)                     │
└────────────────────────────────────────────────────────────┘
                          ↓
┌────────────────────────────────────────────────────────────┐
│  STEP 3: Get Text Emotion Model (Lazy Load)               │
│  - registry.get_model("text_emotion")                     │
│  - IF NOT LOADED: Load from disk + cache                  │
│  - IF LOADED: Return cached instance                      │
└────────────────────────────────────────────────────────────┘
                          ↓
┌────────────────────────────────────────────────────────────┐
│  STEP 4: TextEmotionModel.predict(text)                   │
│  - Vectorize text                                         │
│  - Run ML model                                           │
│  - Return: {"emotion": "sadness", "confidence": 0.92}     │
└────────────────────────────────────────────────────────────┘
                          ↓
┌────────────────────────────────────────────────────────────┐
│  STEP 5: Get Crisis Detection Model (Lazy Load)           │
│  - registry.get_model("crisis_detection")                 │
└────────────────────────────────────────────────────────────┘
                          ↓
┌────────────────────────────────────────────────────────────┐
│  STEP 6: CrisisDetectionModel.predict(text, emotion)      │
│  - Detect crisis keywords: ["hopeless", "don't want..."]  │
│  - Run ML crisis model                                    │
│  - Combine scores: keyword_score + ml_score = 95          │
│  - Return: {"score": 95, "level": "critical"}            │
└────────────────────────────────────────────────────────────┘
                          ↓
┌────────────────────────────────────────────────────────────┐
│  STEP 7: MLPipelineManager._build_response()              │
│  - Combine emotion + crisis results                       │
│  - Generate recommendations (based on crisis level)       │
│  - Add support resources (hotlines)                       │
└────────────────────────────────────────────────────────────┘
                          ↓
┌────────────────────────────────────────────────────────────┐
│  FINAL RESPONSE:                                          │
│  {                                                        │
│    "emotion": "sadness",                                  │
│    "emotion_confidence": 0.92,                            │
│    "crisis_level": "critical",                            │
│    "crisis_score": 95,                                    │
│    "recommendations": [                                   │
│      "contact_emergency_services",                        │
│      "alert_emergency_contacts",                          │
│      "show_crisis_helplines"                              │
│    ],                                                     │
│    "support_resources": [                                 │
│      {"name": "Suicide Prevention Lifeline", ...}         │
│    ]                                                      │
│  }                                                        │
└────────────────────────────────────────────────────────────┘
                          ↓
┌────────────────────────────────────────────────────────────┐
│  STEP 8: ChatService receives response                    │
│  - IF crisis_level == "critical":                         │
│      → Trigger CrisisService.handle_crisis()              │
│      → Log to crisis_logs table                           │
│      → Send alerts to emergency contacts                  │
│  - Build chatbot response                                 │
│  - Return to Flutter app                                  │
└────────────────────────────────────────────────────────────┘
```

**Total Steps**: 8 (down from 16+)
**Total Components**: 4 classes (down from 15+)

---

## 💻 **Service Layer Integration**

### **How ChatService Uses ML Pipeline**

```python
# app/services/chat/chat_service.py

from ml.pipeline.ml_pipeline_manager import MLPipelineManager

class ChatService:
    def __init__(self):
        self.ml_pipeline = MLPipelineManager()
        self.chat_repo = ChatRepository()
        self.crisis_service = CrisisService()

    async def process_message(self, user_id: int, message_text: str):
        """Process user message with ML analysis"""

        # 1. Save user message to database
        message = self.chat_repo.create_message(
            user_id=user_id,
            text=message_text,
            sender_type="user"
        )

        # 2. Run ML analysis (SINGLE CALL)
        ml_result = await self.ml_pipeline.process_text(
            text=message_text,
            user_context={"user_id": user_id}
        )

        # 3. Handle crisis if detected
        if ml_result["crisis_level"] in ["high", "critical"]:
            await self.crisis_service.handle_crisis(
                user_id=user_id,
                crisis_data=ml_result
            )

        # 4. Generate chatbot response
        bot_response = self._generate_bot_response(ml_result)

        # 5. Save bot message
        self.chat_repo.create_message(
            user_id=user_id,
            text=bot_response["message"],
            sender_type="bot",
            emotion_detected=ml_result["emotion"],
            crisis_level=ml_result["crisis_level"]
        )

        # 6. Return response
        return {
            "message": bot_response,
            "ml_analysis": ml_result
        }
```

**Clean**: Service layer has NO ML logic, just orchestrates business logic

---

## 📊 **Comparison Table**

| Aspect | Old (v2.0) | New MVP (v3.0) | Improvement |
|--------|------------|----------------|-------------|
| **Directories** | 41 | 8 | **81% reduction** |
| **Core Classes** | 15+ | 4 | **73% reduction** |
| **Total LOC (ML)** | ~3000+ | ~500 | **83% reduction** |
| **Complexity** | High | Low | ✅ Easy to implement |
| **Debug Time** | Hard | Easy | ✅ Simple flow |
| **Implementation Time** | 4-6 weeks | 1-2 weeks | ✅ **Faster** |
| **Still Scalable?** | Yes | Yes | ✅ Can extend later |
| **Academic Quality** | Overkill | Appropriate | ✅ **Better for FYP** |

---

## 🎓 **Why This MVP is Better for FYP**

### **1. Implementable in Timeframe**
- **Old**: 4-6 weeks to implement all layers
- **New**: 1-2 weeks for core functionality
- **Benefit**: More time for testing, documentation, presentation prep

### **2. Easy to Debug**
- **Old**: Bug could be in 15+ different components
- **New**: Only 4 core classes to check
- **Benefit**: Faster debugging, less frustration

### **3. Clear Architecture**
- **Old**: Hard to explain all layers in presentation
- **New**: Simple diagram fits on one slide
- **Benefit**: Easier to present to examiners

### **4. Still Demonstrates Skills**
- Clean Architecture ✅ (separation of concerns)
- Design Patterns ✅ (Singleton, Factory, Strategy)
- Async Programming ✅ (async/await)
- Lazy Loading ✅ (performance optimization)
- Scalability ✅ (can add models easily)

### **5. Room for Extensions**
If you finish early, you can add:
- Bias detection model (simple addition)
- Better preprocessing (more features)
- Model versioning (v1, v2)
- Caching layer (Redis)

But core system works WITHOUT these.

---

## 🚀 **Implementation Checklist**

### **Phase 1: Core Setup (Week 1)**
- [ ] Create simplified folder structure
- [ ] Implement BaseModel interface
- [ ] Implement ModelRegistry
- [ ] Implement MLPipelineManager (basic version)

### **Phase 2: Models (Week 2)**
- [ ] Train/integrate TextEmotionModel
- [ ] Train/integrate CrisisDetectionModel
- [ ] Test models individually

### **Phase 3: Integration (Week 3)**
- [ ] Integrate ML Pipeline with ChatService
- [ ] Test end-to-end flow
- [ ] Handle edge cases

### **Phase 4: Polish (Week 4)**
- [ ] Add logging
- [ ] Add error handling
- [ ] Write tests
- [ ] Documentation

---

## 📝 **Summary**

### **What You're Building**
A **clean, simple ML pipeline** that:
- Accepts text input
- Runs 2 ML models (emotion + crisis detection)
- Returns combined results
- Easy to implement, debug, and present

### **What You're NOT Building**
- RAG system with vector databases
- Multimodal audio processing
- Complex orchestration engines
- Microservices architecture

### **Why This is Perfect for FYP**
✅ **Demonstrates** clean architecture principles
✅ **Implementable** in realistic timeframe
✅ **Debuggable** when things go wrong
✅ **Impressive** enough for academic evaluation
✅ **Extensible** if you have extra time

---

**This is a PRODUCTION-QUALITY MVP that you can actually build and demonstrate successfully.**

---

**END OF SIMPLIFIED MVP ARCHITECTURE**
