# Test Case ID: TC109

**Description**: Verify that the user can like a comment.

**Preconditions**: User must have a registered account, must be already logged in and must have posts created before or follow another user with posts that have commented before.

## Test Steps

| Step | Description                          | Expected Screenshot                     | Actual Results             | Status               |
|------|--------------------------------------|-----------------------------------------|----------------------------|----------------------|
| 1    | Navigate to feed                      | ![image1](https://github.com/bounswe/bounswe2024group4/assets/119680995/1d48dc6e-181e-46aa-9ab5-8c3e0a581c6f) |  | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |
| 2    | Press on the comment icon on a post that has commented before and wait for the post page to load     | ![image2](https://github.com/bounswe/bounswe2024group4/assets/119680995/8aa72988-708a-4bef-a3ef-db2c984735e6) |     | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |
| 3    | Press the like icon on a comment   | ![image3](https://github.com/bounswe/bounswe2024group4/assets/119680995/c24a0d60-2a69-4bb7-98cc-7507c81c28b6) |        | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |
| 4    | Refresh the page    | ![image4](https://github.com/bounswe/bounswe2024group4/assets/119680995/3ec54659-6ed4-4249-b4b5-30e2c2e61ff4) |        | - [ ] Pass<br>- [ ] Fail<br>- [ ] Aborted |

## Expected Results

- Pressing on the like icon on a comment should immediately render the icon in filled red style and refreshing the page should retain the state of the like button. In case of a server-side or network issue, this may fail in which case the test should be repeated to see if it is a persistent issue. If it's persistent the test is failed.

## Actual Results


## Overall Status

- [ ] Pass
- [ ] Fail
