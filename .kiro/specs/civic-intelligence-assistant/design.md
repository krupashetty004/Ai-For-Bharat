# Design Document: Civic Intelligence Assistant

## 1. System Overview

The Civic Intelligence Assistant is a RAG-based AI system that democratizes access to government opportunities by intelligently matching citizens with scholarships, jobs, exams, and benefits. The system combines document retrieval, rule-based filtering, and LLM reasoning to provide personalized recommendations with deadline tracking and multilingual support.The platform is designed to reduce opportunity inequality by simplifying eligibility understanding and preventing deadline loss.

### Core Capabilities

- **Intelligent Document Processing**: Ingests government PDFs, extracts structured information, and creates searchable embeddings
- **Personalized Matching**: Combines rule-based filters with AI reasoning to match users with eligible opportunities
- **Proactive Recommendations**: Suggests alternatives When opportunities are missed or users are ineligible
- **Deadline Management**: Tracks application deadlines and sends timely reminders
- **Accessibility**: Supports 10 Indian languages with voice interface for inclusive access
- **Document Verification**: Optional DigiLocker integration for automated profile verification

### Design Principles

1. **Modularity**: Each component operates independently with well-defined interfaces
2. **Scalability**: Horizontal scaling support for growing user base
3. **Privacy-First**: Encryption at rest and in transit, minimal data retention
4. **Hackathon-Ready**: Core features implementable in 24-48 hours with clear extension points

## 2. High-Level Architecture

```mermaid
graph TB
    subgraph "User Interface Layer"
        UI[Web/Mobile UI]
        Voice[Voice Interface]
    end
    
    subgraph "API Gateway"
        API[REST API Gateway]
        Auth[AuThentication]
    end
    
    subgraph "Core Processing Layer"
        ML[Multilingual Processor]
        LLM[LLM Reasoning Engine]
        Eligibility[Eligibility Matcher]
        Recommender[Alternative Recommender]
    end
    
    subgraph "Data Layer"
        Profile[User Profile DB]
        Vector[Vector Database]
        Deadline[Deadline DB]
        Cache[Redis Cache]
    end
    
    subgraph "Background Services"
        Ingestion[Document Ingestion]
        Scraper[Job/Exam Aggregator]
        Notifier[Reminder System]
    end
    
    subgraph "External Services"
        DigiLocker[DigiLocker API]
        STT[Speech-to-Text]
        TTS[Text-to-Speech]
        Translation[Translation API]
    end
    
    UI --> API
    Voice --> API
    API --> Auth
    API --> ML
    ML --> LLM
    ML --> Eligibility
    ML --> Recommender
    LLM --> Vector
    Eligibility --> Profile
    Eligibility --> Vector
    Recommender --> Vector
    Recommender --> Deadline
    Notifier --> Profile
    Notifier --> Deadline
    Ingestion --> Vector
    Scraper --> Deadline
    API --> DigiLocker
    Voice --> STT
    Voice --> TTS
    ML --> Translation
```

### Architecture Layers

**Presentation Layer**: Web/mobile UI and voice interface for user interaction

**API Layer**: REST API gateway with authentication, rate limiting, and request routing

**Processing Layer**: Core business logic including multilingual processing, LLM reasoning, eligibility matching, and recommendations

**Data Layer**: Persistent storage (PostgreSQL for profiles/deadlines, vector database for embeddings) with Redis caching

**Background Services**: Asynchronous workers for document ingestion, web scraping, and scheduled notifications

**External Integrations**: Third-party services for speech, translation, and DigiLocker

## 3. Component Design

### A. Document Ingestion Pipeline

**Purpose**: Transform unstructured government PDFs into searchable, semantically indexed content

**Subcomponents**:

1. **PDF Parser**
   - Input: PDF file (uploaded or scraped)
   - Processing: Extract text using PyPDF2 or pdfplumber, handle OCR for scanned documents
   - Output: Raw text with page metadata
   - Error Handling: Log parsing failures, attempt OCR fallback, notify admin

2. **Text Chunker**
   - Input: Raw document text
   - Processing: Split into 512-token chunks with 50-token overlap using sliding window
   - Strategy: Preserve sentence boundaries, maintain context across chunks
   - Output: List of text chunks with metadata (source, page, chunk_id)

3. **Embedding Generator**
   - Input: Text chunks
   - Model: sentence-transformers/all-MiniLM-L6-v2 or OpenAI text-embedding-ada-002
   - Processing: Generate 384 or 1536-dimensional embeddings per chunk
   - Batch Size: 32 chunks per batch for efficiency
   - Output: Vector embeddings with chunk metadata

4. **Vector Database Writer**
   - Input: Embeddings + metadata
   - Storage: Pinecone, Weaviate, or Qdrant
   - Indexing: Create HNSW index for fast similarity search
   - Metadata: Store {document_id, page_number, opportunity_type, deadline, source_url}
   - Output: Indexed vectors ready for retrieval

**Data Flow**:
```
PDF → Parse → Chunk → Embed → Store
     ↓        ↓       ↓       ↓
   Error   Metadata Batch  Index
```

**Technology Stack**:
- PDF Processing: pdfplumber, pytesseract (OCR)
- Chunking: LangChain TextSplitter
- Embeddings: sentence-transformers or OpenAI API
- Vector DB: Pinecone (managed) or Qdrant (self-hosted)


### B. User Profiling Engine

**Purpose**: Capture, validate, and maintain user attributes for eligibility matching

**Data Model**:
```json
{
  "user_id": "uuid",
  "category": "General|OBC|SC|ST|EWS",
  "disability": {
    "has_disability": boolean,
    "type": "string",
    "percentage": number
  },
  "location": {
    "state": "string",
    "district": "string",
    "pincode": "string"
  },
  "demographics": {
    "age": number,
    "gender": "string",
    "annual_income": number
  },
  "education": {
    "highest_qualification": "string",
    "field_of_study": "string",
    "graduation_year": number
  },
  "preferences": {
    "notification_channel": "email|sms|push",
    "language": "string"
  },
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

**Subcomponents**:

1. **Category Detector**
   - Input: User-provided category or DigiLocker caste certificate
   - Validation: Check against valid categories, verify certificate authenticity
   - Output: Normalized category enum

2. **Location Mapper**
   - Input: State/district name or pincode
   - Processing: Normalize to standard state/district codes using lookup table
   - Geocoding: Map pincode to state/district if needed
   - Output: Standardized location object

3. **Profile Validator**
   - Input: Profile update request
   - Rules: Age > 0, income >= 0, valid email/phone format
   - Processing: Validate required fields, check data types, sanitize inputs
   - Output: Validated profile or error list

4. **Encryption Layer**
   - Input: Sensitive fields (income, disability details, contact info)
   - Processing: AES-256 encryption with user-specific keys
   - Storage: Encrypted fields in database
   - Output: Encrypted data with key reference

**API Endpoints**:
- `POST /profile` - Create profile
- `GET /profile/{user_id}` - Retrieve profile
- `PUT /profile/{user_id}` - Update profile
- `DELETE /profile/{user_id}` - Delete profile (GDPR compliance)

**Database**: PostgreSQL with encrypted columns for sensitive data


### C. Eligibility Matching Engine

**Purpose**: Determine which opportunities a user qualifies for using hybrid rule-based and AI reasoning

**Architecture**: Two-stage filtering pipeline

**Stage 1: Rule-Based Filter**

Fast, deterministic filtering on structured criteria:

```python
def rule_based_filter(user_profile, opportunities):
    eligible = []
    for opp in opportunities:
        if (check_age(user_profile.age, opp.age_range) and
            check_category(user_profile.category, opp.allowed_categories) and
            check_location(user_profile.location, opp.location_restrictions) and
            check_education(user_profile.education, opp.min_education) and
            check_income(user_profile.income, opp.income_ceiling)):
            eligible.append(opp)
    return eligible
