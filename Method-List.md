<!-- https://tableconvert.com/ use this webpage to create you tables. -->
<!-- you can copy the tables and import them on the webpage to edit! -->

# Navigation

- [Select](#select) - search for data
- [Insert](#insert) - add/create data
- [Update](#update) - edit data
- [Delete](#delete) - delete data
- [Method List](#method-list)

> Tip: you can also search by using the browsers builtin "find" (ctrl+f).

---

## Select

- [create_Job](#create_Job)

## Insert

- ...

## Update

- ...

## Delete

- ...

---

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

---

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
