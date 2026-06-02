# AI-Powered Mental Health Crisis Detection Chatbot
## Complete Folder Structure Documentation

---

## 📁 ROOT STRUCTURE

```
mental-health-chatbot/
├── frontend/              # Flutter mobile application
├── backend/               # FastAPI Python backend
├── docs/                  # Project documentation
└── .github/workflows/     # CI/CD pipelines
```

---

## 🎨 FRONTEND (Flutter - Clean Architecture)

### Root Level
```
frontend/
├── lib/                   # Main source code
├── test/                  # Test files
├── assets/                # Static resources
└── .vscode/              # VS Code configurations
```

---

### 📂 **lib/core/** - Core Utilities & Configurations

```
lib/core/
├── config/               # App-wide configurations
│   ├── api_config.dart          # API base URLs, timeouts
│   ├── app_config.dart          # Environment settings
│   └── theme_config.dart        # App theme settings
│
├── constants/            # App constants
│   ├── api_endpoints.dart       # All API endpoint paths
│   ├── app_strings.dart         # Text constants
│   └── asset_paths.dart         # Asset file paths
│
├── error/                # Error handling
│   ├── exceptions.dart          # Custom exception classes
│   ├── failures.dart            # Failure types
│   └── error_handler.dart       # Global error handler
│
├── network/              # Network layer
│   ├── api_client.dart          # HTTP client wrapper
│   ├── network_info.dart        # Connectivity checker
│   └── interceptors.dart        # Auth/logging interceptors
│
└── utils/                # Utility functions
    ├── validators.dart          # Input validation
    ├── formatters.dart          # Data formatting
    └── date_utils.dart          # Date/time helpers
```

**Purpose**: Shared infrastructure code used across all features.

---

### 📂 **lib/features/** - Feature Modules (Clean Architecture)

Each feature follows **Clean Architecture** with three layers:
- **Data Layer**: API calls, models, repository implementations
- **Domain Layer**: Business logic, entities, use cases (pure Dart)
- **Presentation Layer**: UI, controllers/state management

#### **Feature: Auth**
```
lib/features/auth/
│
├── data/
│   ├── models/
│   │   ├── user_model.dart              # JSON ↔ Object mapping
│   │   └── auth_response_model.dart     # API response model
│   │
│   ├── datasources/
│   │   ├── auth_remote_datasource.dart  # API calls (login, register)
│   │   └── auth_local_datasource.dart   # Token storage (SharedPreferences)
│   │
│   └── repositories/
│       └── auth_repository_impl.dart    # Implementation of domain interface
│
├── domain/
│   ├── entities/
│   │   └── user.dart                    # Pure Dart user entity
│   │
│   ├── repositories/
│   │   └── auth_repository.dart         # Abstract interface
│   │
│   └── usecases/
│       ├── login_usecase.dart           # Login business logic
│       ├── register_usecase.dart        # Registration logic
│       └── logout_usecase.dart          # Logout logic
│
└── presentation/
    ├── pages/
    │   ├── login_page.dart              # Login screen
    │   └── register_page.dart           # Registration screen
    │
    ├── widgets/
    │   ├── auth_text_field.dart         # Custom input field
    │   └── auth_button.dart             # Custom button
    │
    └── controllers/
        └── auth_controller.dart         # State management (Provider/Bloc)
```

**Data Flow**:
```
UI → Controller → UseCase → Repository (Interface) → Repository (Impl) → DataSource → API
```

---

#### **Feature: Chat**
```
lib/features/chat/
│
├── data/
│   ├── models/
│   │   ├── message_model.dart           # Chat message model
│   │   └── chat_response_model.dart     # API response
│   │
│   ├── datasources/
│   │   ├── chat_remote_datasource.dart  # Send/receive messages
│   │   └── chat_local_datasource.dart   # Cache messages locally
│   │
│   └── repositories/
│       └── chat_repository_impl.dart
│
├── domain/
│   ├── entities/
│   │   ├── message.dart                 # Message entity
│   │   └── emotion_data.dart            # Emotion metadata
│   │
│   ├── repositories/
│   │   └── chat_repository.dart
│   │
│   └── usecases/
│       ├── send_message_usecase.dart
│       ├── get_chat_history_usecase.dart
│       └── analyze_emotion_usecase.dart
│
└── presentation/
    ├── pages/
    │   └── chat_page.dart               # Main chat interface
    │
    ├── widgets/
    │   ├── message_bubble.dart          # Chat message widget
    │   ├── emotion_indicator.dart       # Emotion display
    │   └── typing_indicator.dart        # "Bot is typing..."
    │
    └── controllers/
        └── chat_controller.dart         # Chat state management
```

