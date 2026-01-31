# Design Document: Nirantar Seva

## Overview

Nirantar Seva is an offline-first Android application that enables ASHA workers to perform health screenings in rural areas without internet connectivity. The app uses on-device machine learning for anemia detection (via eye photos) and TB screening (via cough audio), storing all data locally and syncing to a backend server when connectivity becomes available.

The design prioritizes simplicity for beginner developers and reliability for field use on low-end Android devices. All ML inference happens on-device using pre-trained TensorFlow Lite models, and data persistence uses Android's Room library over SQLite.

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Presentation Layer                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Home UI    │  │ Anemia UI    │  │   TB UI      │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│  ┌──────────────┐  ┌──────────────┐                    │
│  │  Sync UI     │  │  Results UI  │                    │
│  └──────────────┘  └──────────────┘                    │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                     Business Logic Layer                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Screening   │  │  ML Inference│  │  Sync        │  │
│  │  Manager     │  │  Engine      │  │  Manager     │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                     Data Layer                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Room DB     │  │  File Storage│  │  TFLite      │  │
│  │  (SQLite)    │  │  Manager     │  │  Models      │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                     Platform Layer                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  CameraX     │  │ MediaRecorder│  │ WorkManager  │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│  ┌──────────────┐  ┌──────────────┐                    │
│  │  Connectivity│  │  Android     │                    │
│  │  Manager     │  │  Keystore    │                    │
│  └──────────────┘  └──────────────┘                    │
└─────────────────────────────────────────────────────────┘
```

### Architectural Principles

1. **Offline-First**: All core functionality works without network connectivity
2. **Layered Architecture**: Clear separation between UI, business logic, and data layers
3. **MVVM Pattern**: Use Android's ViewModel and LiveData for reactive UI updates
4. **Single Responsibility**: Each component has one clear purpose
5. **Beginner-Friendly**: Use Android's recommended libraries and patterns

## Components and Interfaces

### 1. Presentation Layer Components

#### HomeActivity
Main entry point for the application.

**Responsibilities:**
- Display two primary action buttons: "Anemia Screening" and "TB Screening"
- Navigate to respective screening activities
- Show sync status indicator
- Handle permission requests (camera, microphone, storage)

**Interface:**
```kotlin
class HomeActivity : AppCompatActivity() {
    fun navigateToAnemiaScreening()
    fun navigateToTBScreening()
    fun navigateToSyncStatus()
    fun checkAndRequestPermissions()
}
```

#### AnemiaScreeningActivity
Handles anemia detection workflow.

**Responsibilities:**
- Initialize CameraX for eye photo capture
- Display camera preview with focus indicators
- Capture and save eye photos
- Trigger ML inference
- Display screening results

**Interface:**
```kotlin
class AnemiaScreeningActivity : AppCompatActivity() {
    private lateinit var viewModel: AnemiaViewModel
    private lateinit var cameraProvider: ProcessCameraProvider
    
    fun initializeCamera()
    fun capturePhoto()
    fun displayResult(result: ScreeningResult)
    fun savePatientRecord(photo: File, result: ScreeningResult)
}
```

#### TBScreeningActivity
Handles TB screening workflow.

**Responsibilities:**
- Initialize MediaRecorder for audio capture
- Display recording UI with visual feedback
- Record and save cough audio
- Trigger ML inference
- Display screening results

**Interface:**
```kotlin
class TBScreeningActivity : AppCompatActivity() {
    private lateinit var viewModel: TBViewModel
    private lateinit var mediaRecorder: MediaRecorder
    
    fun initializeRecorder()
    fun startRecording()
    fun stopRecording()
    fun displayResult(result: ScreeningResult)
    fun savePatientRecord(audio: File, result: ScreeningResult)
}
```

#### SyncStatusActivity
Displays sync queue and allows manual sync trigger.

**Responsibilities:**
- Show list of pending patient records
- Display sync progress
- Allow manual sync trigger
- Show sync history

**Interface:**
```kotlin
class SyncStatusActivity : AppCompatActivity() {
    private lateinit var viewModel: SyncViewModel
    
