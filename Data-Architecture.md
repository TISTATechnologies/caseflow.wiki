![Caseflow Data Architecture](images/caseflow-data-arch-100kft.png)

## Definitions

### Caseflow transactional DB

The data store of record for Caseflow. Highly normalized (lots of tables, few columns).

### Caseflow ODS DB

Caseflow Operational Data Store (ODS) is for reporting. Denormalized schema (few tables, lots of columns). See the [ETL section](#ETL) for details on how ODS is populated. ODS is an [industry term](https://en.wikipedia.org/wiki/Operational_data_store).

> An ODS is a database designed to integrate data from multiple sources for 
> additional operations on the data, for reporting, controls and operational decision 
> support. Unlike a production master data store, the data is not passed back to 
> operational systems. It may be passed for further operations and to the data 
> warehouse for reporting.

### VACOLS transactional DB

Oracle data store for legacy appeals. Hosted in VA data center.

### VACOLS copy DB

A replica of the production Oracle DB, hosted in AWS GovCloud. Our copy is synced via AWS DMS. Our copy is for reporting only.

### Redshift

A single instance of [AWS Redshift](https://aws.amazon.com/redshift/), with schemas for each of Caseflow, VACOLS, and ODS. The Redshift product is a NoSQL architecture for column-oriented "big data" reporting. Our Redshift instance is sometimes referred to colloquially as a "data warehouse" but strictly speaking it does not follow the [data warehouse architecture pattern](https://dzone.com/articles/data-warehouse-characteristics-and-benefits).

### Tableau

The [Tableau](https://www.tableau.com/) product provides visualizations and reporting to BVA.

### ETL

The [Extract, Transform, Load](https://en.wikipedia.org/wiki/Extract,_transform,_load) (ETL) process in Caseflow is used to prepare transactional data for reporting. Currently we use an ETL process to populate the [ODS](#Caseflow-ODS-DB) data store. We Extract from the Caseflow transactional DB, Transform the data, and Load into the ODS schema. The Transform step allows for pre-calculating some algorithmically complex values and reducing the number of SQL JOINs required by denormalizing how the data is stored. The Transform step makes the Tableau reporting SQL used to retrieve those complex values easier to maintain and perform faster.

Some Transform examples can illustrate. These examples look at common reporting needs and show the transactional SQL vs the ODS SQL required.

#### Determine the Claimant DOB for an Appeal

Transactional:

```sql
select people.date_of_birth as claimant_dob
from people,claimants,appeals 
where claimants.participant_id=people.participant_id 
  and claimants.decision_review_id=appeals.id 
  and claimants.decision_review_type='Appeal' 
  and appeals.id=123
```

ODS:

```sql
select claimant_dob 
from ods.appeals 
where ods.appeals.appeal_id=123
```

#### Determining the status of an Appeal

BVA has defined a series of status categories. We derive these from the tasks associated with an Appeal.

Transactional:

```sql

```

ODS:

```sql
select status as appeal_task_status
from ods.appeals
where ods.appeals.appeal_id=123
```

## Scheduling

## Schemas