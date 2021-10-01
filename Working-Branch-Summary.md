**Branches:**
See more detailed descriptions of active branches below.
* Merged:
    - feature/add_reviewer_field: Adding the reviewer field to backend and displaying its text value on the “All documents page”
    - feature/dropdown-menu: frontend code for having a drop down menu displayed on the “All Documents” page. 
* Active:
    - feature/add-reviewer-change: Attempts to mirror the document type change functionality to change the reviewer field. Creates `DocumentReviewerChangeView` and registers corresponding events and signals.

Summary of merged changes:
* Updated the document model to include a text field 'Reviewer' with a default value of 'None Assigned'.
* Upon displaying documents at the "All Documents" page, added a SourceColumn to the views to render this attribute content.
* Added a drop down menu to the generic list sub template if and only if the column name is "Reviewer".
Note: The current dropdown menu is hard-coded into the HTML template for the all documents page. As such, as of now, any changes made in the dropdown are not propagated to the backend.

**feature/add-reviewer-change:**
* Motivation: Since Mayan’s pre-existing architecture is complex, we looked towards the functionality related to the ‘document_type’ field to guide our implementation. 
* More specifically, we noticed that the ‘Change Type’ action mirrored what we were trying to implement with reviewers, and so we tried to copy any code related to changing type, altering it to interact with our reviewer field instead. 


