# Requirements Document: Nirantar Seva

## Introduction

Nirantar Seva is an Android application designed to empower ASHA (Accredited Social Health Activist) workers in rural villages to perform basic health screenings without requiring internet connectivity. The app enables anemia detection through eye photo analysis and tuberculosis (TB) screening through cough sound recording, with all data processing happening offline on the device. When internet connectivity becomes available, the app synchronizes collected data to a central system.

## Glossary

- **ASHA_Worker**: Accredited Social Health Activist, a community health worker in rural India
- **App**: The Nirantar Seva Android application
- **Device**: The Android smartphone running the App
- **Patient_Record**: A collection of data about a single patient including photos, audio, and screening results
- **Screening_Result**: The output from ML model analysis (anemia or TB detection)
- **Sync_Queue**: A local storage mechanism that holds Patient_Records waiting to be uploaded
- **Backend_Server**: The remote server that receives synchronized data when internet is available
- **ML_Model**: Pre-trained TensorFlow Lite model for anemia or TB detection
- **Offline_Mode**: The default operating state where the App functions without internet connectivity
- **Sync_Mode**: The state where the App uploads queued data when internet becomes available

## Requirements

### Requirement 1: Offline Anemia Detection

**User Story:** As an ASHA worker, I want to detect anemia by taking a photo of a patient's eye, so that I can screen patients without needing internet connectivity or laboratory equipment.

#### Acceptance Criteria

1. WHEN the ASHA_Worker opens the anemia screening feature, THE App SHALL activate the device camera using CameraX API
2. WHEN the ASHA_Worker captures an eye photo, THE App SHALL save the image to local storage immediately
3. WHEN an eye photo is saved, THE App SHALL run the TensorFlow Lite anemia detection ML_Model on the image
4. WHEN the ML_Model completes analysis, THE App SHALL display the Screening_Result within 5 seconds
5. WHEN a Screening_Result is generated, THE App SHALL store it with the associated photo in a Patient_Record
6. THE App SHALL function in Offline_Mode without requiring any network connectivity for anemia detection

### Requirement 2: Offline TB Screening

**User Story:** As an ASHA worker, I want to screen for tuberculosis by recording a patient's cough sound, so that I can identify potential TB cases in remote areas without internet access.

#### Acceptance Criteria

1. WHEN the ASHA_Worker opens the TB screening feature, THE App SHALL activate the device microphone using MediaRecorder API
2. WHEN the ASHA_Worker starts recording, THE App SHALL capture audio for a minimum of 3 seconds and maximum of 10 seconds
3. WHEN the recording is complete, THE App SHALL save the audio file to local storage immediately
4. WHEN an audio file is saved, THE App SHALL run the TensorFlow Lite TB detection ML_Model on the recording
5. WHEN the ML_Model completes analysis, THE App SHALL display the Screening_Result within 5 seconds
6. THE App SHALL function in Offline_Mode without requiring any network connectivity for TB screening

### Requirement 3: Local Data Storage

**User Story:** As an ASHA worker, I want all patient data stored on my device, so that I can continue working even when there is no internet connectivity for extended periods.

#### Acceptance Criteria

1. WHEN a Patient_Record is created, THE App SHALL store it in the local SQLite database using Room persistence library
2. WHEN storing photos, THE App SHALL save image files to the device internal storage with file size not exceeding 2MB per image
3. WHEN storing audio recordings, THE App SHALL save audio files to the device internal storage with file size not exceeding 5MB per recording
4. WHEN the database reaches 80% of allocated storage, THE App SHALL notify the ASHA_Worker to sync data
5. THE App SHALL maintain data integrity by using database transactions for all write operations
6. WHEN the App is closed or crashes, THE App SHALL preserve all stored Patient_Records without data loss

### Requirement 4: Background Data Synchronization

**User Story:** As an ASHA worker, I want the app to automatically upload patient data when internet becomes available, so that health officials can access screening results without me manually managing uploads.

#### Acceptance Criteria

1. WHEN internet connectivity is detected, THE App SHALL automatically trigger the sync process using WorkManager
2. WHEN sync begins, THE App SHALL upload Patient_Records from the Sync_Queue to the Backend_Server in chronological order
3. WHEN a Patient_Record is successfully uploaded, THE App SHALL mark it as synced in the local database
4. IF internet connectivity is lost during sync, THEN THE App SHALL pause the upload and resume from the last successful record when connectivity returns
5. WHEN all queued records are synced, THE App SHALL display a success notification to the ASHA_Worker
6. THE App SHALL perform sync operations in the background without blocking the user interface

