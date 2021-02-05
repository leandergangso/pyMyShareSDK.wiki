<!-- https://tableconvert.com/ use this webpage to create you tables. -->
<!-- you can copy the tables and import them on the webpage to edit! -->

# Navigation

> Note: everything is sorted alphabetically

These are the available:

- [Methods](#available-methods)
- [Types](#available-types)

More info about each:

- [Method](#method-list)
- [Type](#type-list)

> Tip.1: you can also search by using the browsers builtin "find" (ctrl+f).  
> Tip.2: to go back to the top, select **Method List** from the sidebar on the right.

<br><br>

## Available Methods

- [create_job](#create_job)

<br><br>

## Available Types

- [job](#job)

<br><br>

## Method List

All methods are in lowercase with_a_underscore between words.

### create_job

Use this method to create a new job. On success, the [Job](#job) object is returned.

| **Parameter**     | **Type** | **Required** | **Discription**                         |
|-------------------|----------|--------------|-----------------------------------------|
| leader            | String   | Yes          | Valid leader name on MyShare            |
| name              | String   | Yes          | Name of new job                         |
| start_date        | Datetime | Yes          | Start date and time for job             |
| end_date          | Datetime | Optional     | End date for job                        |
| participant_limit | Int      | Optional     | Amount of users allowed/required on job |

<br><br>

## Type List

All mentioned types are represented as JSON-objects.

### Job

This object represents a job.

| **Parameter** | **Type** | **Discription**                 |
|---------------|----------|---------------------------------|
| id            | Integer  | Unique identifier for this job. |
| name          | String   | Name of the job                 |
| start_date    | Datetime | Start date for job.             |
| end_date      | Datetime | End date for job.               |
| hours         | Datetime | The total length of job.        |
