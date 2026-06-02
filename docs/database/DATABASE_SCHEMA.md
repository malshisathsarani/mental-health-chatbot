# Database Schema Documentation
## AI-Powered Mental Health Crisis Detection Chatbot

**Database**: MySQL
**ORM**: SQLAlchemy (Python Backend)

---

## 📊 Entity Relationship Overview

```
┌──────────────┐         ┌──────────────────┐         ┌──────────────────┐
│    users     │────1:N──│  chat_messages   │────1:N──│   crisis_logs    │
└──────────────┘         └──────────────────┘         └──────────────────┘
       │                                                        │
       │                                                        │
       │1:N                                                     │
       │                                                        │
┌──────────────────┐                                   ┌──────────────────┐
│  voice_records   │                                   │    feedback      │
└──────────────────┘                                   └──────────────────┘
       │
       │1:N
       │
┌──────────────────────┐
│  emergency_contacts  │
└──────────────────────┘
```

---

## 📋 Table Definitions

### 1. **users**

**Description**: Stores user account information

| Column          | Type          | Constraints                          | Description                      |
|-----------------|---------------|--------------------------------------|----------------------------------|
| id              | INT           | PRIMARY KEY, AUTO_INCREMENT          | Unique user identifier           |
| email           | VARCHAR(255)  | UNIQUE, NOT NULL                     | User email (login)               |
| password_hash   | VARCHAR(255)  | NOT NULL                             | Bcrypt hashed password           |
| full_name       | VARCHAR(255)  | NOT NULL                             | User's full name                 |
| date_of_birth   | DATE          | NULL                                 | Date of birth                    |
| gender          | ENUM          | ('male', 'female', 'other', 'prefer_not_to_say') | User gender |
| phone_number    | VARCHAR(20)   | NULL                                 | Contact number                   |
| profile_picture | VARCHAR(500)  | NULL                                 | Profile image path               |
| is_active       | BOOLEAN       | DEFAULT TRUE                         | Account status                   |
| is_verified     | BOOLEAN       | DEFAULT FALSE                        | Email verification status        |
| created_at      | DATETIME      | DEFAULT CURRENT_TIMESTAMP            | Account creation timestamp       |
| updated_at      | DATETIME      | ON UPDATE CURRENT_TIMESTAMP          | Last update timestamp            |

**Indexes**:
- `idx_email` on `email`
- `idx_is_active` on `is_active`

---

### 2. **chat_messages**

**Description**: Stores all chat messages (user & bot)

| Column             | Type          | Constraints                          | Description                      |
|--------------------|---------------|--------------------------------------|----------------------------------|
| id                 | INT           | PRIMARY KEY, AUTO_INCREMENT          | Message ID                       |
| user_id            | INT           | FOREIGN KEY (users.id), NOT NULL     | User who sent/received message   |
| message_text       | TEXT          | NOT NULL                             | Message content                  |
| sender_type        | ENUM          | ('user', 'bot'), NOT NULL            | Who sent the message             |
| emotion_detected   | VARCHAR(50)   | NULL                                 | Detected emotion (sadness, joy, etc.) |
| emotion_confidence | DECIMAL(5,2)  | NULL                                 | Confidence score (0-100)         |
| crisis_level       | ENUM          | ('none', 'low', 'medium', 'high', 'critical'), DEFAULT 'none' | Risk level |
| crisis_score       | DECIMAL(5,2)  | NULL                                 | Numerical crisis score (0-100)   |
| metadata           | JSON          | NULL                                 | Additional analysis data         |
| timestamp          | DATETIME      | DEFAULT CURRENT_TIMESTAMP            | Message timestamp                |

**Indexes**:
- `idx_user_id` on `user_id`
- `idx_timestamp` on `timestamp`
- `idx_crisis_level` on `crisis_level`

**Foreign Keys**:
- `user_id` REFERENCES `users(id)` ON DELETE CASCADE

---

### 3. **voice_records**

**Description**: Stores voice recording metadata and analysis results

| Column             | Type          | Constraints                          | Description                      |
|--------------------|---------------|--------------------------------------|----------------------------------|
| id                 | INT           | PRIMARY KEY, AUTO_INCREMENT          | Record ID                        |
| user_id            | INT           | FOREIGN KEY (users.id), NOT NULL     | User who uploaded audio          |
| audio_file_path    | VARCHAR(500)  | NOT NULL                             | Path to audio file               |
| file_size          | INT           | NOT NULL                             | File size in bytes               |
| duration           | DECIMAL(10,2) | NOT NULL                             | Audio duration (seconds)         |
| format             | VARCHAR(10)   | NOT NULL                             | Audio format (wav, mp3, etc.)    |
| emotion_detected   | VARCHAR(50)   | NULL                                 | Detected emotion                 |
| emotion_confidence | DECIMAL(5,2)  | NULL                                 | Confidence score (0-100)         |
| crisis_level       | ENUM          | ('none', 'low', 'medium', 'high', 'critical'), DEFAULT 'none' | Risk level |
| crisis_score       | DECIMAL(5,2)  | NULL                                 | Numerical crisis score (0-100)   |
| audio_features     | JSON          | NULL                                 | MFCCs, spectrograms, etc.        |
| transcription      | TEXT          | NULL                                 | Speech-to-text result            |
| analyzed_at        | DATETIME      | NULL                                 | Analysis completion time         |
| uploaded_at        | DATETIME      | DEFAULT CURRENT_TIMESTAMP            | Upload timestamp                 |