    fun displayPendingRecords(records: List<PatientRecord>)
    fun triggerManualSync()
    fun showSyncProgress(progress: Int, total: Int)
}
```

### 2. Business Logic Layer Components

#### ScreeningManager
Coordinates the screening workflow.

**Responsibilities:**
- Orchestrate photo/audio capture
- Invoke ML inference
- Save patient records to database
- Add records to sync queue

**Interface:**
```kotlin
class ScreeningManager(
    private val mlEngine: MLInferenceEngine,
    private val repository: PatientRepository,
    private val fileManager: FileStorageManager
) {
    suspend fun processAnemiaScreening(photoFile: File): ScreeningResult
    suspend fun processTBScreening(audioFile: File): ScreeningResult
    suspend fun savePatientRecord(record: PatientRecord): Long
}
```

#### MLInferenceEngine
Handles TensorFlow Lite model loading and inference.

**Responsibilities:**
- Load TFLite models from assets
- Run inference on images and audio
- Return screening results with confidence scores

**Interface:**
```kotlin
class MLInferenceEngine(private val context: Context) {
    private lateinit var anemiaInterpreter: Interpreter
    private lateinit var tbInterpreter: Interpreter
    
    fun initialize()
    fun detectAnemia(imageBitmap: Bitmap): ScreeningResult
    fun detectTB(audioData: FloatArray): ScreeningResult
    fun close()
}
```

**Model Details:**
- Anemia Model: Input 224x224 RGB image, Output: [probability_anemic, probability_normal]
- TB Model: Input: 16kHz audio spectrogram, Output: [probability_tb, probability_normal]
- Both models use quantized INT8 format for efficiency

#### SyncManager
Manages background data synchronization.

**Responsibilities:**
- Monitor network connectivity
- Queue patient records for upload
- Upload records to backend server
- Handle sync failures and retries
- Update sync status in database

**Interface:**
```kotlin
class SyncManager(
    private val repository: PatientRepository,
    private val apiClient: BackendApiClient,
    private val connectivityManager: ConnectivityManager
) {
    fun isNetworkAvailable(): Boolean
    suspend fun syncPendingRecords(): SyncResult
    suspend fun uploadRecord(record: PatientRecord): Boolean
    fun scheduleSyncWork()
}
```

#### SyncWorker (WorkManager)
Background worker for automatic sync.

**Interface:**
```kotlin
class SyncWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {
    override suspend fun doWork(): Result
}
```

**Constraints:**
- Requires network connectivity
- Runs when battery is not low
- Retries with exponential backoff on failure

### 3. Data Layer Components

#### PatientRepository
Abstraction over data sources (Room DB and file storage).

**Responsibilities:**
- CRUD operations for patient records
- Query sync queue
- Update sync status
- Manage database transactions

**Interface:**
```kotlin
class PatientRepository(
    private val patientDao: PatientDao,
    private val fileManager: FileStorageManager
) {
    suspend fun insertPatientRecord(record: PatientRecord): Long
    suspend fun getPendingRecords(): List<PatientRecord>
    suspend fun markAsSynced(recordId: Long)
    suspend fun getAllRecords(): List<PatientRecord>
    suspend fun getRecordById(id: Long): PatientRecord?
}
```

#### PatientDao (Room)
Database access object for patient records.

**Interface:**
```kotlin
@Dao
interface PatientDao {
    @Insert
    suspend fun insert(record: PatientRecordEntity): Long
    
    @Query("SELECT * FROM patient_records WHERE synced = 0 ORDER BY created_at ASC")
    suspend fun getPendingRecords(): List<PatientRecordEntity>
    
    @Query("UPDATE patient_records SET synced = 1 WHERE id = :recordId")
    suspend fun markAsSynced(recordId: Long)
    
    @Query("SELECT * FROM patient_records")
    suspend fun getAllRecords(): List<PatientRecordEntity>
    
