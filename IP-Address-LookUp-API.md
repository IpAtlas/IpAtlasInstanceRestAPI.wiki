## Endpoints
All endpoints require an authentication header:  
**Authorization : Bearer [API KEY]**

### GET /api/v1/lookup

Returns the IP lookup response for the caller's IP address.

**Permissions:** `IP_MY`

**Response:** A `LookUpResponse` object.

---

### GET /api/v1/lookup/{ipAddress}

Returns the IP lookup response for the provided IP address.

**Permissions:** `IP_LOOKUP`

**Parameters:**

- `ipAddress` (path parameter): The IP address to look up.

**Response:** A `LookUpResponse` object.

**Errors:**

- If the IP address is not provided, it returns a `IpAddressNullOrEmpty` error.
- If the provided IP address is not valid, it returns a `IpAddressIsNotValid` error.

---

### POST /api/v1/lookup/batch

Returns the IP lookup responses for a batch of IP addresses.

**Permissions:** `IP_LOOKUP`

**Parameters:**

- `ipAddresses` (request body): A JSON array of IP addresses to look up.

**Response:** A JSON array of `LookUpResponse` objects.

**Errors:**

- If the IP addresses are not provided, it returns a `IpAddressNullOrEmpty` error.
- If the number of IP addresses exceeds 30, it returns a `IpAddressBatchLimitExceeded` error.
- If any of the provided IP addresses is not valid, it returns a `IpAddressIsNotValid` error.