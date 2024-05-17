# Test Case ID: TC106

**Description**: Verify that the user can like a post.

**Preconditions**: User must have a registered account, must be already logged in and must have posts created before or follow another user with posts.

## Test Steps

| Step | Description                          | Expected Screenshot                     | Actual Results             | Status               |
|------|--------------------------------------|-----------------------------------------|----------------------------|----------------------|
| 1    | Navigate to feed                      | <img width="1438" alt="Screen Shot 2024-05-17 at 18 05 34" src="https://github.com/bounswe/bounswe2024group4/assets/70844497/fa1ad2c3-e978-44fa-8eef-1115000f8b83"> |  | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |
| 2    | Hover on the like icon         | <img width="1438" alt="Screen Shot 2024-05-17 at 18 06 07" src="https://github.com/bounswe/bounswe2024group4/assets/70844497/82dc5bf5-afbb-4ad5-ae51-44fd2a3f63ed"> |     | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |
| 3    | Press the like icon    | <img width="1438" alt="Screen Shot 2024-05-17 at 18 06 19" src="https://github.com/bounswe/bounswe2024group4/assets/70844497/10acd096-3f71-47d7-88ec-9939223c8727"> |        | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |
| 4    | Refresh the page    | <img width="1440" alt="Screen Shot 2024-05-17 at 18 17 20" src="https://github.com/bounswe/bounswe2024group4/assets/70844497/3448b0b0-944e-48c9-9e1d-8fb0590e03c2"> |        | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |

## Expected Results

- Pressing on the like icon should immediately render the icon in filled red style and refreshing the page should retain the state of the like button. In case of a server-side or network issue, this may fail in which case the test should be repeated to see if it is a persistent issue. If it's persistent the test is failed.

## Actual Results


## Overall Status

- [ ] Pass
- [ ] Fail
