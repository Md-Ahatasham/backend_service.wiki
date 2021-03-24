### Brief


### Requirement
  * PHP >= 7.2.5
  * composer version 2.0.11

### Installation
  * Run these following commands
    * php artisan mirgate
    * php artisan db:seed --class=EmployeeSeeder

### API Documentation

After run this (php artisan db:seed --class=EmployeeSeeder) command we will get 
  * email: employee@gmail.com, password: 12345678
  * As employee credential for testing purpose and we will get

  * email: manager@gmail.com, password:12345678
  * As manager credential for testing purpose. we will get others record as you can see now.

User is ready now move on to API Documentation:

### Login API
   * Method: POST
   * URL: http://localhost:port/api/login     Ex: http://localhost:8000/api/login

 1. Request:
       ` Content-Type: multipart/form-data;
        Content-Disposition: form-data; name="email" manager@gmail.com    
        Content-Disposition: form-data; name="password" 12345678`
     

 2. Response:
```
{
    "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODAwMFwvYXBpXC9sb2dpbiIsImlhdCI6MTYxNjQ4NTA4MCwiZXhwIjoxNjE2NDg4NjgwLCJuYmYiOjE2MTY0ODUwODAsImp0aSI6IkhxNHFZVFh5VkNYdlBlUnYiLCJzdWIiOjEsInBydiI6Ijg3ZTBhZjFlZjlmZDE1ODEyZmRlYzk3MTUzYTE0ZTBiMDQ3NTQ2YWEifQ._wBR-mGHFeJm3LLeDqDauUSYbmFMOc1FtxmmzS8BHC4",
    "token_type": "bearer",
    "expires_in": 3600
}
```



### Request List Retrieve API
   * Method: GET
   * URL: http://localhost:port/api/requestList     Ex: http://localhost:8000/api/requestList

1. Request Header

   `Accept: application/json`
   `Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODAwMFwvYXBpXC9sb2dpbiIsImlhdCI6MTYxNjQ4NTA4MCwiZXhwIjoxNjE2NDg4NjgwLCJuYmYiOjE2MTY0ODUwODAsImp0aSI6IkhxNHFZVFh5VkNYdlBlUnYiLCJzdWIiOjEsInBydiI6Ijg3ZTBhZjFlZjlmZDE1ODEyZmRlYzk3MTUzYTE0ZTBiMDQ3NTQ2YWEifQ._wBR-mGHFeJm3LLeDqDauUSYbmFMOc1FtxmmzS8BHC4`

2. Response
`{
    "requestList": [
        {
            "id": 3,
            "author": 2,
            "status": "approved",
            "resolved_by": 1,
            "request_created_at": "2020-08-10 12:57:13",
            "vacation_start_date": "2020-08-19 12:57:13",
            "vacation_end_date": "2020-08-23 12:57:13",
            "created_at": "2021-03-23T02:43:39.000000Z",
            "updated_at": "2021-03-23T08:07:18.000000Z",
            "deleted_at": null
        },
        {
            "id": 2,
            "author": 2,
            "status": "approved",
            "resolved_by": 1,
            "request_created_at": "2020-08-09 12:57:13",
            "vacation_start_date": "2020-08-13 12:57:13",
            "vacation_end_date": "2020-08-16 12:57:13",
            "created_at": "2021-03-22T18:43:34.000000Z",
            "updated_at": "2021-03-23T02:23:48.000000Z",
            "deleted_at": null
        },
        {
            "id": 1,
            "author": 2,
            "status": "pending",
            "resolved_by": null,
            "request_created_at": "2020-08-09 12:57:13",
            "vacation_start_date": "2020-08-10 12:57:13",
            "vacation_end_date": "2020-08-12 12:57:13",
            "created_at": "2021-03-22T18:41:59.000000Z",
            "updated_at": "2021-03-22T18:41:59.000000Z",
            "deleted_at": null
        }
    ],
    "remainingLeave": {
        "id": 1,
        "employee_id": 2,
        "year": 2021,
        "total_leave": 30,
        "remaining_leave": 26,
        "created_at": "2021-03-22T18:35:22.000000Z",
        "updated_at": "2021-03-23T08:14:09.000000Z",
        "deleted_at": null
    }
}`

### Request List Filter API
    * Method: POST
    * URL: http://localhost:port/api/requestList

1. Request Header

   `Accept: application/json`
   `Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODAwMFwvYXBpXC9sb2dpbiIsImlhdCI6MTYxNjQ4NTA4MCwiZXhwIjoxNjE2NDg4NjgwLCJuYmYiOjE2MTY0ODUwODAsImp0aSI6IkhxNHFZVFh5VkNYdlBlUnYiLCJzdWIiOjEsInBydiI6Ijg3ZTBhZjFlZjlmZDE1ODEyZmRlYzk3MTUzYTE0ZTBiMDQ3NTQ2YWEifQ._wBR-mGHFeJm3LLeDqDauUSYbmFMOc1FtxmmzS8BHC4`

