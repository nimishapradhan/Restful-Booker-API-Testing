

\# Restful Booker API – Test Cases



\## 1. Project Information



| Item | Details |

|---|---|

| Project | Restful Booker API Testing |

| API | Restful Booker |

| Testing Tool | Postman |

| Test Type | Functional API Testing |

| Base URL | https://restful-booker.herokuapp.com |



\## 2. Detailed Test Cases



\### TC-API-001: Verify API Health



\- \*\*Endpoint:\*\* GET /ping

\- \*\*Precondition:\*\* API server is accessible.

\- \*\*Test Steps:\*\*

&#x20; 1. Open the Verify API Health request.

&#x20; 2. Send a GET request.

&#x20; 3. Verify the response status and body.

\- \*\*Expected Result:\*\*

&#x20; - HTTP status: 201 Created

&#x20; - Response body: Created

&#x20; - Response time below the project threshold of 5000 ms.

\- \*\*Observed Result:\*\* All 4 Postman assertions passed.

\- \*\*Status:\*\* PASS



\### TC-API-002: Create Authentication Token



\- \*\*Endpoint:\*\* POST /auth

\- \*\*Precondition:\*\* Valid demo credentials are available.

\- \*\*Test Steps:\*\*

&#x20; 1. Open Create Authentication Token.

&#x20; 2. Enter the documented demo credentials.

&#x20; 3. Send the POST request.

&#x20; 4. Verify the token in the response.

&#x20; 5. Store the token in the environment variable.

\- \*\*Expected Result:\*\*

&#x20; - HTTP status: 200 OK

&#x20; - Response contains a non-empty token.

\- \*\*Observed Result:\*\* All 4 Postman assertions passed.

\- \*\*Status:\*\* PASS



\### TC-API-003: Create New Booking



\- \*\*Endpoint:\*\* POST /booking

\- \*\*Precondition:\*\* API is accessible.

\- \*\*Test Steps:\*\*

&#x20; 1. Open Create New Booking.

&#x20; 2. Enter valid booking details.

&#x20; 3. Send the POST request.

&#x20; 4. Verify the response data.

&#x20; 5. Store the booking ID.

\- \*\*Expected Result:\*\*

&#x20; - HTTP status: 200 OK

&#x20; - Booking ID is generated.

&#x20; - Booking details match the request.

\- \*\*Observed Result:\*\* All 9 Postman assertions passed.

\- \*\*Status:\*\* PASS



\### TC-API-004: Retrieve Booking by ID



\- \*\*Endpoint:\*\* GET /booking/{id}

\- \*\*Precondition:\*\* A valid booking ID exists.

\- \*\*Test Steps:\*\*

&#x20; 1. Open Retrieve Booking by ID.

&#x20; 2. Use the stored booking ID.

&#x20; 3. Send the GET request.

&#x20; 4. Validate the returned booking details.

\- \*\*Expected Result:\*\*

&#x20; - HTTP status: 200 OK

&#x20; - Correct booking details are returned.

\- \*\*Observed Result:\*\* All 9 Postman assertions passed.

\- \*\*Status:\*\* PASS



\### TC-API-005: Update Existing Booking



\- \*\*Endpoint:\*\* PUT /booking/{id}

\- \*\*Precondition:\*\* Valid booking ID and authentication token.

\- \*\*Test Steps:\*\*

&#x20; 1. Open Update Existing Booking.

&#x20; 2. Provide the booking ID.

&#x20; 3. Include the authentication cookie.

&#x20; 4. Send the updated booking data.

&#x20; 5. Verify the response.

\- \*\*Expected Result:\*\*

&#x20; - HTTP status: 200 OK

&#x20; - All booking fields are updated.

\- \*\*Observed Result:\*\* Successful update response received. Assertion results not yet documented.

\- \*\*Status:\*\* EXECUTED



\### TC-API-006: Partial Update Booking



\- \*\*Endpoint:\*\* PATCH /booking/{id}

\- \*\*Precondition:\*\* Existing booking and valid authentication token.

\- \*\*Test Steps:\*\*

&#x20; 1. Open Partial Update Existing Booking.

&#x20; 2. Provide the booking ID.

&#x20; 3. Include the authentication cookie.

&#x20; 4. Send selected updated fields.

&#x20; 5. Verify changed and unchanged fields.

\- \*\*Expected Result:\*\*

&#x20; - HTTP status: 200 OK

&#x20; - Selected fields are updated.

&#x20; - Other fields remain unchanged.

\- \*\*Observed Result:\*\* All 7 Postman assertions passed.

\- \*\*Status:\*\* PASS



\### TC-API-007: Delete Existing Booking



\- \*\*Endpoint:\*\* DELETE /booking/{id}

\- \*\*Precondition:\*\* Existing booking ID and valid authentication token.

\- \*\*Test Steps:\*\*

&#x20; 1. Open Delete Existing Booking.

&#x20; 2. Provide the booking ID.

&#x20; 3. Include the authentication cookie.

&#x20; 4. Send the DELETE request.

&#x20; 5. Verify deletion using the GET request.

\- \*\*Expected Result:\*\*

&#x20; - HTTP status: 201 Created

&#x20; - Response body: Created

&#x20; - Subsequent GET request returns 404 Not Found.

\- \*\*Observed Result:\*\* Deletion was verified by a subsequent GET request returning 404.

\- \*\*Status:\*\* PASS – DELETION VERIFIED



\## 3. Test Execution Summary



| Test Case | Description | Status |

|---|---|---|

| TC-API-001 | Health Check | PASS |

| TC-API-002 | Authentication | PASS |

| TC-API-003 | Create Booking | PASS |

| TC-API-004 | Retrieve Booking | PASS |

| TC-API-005 | Update Booking | EXECUTED |

| TC-API-006 | Partial Update | PASS |

| TC-API-007 | Delete Booking | PASS – DELETION VERIFIED |



\## 4. Notes



\- Authentication tokens are stored in Postman environment variables.

\- Actual authentication tokens must not be published in GitHub.

\- Booking IDs are dynamically stored after booking creation.

\- The response time threshold is a project-defined assertion, not an official API SLA.

\- Advanced negative testing and automated execution will be added in a future phase.



