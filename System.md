# Design and architecture
There are 4 main parts of this system:
- The classroom worker
- The central system worker
- The curriculum worker
- The user application

***

## Basic outlines
### Classroom worker
This vital part of the system will be hosted on a separate device with a camera. Its purpose is to capture the moment a student walks in, extract a face end send it to the central system through the message broker.
- Language of choice: **Python**

### Central system worker
This is the heart of the system with its own integrated _Siamese neural network_ to gauge the similarity of the face and each possible student by referring to an externally managed Redis store and compiling records of each event. The performance of this particular agent is crucial for the system.
- Language of choice: **Java, Spring framework** 

### The curriculum worker
This agent's job is to update the Redis store when a class ends and compile missed attendance records.
- Language of choice _unimportant_: **Java, Spring framework**

### The user application
This part of the system is needed to make interacting with the system a breeze by giving users access to a web interface to suit their needs (refer to use cases and user stories).
- Technology of choice: **NodeJs with react/different framework**

***

## Architecture
### Classroom worker
Class diagram ==Example==: 
```mermaid
classDiagram
  class Worker {
    - worker_id: int
    - camera: Camera
    - face_detector: FaceDetector
    - grayscaler: Grayscaler
    - message_handler: MessageHandler
    
    + process_frame(): void
    + label_image(image: Image): LabeledImage
  }

  class Camera {
    
    + capture_frame(): Image
  }

  class FaceDetector {
    
    + detect_face(image: Image): Image
  }

  class Grayscaler {
    
    + convert_to_grayscale(image: Image): Image
  }

  class MessageHandler {
    
    + send_to_main_system(image: LabeledImage): void
  }

  class LabeledImage {
    - image: Image
    - timestamp: Timestamp
    - worker_id: int
    
    + constructor(image: Image, timestamp: Timestamp, worker_id: int)
  }

  class Image {
    - image: bytes
  }

  class Timestamp {
    - time
  }

  Worker --|> Camera
  Worker --|> FaceDetector
  Worker --|> Grayscaler
  Worker --|> MessageHandler
  Worker --|> LabeledImage
  LabeledImage --|> Image
  LabeledImage --|> Timestamp

```
Activity diagram - ==TODO==
....

### The central system
Class diagram ==Example==:
```mermaid
classDiagram
  class CentralSystem {
    - message_brokers: MessageBrokers
    - fvector_extractor: FVectorExtractor
    - fvec_matcher: FVecMatcher
    - redis_db: RedisDB
    - postgres: Postgres
    ____
    + process_messages(): void
    + save_record(record: MatchedRecord): void
  }

  class MessageBrokers {
    ____
    + receive_messages(): void
  }

  class FVectorExtractor {
    ____
    + extract_feature_vector(image: Image): FeatureVector
  }

  class FVecMatcher {
    ____
    + match_records(feature_vector: FeatureVector): MatchedRecord
  }

  class RedisDB {
    ____
    + find_records(): List<Record>
  }

  class Postgres {
    ____
    + save_record(record: MatchedRecord): void
  }

  class Image {
    ____
  }

  class FeatureVector {
    ____
  }

  class MatchedRecord {
    - feature_vector: FeatureVector
    - timestamp: Timestamp
    - worker_id: int
    - student_id: int
    - match_percentage: float
    ____
    + constructor(feature_vector: FeatureVector, timestamp: Timestamp, worker_id: int, student_id: int, match_percentage: float)
  }

  class Record {
    - feature_vector: FeatureVector
    - user_id: int
    ____
  }

  class Timestamp {
    ____
  }

  CentralSystem --|> MessageBrokers
  CentralSystem --|> FVectorExtractor
  CentralSystem --|> FVecMatcher
  CentralSystem --|> RedisDB
  CentralSystem --|> Postgres
  FVecMatcher --|> RedisDB
  CentralSystem --|> MatchedRecord
  CentralSystem --|> Record
  MatchedRecord --|> FeatureVector
  Record --|> FeatureVector
  ```

Activity diagram ==Needs improvement==:
```mermaid
graph TD
1[Receive message] 
--> 2[Extract FVector from image]
--> 3[Get Fvector dictionary from Redis]
--> 4[Get simularity score]
--> ie{End of dict}
--false--> 5{Simul > 0.8}
-.false -> next vec.-> 4 

5 --true--> 6[Compile record]
--> 7[Remove from Redis]
--> 8[Save to postgres]

ie --true--> 9[Compile unrec-record]
--> 8
```

***
==To be continued==
