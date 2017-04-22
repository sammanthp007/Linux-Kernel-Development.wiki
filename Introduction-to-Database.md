### Data
Raw facts, or facts that have not yet been processed to reveal their meaning to the end user.

### Information
The result of processing raw data to reveal its meaning. Information consists of transformed data and facilitates decision making.

### Knowledge
The body of information and facts about a specific subject. Knowledge implies familiarity, awareness, and understanding of information as it applies to an environment. A key characteristic is that new knowledge can
be derived from old knowledge.

### Data management
A process that focuses on data collection, storage, and retrieval. Common data management functions include addition, deletion, modification, and listing.

# Database: A shared, integrated computer structure that houses a collection of related data. A database contains two types of data: end-user data (raw facts) and metadata.

### Metadata
Data about data; that is, data about data characteristics and relationships. See also data dictionary.

### Database management system (DBMS)
The collection of programs that manages the database structure and controls access to the data stored in the database.

### Data inconsistency
A condition in which different versions of the same data yield different (inconsistent) results.

### Query
A question or task asked by an end user of a database in the form of SQL code. A specific request for data manipulation issued by the end user or the application to the DBMS.

### Ad hoc query
A “spur-of-the-moment” question.

### Query result set
The collection of data rows returned by a query.

### Roles and Advantages of DBMS
- **Improved data sharing**: DBMS helps create an environment in which end users have better access to more and better-managed data. Such access makes it possible for end users to respond quickly to changes in their environment.
- **Improved data security**
- **Better data integration**: Wider access to well-managed data promotes an integrated view of the organization’s operations and a clearer view of the big picture.
- **Minimized data inconsistency**
- **Improved data access**: Using ad hoc queries and getting query result set.

### data quality
A comprehensive approach to ensuring the accuracy, validity, and timeliness of data.

## Types of Database
## 1. Based on Users
|Single User | Multi User|
| -----| ----- |

### Single-user database
A database that supports only one user at a time.
- **Desktop database**: A single-user database that runs on a personal computer.
### Multiuser database
A database that supports multiple concurrent users.
- **Workgroup database**: A multiuser database that usually supports fewer than 50 users or is used for a specific department in an organization.
- **Enterprise database**: The overall company data representation, which provides support for present and expected future needs.
## 2. Based on location
|Centralized | Distributed| [Cloud] |
| -----| ----- | ----|
### Centralized database
A database located at a single site.
### Distributed database
A logically related database that is stored in two or more physically independent sites.
### Cloud database
A database that is created and maintained using cloud services, such as Microsoft Azure or Amazon AWS.
## 3. Based on type of data stored in them
|General-purpose | Discipline-specific|
| -----| ----- |
### General-purpose database
A database that contains a wide variety of data used in multiple disciplines.
### Discipline-specific database
A database that contains data focused on specific subject areas.

## 4. Based on how they will be used and on the time sensitivity of the information gathered from them
|Operational | Analytical|
| -----| ----- |
| A database that is designed primarily to support a company’s day-to-day operations is classified as an operational database. | A database focused primarily on storing historical data and business metrics used for tactical or strategic decision making.  |
| Also called online transaction processing (OLTP) database, transactional database, or production database | comprise two main components: a data warehouse and an online analytical processing front end. |
| For example, transactions such as product or service sales, payments, and supply purchases reflect critical day-to-day operations.| Such analysis typically requires extensive “data massaging” (data manipulation) to produce information on which to base pricing decisions, sales forecasts, market strategies, and so on. Analytical databases allow the end user to perform advanced analysis of business data using sophisticated tools. |
operational database
A database designed primarily to support a company’s day-to-day operations. Also known as a transactional database, OLTP database, or production database.
online transaction processing (OLTP) database
See operational database.
transactional database
See operational database.
production database
See operational database.
analytical database
A database focused primarily on storing historical data and business metrics used for tactical or strategic decision making.
data warehouse
A specialized database that stores historical and aggregated data in a format optimized for decision support.
online analytical processing (OLAP) A set of tools that provide advanced data analysis for retrieving, processing, and modeling data from the data warehouse.
business intelligence
A set of tools and processes used to capture, collect, integrate, store, and analyze data to support business decision making.
unstructured data
Data that exists in its original, raw state; that is, in the format in which it was collected.