```

**Rule Types**:
- Age: Range check (18-35, <25, etc.)
- Category: Set membership (General, OBC, SC, ST, EWS)
- Location: State/district matching with "All India" support
- Education: Qualification level comparison
- Income: Ceiling check for EWS/income-based schemes

**Stage 2: LLM Reasoning Layer**

Handles complex, ambiguous criteria:

```python
def llm_reasoning(user_profile, opportunity, retrieved_docs):
    prompt = f"""
    User Profile: {user_profile}
    Opportunity: {opportunity.name}
    Eligibility Criteria: {retrieved_docs}
    
    Analyze if the user is eligible. Consider:
    1. Complex conditions (e.g., "domicile of state for 10 years")
    2. Disability reservations and relaxations
    3. Special provisions (sports quota, defense personnel)
    4. Document requirements feasibility
    
    Return: {{"eligible": bool, "reasoning": str, "confidence": float}}
    """
    return llm.generate(prompt)
```

**LLM Use Cases**:
- Interpreting vague criteria ("adequate knowledge of local language")
- Evaluating compound conditions ("either X or Y, but not both")
- Assessing disability-based relaxations
- Determining document availability feasibility

**Ranking Algorithm**:

```python
def rank_opportunities(eligible_opps, user_profile):
    for opp in eligible_opps:
        score = (
            0.4 * relevance_score(opp, user_profile) +
            0.3 * deadline_urgency(opp.deadline) +
            0.2 * benefit_value(opp.scholarship_amount) +
            0.1 * application_ease(opp.required_docs)
        )
        opp.score = score
    return sorted(eligible_opps, key=lambda x: x.score, reverse=True)
```

**Output Format**:
```json
{
  "eligible_opportunities": [
    {
      "id": "uuid",
      "name": "string",
      "type": "scholarship|job|exam",
      "eligibility_match": {
        "rule_based": true,
        "llm_verified": true,
        "confidence": 0.95,
        "reasoning": "string"
      },
      "deadline": "date",
      "relevance_score": 0.87
    }
  ]
}
```


### D. Alternative Recommendation Engine ("Missed This? Suggest This")

**Purpose**: Suggest similar opportunities when users miss deadlines or are ineligible

**Algorithm Pipeline**:

1. **Similarity Search**
   - Input: Missed opportunity embedding
   - Processing: Vector similarity search in embedding space
   - Query: `vector_db.search(missed_opp_embedding, top_k=20)`
   - Output: Top 20 semantically similar opportunities

2. **Eligibility Re-evaluation**
   - Input: Similar opportunities + user profile
   - Processing: Run through eligibility matching engine
   - Filter: Keep only eligible alternatives
   - Output: Eligible similar opportunities

3. **Deadline Status Filter**
   - Input: Eligible alternatives
   - Processing: Check `deadline > current_date`
   - Filter: Remove expired opportunities
   - Output: Active eligible alternatives

4. **Relevance Scoring**
   - Input: Active alternatives
   - Scoring Function:
   ```python
   def relevance_score(alternative, missed_opp, user_profile):
       similarity = cosine_similarity(alt.embedding, missed_opp.embedding)
       deadline_urgency = 1 / (days_until_deadline + 1)
       benefit_ratio = alt.benefit_amount / missed_opp.benefit_amount
       category_match = 1.0 if alt.category == user_profile.category else 0.8
       
       return (0.4 * similarity + 
               0.3 * deadline_urgency + 
               0.2 * benefit_ratio + 
               0.1 * category_match)
   ```
   - Output: Ranked list of alternatives

5. **Explanation Generator**
   - Input: Top 3 alternatives
   - Processing: LLM generates why each is relevant
   - Prompt: "Explain why {alternative} is a good substitute for {missed_opp}"
   - Output: Human-readable explanations

**Example Output**:
```json
{
  "missed_opportunity": "National Merit Scholarship 2024",
  "alternatives": [
    {
      "name": "State Merit Scholarship 2024",
      "similarity_score": 0.89,
      "deadline": "2024-06-30",
      "why_relevant": "Similar merit-based scholarship for your state with comparable benefits",
      "benefit_amount": 50000,
      "application_link": "url"
    },
    {
      "name": "Minority Scholarship Scheme",
      "similarity_score": 0.76,
      "deadline": "2024-07-15",
      "why_relevant": "Alternative scholarship with extended deadline and similar eligibility",
      "benefit_amount": 40000,
      "application_link": "url"
    }
  ]
}
```

**Caching Strategy**: Cache similarity results for popular opportunities to reduce vector search load


### E. Government Job & Exam Aggregator

**Purpose**: Continuously collect and update government job postings and exam notifications

**Data Sources**:

1. **Official Websites**
   - UPSC (upsc.gov.in)
   - SSC (ssc.nic.in)
   - Railway Recruitment Boards
   - State PSCs
   - Banking (IBPS, SBI)

2. **Aggregator Sites**
   - Employment News
   - Sarkari Result portals

**Scraping Architecture**:

```python
class OpportunityScraper:
    def __init__(self, source_config):
        self.source = source_config
        self.parser = self.get_parser(source_config.type)
    
    def scrape(self):
        html = self.fetch_page(self.source.url)
        opportunities = self.parser.extract(html)
        return [self.normalize(opp) for opp in opportunities]
    
    def normalize(self, raw_opp):
        return {
            "title": self.extract_title(raw_opp),
            "organization": self.extract_org(raw_opp),
            "deadline": self.parse_deadline(raw_opp),
            "notification_pdf": self.extract_pdf_link(raw_opp),
            "eligibility": self.extract_eligibility(raw_opp),
            "source_url": raw_opp.url
        }
```

**Deadline Database Schema**:
```sql
CREATE TABLE opportunities (
    id UUID PRIMARY KEY,
    title VARCHAR(500),
    type VARCHAR(50), -- job, exam, scholarship
    organization VARCHAR(200),
    notification_date DATE,
    application_start DATE,
    application_end DATE,
    exam_date DATE,
    eligibility_json JSONB,
    notification_pdf_url TEXT,
    official_url TEXT,
    source VARCHAR(100),
    last_updated TIMESTAMP,
    status VARCHAR(20) -- active, expired, cancelled
);

