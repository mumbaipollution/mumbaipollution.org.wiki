### Artifacts that control mail functionality
1. src/index.html
2. src/js/app.js
3. src/js/main.js

### Mechanism
1.Browse through the index.html for a series of tags with the classes question and answer.
2. The js files constructs the email body by concatenation of a question body followed by a random body out of one of the following answer tags. This is done for each question.
3. For a single email body option, just put the addressal and salutation in a question tag and follow it with just one answer tag containing the complete email body.

In main.js

1. https://github.com/mumbaipollution/mumbaipollution.org/blob/stage/src/js/main.js#L6 is used to set the subject of the email(edited)

2. https://github.com/mumbaipollution/mumbaipollution.org/blob/stage/src/js/main.js#L26 is the address or pool of addresses used for monitoring how many emails went 
