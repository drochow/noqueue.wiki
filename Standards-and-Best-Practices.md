# Backend

## Model

### Updating, Deleting

Always return a Boolean

## Controllers

### Json

All Json Reads and Writes belong in the file JsonCombinators.scala

### DataModels

DataModels are Split into stupid entities (e.g. AnwenderEntity) and DatabaseComponents that take care of persisting these entities

## Miscellaneous

### If-Conditionals

if(bool) {interestingOperation} else {errorHandling}