    @Query("SELECT * FROM patient_records WHERE id = :id")
    suspend fun getRecordById(id: Long): PatientRecordEntity?
}
```

#### FileStorageManager
Manages file operations for photos and audio.

**Responsibilities:**
- Save photos and audio to internal storage
- Compress images to meet size limits
- Retrieve files for sync
- Delete files after successful sync

**Interface:**
```kotlin
class FileStorageManager(private val context: Context) {
    fun savePhoto(bitmap: Bitmap): File
    fun saveAudio(audioPath: String): File
    fun getFile(filePath: String): File?
    fun deleteFile(filePath: String): Boolean
    fun getStorageUsage(): StorageInfo
}
```

#### BackendApiClient
HTTP client for backend communication.

**Responsibilities:**
- Upload patient records to server
- Handle authentication (if required)
- Retry failed requests
- Use HTTPS for secure transmission

**Interface:**
```kotlin
class BackendApiClient(private val baseUrl: String) {
    suspend fun uploadPatientRecord(record: PatientRecord): ApiResponse
    suspend fun uploadFile(file: File, recordId: Long): ApiResponse
}
```

**API Endpoints:**
- POST /api/records - Upload patient record metadata
- POST /api/records/{id}/photo - Upload eye photo
- POST /api/records/{id}/audio - Upload cough audio

## Data Models

### PatientRecord
Core domain model representing a screening session.

```kotlin
data class PatientRecord(
    val id: Long = 0,
    val screeningType: ScreeningType, // ANEMIA or TB
    val result: ScreeningResult,
    val filePath: String, // Path to photo or audio file
    val createdAt: Long, // Timestamp in milliseconds
    val synced: Boolean = false,
    val syncAttempts: Int = 0
)

enum class ScreeningType {
    ANEMIA,
    TB
}
```

### ScreeningResult
Result from ML model inference.

```kotlin
data class ScreeningResult(
    val isPositive: Boolean, // True if anemia/TB detected
    val confidence: Float, // Confidence score 0.0 to 1.0
    val timestamp: Long
)
```

### PatientRecordEntity (Room)
Database entity for persistence.

```kotlin
@Entity(tableName = "patient_records")
data class PatientRecordEntity(
    @PrimaryKey(autoGenerate = true)
    val id: Long = 0,
    
    @ColumnInfo(name = "screening_type")
    val screeningType: String, // "ANEMIA" or "TB"
    
    @ColumnInfo(name = "is_positive")
    val isPositive: Boolean,
    
    @ColumnInfo(name = "confidence")
    val confidence: Float,
    
    @ColumnInfo(name = "file_path")
    val filePath: String,
    
    @ColumnInfo(name = "created_at")
    val createdAt: Long,
    
    @ColumnInfo(name = "synced")
    val synced: Boolean = false,
    
    @ColumnInfo(name = "sync_attempts")
    val syncAttempts: Int = 0
)
```

### StorageInfo
Information about device storage usage.

```kotlin
data class StorageInfo(
    val totalSpace: Long, // Total storage in bytes
    val usedSpace: Long, // Used storage in bytes
    val availableSpace: Long, // Available storage in bytes
    val usagePercentage: Float // Percentage used (0-100)
)
```

### SyncResult
Result of a sync operation.

```kotlin
data class SyncResult(
    val totalRecords: Int,
    val successfulUploads: Int,
    val failedUploads: Int,
    val failedRecordIds: List<Long>
)
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property Reflection

After analyzing all acceptance criteria, I identified several areas where properties can be consolidated:

**Consolidations:**
1. Properties 1.4 and 2.5 (ML inference timing) can be combined into a single property about inference performance across both models
2. Properties 1.6 and 2.6 (offline functionality) can be combined into a single property about offline operation for all screening types
3. Properties 3.2 and 3.3 (file size limits) can be combined into a single property about file size constraints
4. Properties 9.1, 9.2, and 9.3 (sync queue display) can be combined into a single property about UI-database consistency
5. Properties 10.1 and 10.2 (quality constraints) can be combined into a single property about media capture quality

**Redundancies Eliminated:**
- Property 1.2 (photo saving) is subsumed by Property 1.5 (storing result with photo) - if the result is stored with the photo, the photo must have been saved
- Property 2.3 (audio saving) is subsumed by Property 2.4 (running inference on saved audio) - inference requires the file to be saved
- Property 4.3 (marking as synced) is a natural consequence of Property 4.2 (uploading in order) - successful upload implies status update

### Correctness Properties

Property 1: Photo capture and persistence
*For any* captured eye photo, the App should save it to local storage and the file should be retrievable with size not exceeding 2MB
**Validates: Requirements 1.2, 3.2**