CREATE INDEX idx_deadline ON opportunities(application_end) WHERE status = 'active';
CREATE INDEX idx_type ON opportunities(type);
```

**Update Schedule**:
- High-priority sources: Every 6 hours
- Medium-priority sources: Daily
- Low-priority sources: Weekly

**Change Detection**:
- Store content hash of each opportunity
- Compare hash on each scrape to detect updates
- Trigger re-ingestion if content changes

**Error Handling**:
- Retry failed scrapes with exponential backoff
- Log source unavailability
- Alert admin if source fails for >24 hours
- Maintain last-known-good data

**API Endpoints**:
- `GET /opportunities?type={type}&deadline_after={date}` - List active opportunities
- `GET /opportunities/{id}` - Get opportunity details
- `POST /admin/scrape/{source}` - Trigger manual scrape


### F. Reminder & Notification System

**Purpose**: Send timely deadline reminders to users via their preferred channels

**Architecture**: Event-driven notification system with scheduled jobs

**Components**:

1. **Notification Scheduler**
   - Technology: Celery Beat or APScheduler
   - Schedule: Runs every hour to check upcoming deadlines
   - Query: Find opportunities with deadlines in [7 days, 3 days, 1 day]
   - Output: Queue notification tasks

2. **User Subscription Manager**
   ```sql
   CREATE TABLE user_subscriptions (
       id UUID PRIMARY KEY,
       user_id UUID REFERENCES users(id),
       opportunity_id UUID REFERENCES opportunities(id),
       subscribed_at TIMESTAMP,
       notification_preferences JSONB,
       reminders_sent JSONB -- {7d: true, 3d: false, 1d: false}
   );
   ```

3. **Notification Dispatcher**
   ```python
   class NotificationDispatcher:
       def send_reminder(self, user, opportunity, days_left):
           message = self.format_message(opportunity, days_left)
           
           if user.preferences.channel == 'email':
               self.email_service.send(user.email, message)
           elif user.preferences.channel == 'sms':
               self.sms_service.send(user.phone, message)
           elif user.preferences.channel == 'push':
               self.push_service.send(user.device_token, message)
           
           self.mark_reminder_sent(user, opportunity, days_left)
   ```

4. **Message Templates**
   ```python
   templates = {
       "7_days": "🔔 Reminder: {opportunity_name} deadline in 7 days ({deadline}). Apply now: {link}",
       "3_days": "⚠️ Urgent: Only 3 days left for {opportunity_name}. Deadline: {deadline}. {link}",
       "1_day": "🚨 Last day to apply for {opportunity_name}! Deadline: {deadline}. {link}"
   }
   ```

**Notification Channels**:

1. **Email**
   - Service: SendGrid or AWS SES
   - Template: HTML email with opportunity details
   - Rate Limit: 100 emails/hour per user

2. **SMS**
   - Service: Twilio or AWS SNS
   - Template: Plain text with link
   - Rate Limit: 10 SMS/day per user

3. **Push Notifications**
   - Service: Firebase Cloud Messaging
   - Template: Rich notification with action buttons
   - Rate Limit: 50 push/day per user

**Deadline Status Management**:
```python
def update_deadline_status():
    # Mark expired opportunities
    expired = db.query(Opportunity).filter(
        Opportunity.application_end < datetime.now(),
        Opportunity.status == 'active'
    ).update({'status': 'expired'})
    
    # Unsubscribe users from expired opportunities
    db.query(UserSubscription).filter(
        UserSubscription.opportunity_id.in_(expired_ids)
    ).delete()
```

**User Controls**:
- `POST /subscriptions/{opportunity_id}` - Subscribe to reminders
- `DELETE /subscriptions/{opportunity_id}` - Unsubscribe
- `PUT /preferences/notifications` - Update notification preferences
- `GET /subscriptions` - List active subscriptions


### G. Multilingual Processing Layer

**Purpose**: Enable users to interact in their native language while maintaining English as the processing language

**Supported Languages**: Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, English

**Architecture**:

```mermaid
graph LR
    Input[User Query] --> Detect[Language Detection]
    Detect --> Translate[Translation to English]
    Translate --> Process[Core Processing]
    Process --> Response[English Response]
    Response --> TranslateBack[Translation to User Language]
    TranslateBack --> Output[Localized Response]
```

**Components**:

1. **Language Detector**
   - Library: langdetect or fastText
   - Input: User query text
   - Processing: Detect language with confidence score
   - Fallback: Default to English if confidence < 0.8
   - Output: ISO 639-1 language code (hi, ta, te, etc.)

2. **Translation Engine**
   - Option A: Google Cloud Translation API (production)
   - Option B: IndicTrans2 (open-source, Indian languages)
   - Option C: mBART or M2M100 (self-hosted)
   
   ```python
   class TranslationService:
       def __init__(self):
           self.translator = GoogleTranslator()  # or IndicTrans2
           self.cache = RedisCache()
       
       def translate(self, text, source_lang, target_lang):
           cache_key = f"{source_lang}:{target_lang}:{hash(text)}"
           
           if cached := self.cache.get(cache_key):
               return cached
           
           translated = self.translator.translate(
               text, 
               source=source_lang, 
               target=target_lang
           )
           
           self.cache.set(cache_key, translated, ttl=86400)
           return translated
   ```

3. **Term Preservation**
   - Maintain glossary of terms that should not be translated
   - Examples: "UPSC", "SSC", "DigiLocker", "Aadhaar"
   - Processing: Mask terms before translation, restore after
   
   ```python
   def preserve_terms(text, glossary):
       masked = text
       replacements = {}
       for i, term in enumerate(glossary):
           if term in text:
               placeholder = f"__TERM_{i}__"
               masked = masked.replace(term, placeholder)
               replacements[placeholder] = term
       return masked, replacements
   
   def restore_terms(text, replacements):
       for placeholder, term in replacements.items():
           text = text.replace(placeholder, term)
       return text
   ```

4. **Quality Assurance**
   - Back-translation check for critical responses
   - Confidence scoring for translations
   - Fallback to English with disclaimer if translation fails

**Caching Strategy**:
- Cache common queries and responses per language
- TTL: 24 hours for dynamic content, 7 days for static content
- Cache key: `{language}:{query_hash}`

**Error Handling**:
```python
def safe_translate(text, source, target):
    try:
        return translate(text, source, target)
    except TranslationError as e:
        log_error(e)
        return {
            "text": text,  # Return original
            "error": "Translation unavailable. Showing in English.",
            "fallback": True
        }
```


### H. Voice Interface Layer

**Purpose**: Enable hands-free interaction for users with low literacy or accessibility needs

**Architecture**:

```mermaid
graph LR
    Audio[Audio Input] --> STT[Speech-to-Text]
    STT --> Text[Text Query]
    Text --> Process[Core Processing]
    Process --> Response[Text Response]
    Response --> TTS[Text-to-Speech]
    TTS --> AudioOut[Audio Output]
```

**Components**:

1. **Speech-to-Text (STT)**
   - Option A: Google Cloud Speech-to-API (production)
   - Option B: Whisper API (OpenAI)
   - Option C: Coqui STT (self-hosted)
   
   ```python
   class SpeechToText:
       def __init__(self):
           self.client = speech.SpeechClient()
       
       def transcribe(self, audio_bytes, language_code):
           audio = speech.RecognitionAudio(content=audio_bytes)
           config = speech.RecognitionConfig(
               encoding=speech.RecognitionConfig.AudioEncoding.LINEAR16,
               sample_rate_hertz=16000,
               language_code=language_code,
               enable_automatic_punctuation=True
           )
           
           response = self.client.recognize(config=config, audio=audio)
           
           if response.results:
               return response.results[0].alternatives[0].transcript
           else:
               raise TranscriptionError("Could not transcribe audio")
   ```

2. **Text-to-Speech (TTS)**
   - Option A: Google Cloud Text-to-Speech (production)
   - Option B: Amazon Polly
   - Option C: Coqui TTS (self-hosted)
   
   ```python
   class TextToSpeech:
       def __init__(self):
           self.client = texttospeech.TextToSpeechClient()
       
       def synthesize(self, text, language_code, voice_gender='NEUTRAL'):
           synthesis_input = texttospeech.SynthesisInput(text=text)
           
           voice = texttospeech.VoiceSelectionParams(
               language_code=language_code,
               ssml_gender=voice_gender
           )
           
           audio_config = texttospeech.AudioConfig(
               audio_encoding=texttospeech.AudioEncoding.MP3,
               speaking_rate=0.9  # Slightly slower for clarity
           )
           
           response = self.client.synthesize_speech(
               input=synthesis_input,
               voice=voice,
               audio_config=audio_config
           )
           
           return response.audio_content
   ```

3. **Conversation Context Manager**
   - Maintain conversation state across voice interactions
   - Store last 5 exchanges in session
   - Enable follow-up questions without repeating context
   
   ```python
   class VoiceSession:
       def __init__(self, user_id):
           self.user_id = user_id
           self.history = []
           self.context = {}
       
       def add_exchange(self, user_input, system_response):
           self.history.append({
               "user": user_input,
               "system": system_response,
               "timestamp": datetime.now()
           })
           if len(self.history) > 5:
               self.history.pop(0)
       
       def get_context(self):
           return "\n".join([
               f"User: {ex['user']}\nSystem: {ex['system']}"
               for ex in self.history
           ])
   ```

4. **Audio Processing**
   - Format: 16kHz, 16-bit, mono WAV or MP3
   - Max duration: 60 seconds per query
   - Noise reduction: Apply basic filtering before STT
   - Silence detection: Trim leading/trailing silence

**API Endpoints**:
- `POST /voice/query` - Submit audio, receive audio response
  - Request: `multipart/form-data` with audio file + language
  - Response: JSON with text + audio URL
- `GET /voice/session/{session_id}` - Retrieve conversation history
- `DELETE /voice/session/{session_id}` - Clear session

**Error Handling**:
```python
def handle_voice_query(audio, language):
    try:
        text = stt.transcribe(audio, language)
        response_text = process_query(text, language)
        audio_response = tts.synthesize(response_text, language)
        return {"text": response_text, "audio": audio_response}
    except TranscriptionError:
        return error_response("Could not understand audio. Please try again.")
    except Exception as e:
        log_error(e)
        return error_response("Voice service temporarily unavailable.")