---

#### **Feature: Voice Analysis**
```
lib/features/voice_analysis/
│
├── data/
│   ├── models/
│   │   ├── voice_analysis_model.dart    # Voice analysis result
│   │   └── audio_file_model.dart        # Audio metadata
│   │
│   ├── datasources/
│   │   └── voice_remote_datasource.dart # Upload & analyze audio
│   │
│   └── repositories/
│       └── voice_repository_impl.dart
│
├── domain/
│   ├── entities/
│   │   └── voice_analysis.dart          # Analysis result entity
│   │
│   ├── repositories/
│   │   └── voice_repository.dart
│   │
│   └── usecases/
│       ├── record_audio_usecase.dart
│       └── analyze_voice_usecase.dart
│
└── presentation/
    ├── pages/
    │   └── voice_analysis_page.dart
    │
    ├── widgets/
    │   ├── audio_recorder.dart          # Recording UI
    │   ├── waveform_visualizer.dart     # Audio visualization
    │   └── emotion_chart.dart           # Results display
    │
    └── controllers/
        └── voice_controller.dart
```

---

#### **Feature: Crisis Detection**
```
lib/features/crisis_detection/
│
├── data/
│   ├── models/
│   │   ├── crisis_event_model.dart      # Crisis event data
│   │   └── emergency_contact_model.dart # Emergency contacts
│   │
│   ├── datasources/
│   │   └── crisis_remote_datasource.dart
│   │
│   └── repositories/
│       └── crisis_repository_impl.dart
│
├── domain/
│   ├── entities/
│   │   ├── crisis_event.dart
│   │   └── support_resource.dart        # Helpline info
│   │
│   ├── repositories/
│   │   └── crisis_repository.dart
│   │
│   └── usecases/
│       ├── get_crisis_logs_usecase.dart
│       ├── trigger_emergency_alert_usecase.dart
│       └── get_support_resources_usecase.dart
│
└── presentation/
    ├── pages/
    │   ├── crisis_support_page.dart     # Emergency resources
    │   └── breathing_exercise_page.dart # Calming exercises
    │
    ├── widgets/
    │   ├── crisis_banner.dart           # Alert banner
    │   ├── emergency_button.dart        # Quick action button
    │   └── helpline_card.dart           # Helpline display
    │
    └── controllers/
        └── crisis_controller.dart
```

---

#### **Feature: Profile**
```
lib/features/profile/
│
├── data/
│   ├── models/
│   │   └── user_profile_model.dart
│   │
│   ├── datasources/
│   │   └── profile_remote_datasource.dart
│   │
│   └── repositories/
│       └── profile_repository_impl.dart
│
├── domain/
│   ├── entities/
│   │   └── user_profile.dart
│   │
│   ├── repositories/
│   │   └── profile_repository.dart
│   │
│   └── usecases/
│       ├── get_profile_usecase.dart
│       └── update_profile_usecase.dart
│
└── presentation/
    ├── pages/
    │   └── profile_page.dart
    │
    ├── widgets/
    │   └── profile_card.dart
    │
    └── controllers/
        └── profile_controller.dart
```

---

### 📂 **lib/shared/** - Shared Components Across Features

```
lib/shared/
│
├── data/
│   ├── models/
│   │   └── api_response_model.dart      # Generic API wrapper
│   │
│   ├── datasources/
│   │   └── base_datasource.dart         # Base API client
│   │
│   └── repositories/
│       └── base_repository_impl.dart    # Common repo logic
│
├── domain/
│   ├── entities/
│   │   └── base_entity.dart             # Base entity class
│   │
│   ├── repositories/
│   │   └── base_repository.dart
│   │
│   └── usecases/
│       └── base_usecase.dart            # UseCase abstract class
│
└── presentation/
    ├── widgets/
    │   ├── custom_button.dart           # Reusable button
    │   ├── loading_indicator.dart       # Loading spinner
    │   └── error_widget.dart            # Error display
    │
    └── controllers/
        └── base_controller.dart         # Base controller
```

---

### 📂 **assets/** - Static Resources

```
assets/
├── images/
│   ├── logo.png
│   ├── onboarding_1.png
│   └── placeholder_avatar.png
│
├── icons/
│   ├── chat_icon.svg
│   ├── voice_icon.svg
│   └── emergency_icon.svg
│
├── fonts/
│   ├── Roboto-Regular.ttf
│   └── Roboto-Bold.ttf
│
└── audio/
    └── notification_sound.mp3
```

