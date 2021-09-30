This was a mockup our team made for what we envisioned the final result to look like:
https://drive.google.com/file/d/1mGEOB_DuJ9XRfeIG5PavNn_pHKIa3U1W/view?usp=sharing 

Here are the tests for each of the tasks we listed:

1. Extend the existing document model to include an extra “reviewer” field. Valid values could be foreign keys to users with valid authorization.
    a) Visually verify that an extra reviewer field can be seen
    b) Use mouse to change dimensions of browser (make it larger, smaller, wider, narrower) and verify that the reviewer field doesn’t disappear
    c) Navigate to a different page and go back to the reviewer page and make sure the reviewer field is still there
2. Extend the existing user model to indicate whether a user is a “reviewer”
    a) We did not have time to implement this feature so there’s no need to test it for now
3. Implement a dropdown menu and allow admin to select from reviewers and assign it to a document
   a) Make sure the dropdown box is there for each document
   b) Make sure the dropdown is set to “No reviewer” by default for each document
   c) Click on the dropdown, make sure that the dropdown menu pops up
   d) Make sure user can select a reviewer. If yes, select a reviewer, reload the page, and make sure that reviewer is still listed as the reviewer for the document
   e) Try selecting a different reviewer. Again, reload the page and make sure the change persists 
4. Set default “None” value to “reviewer” field
   a) See step (a), (b) of task 3
5. Display reviewer currently assigned to applicant using “reviewer” field; the frontend page that indexes all documents should be extended to display additional field
   a)Again, see tests (a), (d) of task 3