```

**Performance Optimization**:
- Stream audio for real-time transcription
- Cache TTS output for common responses
- Use WebRTC for low-latency audio transmission


### I. DigiLocker Integration Layer (Optional)

**Purpose**: Automatically verify user documents and populate profile information

**DigiLocker Overview**: Government of India's digital document storage service providing API access to issued documents (Aadhaar, PAN, certificates, etc.)

**Integration Flow**:

```mermaid
sequenceDiagram
    User->>System: Click "Connect DigiLocker"
    System->>DigiLocker: OAuth Authorization Request
    DigiLocker->>User: Login & Consent Screen
    User->>DigiLocker: Grant Access
    DigiLocker->>System: Authorization Code
    System->>DigiLocker: Exchange Code for Token
    DigiLocker->>System: Access Token
    System->>DigiLocker: Request Documents
    DigiLocker->>System: Document Data (XML/JSON)
    System->>System: Parse & Populate Profile
    System->>User: Profile Auto-filled
```

**Components**:

1. **OAuth Handler**
   ```python
   class DigiLockerOAuth:
       def __init__(self):
           self.client_id = config.DIGILOCKER_CLIENT_ID
           self.client_secret = config.DIGILOCKER_CLIENT_SECRET
           self.redirect_uri = config.DIGILOCKER_REDIRECT_URI
       
       def get_authorization_url(self, state):
           return (
               f"https://digilocker.gov.in/public/oauth2/1/authorize"
               f"?client_id={self.client_id}"
               f"&redirect_uri={self.redirect_uri}"
               f"&response_type=code"
               f"&state={state}"
           )
       
       def exchange_code_for_token(self, code):
           response = requests.post(
               "https://digilocker.gov.in/public/oauth2/1/token",
               data={
                   "code": code,
                   "client_id": self.client_id,
                   "client_secret": self.client_secret,
                   "grant_type": "authorization_code"
               }
           )
           return response.json()["access_token"]
   ```

2. **Token Storage**
   ```sql
   CREATE TABLE digilocker_tokens (
       user_id UUID PRIMARY KEY REFERENCES users(id),
       access_token TEXT ENCRYPTED,
       refresh_token TEXT ENCRYPTED,
       expires_at TIMESTAMP,
       created_at TIMESTAMP
   );
   ```

3. **Document Retriever**
   ```python
   class DigiLockerClient:
       def __init__(self, access_token):
           self.token = access_token
           self.base_url = "https://api.digilocker.gov.in"
       
       def get_issued_documents(self):
           response = requests.get(
               f"{self.base_url}/public/oauth2/1/files/issued",
               headers={"Authorization": f"Bearer {self.token}"}
           )
           return response.json()
       
       def get_document(self, doc_uri):
           response = requests.get(
               f"{self.base_url}/public/oauth2/2/files/{doc_uri}",
               headers={"Authorization": f"Bearer {self.token}"}
           )
           return response.content  # XML or PDF
   ```

4. **Document Parser**
   ```python
   class DocumentParser:
       def parse_aadhaar(self, xml_data):
           root = ET.fromstring(xml_data)
           return {
               "name": root.find(".//name").text,
               "dob": root.find(".//dob").text,
               "gender": root.find(".//gender").text,
               "address": self.parse_address(root.find(".//address"))
           }
       
       def parse_caste_certificate(self, xml_data):
           root = ET.fromstring(xml_data)
           return {
               "category": root.find(".//category").text,
               "certificate_number": root.find(".//cert_no").text,
               "issue_date": root.find(".//issue_date").text
           }
       
       def parse_income_certificate(self, xml_data):
           root = ET.fromstring(xml_data)
           return {
               "annual_income": int(root.find(".//income").text),
               "financial_year": root.find(".//fy").text
           }
   ```

5. **Profile Auto-filler**
   ```python
   def autofill_profile(user_id, access_token):
       client = DigiLockerClient(access_token)
       documents = client.get_issued_documents()
       
       profile_updates = {}
       
       for doc in documents:
           if doc['type'] == 'ADHAR':
               aadhaar_data = parser.parse_aadhaar(
                   client.get_document(doc['uri'])
               )
               profile_updates.update({
                   "age": calculate_age(aadhaar_data['dob']),
                   "gender": aadhaar_data['gender'],
                   "location": extract_location(aadhaar_data['address'])
               })
           
           elif doc['type'] == 'CASTE':
               caste_data = parser.parse_caste_certificate(
                   client.get_document(doc['uri'])
               )
               profile_updates['category'] = caste_data['category']
           
           elif doc['type'] == 'INCCERT':
               income_data = parser.parse_income_certificate(
                   client.get_document(doc['uri'])
               )
               profile_updates['annual_income'] = income_data['annual_income']
       
       update_user_profile(user_id, profile_updates)
   ```

**Security Considerations**:
- Store tokens encrypted at rest
- Use HTTPS for all API calls
- Implement token refresh before expiry
- Never log or expose tokens
- Request minimal document access scope
- Delete tokens on user request

**User Controls**:
- `POST /digilocker/connect` - Initiate OAuth flow
- `GET /digilocker/callback` - Handle OAuth callback
- `POST /digilocker/sync` - Manually sync documents
- `DELETE /digilocker/disconnect` - Revoke access and delete tokens

**Fallback**: If DigiLocker unavailable, allow manual profile entry


### J. LLM Reasoning Engine

**Purpose**: Provide intelligent interpretation of eligibility criteria and generate human-readable explanations

**Architecture**:

```mermaid
graph TB
    Query[User Query] --> Retrieval[Vector Retrieval]
    Profile[User Profile] --> Context[Context Builder]
    Retrieval --> Context
    Context --> Prompt[Prompt Constructor]
    Prompt --> LLM[LLM API]
    LLM --> Parser[Response Parser]
    Parser --> Output[Structured Output]