---

### 📂 **test/** - Testing

```
test/
├── unit/                 # Unit tests (logic only)
│   ├── usecases/
│   └── repositories/
│
├── widget/               # Widget tests (UI components)
│   └── widgets/
│
└── integration/          # Integration tests (full flows)
    └── auth_flow_test.dart
```

---

## 🔧 BACKEND (FastAPI - Repository Pattern)

### Root Level
```
backend/
├── app/                  # Main application code
├── scripts/              # Utility scripts
├── logs/                 # Application logs
├── uploads/              # User-uploaded files
└── .vscode/             # VS Code settings
```

---

### 📂 **app/api/** - API Layer

```
app/api/
│
├── routes/               # Route definitions
│   ├── auth.py                  # /api/auth/* routes
│   ├── chat.py                  # /api/chat/* routes
│   ├── voice.py                 # /api/voice/* routes
│   ├── crisis.py                # /api/crisis/* routes
│   └── profile.py               # /api/profile/* routes
│
├── controllers/          # Request/response handling
│   ├── auth_controller.py       # Handle auth requests
│   ├── chat_controller.py       # Handle chat requests
│   ├── voice_controller.py      # Handle voice uploads
│   └── crisis_controller.py     # Handle crisis events
│
├── dependencies/         # Dependency injection
│   ├── auth.py                  # Get current user
│   ├── database.py              # Get DB session
│   └── services.py              # Service dependencies
│
└── middlewares/          # Request/response middlewares
    ├── auth_middleware.py       # JWT validation
    ├── logging_middleware.py    # Request logging
    └── error_middleware.py      # Error handling
```

**Request Flow**:
```
HTTP Request → Middleware → Route → Controller → Service → Repository → Database
```

---

### 📂 **app/core/** - Core Configurations

```
app/core/
│
├── config/
│   ├── settings.py              # Environment variables
│   ├── database_config.py       # DB connection settings
│   └── ml_config.py             # ML model paths/settings
│
├── security/
│   ├── jwt.py                   # JWT token generation
│   ├── password.py              # Password hashing
│   └── permissions.py           # Role-based access
│
├── logging/
│   ├── logger.py                # Logging setup
│   └── formatters.py            # Log formatting
│
└── exceptions/
    ├── custom_exceptions.py     # Custom error classes
    └── handlers.py              # Exception handlers
```

---

### 📂 **app/models/** - SQLAlchemy ORM Models

```
app/models/
├── user.py                      # User table
├── chat_message.py              # ChatMessage table
├── voice_record.py              # VoiceRecord table
├── crisis_log.py                # CrisisLog table
├── feedback.py                  # Feedback table
└── emergency_contact.py         # EmergencyContact table
```

**Example Structure**:
```python
# user.py
class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True)
    email = Column(String(255), unique=True)
    password_hash = Column(String(255))
    created_at = Column(DateTime)
```

---

### 📂 **app/schemas/** - Pydantic Schemas

```
app/schemas/
│
├── requests/             # Request validation schemas
│   ├── auth_schemas.py          # LoginRequest, RegisterRequest
│   ├── chat_schemas.py          # SendMessageRequest
│   └── voice_schemas.py         # VoiceAnalysisRequest
│
└── responses/            # Response schemas
    ├── auth_schemas.py          # LoginResponse, UserResponse
    ├── chat_schemas.py          # MessageResponse
    └── voice_schemas.py         # VoiceAnalysisResponse
```

---

### 📂 **app/repositories/** - Data Access Layer (Repository Pattern)

```
app/repositories/
├── base_repository.py           # Abstract base repository
├── user_repository.py           # User CRUD operations
├── chat_repository.py           # Chat message operations
├── voice_repository.py          # Voice record operations
├── crisis_repository.py         # Crisis log operations
└── feedback_repository.py       # Feedback operations
```

**Purpose**:
- Abstraction layer between services and database
- All database queries go through repositories
- Enables easier testing and mocking

**Example**:
```python
# chat_repository.py
class ChatRepository:
    def create_message(self, db: Session, message_data: dict):
        message = ChatMessage(**message_data)
        db.add(message)
        db.commit()
        return message

    def get_user_messages(self, db: Session, user_id: int):
        return db.query(ChatMessage).filter_by(user_id=user_id).all()
```

---

### 📂 **app/services/** - Business Logic Layer

