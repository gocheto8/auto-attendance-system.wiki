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