```

**Components**:

1. **Context Builder**
   ```python
   class ContextBuilder:
       def build_context(self, user_profile, retrieved_docs, query):
           return {
               "user_profile": {
                   "age": user_profile.age,
                   "category": user_profile.category,
                   "education": user_profile.education.highest_qualification,
                   "location": f"{user_profile.location.district}, {user_profile.location.state}",
                   "income": user_profile.annual_income,
                   "disability": user_profile.disability.has_disability
               },
               "retrieved_documents": [
                   {
                       "content": doc.text,
                       "source": doc.metadata.source,
                       "relevance": doc.score
                   }
                   for doc in retrieved_docs[:5]  # Top 5 chunks
               ],
               "query": query
           }
   ```

2. **Prompt Constructor**
   ```python
   class PromptConstructor:
       def create_eligibility_prompt(self, context):
           return f"""
   You are an expert assistant helping Indian citizens understand government opportunities.
   
   User Profile:
   - Age: {context['user_profile']['age']}
   - Category: {context['user_profile']['category']}
   - Education: {context['user_profile']['education']}
   - Location: {context['user_profile']['location']}
   - Annual Income: ₹{context['user_profile']['income']}
   - Disability: {context['user_profile']['disability']}
   
   User Query: {context['query']}
   
   Relevant Document Excerpts:
   {self.format_documents(context['retrieved_documents'])}
   
   Task: Analyze if the user is eligible for the opportunities mentioned in the documents.
   
   Provide your response in this JSON format:
   {{
       "eligible": true/false,
       "confidence": 0.0-1.0,
       "reasoning": "Detailed explanation citing specific criteria",
       "required_documents": ["list", "of", "documents"],
       "deadline": "YYYY-MM-DD or null",
       "application_link": "URL or null",
       "additional_notes": "Any special conditions or relaxations"
   }}
   
   Be specific and cite exact criteria from the documents.
   """
       
       def create_alternative_prompt(self, missed_opp, alternatives):
           return f"""
   The user missed the opportunity: {missed_opp['name']}
   
   Here are similar opportunities:
   {self.format_alternatives(alternatives)}
   
   For each alternative, explain in 1-2 sentences why it's a good substitute.
   Focus on: similar benefits, eligibility match, and deadline availability.
   
   Format: JSON array of {{"name": str, "explanation": str}}
   """
   ```

3. **LLM Client**
   ```python
   class LLMClient:
       def __init__(self):
           self.client = OpenAI(api_key=config.OPENAI_API_KEY)
           self.model = "gpt-4-turbo-preview"  # or gpt-3.5-turbo for cost
       
       def generate(self, prompt, temperature=0.3):
           response = self.client.chat.completions.create(
               model=self.model,
               messages=[
                   {"role": "system", "content": "You are a helpful government opportunity assistant."},
                   {"role": "user", "content": prompt}
               ],
               temperature=temperature,
               response_format={"type": "json_object"}
           )
           return response.choices[0].message.content
   ```

4. **Response Parser**
   ```python
   class ResponseParser:
       def parse_eligibility_response(self, llm_output):
           try:
               data = json.loads(llm_output)
               return EligibilityResult(
                   eligible=data['eligible'],
                   confidence=data['confidence'],
                   reasoning=data['reasoning'],
                   required_documents=data['required_documents'],
                   deadline=self.parse_date(data['deadline']),
                   application_link=data['application_link'],
                   additional_notes=data.get('additional_notes', '')
               )
           except (json.JSONDecodeError, KeyError) as e:
               log_error(f"Failed to parse LLM response: {e}")
               return self.fallback_response()
   ```

**Prompt Engineering Best Practices**:
- Use structured output format (JSON) for consistency
- Include few-shot examples for complex tasks
- Set low temperature (0.2-0.3) for factual responses
- Limit context to top 5 most relevant chunks
- Include explicit instructions to cite sources

**Cost Optimization**:
- Cache LLM responses for identical queries (24-hour TTL)
- Use GPT-3.5-turbo for simple queries, GPT-4 for complex reasoning
- Implement token counting to stay within budget
- Batch similar queries when possible

**Fallback Strategy**:
```python
def safe_llm_call(prompt):
    try:
        return llm.generate(prompt)
    except RateLimitError:
        return cached_response_or_queue(prompt)
    except APIError as e:
        log_error(e)
        return rule_based_fallback()
```


### K. Response Formatter

**Purpose**: Transform raw system outputs into user-friendly, actionable responses

**Output Structure**:

```json
{
  "query": "Am I eligible for PM Scholarship?",
  "response": {
    "summary": {
      "eligible": true,
      "confidence": 0.92,
      "opportunity_name": "PM Scholarship Scheme 2024",
      "opportunity_type": "scholarship"
    },
    "eligibility_explanation": "You are eligible for this scholarship because:\n1. Your age (22) falls within the 18-25 range\n2. You belong to the General category which is eligible\n3. Your family income (₹4,50,000) is below the ₹6,00,000 ceiling\n4. You have completed graduation, meeting the education requirement",
    "required_documents": [
      "Aadhaar Card",
      "Income Certificate (issued within 6 months)",
      "Graduation Mark Sheet",
      "Bank Account Details",
      "Passport Size Photograph"
    ],
    "deadline": {
      "date": "2024-06-30",
      "days_remaining": 45,
      "urgency": "medium"
    },
    "application_process": {
      "official_link": "https://scholarships.gov.in/pm-scholarship",
      "steps": [
        "Register on National Scholarship Portal",
        "Fill application form with personal details",
        "Upload required documents",
        "Submit application and note registration number"
      ]
    },
    "additional_info": {
      "scholarship_amount": "₹2,500 per month for 10 months",
      "selection_criteria": "Merit-based selection from eligible applicants",
      "contact": "helpdesk@scholarships.gov.in"
    },
    "alternatives": [
      {
        "name": "State Merit Scholarship",
        "reason": "Similar merit-based scholarship with extended deadline",
        "deadline": "2024-07-15",
        "link": "https://state.gov.in/scholarship"
      }
    ]
  },
  "metadata": {
    "response_time_ms": 1250,
    "sources_consulted": 3,
    "language": "en"
  }
}
```

**Formatting Components**:

1. **Summary Generator**
   ```python
   class SummaryGenerator:
       def generate_summary(self, eligibility_result):
           if eligibility_result.eligible:
               return f"✅ You are eligible for {eligibility_result.opportunity_name}"
           else:
               return f"❌ You are not eligible for {eligibility_result.opportunity_name}"
   ```

2. **Explanation Formatter**
   ```python
   class ExplanationFormatter:
       def format_reasoning(self, reasoning, criteria_met, criteria_failed):
           explanation = []
           
           if criteria_met:
               explanation.append("You qualify because:")
               for i, criterion in enumerate(criteria_met, 1):
                   explanation.append(f"{i}. {criterion}")
           
           if criteria_failed:
               explanation.append("\nHowever, you do not meet:")
               for i, criterion in enumerate(criteria_failed, 1):
                   explanation.append(f"{i}. {criterion}")
           
           return "\n".join(explanation)
   ```

3. **Deadline Formatter**
   ```python
   class DeadlineFormatter:
       def format_deadline(self, deadline_date):
           days_remaining = (deadline_date - datetime.now().date()).days
           
           if days_remaining < 0:
               urgency = "expired"
               message = "⚠️ Deadline has passed"
           elif days_remaining <= 3:
               urgency = "critical"
               message = f"🚨 Only {days_remaining} days left!"
           elif days_remaining <= 7:
               urgency = "high"
               message = f"⚠️ {days_remaining} days remaining"
           elif days_remaining <= 30:
               urgency = "medium"
               message = f"📅 {days_remaining} days remaining"
           else:
               urgency = "low"
               message = f"📅 {days_remaining} days remaining"
           
           return {
               "date": deadline_date.isoformat(),
               "days_remaining": days_remaining,
               "urgency": urgency,
               "message": message
           }
   ```

4. **Document List Formatter**
   ```python
   class DocumentFormatter:
       def format_documents(self, documents):
           formatted = []
           for doc in documents:
               formatted.append({
                   "name": doc,
                   "icon": self.get_icon(doc),
                   "help_text": self.get_help_text(doc)
               })
           return formatted
       
       def get_help_text(self, doc_name):
           help_texts = {
               "Income Certificate": "Must be issued within last 6 months by Tehsildar",
               "Aadhaar Card": "Ensure name matches exactly with other documents",
               "Mark Sheet": "Original or attested copy required"
           }
           return help_texts.get(doc_name, "")
   ```

5. **Multilingual Formatter**
   ```python
   class MultilingualFormatter:
       def format_response(self, response, target_language):
           if target_language == 'en':
               return response
           
           # Translate user-facing text, preserve structured data
           translated = {
               "query": translate(response['query'], 'en', target_language),
               "response": {
                   "summary": self.translate_summary(response['response']['summary'], target_language),
                   "eligibility_explanation": translate(response['response']['eligibility_explanation'], 'en', target_language),
                   "required_documents": [translate(doc, 'en', target_language) for doc in response['response']['required_documents']],
                   "deadline": response['response']['deadline'],  # Keep dates as-is
                   "application_process": self.translate_process(response['response']['application_process'], target_language),
                   "additional_info": self.translate_info(response['response']['additional_info'], target_language),
                   "alternatives": self.translate_alternatives(response['response']['alternatives'], target_language)
               },
               "metadata": response['metadata']
           }
           return translated
   ```

**Response Templates**:

```python
templates = {
    "eligible": """
✅ Good news! You are eligible for {opportunity_name}.

{explanation}

📋 Documents Required:
{documents}

⏰ Deadline: {deadline}

🔗 Apply here: {link}

💡 Tip: {tip}
""",
    
    "not_eligible": """
❌ Unfortunately, you are not eligible for {opportunity_name}.

{explanation}

🔄 But don't worry! Here are similar opportunities you can apply for:
{alternatives}
""",
    
    "alternatives": """
🔄 Since you missed {missed_opportunity}, here are alternatives:

{alternative_list}
"""
}
```

**API Response Format**:
- Success: HTTP 200 with formatted JSON
- Partial Success: HTTP 200 with warnings in metadata
- Error: HTTP 4xx/5xx with error message and request_id for debugging


## 4. Data Flow Explanation

### End-to-End Query Flow

```mermaid
sequenceDiagram
    participant User
    participant API
    participant ML as Multilingual Layer
    participant LLM as LLM Engine
    participant Vector as Vector DB
    participant Profile as Profile DB
    participant Formatter
    
    User->>API: "Am I eligible for PM Scholarship?" (Hindi)
    API->>ML: Detect language & translate
    ML->>API: Translated query (English)
    API->>Profile: Fetch user profile
    Profile->>API: User data
    API->>Vector: Semantic search for "PM Scholarship"
    Vector->>API: Top 5 relevant chunks
    API->>LLM: Context + Profile + Query
    LLM->>API: Eligibility analysis (JSON)
    API->>Formatter: Format response
    Formatter->>ML: Translate to Hindi
    ML->>Formatter: Translated response
    Formatter->>API: Final formatted response
    API->>User: Eligibility result (Hindi)