**Indexes**:
- `idx_user_id` on `user_id`
- `idx_analyzed_at` on `analyzed_at`
- `idx_crisis_level` on `crisis_level`

**Foreign Keys**:
- `user_id` REFERENCES `users(id)` ON DELETE CASCADE

---

### 4. **crisis_logs**

**Description**: Logs all crisis events and alerts

| Column             | Type          | Constraints                          | Description                      |
|--------------------|---------------|--------------------------------------|----------------------------------|
| id                 | INT           | PRIMARY KEY, AUTO_INCREMENT          | Crisis event ID                  |
| user_id            | INT           | FOREIGN KEY (users.id), NOT NULL     | User in crisis                   |
| event_type         | ENUM          | ('text', 'voice', 'manual'), NOT NULL | Source of crisis detection      |
| risk_score         | DECIMAL(5,2)  | NOT NULL                             | Risk score (0-100)               |
| risk_level         | ENUM          | ('low', 'medium', 'high', 'critical'), NOT NULL | Crisis severity |
| message_id         | INT           | FOREIGN KEY (chat_messages.id), NULL | Related chat message             |
| voice_record_id    | INT           | FOREIGN KEY (voice_records.id), NULL | Related voice record             |
| keywords_detected  | JSON          | NULL                                 | List of crisis keywords found    |
| alert_sent         | BOOLEAN       | DEFAULT FALSE                        | Alert notification sent          |
| emergency_contacted| BOOLEAN       | DEFAULT FALSE                        | Emergency contacts notified      |
| support_provided   | TEXT          | NULL                                 | Resources/actions provided       |
| triggered_at       | DATETIME      | DEFAULT CURRENT_TIMESTAMP            | When crisis was detected         |
| resolved_at        | DATETIME      | NULL                                 | When crisis was resolved         |
| resolved_by        | ENUM          | ('self', 'therapist', 'emergency', NULL) | How crisis was resolved |
| notes              | TEXT          | NULL                                 | Additional notes                 |

**Indexes**:
- `idx_user_id` on `user_id`
- `idx_triggered_at` on `triggered_at`
- `idx_risk_level` on `risk_level`
- `idx_resolved_at` on `resolved_at`

**Foreign Keys**:
- `user_id` REFERENCES `users(id)` ON DELETE CASCADE
- `message_id` REFERENCES `chat_messages(id)` ON DELETE SET NULL
- `voice_record_id` REFERENCES `voice_records(id)` ON DELETE SET NULL

---

### 5. **emergency_contacts**

**Description**: Stores user's emergency contact information

| Column             | Type          | Constraints                          | Description                      |
|--------------------|---------------|--------------------------------------|----------------------------------|
| id                 | INT           | PRIMARY KEY, AUTO_INCREMENT          | Contact ID                       |
| user_id            | INT           | FOREIGN KEY (users.id), NOT NULL     | User who added contact           |
| contact_name       | VARCHAR(255)  | NOT NULL                             | Contact's name                   |
| relationship       | VARCHAR(100)  | NULL                                 | Relationship (parent, friend)    |
| phone_number       | VARCHAR(20)   | NOT NULL                             | Contact phone number             |
| email              | VARCHAR(255)  | NULL                                 | Contact email                    |
| notify_on_crisis   | BOOLEAN       | DEFAULT TRUE                         | Send alerts to this contact      |
| priority           | INT           | DEFAULT 1                            | Contact priority (1 = highest)   |
| is_active          | BOOLEAN       | DEFAULT TRUE                         | Contact is active                |
| created_at         | DATETIME      | DEFAULT CURRENT_TIMESTAMP            | When contact was added           |
| updated_at         | DATETIME      | ON UPDATE CURRENT_TIMESTAMP          | Last update timestamp            |

**Indexes**:
- `idx_user_id` on `user_id`
- `idx_notify_on_crisis` on `notify_on_crisis`

**Foreign Keys**:
- `user_id` REFERENCES `users(id)` ON DELETE CASCADE

---

### 6. **feedback**

**Description**: Stores user feedback and bias detection logs

