Handles where data comes from, whether it's the network, database,or cache.

data/

repository/
remote/
local/
mapper/

Contains:

Repository implementations
API services
Room DAOs
Local data sources
Remote data sources
DTO → Domain model mappers


Example

UserRepositoryImpl

↓

UserApi

↓

UserDao

The UI should never access Retrofit or Room directly—it always goes through the repository.