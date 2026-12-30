## 1. Overview

Twila was tested in Momen's Preview to check out the functionality, the data it was handling, the access restrictions and the responsiveness of the interface.
Testing was all about making sure that the key application functionality worked as required and that user-specific information was protected via the account ownership criteria.

## 2. Functional Testing

Mood Tracker - Creating mood check-ins                    | Passed |
Mood Tracker - Retrieving recorded entries                | Passed |
Mood Tracker - Deleting mood entries                      | Passed |
Chat - Retrieving conversation history                    | Passed |
Chat - Deleting conversations                             | Passed |
Chat - Deleting associated messages with a conversation   | Passed |
Navigation - Accessing application sections               | Passed |

## 3. Privacy and Access Control Testing

Access restrictions were put in place to see if users could only access the records relating to their own accounts.
Tests included:
- Anonymous access attempts to the mood, journal, memory and conversation records.
- Verification of account ownership criteria.
- Testing unauthorised deletion of conversation.
- Testing authorised deletion by the record owner.

The access restrictions that were tested worked as expected.

## 4. Database Testing

Database ops were tested via the app in the backend environment.
The tests included:
- Inserting mood entries.
- Retrieving mood entries.
- Deleting mood entries.
- Retrieving conversation history.
- Deletion of conversations and their associated messages.

## 5. Interface Testing

Twila was checked in on both the desktop and mobile Preview layouts.
Testing focused on:
- Navigation and sidebar behaviour.
- Component alignment and spacing.
- Text and row overflow.
- Interface elements are arranged in a responsive manner.
- Consistency of the application's visual design.

Adjustments were made in response to the layout issues that were picked up.

## 6. Known Limitations

The current implementation has a few limitations which could be addressed in a future version.
These include:
- The Mood Tracker currently shows the recorded days as individual indicators rather than in the form of a normal calendar grid.
- The chat history uses sequential conversation labels rather than message based conversation previews.
- The chat input doesn't currently support the use of Shift+enter to insert a new line.

## 7. Conclusion

Testing was used to validate the main application features, the data operations, the ownership based access restrictions and the responsive interface behaviour.
The process also highlighted areas for further refinement, providing a solid basis on which to build further development of Twila.

**Project:** Twila  
**Testing environment:** Momen Preview  
**Hackathon:** Cosmo Hacks 2026
