
## Endpoint Overview

This endpoint allows applicants to submit their application by specifying their competencies and availability periods.

**URL**: `/applicant/apply`  
**Method**: `POST`  
**Auth Required**: Yes  
**Permissions Required**: Applicant

## Request Headers

- `Content-Type`: `application/json`
- `Authorization`: `Bearer <access_token>`

## Request Body

The request body should include competence profile information and availability periods.

```json
{
  "competenceProfileInformationDTOs": [
    {
      "competenceDTO": {
        "competenceId": 1,
        "name": "ticket sales"
      },
      "yearsOfExperience": 5.0
    },
    {
      "competenceDTO": {
        "competenceId": 3,
        "name": "roller coaster operation"
      },
      "yearsOfExperience": 3.5
    }
  ],
  "availabilityPeriodDTOs": [
    {
      "fromDate": "2024-05-01",
      "toDate": "2024-08-31"
    },
    {
      "fromDate": "2024-09-01",
      "toDate": "2024-12-31"
    }
  ]
}


```

## Successful responses: 
**Successful application submission**: `201 created` with success message in body

## Error responses:
**Validation check fail due to missing fields or wrong format**: `400 bad request` with field(s) and message in body

**Database issue or failure to reach**: `500 internal server error` error message in body