Property 2: Audio capture and persistence
*For any* completed cough recording, the App should save it to local storage and the file should be retrievable with size not exceeding 5MB
**Validates: Requirements 2.3, 3.3**

Property 3: ML inference triggers on media save
*For any* saved photo or audio file, the corresponding ML model (anemia or TB) should be invoked for inference
**Validates: Requirements 1.3, 2.4**

Property 4: ML inference performance
*For any* valid input (photo or audio), ML model inference should complete and return a result within 5 seconds
**Validates: Requirements 1.4, 2.5, 5.3**

Property 5: Screening result persistence
*For any* generated screening result, it should be stored in the database as a PatientRecord with the associated media file path
**Validates: Requirements 1.5**

Property 6: Offline operation completeness
*For any* screening workflow (anemia or TB), all operations from capture to result storage should complete successfully without network connectivity
**Validates: Requirements 1.6, 2.6**

Property 7: Audio recording duration constraints
*For any* cough audio recording, the duration should be between 3 and 10 seconds inclusive
**Validates: Requirements 2.2**

Property 8: Database persistence round-trip
*For any* PatientRecord inserted into the database, querying by its ID should return an equivalent record
**Validates: Requirements 3.1**

Property 9: Media file size constraints
*For any* saved media file (photo or audio), the file size should not exceed the specified limit (2MB for photos, 5MB for audio)
**Validates: Requirements 3.2, 3.3**

Property 10: Transaction atomicity
*For any* database write operation, if the operation fails, no partial data should be persisted to the database
**Validates: Requirements 3.5**

Property 11: Crash recovery
*For any* PatientRecord saved before app termination (normal or crash), the record should be retrievable after app restart
**Validates: Requirements 3.6**

Property 12: Sync chronological ordering
*For any* set of pending PatientRecords in the sync queue, they should be uploaded to the backend in chronological order (oldest first)
**Validates: Requirements 4.2**

Property 13: Sync status update
*For any* PatientRecord successfully uploaded to the backend, its synced flag should be set to true in the local database
**Validates: Requirements 4.3**

Property 14: Sync resumption after connectivity loss
*For any* sync operation interrupted by network loss, when connectivity is restored, the sync should resume from the next unsynced record without re-uploading already synced records
**Validates: Requirements 4.4**

Property 15: Background sync non-blocking
*For any* sync operation running in the background, the UI should remain responsive and user interactions should not be blocked
**Validates: Requirements 4.6**

Property 16: Button accessibility sizing
*For any* interactive button in the UI, the touch target size should be at least 48dp by 48dp
**Validates: Requirements 6.2**

Property 17: Text readability sizing
*For any* text displayed in the UI, the font size should be at least 16sp
**Validates: Requirements 6.4**

Property 18: UI transition performance
*For any* screen transition on minimum spec devices (2GB RAM), the transition should complete within 1 second
**Validates: Requirements 7.3**

Property 19: Data encryption at rest
*For any* PatientRecord stored in the database, sensitive fields should be encrypted using Android Keystore
**Validates: Requirements 8.1**

Property 20: Network isolation during offline mode
*For any* operation performed while not in sync mode, no network requests should be made
**Validates: Requirements 8.2**

Property 21: HTTPS protocol enforcement
*For any* network request made during sync, the protocol should be HTTPS
**Validates: Requirements 8.5**

Property 22: Sync queue UI consistency
*For any* state of the sync queue in the database, the displayed count and record details in the UI should match the actual database state
**Validates: Requirements 9.1, 9.2, 9.3**

Property 23: Media capture quality constraints
*For any* captured photo, the resolution should be at least 640x480 pixels, and for any audio recording, the sample rate should be at least 16kHz
**Validates: Requirements 10.1, 10.2**

## Error Handling

### Error Categories and Handling Strategies

#### 1. Camera/Microphone Access Errors

**Scenarios:**
- Permission denied by user
- Camera/microphone in use by another app
- Hardware not available

**Handling:**
```kotlin
try {
    cameraProvider.bindToLifecycle(...)
} catch (e: CameraAccessException) {
    // Show user-friendly error dialog
    showErrorDialog("Unable to access camera. Please check permissions.")
    // Log error for debugging
    Log.e(TAG, "Camera access failed", e)
    // Disable camera-dependent features
    disableAnemiaScreening()
}
```