2. Request:
    
      ` Content-Type: multipart/form-data;`
       `Content-Disposition: form-data; status="status"  like = approved/pending/rejected`
     
3. Response
`{
    "requestList": [
        {
            "id": 3,
            "author": 2,
            "status": "approved",
            "resolved_by": 1,
            "request_created_at": "2020-08-10 12:57:13",
            "vacation_start_date": "2020-08-19 12:57:13",
            "vacation_end_date": "2020-08-23 12:57:13",
            "created_at": "2021-03-23T02:43:39.000000Z",
            "updated_at": "2021-03-23T08:07:18.000000Z",
            "deleted_at": null
        },
        {
            "id": 2,
            "author": 2,
            "status": "approved",
            "resolved_by": 1,
            "request_created_at": "2020-08-09 12:57:13",
            "vacation_start_date": "2020-08-13 12:57:13",
            "vacation_end_date": "2020-08-16 12:57:13",
            "created_at": "2021-03-22T18:43:34.000000Z",
            "updated_at": "2021-03-23T02:23:48.000000Z",
            "deleted_at": null
        }
    ],
    "remainingLeave": {
        "id": 1,
        "employee_id": 2,
        "year": 2021,
        "total_leave": 30,
        "remaining_leave": 26,
        "created_at": "2021-03-22T18:35:22.000000Z",
        "updated_at": "2021-03-23T08:14:09.000000Z",
        "deleted_at": null
    }
}`


### Create Leave Request API
  * Method: POST
  * URL: http://localhost/port/api/createRequest
1. Request Header

  ```Accept: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODAwMFwvYXBpXC9sb2dpbiIsImlhdCI6MTYxNjU0OTg4OSwiZXhwIjoxNjE2NTUzNDg5LCJuYmYiOjE2MTY1NDk4ODksImp0aSI6IlJreVhWbEswRmJSYnpMUmwiLCJzdWIiOjIsInBydiI6Ijg3ZTBhZjFlZjlmZDE1ODEyZmRlYzk3MTUzYTE0ZTBiMDQ3NTQ2YWEifQ.bKJ1ILYpOBoETb5dnu2rQmJzA6H52m1XVXxTOFda81Q```

2. Request:

   `Content-Disposition: form-data; `
   `name="request_created_at" 2021-03-24 18:43:34`
   `name="vacation_start_date" 2021-03-28 18:43:34`
   `name="vacation_end_date"  2021-04-14 18:43:34`

3.Response

  * if all criteria fulfilled then 
  `{
    "status": "successfully created request"
}`
 * if not then 
   `{
    "status": "No more leave remaining"
}`





It's November, and everyone is planning their holiday vacation. But management is struggling! They need a solution to approve vacation requests while also ensuring that there are still enough employees in the office to achieve end-of-year goals.  

Your task is to build one HTTP API that allows employees to make vacation requests, and another that provides managers with an overview of all vacation requests and allows them to decline or approve requests.

### Tasks

- Implement assignment using:
    - Language: PHP
    - Framework: Laravel
- There should be API routes that allow workers to:
    - See their requests
        - Filter by status (approved, pending, rejected)
    - See their number of remaining vacation days
    - Make a new request if they have not exhausted their total limit (30 per year)
- There should be API routes that allow managers to:
    - See an overview of all requests
        - Filter by pending and approved
    - See an overview for each individual employee
    - See an overview of overlapping requests
    - Process an individual request and either approve or reject it

Each request should, at minimum, have the following signature:
```
{
  "id": ENTITY_ID,
  "author": WORKER_ID,
  "status": STATUS_OPTION, // may be one of: "approved", "rejected", "pending"
  "resolved_by": MANAGER_ID,
  "request_created_at": "2020-08-09T12:57:13.506Z",
  "vacation_start_date" "2020-08-24T00:00:00.000Z",
  "vacation_end_date" "2020-09-04T00:00:00.000Z",
}
```
You are expected to design any other required models and routes for your API.

### Evaluation Criteria

- PHP best practices
- Completeness: Did you include all features?
- Correctness: Does the solution perform in a logical way?
- Maintainability: Is the solution written in a clean, maintainable way?
- Testing: Has the solution been adequately tested?
- Documentation: Is the API well-documented?

### Submit

Please organize, design, test, and document your code as if it were going into production - then push your changes to the master branch. After you have pushed your code, let us know by replying to the email we sent.

All the best and happy coding,

The Devnet Limited Team
