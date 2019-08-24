## Formato de commits
### Labels
​
When you are creating a new issue you need to add labels to indicate status, type and priority. 
​
#### Status Labels
​
* **Status: Abandoned** - It is not longer relevant for the project. 
* **Status: Completed** - It was finished. 
* **Status: Blocked** - It depends on another task. 
* **Status: In Progress** - It is in progress. 
* **Status: On Hold** - It is ready to be taken. 
* **Status: Revision Needed** - Somebody needs to provide more information. 
​
#### Type Labels
​
* **Type: Feat** - It is a new feature.
* **Type: Fix** - It is a bug fix.
* **Type: Chore** - It does not affect src or test files.
* **Type: Docs** - It modify the documentation. 
* **Type: Style** - It does not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* **Type: Test** - It add missing tests or fix them. 
​
#### Priority Labels
​
* **Priority: Critical** - It need to be completed right now. 
* **Priority: High** - It need to be completed for the next release. 
* **Priority: Medium** - It need to be completed for this sprint or the following sprint.
* **Priority: Low** - It need to be completed in the future. 
​
### Template
​
In order to be more explicit when you open an issue you need follow this template. 
​
>
> **Brief description**
> -----
> Help us understand the issue or todo. More clarity = Faster resolution.
>
> **Make sure your issue includes**
> ----
> - Appropriate tag s for _status_, _type_ and _priority_.
> - A gif / video that supports issue description (if needed).
> - Link(s) to related commit(s) or pull-request(s) (if needed). 
> - Link(s) to relevant resources to solve the issue (if needed).
> - Any sub-task list of necessary steps (if needed).
> - Any @mention for heads up (if needed).
>
​
## Git workflow
​
### Master and Develop branches
​
The central repo holds two main branches with an infinite lifetime **master** and **develop**.
​
#### Master
​
We consider master to be the main branch where the source code of HEAD always
reflects a production-ready state.
​
#### Develop
​
We consider develop to be the main branch where the source code of HEAD always
reflects a state with the latest delivered development changes for the next
release.
​
#### Master to Develop
​
When the source code in the develop branch reaches a stable point and is ready
to be released, all of the changes should be merged back into master. Therefore,
each time when changes are merged back into master, this is a new production
release by definition.
​
## Semantic Commits
​
We have very precise rules over how our git commit messages can be formatted. This leads to more readable messages that are easy to follow when looking through the project history. 
​
**Example:**
```
Fix[consultation]: Add hat wobble
^--^^------------^ ^------------^
|   |               |
|   |               +--> Description in present tense and Capitalised.
|   |
|   +---------------> Scope (Optional, lowercase)
|
+-------------------> Type: Feat, Fix, Chore, Docs, Revert, Refactor, Style, or Test. (Capitalised)
```
​
### Type
* **Feat:** A new feature
* **Fix:** A bug fix
* **Chore:** Other changes that don't modify src or test files
* **Docs:** Documentation only changes
* **Refactor:** A code change that neither fixes a bug nor adds a feature
* **Style:** Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* **Test:** Adding missing tests or correcting existing tests
* **Revert:** If the commit reverts a previous commit, it should begin with ``revert:``, followed by the header of the reverted commit. In the body it should say: ``This reverts commit <hash>``., where the hash is the SHA of the commit being reverted.
​
### Scope
The scope could be anything specifying place of the commit change. For example: consultations, person/medical-history, etc.
​
### Description
The commit summary contains succinct description of the change:
* Use the imperative, present tense: "Change" not "Changed" nor "Changes".
* Capitalize first letter