**User Experience:**
- Display clear error message in Hindi and English
- Provide button to open app settings for permission grant
- Gracefully disable affected feature without crashing

#### 2. ML Model Loading Errors

**Scenarios:**
- Model file corrupted or missing
- Insufficient memory to load model
- Incompatible model format

**Handling:**
```kotlin
try {
    anemiaInterpreter = Interpreter(loadModelFile("anemia_model.tflite"))
} catch (e: IOException) {
    Log.e(TAG, "Failed to load anemia model", e)
    showErrorDialog("Anemia screening unavailable. Please reinstall the app.")
    disableAnemiaScreening()
} catch (e: OutOfMemoryError) {
    Log.e(TAG, "Insufficient memory for model", e)
    showErrorDialog("Device memory too low. Please close other apps.")
}
```

**User Experience:**
- Inform user which screening feature is unavailable
- Suggest remediation (reinstall, free memory)
- Allow other features to continue working

#### 3. Storage Errors

**Scenarios:**
- Insufficient storage space
- Storage permission denied
- File system errors

**Handling:**
```kotlin
fun savePhoto(bitmap: Bitmap): File? {
    val storageInfo = getStorageUsage()
    if (storageInfo.availableSpace < MIN_REQUIRED_SPACE) {
        showErrorDialog("Storage full. Please sync data or free up space.")
        return null
    }
    
    try {
        val file = File(context.filesDir, "photo_${System.currentTimeMillis()}.jpg")
        FileOutputStream(file).use { out ->
            bitmap.compress(Bitmap.CompressFormat.JPEG, 85, out)
        }
        return file
    } catch (e: IOException) {
        Log.e(TAG, "Failed to save photo", e)
        showErrorDialog("Unable to save photo. Please try again.")
        return null
    }
}
```

**User Experience:**
- Warn user when storage reaches 80% capacity
- Prompt to sync data to free space
- Prevent new captures when storage critically low

#### 4. Database Errors

**Scenarios:**
- Database corruption
- Transaction failures
- Query errors

**Handling:**
```kotlin
suspend fun insertPatientRecord(record: PatientRecord): Long? {
    return try {
        database.withTransaction {
            patientDao.insert(record.toEntity())
        }
    } catch (e: SQLiteException) {
        Log.e(TAG, "Database error", e)
        showErrorDialog("Failed to save record. Please try again.")
        null
    }
}
```

**User Experience:**
- Retry failed operations automatically (up to 3 times)
- Inform user if data cannot be saved
- Preserve captured media for manual retry

#### 5. Network/Sync Errors

**Scenarios:**
- Network timeout
- Server unavailable
- Authentication failure
- Partial upload failure

**Handling:**
```kotlin
suspend fun uploadRecord(record: PatientRecord): Boolean {
    return try {
        val response = apiClient.uploadPatientRecord(record)
        if (response.isSuccessful) {
            repository.markAsSynced(record.id)
            true
        } else {
            Log.w(TAG, "Upload failed: ${response.code}")
            incrementSyncAttempts(record.id)
            false
        }
    } catch (e: IOException) {
        Log.e(TAG, "Network error during sync", e)
        incrementSyncAttempts(record.id)
        false
    }
}
```

**Retry Strategy:**
- Exponential backoff: 1 min, 5 min, 15 min
- Maximum 3 attempts per record
- Flag for manual review after 3 failures

**User Experience:**
- Show sync progress with success/failure counts
- Allow user to retry failed uploads manually
- Notify when sync completes or requires attention

#### 6. ML Inference Errors

**Scenarios:**
- Invalid input format
- Model inference timeout
- Unexpected model output

**Handling:**
```kotlin
fun detectAnemia(imageBitmap: Bitmap): ScreeningResult? {
    try {
        val inputArray = preprocessImage(imageBitmap)
        val outputArray = Array(1) { FloatArray(2) }
        
        anemiaInterpreter.run(inputArray, outputArray)
        
        val confidence = outputArray[0][0]
        return ScreeningResult(
            isPositive = confidence > 0.5f,
            confidence = confidence,
            timestamp = System.currentTimeMillis()
        )
    } catch (e: IllegalArgumentException) {
        Log.e(TAG, "Invalid input for model", e)
        showErrorDialog("Photo quality insufficient. Please retake.")
        return null
    } catch (e: Exception) {
        Log.e(TAG, "Inference failed", e)
        showErrorDialog("Analysis failed. Please try again.")
        return null
    }
}
```

