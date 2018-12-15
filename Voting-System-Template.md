# Voting System Template
To allow multiple voting systems with a wide variety of options (vetos, multiple rounds etc) there is a generic template which voting methods are formed from.

## Basic Format
```
function votingMethod(method,suggestionStyle,votingStyle){
    this.method = method;
    this.suggestionStyle = suggestionStyle;
    this.votingStyle = votingStyle;
    }
```

The voting system should have a:
* Method - This is the name of the voting system
* Suggestion Style- This is the style of suggesting you will be using in the movie night
* Voting Style- This is the style of voting you will be using in the movie night, this takes an array of values in order that you want them to occur

Example:
```
new votingMethod("Multi Vote","twoSelect",["multiChoice"]);
```

## Suggestion Styles
### Single Select
Each user can pick one movie to suggest- IMPLEMENTED
```
function singleSelect(){
    // Show the table
    switchSection('vote');
}
```
Immediately the screen switches to allow voting

### Two Select
Each user can pick two movies to suggest- IMPLEMENTED
```
function twoSelect(){
    switchSection('search');
    votingSystem.suggestionStyle = "singleSelect";
}
```
The screen redirects to allow another choice and then treats the voting system as if it were single select

## Voting Styles
### Multi Choice
Each user can vote for each option once- IMPLEMENTED

### Single Choice
Each user can vote only once across all options

### Single Veto
Each user can veto an option, this should be paired with another voting style.

### Point Allocation
Each user gets 10 points they can split across all movies and rate them
