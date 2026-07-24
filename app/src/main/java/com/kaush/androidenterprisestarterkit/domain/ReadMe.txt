Contains the business logic and remains independent of Android frameworks.

domain/

model/
repository/
usecase/

Contains:

Domain models
Repository interfaces
Use cases (business operations)

Example:

GetUsersUseCase

↓

UserRepository

The domain layer knows nothing about Retrofit, Room, Compose, or Android APIs.