**User Experience:**
- Allow user to retake photo/audio
- Provide guidance on capture quality
- Save media even if inference fails (for later retry)

### Error Logging Strategy

For hackathon/beginner context, use simple Android logging:

```kotlin
object AppLogger {
    private const val TAG = "NirantarSeva"
    
    fun logError(component: String, message: String, throwable: Throwable? = null) {
        Log.e(TAG, "[$component] $message", throwable)
    }
    
    fun logWarning(component: String, message: String) {
        Log.w(TAG, "[$component] $message")
    }
    
    fun logInfo(component: String, message: String) {
        Log.i(TAG, "[$component] $message")
    }
}
```

## Testing Strategy

### Dual Testing Approach

The testing strategy combines unit tests for specific examples and edge cases with property-based tests for universal correctness properties. Both approaches are complementary and necessary for comprehensive coverage.

**Unit Tests:**
- Focus on specific examples that demonstrate correct behavior
- Test edge cases and error conditions
- Verify integration points between components
- Use JUnit 4 and AndroidX Test libraries

**Property-Based Tests:**
- Verify universal properties across many generated inputs
- Use Kotest property testing library for Kotlin
- Each test runs minimum 100 iterations with randomized inputs
- Each property test references its design document property

### Testing Tools and Libraries

**For Unit Testing:**
- JUnit 4: Core testing framework
- AndroidX Test: Android-specific testing utilities
- Mockito: Mocking framework for dependencies
- Robolectric: Android framework simulation for local tests
- Espresso: UI testing framework

**For Property-Based Testing:**
- Kotest: Property testing library for Kotlin
- Configuration: Minimum 100 iterations per property test
- Generators: Custom generators for domain models

### Property-Based Test Configuration

Each property test must:
1. Run minimum 100 iterations
2. Include a comment tag referencing the design property
3. Use format: `// Feature: nirantar-seva, Property N: [property text]`

Example:
```kotlin
class ScreeningPropertiesTest : StringSpec({
    // Feature: nirantar-seva, Property 8: Database persistence round-trip
    "any PatientRecord inserted should be retrievable by ID" {
        checkAll(100, Arb.patientRecord()) { record ->
            val id = repository.insertPatientRecord(record)
            val retrieved = repository.getRecordById(id)
            
            retrieved shouldNotBe null
            retrieved?.screeningType shouldBe record.screeningType
            retrieved?.result shouldBe record.result
        }
    }
})
```

### Test Organization

```
app/
├── src/
│   ├── test/                    # Local unit tests
│   │   ├── java/com/nirantarseva/
│   │   │   ├── data/
│   │   │   │   ├── PatientRepositoryTest.kt
│   │   │   │   ├── FileStorageManagerTest.kt
│   │   │   ├── ml/
│   │   │   │   ├── MLInferenceEngineTest.kt
│   │   │   ├── sync/
│   │   │   │   ├── SyncManagerTest.kt
│   │   │   ├── properties/
│   │   │   │   ├── ScreeningPropertiesTest.kt
│   │   │   │   ├── StoragePropertiesTest.kt
│   │   │   │   ├── SyncPropertiesTest.kt
│   │   │   │   ├── UIPropertiesTest.kt
│   │
│   ├── androidTest/             # Instrumented tests
│   │   ├── java/com/nirantarseva/
│   │   │   ├── ui/
│   │   │   │   ├── HomeActivityTest.kt
│   │   │   │   ├── AnemiaScreeningTest.kt
│   │   │   │   ├── TBScreeningTest.kt
│   │   │   ├── integration/
│   │   │   │   ├── EndToEndScreeningTest.kt
│   │   │   │   ├── OfflineSyncTest.kt
```

### Unit Test Coverage

**Data Layer Tests:**
- PatientRepository CRUD operations
- Database transaction handling
- File storage and retrieval
- Storage space calculations

**Business Logic Tests:**
- ScreeningManager workflow coordination
- ML model loading and inference
- Sync queue management
- Error handling scenarios

