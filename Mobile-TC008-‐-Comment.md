# Test Case ID: TC008

**Description**: Verify that the user can comment on a post.

**Preconditions**: User must have a registered account, must be already logged in and must have posts created before or follow another user with posts.

## Test Steps

| Step | Description                          | Expected Screenshot                     | Actual Results             | Status               |
|------|--------------------------------------|-----------------------------------------|----------------------------|----------------------|
| 1    | Go to the feed page                     | <img width="250" src="https://github.com/bounswe/bounswe2024group4/assets/88784379/5974dbc6-dfee-4b4a-8a46-ac99f79a6c0e"> |  | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |
| 2    | Press on the comment icon and see the previous comments        | <img width="250" src="https://github.com/bounswe/bounswe2024group4/assets/88784379/4313cb1c-74ea-4b8d-a520-a991dd5fec78"> |     | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |
| 3    | Press on the comment bar, type in a comment and press on the "Comment" button on right.   | <img width="250" src="https://github.com/bounswe/bounswe2024group4/assets/88784379/e127ccf4-9b1c-47f4-8ed2-a0b3617490a3"> |        | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |
| 4    | You should now see your comment on the post in comments section. | <img width="250" src="https://github.com/bounswe/bounswe2024group4/assets/88784379/7d2e4626-b390-4cd0-b558-a2d5a73173e2" > |        | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |

## Expected Results

- Commenting should immediately add the comment at the end of current comments list. In case of a server-side or network issue, this may fail and the comment might be reverted in which case the test should be repeated to see if it is a persistent issue. If it's persistent the test is failed.

## Actual Results


## Overall Status

- [ ] Pass
- [ ] Fail