```
app/services/
│
├── auth/
│   ├── auth_service.py          # Login, register, token refresh
│   └── password_service.py      # Password reset logic
│
├── chat/
│   └── chat_service.py          # Message processing, chat logic
│
├── voice/
│   └── voice_service.py         # Audio processing orchestration
│
├── crisis/
│   └── crisis_service.py        # Crisis event handling
│
├── ml_integration/
│   └── ml_service.py            # ML model orchestration
│
└── notification/
    └── notification_service.py  # Push notifications, emails, SMS
```

**Service Layer Responsibilities**:
- Business logic execution
- Orchestrate between repositories
- Call ML models
- Handle complex workflows

**Example Flow**:
```python
# chat_service.py
class ChatService:
    def process_message(self, user_id: int, message_text: str):
        # 1. Save message via repository
        message = chat_repo.create_message(...)

        # 2. Analyze emotion via ML service
        emotion = ml_service.analyze_text_emotion(message_text)

        # 3. Check for crisis
        crisis_score = ml_service.detect_crisis(message_text)

        # 4. If crisis, trigger alert
        if crisis_score > 50:
            crisis_service.handle_crisis(user_id, crisis_score)

        # 5. Return response
        return build_response(message, emotion, crisis_score)
```

---

### 📂 **app/ml/** - Machine Learning Modules

```
app/ml/
│
├── text_emotion/         # NLP Emotion Detection
│   ├── models/
│   │   ├── text_classifier.py       # Model class
│   │   └── model_loader.py          # Load pretrained model
│   │
│   ├── preprocessors/
│   │   ├── text_cleaner.py          # Text cleaning
│   │   └── tokenizer.py             # Tokenization
│   │
│   └── utils/
│       └── emotion_mapper.py        # Map predictions to emotions
│
├── speech_emotion/       # Speech Emotion Recognition
│   ├── models/
│   │   ├── audio_classifier.py      # Audio emotion model
│   │   └── model_loader.py
│   │
│   ├── preprocessors/
│   │   ├── audio_processor.py       # Audio preprocessing
│   │   └── feature_extractor.py     # MFCCs, spectrograms
│   │
│   └── utils/
│       └── audio_utils.py           # Audio file handling
│
├── crisis_detection/     # Crisis Risk Assessment
│   ├── models/
│   │   ├── crisis_model.py          # Crisis detection model
│   │   └── keyword_detector.py      # Keyword-based detection
│   │
│   ├── scoring/
│   │   ├── risk_scorer.py           # Calculate risk score (0-100)
│   │   └── threshold_manager.py     # Risk thresholds
│   │
│   └── utils/
│       └── pattern_analyzer.py      # Analyze message patterns
│
├── bias_detection/       # Bias Detection & Feedback
│   ├── models/
│   │   └── bias_detector.py         # Detect biased predictions
│   │
│   ├── feedback/
│   │   ├── feedback_collector.py    # Collect user feedback
│   │   └── bias_logger.py           # Log bias events
│   │
│   └── utils/
│       └── fairness_metrics.py      # Calculate fairness metrics
│
├── shared/               # Shared ML components
│   ├── vectorizers/
│   │   └── text_vectorizer.py       # TF-IDF, Word2Vec
│   │
│   ├── tokenizers/
│   │   └── custom_tokenizer.py      # Custom tokenization
│   │
│   └── encoders/
│       └── label_encoder.py         # Encode labels
│
├── training/             # Model Training
│   ├── datasets/
│   │   ├── emotion_dataset.csv
│   │   └── crisis_dataset.csv
│   │
│   ├── notebooks/
│   │   ├── emotion_training.ipynb
│   │   └── crisis_training.ipynb
│   │
│   └── experiments/
│       └── training_logs/
│
├── pretrained_models/    # Saved models
│   ├── text_emotion_model.pkl
│   ├── speech_emotion_model.h5
│   └── crisis_model.pkl
│
└── evaluation/           # Model evaluation
    ├── metrics.py               # Accuracy, F1, etc.
    └── model_evaluator.py       # Evaluate models
```

---

### 📂 **app/database/** - Database Configuration

```
app/database/
├── connection.py         # MySQL connection setup
├── base.py               # SQLAlchemy Base class
└── session.py            # Session management
```

---

### 📂 **app/utils/** - Utility Functions

```
app/utils/
├── date_utils.py         # Date/time helpers
├── file_utils.py         # File operations
└── validators.py         # Data validation
```

---

### 📂 **app/tests/** - Backend Tests

