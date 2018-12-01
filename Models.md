# Activity
One instance of an activity or exercise (e.g. bench press, squat, jog, basketball game, etc.)
* Id (string)
* User (BearstrengthUser)
* Name (string)
* Category (Category)

# Category
Descriptor for an Activity (Strength, Endurance, Flexibility, Balance, or Other)
* Id (byte)
* Name (string)

# Routine
A list of Activities that make up a workout routine.
* Id (string)
* Name (string)
* Sequence (integer)
* Sets (integer)
* Repetitions (integer)
* Weight (integer)
* Rest (TimeSpan)
* BearstrengthUser (BearstrengthUser)
* Activity (Activity)

# Workout
An instance of a routine. Contains data for each individual set.
* Id (string)
* Sequence (integer)
* Set (integer)
* Weight (integer)
* Reps (integer)
* BearstrengthUser (BearstrengthUser)
* Routine (Routine)

# BearstrengthUser : IdentityUser
An authenticated user. _Default field structure is determined by IdentityUser, below fields are relevant_
* Id (string)
* Email (string)
* Name (string)
* UserName (string)

# BearstrengthDbContext : DbContext
An instance of the database context. Needed for CRUD functionality. Properties map the Models to their respective database tables
* Activities (DbSet<Activity>)
* Categories (DbSet<Category>)