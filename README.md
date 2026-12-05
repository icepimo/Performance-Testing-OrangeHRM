# OrangeHRM Performance Testing Using Apache JMeter

## Project Overview

This project focuses on performing performance testing on the OrangeHRM web application using **Apache JMeter**.

The main objective is to evaluate the application's response time and behavior while executing different user workflows, including authentication and employee management operations.

The test plan simulates user interactions through HTTP requests and uses assertions to validate server responses.

## Application Under Test

- **Application:** OrangeHRM
- **Website:** https://opensource-demo.orangehrmlive.com/
- **Testing Type:** Performance Testing
- **Testing Tool:** Apache JMeter
- **Protocol:** HTTPS

## Tools & Technologies

- Apache JMeter 5.6.3
- OrangeHRM Demo Application
- CSV Data Set Config
- HTTP Request Sampler
- HTTP Cookie Manager
- Response Assertions
- Transaction Controller
- Uniform Random Timer

## Test Scenarios

The JMeter test plan covers the following scenarios:

| Scenario ID | Test Scenario | Description |
|---|---|---|
| T01 | Login Page | Send a GET request to access the login page. |
| T02 | Login | Authenticate the user using a POST request. |
| T03 | Search Employees | Search for employees using employee search parameters. |
| T04 | Add Employee | Access the employee creation functionality. |
| T05 | View Employee | Retrieve employee personal details. |
| T06 | Delete Employee | Send a DELETE request to remove an employee. |
| T07 | Logout | Execute the logout request. |

## Test Plan Configuration

The test plan includes:

- **Thread Group:** HR Users
- **Number of Threads:** 1 virtual user
- **Ramp-Up Period:** 1 second
- **Loop Count:** 1
- **HTTP Request Defaults:** Configured for the OrangeHRM application.
- **HTTP Cookie Manager:** Manages session cookies.
- **Transaction Controllers:** Measure individual business transactions.
- **Response Assertions:** Validate expected responses.
- **Uniform Random Timer:** Adds a delay between selected requests (2–5 seconds).

## Test Data Management

The project uses a CSV file (`Emp - Sheet1.csv`) to provide employee test data.

The CSV file contains the following fields:

- First Name
- Last Name
- Search Word

The test plan uses **CSV Data Set Config** to parameterize employee information and search values.

This makes it possible to reuse the test plan with different employee data.

## JMeter Listeners & Reports

The test plan includes the following listeners for analyzing test execution results:

1. **View Results Tree:** Inspect individual request and response details.
2. **Summary Report:** Review overall test execution statistics.
3. **Aggregate Report:** Analyze aggregated performance metrics.
4. **Assertion Results:** Review assertion outcomes.

## Project Files

| File | Description |
|---|---|
| `review-lab.jmx` | JMeter performance test plan. |
| `Emp - Sheet1.csv` | CSV file containing employee test data. |

## How to Run the Project

1. Download and install Apache JMeter.
2. Clone or download this repository.
3. Open Apache JMeter.
4. Open the `review-lab.jmx` file.
5. Update the CSV Data Set Config file path to match your local machine.
6. Verify that the OrangeHRM demo application is accessible.
7. Review the test configuration and test data.
8. Run the test plan.
9. Analyze the execution results using the available JMeter listeners.

## Important Notes

- The current configuration uses one virtual user and one iteration. It is a basic performance test configuration, not a high-load or stress test.
- The CSV file path must be updated before execution.
- The demo application may change, so session tokens and request parameters might need to be updated.
- Use the public demo environment responsibly and avoid excessive load.

## Skills Demonstrated

- Performance Testing Fundamentals
- Apache JMeter
- Test Plan Creation
- HTTP Request Configuration (GET, POST, DELETE)
- CSV Data Parameterization
- Response Assertions
- Transaction Controllers
- Session and Cookie Management
- Performance Test Results Analysis

---

**Author:** Ahmed Bilal

**Field:** Software Testing Engineering | Performance Testing