| Column             | Type          | Constraints                          | Description                      |
|--------------------|---------------|--------------------------------------|----------------------------------|
| id                 | INT           | PRIMARY KEY, AUTO_INCREMENT          | Feedback ID                      |
| user_id            | INT           | FOREIGN KEY (users.id), NOT NULL     | User providing feedback          |
| model_type         | ENUM          | ('text_emotion', 'speech_emotion', 'crisis_detection'), NOT NULL | Which model |
| input_data         | TEXT          | NULL                                 | Original input (text/file path)  |
| predicted_emotion  | VARCHAR(50)   | NULL                                 | Model's prediction               |
| actual_emotion     | VARCHAR(50)   | NULL                                 | User's correction                |
| predicted_crisis   | DECIMAL(5,2)  | NULL                                 | Predicted crisis score           |
| actual_crisis      | DECIMAL(5,2)  | NULL                                 | User's assessment                |
| bias_reported      | BOOLEAN       | DEFAULT FALSE                        | User reported bias               |
| bias_type          | ENUM          | ('gender', 'age', 'cultural', 'language', 'other', NULL) | Type of bias |
| feedback_text      | TEXT          | NULL                                 | User's comments                  |
| confidence_score   | DECIMAL(5,2)  | NULL                                 | Model's confidence               |
| was_helpful        | BOOLEAN       | NULL                                 | Was the response helpful?        |
| created_at         | DATETIME      | DEFAULT CURRENT_TIMESTAMP            | Feedback timestamp               |

**Indexes**:
- `idx_user_id` on `user_id`
- `idx_model_type` on `model_type`
- `idx_bias_reported` on `bias_reported`
- `idx_created_at` on `created_at`

**Foreign Keys**:
- `user_id` REFERENCES `users(id)` ON DELETE CASCADE

---

## 📊 Additional Tables (Optional/Future)

### 7. **sessions** (For JWT token management)

| Column          | Type          | Constraints                          | Description                      |
|-----------------|---------------|--------------------------------------|----------------------------------|
| id              | INT           | PRIMARY KEY, AUTO_INCREMENT          | Session ID                       |
| user_id         | INT           | FOREIGN KEY (users.id), NOT NULL     | User                             |
| token           | VARCHAR(500)  | NOT NULL                             | JWT token                        |
| refresh_token   | VARCHAR(500)  | NOT NULL                             | Refresh token                    |
| device_info     | VARCHAR(255)  | NULL                                 | Device identifier                |
| ip_address      | VARCHAR(50)   | NULL                                 | IP address                       |
| expires_at      | DATETIME      | NOT NULL                             | Token expiration                 |
| created_at      | DATETIME      | DEFAULT CURRENT_TIMESTAMP            | Session start                    |

---

### 8. **support_resources** (Mental health resources)

| Column          | Type          | Constraints                          | Description                      |
|-----------------|---------------|--------------------------------------|----------------------------------|
| id              | INT           | PRIMARY KEY, AUTO_INCREMENT          | Resource ID                      |
| name            | VARCHAR(255)  | NOT NULL                             | Resource name                    |
| type            | ENUM          | ('hotline', 'website', 'app', 'exercise', 'article') | Type        |
| description     | TEXT          | NULL                                 | Description                      |
| contact_number  | VARCHAR(20)   | NULL                                 | Phone number (for hotlines)      |
| url             | VARCHAR(500)  | NULL                                 | Website URL                      |
| country         | VARCHAR(100)  | NULL                                 | Country/region                   |
| is_24_7         | BOOLEAN       | DEFAULT FALSE                        | Available 24/7                   |
| is_active       | BOOLEAN       | DEFAULT TRUE                         | Currently active                 |
| created_at      | DATETIME      | DEFAULT CURRENT_TIMESTAMP            | Created                          |

---

### 9. **user_preferences**

| Column                  | Type          | Constraints                          | Description                      |
|-------------------------|---------------|--------------------------------------|----------------------------------|
| id                      | INT           | PRIMARY KEY, AUTO_INCREMENT          | Preference ID                    |
| user_id                 | INT           | FOREIGN KEY (users.id), UNIQUE, NOT NULL | User                         |
| crisis_alerts_enabled   | BOOLEAN       | DEFAULT TRUE                         | Enable crisis alerts             |
| push_notifications      | BOOLEAN       | DEFAULT TRUE                         | Enable push notifications        |
| email_notifications     | BOOLEAN       | DEFAULT TRUE                         | Enable email notifications       |
| data_collection_consent | BOOLEAN       | DEFAULT TRUE                         | Consent for ML training          |
| theme                   | ENUM          | ('light', 'dark', 'auto'), DEFAULT 'auto' | UI theme                    |
| language                | VARCHAR(10)   | DEFAULT 'en'                         | Preferred language               |
| updated_at              | DATETIME      | ON UPDATE CURRENT_TIMESTAMP          | Last updated                     |

