# Requirements
- predefined opinion types, for now: late, abusive, drunk ... to be added later.
- opinion should have ^type and custom description

# Use case
- search by phone number
- add opinion
- register should include verification 

# DB
|User.   |
|--------|
|login   |
|passowrd|
|verified|

|Opinion     |
|------------|
|tel_nr      |
|opinion_type|
|comment     |


enum OpinonType {
   abusive,
   drunk,
   late,
}