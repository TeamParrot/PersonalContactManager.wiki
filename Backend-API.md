## /api/login

POST

Logs a user in with the given credentials.

**Expects** a json body containing the login credentials.

```json
{
  "username": "leinecker01",
  "password": "foobar"
}
```

**Returns** 200 OK and a json body which contains the login token on successful login.

```json
{
  "token": "eyJhbGc...5CSpyHI"
}
```

**Returns** 401 Unauthorized if the login fails.

## /api/logout

POST

Logs a user out with the given token.

**Expects** a json body containing the session token.

```json
{
  "token": "eyJhbGc...5CSpyHI"
}
```

**Returns** 200 OK if the user was logged out.

**Returns** 401 Unauthorized if the token is malformed.

## /api/register

POST

Creates an account for the given credentials.

**Expects** a json body containing the login credentials.

```json
{
  "username": "leinecker01",
  "password": "foobar"
}
```

**Returns** 200 OK and a json body which contains the login token.

```json
{
  "token": "eyJhbGc...5CSpyHI"
}
```

**Returns** 409 Conflict if a user already exists with that username.

## /api/contacts

GET

Gets all the contacts associated with the given login token.

**Expects** a json body containing the session token.

```json
{
  "token": "eyJhbGc...5CSpyHI"
}
```

**Returns** 200 OK and a json list of the contacts for the given token if logged in.

```json
[
  {
    "id": "1j4Fqp",
    "firstname": "bob",
    "lastname": "dole",
    "phonenumber": "4075559999",
    "email": "dummy@fakemail.net",
    "address": "123 fake st",
    "city": "Orlando",
    "state": "Florida",
    "zip": "32816"
  },
  {
    "id": "2rjp1Pq",
    "firstname": "jim",
    "lastname": "henson",
    "phonenumber": "4075558888",
    "email": "elmo@fakemail.net",
    "address": "sesame street",
    "city": "Oakland",
    "state": "California",
    "zip": "21765"
  }
]
```

**Returns** 401 Unauthorized if the login token is malformed or expired.

## /api/contacts

POST

Creates a new contact in the database for the user corresponding to the given login token.

**Expects** a json body containing a single new contact for the logged in user.

```json
{
  "token": "eyJhbGc...5CSpyHI",
  "contact": {
    "firstname": "bob",
    "lastname": "dole",
    "phonenumber": "4075559999",
    "email": "dummy@fakemail.net",
    "address": "123 fake st",
    "city": "Orlando",
    "state": "Florida",
    "zip": "32816"
  }
}
```

**Returns** a json body containing the _id_ of the created contact.

```json
{
  "id": "1j4Fqp"
}
```

## /api/contacts/\<id\>

DELETE

Deletes a contact with the given _id_.

**Expects** a json body containing the session token.

```json
{
  "token": "eyJhbGc...5CSpyHI"
}
```

**Returns** 200 OK on successful deletion.

**Returns** 401 Unauthorized if the login token is malformed or expired.

**Returns** 404 Not Found if no contact exists with the given _id_ for the logged in user.

## /api/contacts/\<id\>

PUT

Updates a contact with given _id_.

**Expects** a json body containing the contact's updated details.

```json
{
  "token": "eyJhbGc...5CSpyHI",
  "contact": {
    "firstname": "bob",
    "lastname": "dole",
    "phonenumber": "4075559999",
    "email": "dummy@fakemail.net",
    "address": "123 fake st",
    "city": "Orlando",
    "state": "Florida",
    "zip": "32816"
  }
}
```

**Returns** 200 OK on successful update.

**Returns** 401 Unauthorized if the login token is malformed or expired.

**Returns** 404 Not Found if no contact exists with the given _id_ for the logged in user.