---

## 🔄 Sample Queries

### **1. Get user chat history with emotions**
```sql
SELECT
    cm.id,
    cm.message_text,
    cm.sender_type,
    cm.emotion_detected,
    cm.emotion_confidence,
    cm.crisis_level,
    cm.timestamp
FROM chat_messages cm
WHERE cm.user_id = 123
ORDER BY cm.timestamp DESC
LIMIT 50;
```

### **2. Get all high/critical crisis events in last 24 hours**
```sql
SELECT
    cl.*,
    u.full_name,
    u.email
FROM crisis_logs cl
JOIN users u ON cl.user_id = u.id
WHERE cl.risk_level IN ('high', 'critical')
  AND cl.triggered_at >= NOW() - INTERVAL 24 HOUR
  AND cl.resolved_at IS NULL
ORDER BY cl.risk_score DESC;
```

### **3. Get user's voice analysis history**
```sql
SELECT
    vr.id,
    vr.audio_file_path,
    vr.duration,
    vr.emotion_detected,
    vr.emotion_confidence,
    vr.crisis_score,
    vr.transcription,
    vr.analyzed_at
FROM voice_records vr
WHERE vr.user_id = 123
ORDER BY vr.analyzed_at DESC;
```

### **4. Get feedback for bias analysis**
```sql
SELECT
    f.model_type,
    f.bias_type,
    f.predicted_emotion,
    f.actual_emotion,
    COUNT(*) as feedback_count
FROM feedback f
WHERE f.bias_reported = TRUE
GROUP BY f.model_type, f.bias_type, f.predicted_emotion, f.actual_emotion;
```

### **5. Get user's emergency contacts for crisis alert**
```sql
SELECT
    ec.contact_name,
    ec.relationship,
    ec.phone_number,
    ec.email,
    ec.priority
FROM emergency_contacts ec
WHERE ec.user_id = 123
  AND ec.is_active = TRUE
  AND ec.notify_on_crisis = TRUE
ORDER BY ec.priority ASC;
```

### **6. Calculate average crisis score by user**
```sql
SELECT
    u.id,
    u.full_name,
    AVG(cm.crisis_score) as avg_crisis_score,
    COUNT(CASE WHEN cm.crisis_level IN ('high', 'critical') THEN 1 END) as high_crisis_count,
    COUNT(*) as total_messages
FROM users u
JOIN chat_messages cm ON u.id = cm.user_id
WHERE cm.timestamp >= NOW() - INTERVAL 30 DAY
GROUP BY u.id, u.full_name
HAVING avg_crisis_score > 30
ORDER BY avg_crisis_score DESC;
```

---

## 🔐 Security Considerations

1. **Password Storage**: Never store plain-text passwords. Use bcrypt hashing.
2. **Data Encryption**: Encrypt sensitive fields (phone numbers, emails) at rest.
3. **Access Control**: Implement row-level security for multi-tenant data.
4. **Audit Logging**: Log all access to crisis_logs and emergency_contacts tables.
5. **Data Retention**: Implement data retention policies for GDPR compliance.
6. **Anonymization**: Provide option to anonymize user data for ML training.

---

## 🔗 Relationships Summary

- **users** 1:N **chat_messages**
- **users** 1:N **voice_records**
- **users** 1:N **crisis_logs**
- **users** 1:N **emergency_contacts**
- **users** 1:N **feedback**
- **chat_messages** 1:1 **crisis_logs** (optional)
- **voice_records** 1:1 **crisis_logs** (optional)

---

## 📈 Indexing Strategy

**High-Read Tables**:
- `chat_messages`: Index on `user_id`, `timestamp`, `crisis_level`
- `crisis_logs`: Index on `user_id`, `triggered_at`, `risk_level`

**Low-Write Tables**:
- `users`: Index on `email`, `is_active`
- `emergency_contacts`: Composite index on `(user_id, notify_on_crisis)`

**Analytics**:
- Create materialized views for frequently used aggregations

---

## 🧪 Testing Data

**Sample User**:
```sql
INSERT INTO users (email, password_hash, full_name, gender)
VALUES ('john.doe@example.com', '$2b$12$...hashed...', 'John Doe', 'male');
```

**Sample Chat Message**:
```sql
INSERT INTO chat_messages (user_id, message_text, sender_type, emotion_detected, emotion_confidence, crisis_level, crisis_score)
VALUES (1, 'I feel really sad today', 'user', 'sadness', 85.50, 'low', 25.00);
```

**Sample Crisis Log**:
```sql
INSERT INTO crisis_logs (user_id, event_type, risk_score, risk_level, message_id, keywords_detected, alert_sent)
VALUES (1, 'text', 92.50, 'critical', 123, '["suicide", "hopeless"]', TRUE);
```

---

**END OF DATABASE SCHEMA DOCUMENTATION**
