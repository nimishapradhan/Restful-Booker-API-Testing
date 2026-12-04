

\# Restful Booker API – Test Scenarios



\## Project Information

\- Project: Restful Booker API Testing

\- Testing Tool: Postman

\- API: Restful Booker

\- Base URL: https://restful-booker.herokuapp.com

\- Testing Type: Functional API Testing



\## Test Scenarios



| Scenario ID | Test Scenario | HTTP Method | Expected Result |

|---|---|---|---|

| TS-001 | Verify API health | GET | API returns successful health response |

| TS-002 | Generate authentication token | POST | Valid token is generated |

| TS-003 | Create a new booking | POST | Booking is created successfully |

| TS-004 | Retrieve booking by ID | GET | Correct booking details are returned |

| TS-005 | Update an existing booking | PUT | Booking details are updated |

| TS-006 | Partially update a booking | PATCH | Selected fields are updated |

| TS-007 | Delete an existing booking | DELETE | Booking is deleted successfully |



\## Testing Objectives

1\. Verify API endpoint functionality.

2\. Validate HTTP status codes.

3\. Validate JSON response data.

4\. Verify booking creation and retrieval.

5\. Verify full and partial booking updates.

6\. Verify booking deletion.

7\. Validate authentication for protected operations.



\## Test Execution Status

Core API scenarios have been executed in Postman. Detailed results and evidence are maintained separately.



