## GraphQL Queries and Mutations

Using the playground, the full `query` or `mutation` can be input in the main box

<img width="748" alt="Screenshot 2022-02-20 at 19 56 50" src="https://user-images.githubusercontent.com/5462605/154861741-be04d254-0b02-44f2-8ac4-153efe135f6a.png">

If a `token` needs to be provided (any protected `query` or `mutation` after `login`):

<img width="703" alt="Screenshot 2022-02-20 at 19 59 18" src="https://user-images.githubusercontent.com/5462605/154861936-5e513435-3d1e-4dd6-8aca-f9ed31703815.png">


More info on using the GraphQL Playground [here](https://docs.wellline.com/wellline-recipes/timeline-service-graphql-api/using-the-graphql-playground-1)

### Creation of users

Requires login (see below)

```
mutation signUp($userInput: SignUpUserInput!) {
  signUpWithEmail(userInput: $userInput) {
    userId
    username
    email
    firstName
    lastName  	
  }
}
---
{
 "userInput": {
  "username": "testUser1",
  "email": "moneycolTestUser1@mailinator.com",
  "password": "testPass",
  "repeatedPassword": "testPass",
  "firstName": "dafe",
  "lastName": "Dafe52"
}
}
```
### Update profile

Requires login (see below)

```
mutation updateUserProfile($input: UpdateUserProfileInput!) {
  updateUserProfile(updateUserProfileInput: $input) {
    userId,
    username,
    email,
    firstName,
    lastName
  }
}

----

{
  "input": {
    "username": "dafe52",
    "firstName": "Alph",
    "lastName": "Argsh",
    "userId": "13M99QaYnCZ2AKkwDo4Y"
  }
}
```




### Verify email

```
mutation verifyEmail($input: VerifyEmailInput!) {
  verifyEmail(verifyEmailInput: $input) {
    comebackUrl
    result
  }
}
---
{
  "input": {
    "email": "moneycoltestuser1@mailinator.com",
    "code":"ccSwSFB8rtfDuHGmYLSKUpZp4ThKSyRSwc1gFOpVxVQAAAFyeQrbVA",
    "lang": "en",
    "comebackUrl": "http%3A%2F%2Flocalhost%3A4000%2Flogin%3Femail%3DmoneycolTestUser1%40mailinator.com"
  }
}
```

### Login

```
mutation login($email: String!, $password: String!) {
  loginWithEmail(email: $email, password: $password) {
    token
    email
    userId
  }
}

---

{
  "email": "moneycoltestuser1@mailinator.com",
  "password": "testPassword1"
}

```