### Requirement 5: ML Model Management

**User Story:** As a developer, I want to bundle pre-trained ML models with the app, so that ASHA workers can perform screenings immediately after installation without downloading additional files.

#### Acceptance Criteria

1. THE App SHALL include TensorFlow Lite models in the APK with total model size not exceeding 50MB
2. WHEN the App launches for the first time, THE App SHALL load both anemia and TB ML_Models into memory
3. WHEN an ML_Model performs inference, THE App SHALL complete processing within 5 seconds on devices with minimum 2GB RAM
4. THE App SHALL use quantized TensorFlow Lite models to optimize for speed and storage
5. IF an ML_Model fails to load, THEN THE App SHALL display an error message and disable the corresponding screening feature

### Requirement 6: Simple User Interface

**User Story:** As an ASHA worker who may have limited smartphone experience, I want a simple interface with large buttons and clear instructions, so that I can easily navigate the app during field visits.

#### Acceptance Criteria

1. WHEN the App launches, THE App SHALL display a home screen with two large buttons for anemia and TB screening
2. WHEN displaying buttons, THE App SHALL use minimum touch target size of 48dp by 48dp for accessibility
3. WHEN showing screening results, THE App SHALL use clear visual indicators with color coding and text labels
4. THE App SHALL display all text in Hindi and English with font size minimum 16sp for readability
5. WHEN an error occurs, THE App SHALL display user-friendly error messages without technical jargon

### Requirement 7: Device Compatibility

**User Story:** As a project stakeholder, I want the app to run on affordable Android devices, so that it can be deployed widely in rural areas with budget constraints.

#### Acceptance Criteria

1. THE App SHALL support Android devices running Android 8.0 (API level 26) or higher
2. THE App SHALL function on devices with minimum 2GB RAM and 16GB internal storage
3. WHEN running on low-end devices, THE App SHALL maintain responsive UI with screen transitions completing within 1 second
4. THE App SHALL request only essential permissions: camera, microphone, and storage access
5. WHEN battery level drops below 15%, THE App SHALL disable background sync to conserve power

### Requirement 8: Data Privacy and Security

**User Story:** As an ASHA worker, I want patient data to be stored securely on my device, so that I can maintain patient confidentiality and comply with health data regulations.

#### Acceptance Criteria

1. WHEN storing Patient_Records, THE App SHALL encrypt sensitive data using Android Keystore system
2. THE App SHALL not transmit any data over the network except during explicit sync operations
3. WHEN the App is uninstalled, THE App SHALL remove all local patient data from the device
4. THE App SHALL not require patient names or personally identifiable information for basic screening functionality
5. WHEN syncing to Backend_Server, THE App SHALL use HTTPS protocol for encrypted data transmission

### Requirement 9: Sync Queue Management

**User Story:** As an ASHA worker, I want to see which patient records are waiting to be uploaded, so that I can track my work and ensure all data reaches the health system.

#### Acceptance Criteria

1. WHEN the ASHA_Worker opens the sync status screen, THE App SHALL display the count of pending Patient_Records in the Sync_Queue
2. WHEN displaying the Sync_Queue, THE App SHALL show the date and time each Patient_Record was created
3. WHEN a sync operation completes, THE App SHALL update the queue display to reflect successfully uploaded records
4. THE App SHALL allow the ASHA_Worker to manually trigger sync when internet is available
5. IF a Patient_Record fails to upload after 3 attempts, THEN THE App SHALL flag it for manual review

### Requirement 10: Camera and Audio Quality

**User Story:** As an ASHA worker, I want to capture clear photos and audio recordings, so that the ML models can provide accurate screening results.

#### Acceptance Criteria

1. WHEN capturing eye photos, THE App SHALL use minimum resolution of 640x480 pixels for adequate detail
2. WHEN recording cough sounds, THE App SHALL use audio sample rate of 16kHz or higher for TB detection
3. WHEN the camera preview is active, THE App SHALL display focus indicators to help the ASHA_Worker capture clear images
4. WHEN recording audio, THE App SHALL display a visual indicator showing recording is in progress
5. IF ambient light is insufficient for photography, THEN THE App SHALL suggest enabling the device flashlight