```
app/tests/
├── unit/                 # Unit tests
│   ├── test_services.py
│   └── test_repositories.py
│
├── integration/          # Integration tests
│   └── test_api_flow.py
│
└── e2e/                  # End-to-end tests
    └── test_chat_flow.py
```

---

### 📂 **scripts/** - Utility Scripts

```
scripts/
├── deployment/
│   ├── deploy.sh                # Deployment script
│   └── setup_env.sh             # Environment setup
│
├── migrations/
│   └── run_migrations.py        # Database migrations
│
└── data_processing/
    ├── preprocess_datasets.py   # Clean ML datasets
    └── generate_fake_data.py    # Generate test data
```

---

### 📂 **uploads/** - User Uploads

```
uploads/
├── audio/                # Voice recordings
│   └── user_123_recording.wav
│
└── images/               # Profile pictures
    └── user_123_avatar.jpg
```

---

## 📚 DOCUMENTATION

```
docs/
│
├── architecture/
│   ├── FOLDER_STRUCTURE.txt         # This file
│   ├── DATA_FLOW.txt                # Data flow diagrams
│   └── CLEAN_ARCHITECTURE.md        # Architecture guide
│
├── api/
│   ├── API_SPECIFICATION.md         # API documentation
│   └── POSTMAN_COLLECTION.json      # API testing
│
├── database/
│   ├── SCHEMA.md                    # Database schema
│   └── ERD.png                      # Entity-relationship diagram
│
├── ml_models/
│   ├── TEXT_EMOTION_MODEL.md        # Text emotion docs
│   ├── SPEECH_EMOTION_MODEL.md      # Speech emotion docs
│   ├── CRISIS_DETECTION.md          # Crisis model docs
│   └── BIAS_DETECTION.md            # Bias detection docs
│
└── deployment/
    ├── DEPLOYMENT_GUIDE.md          # Deployment instructions
    └── ENVIRONMENT_SETUP.md         # Environment setup
```

---

## 🔄 CI/CD

```
.github/workflows/
├── frontend_ci.yml       # Flutter CI/CD pipeline
├── backend_ci.yml        # FastAPI CI/CD pipeline
└── deploy.yml            # Deployment workflow
```

---

## 📊 DATABASE SCHEMA (MySQL)

### Tables:

1. **users**
   - id, email, password_hash, full_name, created_at, updated_at

2. **chat_messages**
   - id, user_id (FK), message_text, sender_type (user/bot), emotion_detected,
     crisis_level, timestamp

3. **voice_records**
   - id, user_id (FK), audio_file_path, duration, emotion_detected,
     crisis_level, analyzed_at

4. **crisis_logs**
   - id, user_id (FK), event_type, risk_score, message_id (FK),
     voice_record_id (FK), triggered_at, resolved_at

5. **emergency_contacts**
   - id, user_id (FK), contact_name, phone_number, relationship,
     notify_on_crisis (boolean)

6. **feedback**
   - id, user_id (FK), model_type (text/speech/crisis), predicted_emotion,
     actual_emotion, bias_reported (boolean), feedback_text, created_at

---

## 🎯 KEY PRINCIPLES

### Flutter (Frontend)
✅ **Clean Architecture** with strict layer separation
✅ **Repository Pattern** for all data operations
✅ **No direct API calls** in UI layer
✅ **Dependency Injection** for testability
✅ **Feature-based** folder structure

### FastAPI (Backend)
✅ **Repository Pattern** for database access
✅ **Service Layer** for business logic
✅ **SQLAlchemy ORM** for database operations
✅ **Pydantic** for request/response validation
✅ **Separation of concerns** (API → Service → Repository → DB)

### Machine Learning
✅ **Modular ML models** (text, speech, crisis, bias)
✅ **Preprocessing pipelines** for each model
✅ **Bias detection** integrated into predictions
✅ **Training notebooks** for reproducibility

---

## 📈 SCALABILITY CONSIDERATIONS

- **Microservices-ready**: Each ML module can be separated into its own service
- **Horizontal scaling**: Stateless services enable easy scaling
- **Caching layer**: Redis can be added for frequently accessed data
- **Load balancing**: Backend can be load-balanced across multiple instances
- **Database sharding**: User data can be sharded by user_id for large scale

---

## 🔐 SECURITY

- JWT-based authentication
- Password hashing (bcrypt)
- Input validation (Pydantic)
- SQL injection prevention (ORM)
- Rate limiting on API endpoints
- HTTPS enforcement in production
- Sensitive data encryption

---

**END OF FOLDER STRUCTURE DOCUMENTATION**
