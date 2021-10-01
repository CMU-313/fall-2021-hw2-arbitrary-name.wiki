**Branches:**
See more detailed descriptions of active branches below.
* Master:
    - `master`: this branch contains all of hw1 enhancements on accessibility as well as the changes of the merged branches. This branch is our presentable product branch. 
* Merged:
    - `feature/add_reviewer_field`: Adding the reviewer field to backend and displaying its text value on the “All documents" page. The pull request that merged this branch can be found at [pull request #12](https://github.com/CMU-313/fall-2021-hw2-arbitrary-name/pull/12)
    - `feature/dropdown-menu`: Frontend code for having a drop down menu displayed on the “All Documents” page. The pull request that merged this branch can be found at [pull request #11](https://github.com/CMU-313/fall-2021-hw2-arbitrary-name/pull/11)
    - `feature/update_readme`: Updated readme to link info on documentation for how to use and test our feature. The pull request that merged this branch can be found at [pull request #13](https://github.com/CMU-313/fall-2021-hw2-arbitrary-name/pull/13)
* Active:
    - `feature/add-reviewer-change`: Attempts to mirror the document type change functionality to change the reviewer field. Creates `DocumentReviewerChangeView` and registers corresponding events and signals.

**Summary of merged changes:**
* Updated the document model to include a text field 'Reviewer' with a default value of 'None Assigned'.
* Upon displaying documents at the "All Documents" page, added a `SourceColumn` to the views to render this attribute content.
* Added a drop down menu to the generic list sub template if and only if the column name is "Reviewer".
Note: While the drop down menu does not show up for other columns (retaining functionality for other parts of Mayan), it is hard-coded into the HTML template for the All Documents page. As such, as of now, any changes made in the dropdown are not propagated to the backend.

**Elaboration on `feature/add-reviewer-change:`**
* Motivation: Since Mayan’s pre-existing architecture is complex, we looked towards the functionality related to the ‘document_type’ field to guide our implementation. 
* More specifically, we noticed that the ‘Change Type’ action mirrored what we were trying to implement with reviewers, and so we tried to copy any code related to changing type, altering it to interact with our reviewer field instead. 

**Some other attempts we have made:**
* We originally tried to simply add a `Reviewer` field to the document model and propagate it up to the index page. However, the index page was not created by simply querying all the relevant entries in the document model. Instead, it uses multiple models and methods to propagate up other information. We attempted to code trace through the `IndexInstanceNodeView` controller, which is responsible for the index page, but it's calls but too numerous for us to extend within the timeframe of the sprint.  
* We also tried using a simple form and dropdown and placing it into the `DocumentListView` without worrying about Mayan's preexisting form. We ran into issues having this form actually update the model instance however, as it was not integrated with any of Mayan's functionality to actually change a model's fields.
* We tried to mimic the behavior of `Tag` to achieve reviewer assignment, but the attempt failed due to the complexity across various models. It was not practical to rewrite everything in `Tags`, nor is it to simply copy and change every `Tag` to `Reviewer`. 