**UI Tests:**
- Activity lifecycle handling
- User interaction flows
- Permission request handling
- Error dialog display

### Property-Based Test Coverage

**Property 8: Database persistence round-trip**
```kotlin
// Feature: nirantar-seva, Property 8: Database persistence round-trip
checkAll(Arb.patientRecord()) { record ->
    val id = repository.insertPatientRecord(record)
    val retrieved = repository.getRecordById(id)
    retrieved shouldBe equivalent to record
}
```

**Property 6: Offline operation completeness**
```kotlin
// Feature: nirantar-seva, Property 6: Offline operation completeness
checkAll(Arb.screeningType(), Arb.mediaFile()) { type, file ->
    disableNetwork()
    val result = screeningManager.processScreening(type, file)
    result shouldNotBe null
    result.synced shouldBe false
}
```

**Property 12: Sync chronological ordering**
```kotlin
// Feature: nirantar-seva, Property 12: Sync chronological ordering
checkAll(Arb.list(Arb.patientRecord(), 5..20)) { records ->
    records.forEach { repository.insertPatientRecord(it) }
    val pending = repository.getPendingRecords()
    pending shouldBe sortedBy { it.createdAt }
}
```

**Property 23: Media capture quality constraints**
```kotlin
// Feature: nirantar-seva, Property 23: Media capture quality constraints
checkAll(Arb.capturedPhoto()) { photo ->
    photo.width shouldBeGreaterThanOrEqual 640
    photo.height shouldBeGreaterThanOrEqual 480
}

checkAll(Arb.audioRecording()) { audio ->
    audio.sampleRate shouldBeGreaterThanOrEqual 16000
}
```

### Integration Testing

**End-to-End Screening Flow:**
1. Launch app
2. Navigate to screening feature
3. Capture media (photo/audio)
4. Verify ML inference runs
5. Verify result displayed
6. Verify record saved to database
7. Verify record appears in sync queue

**Offline-to-Online Sync Flow:**
1. Disable network
2. Create multiple patient records
3. Verify records queued locally
4. Enable network
5. Verify automatic sync triggers
6. Verify records uploaded in order
7. Verify sync status updated

### Test Data Generators

For property-based testing, create custom generators:

```kotlin
object Generators {
    fun Arb.Companion.patientRecord() = arbitrary {
        PatientRecord(
            id = Arb.long(0..Long.MAX_VALUE).bind(),
            screeningType = Arb.enum<ScreeningType>().bind(),
            result = Arb.screeningResult().bind(),
            filePath = Arb.string(10..50).bind(),
            createdAt = Arb.long(0..System.currentTimeMillis()).bind(),
            synced = Arb.bool().bind(),
            syncAttempts = Arb.int(0..3).bind()
        )
    }
    
    fun Arb.Companion.screeningResult() = arbitrary {
        ScreeningResult(
            isPositive = Arb.bool().bind(),
            confidence = Arb.float(0f..1f).bind(),
            timestamp = Arb.long(0..System.currentTimeMillis()).bind()
        )
    }
    
    fun Arb.Companion.capturedPhoto() = arbitrary {
        Bitmap.createBitmap(
            Arb.int(640..1920).bind(),
            Arb.int(480..1080).bind(),
            Bitmap.Config.ARGB_8888
        )
    }
}
```

### Testing Priorities for Hackathon

Given the hackathon timeline, prioritize:

1. **Critical Path Tests** (Must Have):
   - Photo capture and save
   - Audio recording and save
   - ML inference execution
   - Database persistence
   - Basic sync functionality

2. **Property Tests** (Should Have):
   - Offline operation (Property 6)
   - Database round-trip (Property 8)
   - File size constraints (Property 9)
   - Sync ordering (Property 12)

3. **Edge Cases** (Nice to Have):
   - Storage full scenarios
   - Network interruption during sync
   - Model loading failures
   - Crash recovery

### Continuous Testing During Development

For beginner developers in hackathon:
- Run unit tests after each component implementation
- Use Android Studio's built-in test runner
- Fix failing tests before moving to next component
- Run property tests before final submission

## Implementation Notes for Beginners

### Development Environment Setup

