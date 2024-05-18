# Test Case ID: TC107

**Description**: Verify that the user can comment on a post.

**Preconditions**: User must have a registered account, must be already logged in and must have posts created before or follow another user with posts.

## Test Steps

| Step | Description                          | Expected Screenshot                     | Actual Results             | Status               |
|------|--------------------------------------|-----------------------------------------|----------------------------|----------------------|
| 1    | Navigate to feed                      | <img width="1438" alt="Screen Shot 2024-05-19 at 02 33 57" src="https://github.com/bounswe/bounswe2024group4/assets/70844497/cb1f3370-60c3-42b0-bb97-74f07f8d6104"> |  | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |
| 2    | Hover on the comment icon         | <img width="1438" alt="Screen Shot 2024-05-19 at 02 34 11" src="https://github.com/bounswe/bounswe2024group4/assets/70844497/cfbb7a69-2e07-4e7a-91b0-6905d9e98cb7"> |     | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |
| 3    | Press the comment icon and wait for the post page to load | <img width="1438" alt="Screen Shot 2024-05-19 at 02 34 22" src="https://github.com/bounswe/bounswe2024group4/assets/70844497/c3643db7-553b-435b-b73b-4f1c3b5e698e"> |        | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |
| 4    | Write a comment    | <img width="1438" alt="Screen Shot 2024-05-19 at 02 35 35" src="https://github.com/bounswe/bounswe2024group4/assets/70844497/203df207-ab67-4b4e-a3df-63468e25dfc0"> |        | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |
| 5    | Press enter and send the comment | <img width="1438" alt="Screen Shot 2024-05-19 at 02 35 47" src="https://github.com/bounswe/bounswe2024group4/assets/70844497/7888e901-8b52-4995-8f36-84fbe7311dde"> |        | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |
| 6    | Refresh the page | <img width="1438" alt="Screen Shot 2024-05-19 at 02 36 33" src="https://github.com/bounswe/bounswe2024group4/assets/70844497/57aa5040-6834-4d79-a699-8f309ea592e0"> |        | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |

## Expected Results

- Commenting should immediately add the comment at the end of current comments list. It is expected that the new comment won't have profile picture and like count information as this is done in UI and actual information requires a refresh to get a response from the server. In case of a server-side or network issue, this may fail and the comment might be reverted in which case the test should be repeated to see if it is a persistent issue. If it's persistent the test is failed.

## Actual Results


## Overall Status

- [ ] Pass
- [ ] Fail
