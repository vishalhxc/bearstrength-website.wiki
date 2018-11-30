# Design

## Models
**Activity**: One instance of an activity or exercise (e.g. bench press, squat, jog, basketball game, etc.)
* Id (string)
* User (BearstrengthUser)
* Name (string)
* Category (Category)

**Category**: Descriptor for an Activity (Strength, Endurance, Flexibility, Balance, or Other)
* Id (byte)
* Name (string)

**BearstrengthUser**: An authenticated user. _Default field structure is determined by IdentityUser, below fields are relevant_
* Id (string)
* Email (string)
* Name (string)
* UserName (string)

**Routine**: A list of Activities that make up a workout routine.
* Id (string)
* BearstrengthUser (BearstrengthUser)
* Name (string)
* Activity (string)
* 

**Workout**: An instance of a routine with data
* Id (string)
* BearstrengthUser (BearstrengthUser)
* Routine
* Activity