```

### Document Ingestion Flow

```mermaid
sequenceDiagram
    participant Admin
    participant Scraper
    participant Parser
    participant Chunker
    participant Embedder
    participant Vector as Vector DB
    participant Deadline as Deadline DB
    
    Admin->>Scraper: Trigger scrape job
    Scraper->>Scraper: Fetch government websites
    Scraper->>Parser: Raw HTML + PDFs
    Parser->>Parser: Extract text & metadata
    Parser->>Chunker: Document text
    Chunker->>Chunker: Split into chunks
    Chunker->>Embedder: Text chunks
    Embedder->>Embedder: Generate embeddings
    Embedder->>Vector: Store embeddings + metadata
    Parser->>Deadline: Store deadline info
    Deadline->>Admin: Ingestion complete
```

### Alternative Recommendation Flow

```mermaid
sequenceDiagram
    participant User
    participant API
    participant Vector as Vector DB
    participant Eligibility
    participant Deadline as Deadline DB
    participant LLM
    
    User->>API: "I missed UPSC exam, suggest alternatives"
    API->>Vector: Find similar opportunities
    Vector->>API: Top 20 similar exams
    API->>Eligibility: Check eligibility for each
    Eligibility->>API: Eligible alternatives
    API->>Deadline: Filter by active deadlines
    Deadline->>API: Active opportunities
    API->>API: Rank by relevance
    API->>LLM: Generate explanations
    LLM->>API: Why each is relevant
    API->>User: Top 3 alternatives with reasons
```

### Reminder Notification Flow

```mermaid
sequenceDiagram
    participant Scheduler
    participant DB as Deadline DB
    participant Subscriptions
    participant Dispatcher
    participant User
    
    Scheduler->>DB: Check deadlines (hourly)
    DB->>Scheduler: Opportunities with deadlines in [7d, 3d, 1d]
    Scheduler->>Subscriptions: Get subscribed users
    Subscriptions->>Scheduler: User list
    loop For each user
        Scheduler->>Dispatcher: Send reminder
        Dispatcher->>User: Email/SMS/Push notification
        Dispatcher->>Subscriptions: Mark reminder sent
    end
```

### Voice Interaction Flow

```mermaid
sequenceDiagram
    participant User
    participant Voice as Voice API
    participant STT
    participant Core as Core System
    participant TTS
    
    User->>Voice: Audio query (Hindi)
    Voice->>STT: Convert to text
    STT->>Voice: "मुझे छात्रवृत्ति चाहिए"
    Voice->>Core: Process text query
    Core->>Voice: Text response
    Voice->>TTS: Convert to speech (Hindi)
    TTS->>Voice: Audio response
    Voice->>User: Audio output
```

### DigiLocker Integration Flow

```mermaid
sequenceDiagram
    participant User
    participant System
    participant DigiLocker
    participant Parser
    participant Profile
    
    User->>System: Connect DigiLocker
    System->>DigiLocker: OAuth request
    DigiLocker->>User: Login & consent
    User->>DigiLocker: Approve
    DigiLocker->>System: Access token
    System->>DigiLocker: Request documents
    DigiLocker->>System: Document XML
    System->>Parser: Parse documents
    Parser->>Profile: Extract profile data
    Profile->>System: Update complete
    System->>User: Profile auto-filled
