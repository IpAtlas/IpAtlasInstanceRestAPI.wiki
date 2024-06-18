
## Endpoints
All endpoints require an authentication header:  
**Authorization : Bearer [API KEY]**

### GET /api/v1/versions

Returns all available database versions DB and Proxy.

**Permissions:** `DB_METADATA` or `PROXY_METADATA`

**Response:** A JSON array of `DatabaseVersion` objects.

---

### GET /api/v1/versions/latest

Returns the latest database version DB and Proxy.

**Permissions:** `DB_METADATA` or `PROXY_METADATA`

**Response:** A JSON array of `DatabaseVersion` objects.

---

### GET /api/v1/versions/{version}

Returns the database version by version.

**Permissions:** `DB_METADATA` or `PROXY_METADATA`

**Parameters:**

- `version` (path parameter): The version of the database.

**Response:** A JSON array of `DatabaseVersion` objects.

**Errors:**

- If the database version is not found, it returns a `DatabaseVersionNotFound` error.

---

### PUT /api/v1/versions/{version}/pin

Pins the database version by db version.

**Permissions:** `DB_PINING`

**Parameters:**

- `version` (path parameter): The version of the database to pin.

**Response:** A `DatabasePin` object.

**Errors:**

- If the version is not provided, it returns a `PinningVersionRequired` error.
- If the provided DB version is invalid, it returns a `InvalidDatabaseVersion` error.