1. **Android Studio**: Download latest stable version (Hedgehog or newer)
2. **Android SDK**: Install SDK for API 26 (Android 8.0) minimum
3. **Emulator**: Create AVD with 2GB RAM, API 26, for testing
4. **Dependencies**: Add to `build.gradle`:

```gradle
dependencies {
    // Core Android
    implementation 'androidx.core:core-ktx:1.12.0'
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.google.android.material:material:1.11.0'
    
    // Room Database
    implementation 'androidx.room:room-runtime:2.6.1'
    implementation 'androidx.room:room-ktx:2.6.1'
    kapt 'androidx.room:room-compiler:2.6.1'
    
    // CameraX
    implementation 'androidx.camera:camera-camera2:1.3.1'
    implementation 'androidx.camera:camera-lifecycle:1.3.1'
    implementation 'androidx.camera:camera-view:1.3.1'
    
    // TensorFlow Lite
    implementation 'org.tensorflow:tensorflow-lite:2.14.0'
    implementation 'org.tensorflow:tensorflow-lite-support:0.4.4'
    
    // WorkManager
    implementation 'androidx.work:work-runtime-ktx:2.9.0'
    
    // Networking
    implementation 'com.squareup.retrofit2:retrofit:2.9.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.9.0'
    
    // Testing
    testImplementation 'junit:junit:4.13.2'
    testImplementation 'io.kotest:kotest-runner-junit5:5.8.0'
    testImplementation 'io.kotest:kotest-assertions-core:5.8.0'
    testImplementation 'io.kotest:kotest-property:5.8.0'
    androidTestImplementation 'androidx.test.ext:junit:1.1.5'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.5.1'
}
```

### Simplified Implementation Approach

**Phase 1: Basic UI and Navigation (Day 1)**
- Create HomeActivity with two buttons
- Create AnemiaScreeningActivity and TBScreeningActivity
- Implement basic navigation

**Phase 2: Camera and Audio Capture (Day 1-2)**
- Implement CameraX for photo capture
- Implement MediaRecorder for audio recording
- Save files to internal storage

**Phase 3: Database Setup (Day 2)**
- Define Room entities and DAOs
- Create database and repository
- Test basic CRUD operations

**Phase 4: ML Integration (Day 2-3)**
- Add pre-trained TFLite models to assets
- Implement MLInferenceEngine
- Connect inference to capture workflow

**Phase 5: Sync Mechanism (Day 3)**
- Implement basic sync queue
- Create WorkManager worker
- Test manual sync

**Phase 6: Testing and Polish (Day 3-4)**
- Write critical unit tests
- Write key property tests
- Fix bugs and improve UI

### Where to Find Pre-trained Models

For hackathon purposes, use these resources:

**Anemia Detection:**
- TensorFlow Hub: Search for "anemia detection" or "eye classification"
- Kaggle: Look for anemia detection datasets with pre-trained models
- Alternative: Use a simple image classification model and fine-tune on small dataset

**TB Detection:**
- GitHub: Search for "cough classification" or "respiratory sound classification"
- Papers with Code: Look for audio classification models
- Alternative: Use audio classification model (e.g., YAMNet) and adapt

**Model Conversion:**
```python
# Convert TensorFlow model to TFLite
import tensorflow as tf

converter = tf.lite.TFLiteConverter.from_saved_model('model_path')
converter.optimizations = [tf.lite.Optimize.DEFAULT]  # Quantization
tflite_model = converter.convert()

with open('model.tflite', 'wb') as f:
    f.write(tflite_model)
```

### Debugging Tips

1. **Use Logcat**: Monitor logs in Android Studio
2. **Database Inspector**: View Room database contents in real-time
3. **Network Profiler**: Monitor sync operations
4. **Layout Inspector**: Debug UI issues
5. **Breakpoints**: Step through code in critical sections

### Common Pitfalls to Avoid

1. **Don't run ML inference on UI thread** - Use coroutines
2. **Don't forget permissions** - Request at runtime
3. **Don't hardcode file paths** - Use context.filesDir
4. **Don't skip error handling** - Wrap in try-catch
5. **Don't forget to close resources** - Use `use` blocks

This design provides a solid foundation for a hackathon project while remaining achievable for a beginner developer. The focus is on core functionality with clear extension points for future enhancements.