```


## 5. Technology Stack

### Backend

**API Framework**:
- Primary: FastAPI (Python) - async support, automatic OpenAPI docs
- Alternative: Express.js (Node.js) - if JavaScript ecosystem preferred

**Database**:
- Relational: PostgreSQL 15+ - user profiles, deadlines, subscriptions
- Vector: Pinecone (managed) or Qdrant (self-hosted) - document embeddings
- Cache: Redis 7+ - query caching, session management

**Background Jobs**:
- Celery + Redis - document ingestion, scraping, notifications
- Alternative: Bull (Node.js) or APScheduler (Python)

**LLM & AI**:
- LLM: OpenAI GPT-4-turbo or GPT-3.5-turbo
- Embeddings: sentence-transformers/all-MiniLM-L6-v2 or OpenAI text-embedding-ada-002
- Framework: LangChain - RAG orchestration

**Translation & Speech**:
- Translation: Google Cloud Translation API or IndicTrans2
- STT: Google Cloud Speech-to-Text or Whisper API
- TTS: Google Cloud Text-to-Speech or Amazon Polly

**Web Scraping**:
- Requests + BeautifulSoup4 - HTML parsing
- Playwright - JavaScript-heavy sites
- pdfplumber - PDF text extraction
- pytesseract - OCR for scanned documents

### Frontend

**Web Application**:
- Framework: React 18+ with TypeScript
- UI Library: Tailwind CSS + shadcn/ui
- State Management: Zustand or React Query
- Voice: Web Speech API or custom audio player

**Mobile Application** (Optional):
- React Native - cross-platform
- Alternative: Flutter

### Infrastructure

**Hosting**:
- API: AWS EC2, Google Cloud Run, or Railway
- Database: AWS RDS (PostgreSQL) or Supabase
- Vector DB: Pinecone (managed) or self-hosted Qdrant
- Static Assets: AWS S3 + CloudFront or Vercel

**Containerization**:
- Docker + Docker Compose - local development
- Kubernetes - production scaling (optional)

**CI/CD**:
- GitHub Actions - automated testing and deployment
- Alternative: GitLab CI or CircleCI

**Monitoring**:
- Application: Sentry - error tracking
- Logs: CloudWatch or Datadog
- Metrics: Prometheus + Grafana (optional)

### Development Tools

**Version Control**: Git + GitHub

**API Documentation**: Swagger/OpenAPI (auto-generated by FastAPI)

**Testing**:
- Unit: pytest (Python) or Jest (JavaScript)
- Integration: pytest + httpx
- Load: Locust or k6

**Code Quality**:
- Linting: Ruff (Python) or ESLint (JavaScript)
- Formatting: Black (Python) or Prettier (JavaScript)
- Type Checking: mypy (Python) or TypeScript

### Third-Party Services

**Authentication**: Auth0, Firebase Auth, or custom JWT

**Notifications**:
- Email: SendGrid or AWS SES
- SMS: Twilio or AWS SNS
- Push: Firebase Cloud Messaging

**DigiLocker**: Official DigiLocker API (requires government approval)

### Hackathon MVP Stack (Simplified)

For rapid prototyping in 24-48 hours:

- Backend: FastAPI + SQLite + Qdrant (local)
- Frontend: React + Tailwind CSS
- LLM: OpenAI API (GPT-3.5-turbo)
- Embeddings: sentence-transformers (local)
- Translation: Google Translate API (free tier)
- Hosting: Vercel (frontend) + Railway (backend)
- Skip: Voice interface, DigiLocker, advanced scraping


## 6. Security & Privacy

### Data Protection

**Encryption**:
- At Rest: AES-256 encryption for sensitive fields (income, disability, contact info)
- In Transit: TLS 1.3 for all API communications
- Database: Encrypted PostgreSQL volumes
- Tokens: Encrypted storage for OAuth tokens (DigiLocker, auth)

**Data Minimization**:
- Collect only necessary profile information
- Don't store DigiLocker documents permanently
- Auto-delete expired opportunities and old notifications
- Implement data retention policies (e.g., 2 years for inactive users)

**Access Control**:
```python
# Role-based access control
roles = {
    "user": ["read_own_profile", "update_own_profile", "query_opportunities"],
    "admin": ["read_all_profiles", "manage_documents", "view_logs"],
    "scraper": ["write_opportunities", "update_deadlines"]
}

def check_permission(user, action):
    return action in roles[user.role]
```

**Authentication**:
- JWT tokens with short expiry (15 minutes access, 7 days refresh)
- Secure password hashing (bcrypt with salt)
- Optional 2FA for sensitive operations
- Rate limiting on auth endpoints (5 attempts per 15 minutes)

### Privacy Compliance

**GDPR/Data Protection**:
- Right to access: `GET /profile/export` - download all user data
- Right to deletion: `DELETE /profile` - complete data removal within 30 days
- Right to rectification: `PUT /profile` - update incorrect data
- Consent management: Explicit opt-in for notifications and DigiLocker

**Data Sharing**:
- No third-party data sharing without explicit consent
- Anonymized analytics only (no PII)
- Clear privacy policy and terms of service

**Audit Logging**:
```sql
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY,
    user_id UUID,
    action VARCHAR(100),
    resource VARCHAR(100),
    timestamp TIMESTAMP,
    ip_address INET,
    user_agent TEXT
);

-- Log sensitive operations
INSERT INTO audit_logs (user_id, action, resource, timestamp, ip_address)
VALUES (?, 'profile_access', 'user_profile', NOW(), ?);
```

### API Security

**Rate Limiting**:
```python
# Per-user rate limits
limits = {
    "/query": "10 per minute",
    "/profile": "5 per minute",
    "/voice/query": "5 per minute",
    "/digilocker/*": "3 per minute"
}
```

**Input Validation**:
- Sanitize all user inputs to prevent injection attacks
- Validate file uploads (type, size, content)
- Use parameterized queries for database operations
- Implement CORS policies

**API Key Management**:
- Rotate API keys regularly (OpenAI, Google Cloud, etc.)
- Store keys in environment variables or secret managers (AWS Secrets Manager)
- Never commit keys to version control
- Use separate keys for dev/staging/production

### Vulnerability Prevention

**Common Threats**:
- SQL Injection: Use ORMs (SQLAlchemy) with parameterized queries
- XSS: Sanitize user inputs, use Content Security Policy headers
- CSRF: Implement CSRF tokens for state-changing operations
- DDoS: Use rate limiting, CDN (CloudFlare), and load balancers

**Dependency Management**:
- Regular security audits: `pip-audit` or `npm audit`
- Automated dependency updates: Dependabot
- Pin dependency versions in production

**Secure Defaults**:
```python
# Security headers
headers = {
    "X-Content-Type-Options": "nosniff",
    "X-Frame-Options": "DENY",
    "X-XSS-Protection": "1; mode=block",
    "Strict-Transport-Security": "max-age=31536000; includeSubDomains",
    "Content-Security-Policy": "default-src 'self'"
}
```

### Incident Response

**Monitoring**:
- Real-time alerts for suspicious activity (multiple failed logins, unusual API usage)
- Log aggregation and analysis
- Regular security audits and penetration testing

**Breach Protocol**:
1. Immediately revoke compromised credentials
2. Notify affected users within 72 hours
3. Investigate root cause and patch vulnerability
4. Document incident and response
5. Report to authorities if required by law


## 7. Scalability Plan

### Horizontal Scaling

**API Layer**:
- Stateless API servers behind load balancer
- Auto-scaling based on CPU/memory usage
- Target: Handle 1000 concurrent users initially, scale to 100k+

```yaml
# Kubernetes deployment example
apiVersion: apps/v1
kind: Deployment
metadata:
  name: civic-assistant-api
spec:
  replicas: 3  # Start with 3, auto-scale to 20
  template:
    spec:
      containers:
      - name: api
        image: civic-assistant:latest
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: civic-assistant-api
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

**Database Scaling**:
- PostgreSQL: Read replicas for query distribution
- Vector DB: Sharding by opportunity type or region
- Redis: Cluster mode for distributed caching

**Background Workers**:
- Celery workers: Scale based on queue length
- Separate queues for different priorities (urgent notifications, routine scraping)

### Caching Strategy

**Multi-Level Caching**:

1. **Application Cache** (Redis):
   ```python
   cache_config = {
       "user_profiles": {"ttl": 3600},  # 1 hour
       "opportunities": {"ttl": 1800},  # 30 minutes
       "llm_responses": {"ttl": 86400},  # 24 hours
       "translations": {"ttl": 604800}  # 7 days
   }
   ```

2. **CDN Cache** (CloudFront):
   - Static assets: 1 year
   - API responses (public data): 5 minutes
   - User-specific data: No cache

3. **Database Query Cache**:
   - Frequently accessed opportunities
   - Popular search queries
   - Deadline listings

**Cache Invalidation**:
```python
def invalidate_cache(event):
    if event.type == "opportunity_updated":
        cache.delete(f"opportunity:{event.opportunity_id}")
        cache.delete_pattern("opportunities:list:*")
    elif event.type == "profile_updated":
        cache.delete(f"profile:{event.user_id}")
```

### Database Optimization

**Indexing Strategy**:
```sql
-- Frequently queried fields
CREATE INDEX idx_opportunities_deadline ON opportunities(application_end) WHERE status = 'active';
CREATE INDEX idx_opportunities_type ON opportunities(type);
CREATE INDEX idx_user_category ON users(category);
CREATE INDEX idx_user_location ON users((location->>'state'), (location->>'district'));

-- Composite indexes for common queries
CREATE INDEX idx_opp_type_deadline ON opportunities(type, application_end) WHERE status = 'active';

-- Full-text search
CREATE INDEX idx_opportunities_fts ON opportunities USING GIN(to_tsvector('english', title || ' ' || organization));
```

