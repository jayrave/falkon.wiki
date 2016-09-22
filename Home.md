#Falkon
Clean & simple Object-Mapping (OM) to talk with the database for Android & Kotlin

##Design Principles
 - Domain models are untouched (no annotations, no classes to be extend)
 - No implicit joins (relationships are not managed; this is not an ORM, just an OM) 
 - No active record pattern (no magic behind the scenes. everything is explicit)
 - Minimal reflection (can be completely eschewed if desired)
 - Generated SQL should be as clean as handwritten SQL (can be logged & understand what is being done)
 - Should be able to talk with different database engines/abstractions