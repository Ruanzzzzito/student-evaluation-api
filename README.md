README.md
# Student Evaluation API 

## Overview 

The Student Evaluation API allows clients to evaluate a student's performance based on a numeric grade between 0 and 10. The API returns the academic status according to predefined rules. 

This API follows REST principles and uses JSON for request and response bodies.

## Base URL
```bash
https://api.studentevaluation.com/v1
```

## Authentication 

All endpoints require a Bearer token in the Authorization header: 

```
Authorization: Bearer YOUR_API_TOKEN
```

## Endpoint: Evaluate Student 
 
### POST /evaluate

Evaluates a student's academic status based on the provided grade.

### Request Body

```json
{
    "grade": 8.5
}
```
### Validation Rules: 
- Grade must be a number
- Grade must be between 0 and 10

### Response Examples: 

#### 200 OK - Approved
```json
{
    "grade": 8.5,
    "status": "Approved"
}
```

#### 200 OK - Recovery
```json
{
    "grade": 5.5,
    "status": "Recovery"
}
```

#### 200 OK - Failed
```json
{
    "grade": 3.0,
    "status": "Failed"
}
```

#### 400 Bad Request - Invalid Input
```json
{
    "error": "Grade must be a number between 0 and 10"
}
```

### Business Rules
| Grade Range   |  Status    | 
|---------------|-----------| 
| 7 - 10        |  Approved |  
| 5 - 6.9       |  Recovery |   
| 0 - 4.9       |  Failed   |

### Versioning 
Current API version: v1