**Query Optimization**:
- Use EXPLAIN ANALYZE to identify slow queries
- Implement pagination for large result sets
- Use connection pooling (PgBouncer)
- Batch database operations where possible

**Partitioning**:
```sql
-- Partition opportunities by year
CREATE TABLE opportunities_2024 PARTITION OF opportunities
    FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');

CREATE TABLE opportunities_2025 PARTITION OF opportunities
    FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
```

### Vector Database Scaling

**Pinecone** (Managed):
- Start with p1 pod (1M vectors, 100 QPS)
- Scale to p2 pods for higher throughput
- Use namespaces to organize by opportunity type

**Qdrant** (Self-hosted):
- Distributed deployment with multiple nodes
- Shard by opportunity category or region
- Replicate for high availability

**Optimization**:
```python
# Batch embedding generation
def batch_embed(texts, batch_size=32):
    embeddings = []
    for i in range(0, len(texts), batch_size):
        batch = texts[i:i+batch_size]
        embeddings.extend(model.encode(batch))
    return embeddings

# Approximate nearest neighbor search
vector_db.search(
    query_vector,
    top_k=20,
    ef=100,  # Exploration factor for HNSW
    include_metadata=True
)
```

### Performance Targets

**Response Times** (95th percentile):
- Simple query (cached): < 200ms
- Complex query (LLM): < 3s
- Voice query: < 5s
- Document ingestion: < 30s per document

**Throughput**:
- API: 1000 requests/second
- Background jobs: 100 documents/minute ingestion
- Notifications: 10,000 emails/hour

**Availability**:
- Uptime: 99.9% (8.76 hours downtime/year)
- Database: Multi-AZ deployment for failover
- API: Health checks and automatic restart

### Cost Optimization

**LLM Usage**:
- Use GPT-3.5-turbo for simple queries (10x cheaper than GPT-4)
- Implement aggressive caching (24-hour TTL)
- Batch similar queries
- Set max token limits

**Infrastructure**:
- Use spot instances for non-critical workers
- Auto-scale down during low-traffic hours
- Optimize database queries to reduce compute
- Use CDN for static assets

**Monitoring**:
```python
# Track costs per component
cost_metrics = {
    "llm_api_calls": {"count": 1000, "cost": 0.02},
    "vector_db_queries": {"count": 5000, "cost": 0.01},
    "translation_api": {"count": 500, "cost": 0.005}
}
```


## 8. Future Enhancements

### Phase 2 Features (Post-MVP)

**1. Advanced Personalization**
- Machine learning model to predict user interests based on query history
- Proactive opportunity suggestions: "Based on your profile, you might be interested in..."
- Personalized deadline reminders based on user behavior (early vs. last-minute applicants)

**2. Application Tracking**
- Track application status across multiple opportunities
- Integration with government portals to fetch application status
- Timeline view of all applications with status updates

**3. Document Management**
- Secure document storage within The system
- Document templates for common applications
- Auto-fill application forms using stored documents
- Document expiry tracking (e.g., income certificate valid for 6 months)

**4. Community Features**
- User forums for discussing opportunities
- Success stories and application tips
- Peer review of application documents
- Q&A section with verified answers

**5. Enhanced Analytics**
- Dashboard showing application success rates
- Opportunity popularity and competition metrics
- Historical data on cutoffs and selection criteria
- Predictive analytics for admission chances

### Phase 3 Features (Long-term)

**1. AI-Powered Application Assistant**
- Generate application essays and statements of purpose
- Review and improve application documents
- Mock interview preparation with AI
- Personalized study plans for competitive exams

**2. Expanded Coverage**
- International scholarships and opportunities
- Private sector scholarships and internships
- Research grants and fellowships
- Skill development programs and certifications

**3. Mobile-First Features**
- Offline mode for areas with poor connectivity
- SMS-based interface for feature phones
- WhatsApp bot integration
- Progressive Web App (PWA) for app-like experience

**4. Advanced Voice Features**
- Multi-turn conversational AI
- Voice-based form filling
- Regional accent support
- Voice authentication for secure access

**5. Blockchain Integration**
- Verifiable credentials on blockchain
- Tamper-proof application records
- Smart contracts for scholarship disbursement
- Decentralized identity management

### Technical Improvements

**1. Performance Optimization**
- Edge computing for faster response times
- GraphQL API for flexible data fetching
- Server-side rendering for better SEO
- Progressive image loading

**2. AI/ML Enhancements**
- Fine-tuned LLM on Indian government documents
- Custom embedding model for better semantic search
- Automated document classification and tagging
- Anomaly detection for fraudulent opportunities

**3. Integration Ecosystem**
- API marketplace for third-party integrations
- Webhooks for real-time updates
- OAuth provider for other apps to use our authentication
- Export data to popular productivity tools (Google Calendar, Notion)

**4. Advanced Monitoring**
- User behavior analytics
- A/B testing framework
- Performance profiling and optimization
- Predictive scaling based on usage patterns

### Accessibility Improvements

**1. Enhanced Accessibility**
- Screen reader optimization
- High contrast mode
- Keyboard navigation
- Dyslexia-friendly fonts and layouts

**2. Inclusive Design**
- Support for more regional languages (Odia, Assamese, etc.)
- Sign language video support
- Simplified language mode for low-literacy users
- Audio descriptions for visual content

### Compliance and Governance

**1. Regulatory Compliance**
- Digital India compliance
- Accessibility standards (WCAG 2.1 AA)
- Data localization requirements
- Regular security audits and certifications

**2. Quality Assurance**
- Automated testing for all features
- User acceptance testing with diverse user groups
- Continuous monitoring and feedback loops
- Regular updates based on user feedback

### Sustainability

**1. Environmental Impact**
- Carbon-neutral hosting
- Optimize for energy efficiency
- Green coding practices
- Sustainable infrastructure choices

**2. Social Impact**
- Free tier for economically disadvantaged users
- Partnerships with NGOs and educational institutions
- Scholarship fund for platform users
- Open-source core components for community benefit

### Monetization Strategy (Optional)

**1. Freemium Model**
- Free: Basic eligibility checking, 5 queries/day
- Premium: Unlimited queries, priority support, advanced features
- Enterprise: Bulk access for educational institutions

**2. B2B Services**
- White-label solution for state governments
- API access for educational institutions
- Analytics dashboard for policy makers
- Custom integrations for organizations

**3. Partnerships**
- Affiliate commissions from coaching institutes
- Sponsored opportunities (clearly marked)
- Government contracts for citizen services
- Grant funding from social impact investors

### Roadmap Timeline

**Q1 2024**: MVP launch with core features
**Q2 2024**: Voice interface, DigiLocker integration
**Q3 2024**: Mobile app, community features
**Q4 2024**: Advanced analytics, application tracking
**2025**: International expansion, AI assistant, blockchain integration

---

## Conclusion

This design provides a comprehensive, modular architecture for the Civic Intelligence Assistant. The system is designed to be:

- **Scalable**: From hackathon prototype to production-ready system
- **Accessible**: Multilingual, voice-enabled, inclusive design
- **Intelligent**: RAG-based reasoning with LLM-powered explanations
- **Privacy-First**: Encryption, minimal data retention, user control
- **Extensible**: Clear interfaces for adding new features

The modular design allows for incremental development, starting with core features (document ingestion, eligibility matching, basic UI) and progressively adding advanced capabilities (voice, DigiLocker, recommendations).

For a hackathon MVP, focus on:
1. Document ingestion pipeline (A)
2. User profiling (B)
3. Eligibility matching (C)
4. Basic web UI
5. Simple deadline tracking

This provides a working demo that showcases the core value proposition while leaving room for future enhancements.
