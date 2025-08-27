# DynamoDB Student Records Project Documentation

## Project Overview

This project demonstrates the core functionality of Amazon DynamoDB through a practical Student Records management system. The implementation showcases essential DynamoDB operations including table creation, indexing, querying, scanning, and backup management using the AWS Management Console.

## Architecture

### Database Design
- **Primary Table**: `StudentRecords`
- **Partition Key**: `StudentId` (String) - Uniquely identifies each student
- **Sort Key**: `CourseName` (String) - Enables multiple courses per student
- **Global Secondary Index**: `CourseGrades-GSI` for course-based queries

### Data Model
```
StudentRecords Table:
├── StudentId (String, Partition Key)
├── CourseName (String, Sort Key)  
├── Grade (Number)
├── Attendance (Number)
└── Credits (Number)

CourseGrades-GSI Index:
├── CourseName (String, Partition Key)
└── Grade (Number, Sort Key)
```

## Features Implemented

### 1. Table Management
- **Table Creation**: Automated setup with composite primary key
- **Global Secondary Index**: Course-grade ranking capabilities
- **Item Management**: CRUD operations for student records

### 2. Query Operations
- **Primary Key Queries**: Retrieve all courses for a specific student
- **GSI Queries**: Find students by course and grade rankings
- **Scan Operations**: Filter records across the entire table
- **PartiQL Support**: SQL-like query interface

### 3. Data Operations
- **Item Creation**: Add new student records
- **Item Updates**: Modify existing grades and attributes
- **Filtering**: Advanced search capabilities with conditions

### 4. Backup & Recovery
- **Point-in-Time Recovery (PITR)**: Continuous backup for 35 days
- **Data Protection**: Automated recovery capabilities

## Technical Specifications

### Prerequisites
- AWS Account with DynamoDB permissions (`dynamodb:*`)
- Modern web browser for AWS Console access
- Basic understanding of NoSQL concepts

### AWS Services Used
- **Amazon DynamoDB**: Primary database service
- **AWS Management Console**: Interface for all operations
- **PartiQL**: SQL-compatible query language

### Performance Characteristics
- **Read/Write Capacity**: Utilizes DynamoDB free tier (25 RCUs/WCUs)
- **Storage**: Up to 25GB under free tier
- **Latency**: Single-digit millisecond response times
- **Scalability**: Automatic scaling based on demand

## Implementation Details

### Table Structure
The `StudentRecords` table uses a composite primary key design:
- **Partition Key**: `StudentId` enables efficient student-specific queries
- **Sort Key**: `CourseName` allows multiple courses per student
- **Attributes**: Grade, Attendance, and Credits for comprehensive records

![Table Creation](screenshots/createing-table.png)
*Figure 1: Creating the StudentRecords table with composite primary key*

### Index Strategy
The `CourseGrades-GSI` provides alternative access patterns:
- **Partition Key**: `CourseName` for course-specific queries
- **Sort Key**: `Grade` enables ranking and filtering by performance

![Global Secondary Index](screenshots/creating-global-index.png)
*Figure 2: Creating the CourseGrades-GSI for alternative query patterns*

### Query Patterns
1. **Student-Centric**: Find all courses for a specific student
2. **Course-Centric**: List all students in a specific course
3. **Performance-Based**: Rank students by grades within courses
4. **Filtering**: Find high-performing students across all courses

## Sample Data Structure

### Student Records
```json
{
  "StudentId": "S101",
  "CourseName": "Mathematics", 
  "Grade": 88,
  "Attendance": 90,
  "Credits": 3
}
```

### Query Results
```json
[
  {
    "StudentId": "S101",
    "CourseName": "Mathematics",
    "Grade": 88,
    "Attendance": 90,
    "Credits": 3
  },
  {
    "StudentId": "S101", 
    "CourseName": "Physics",
    "Grade": 88,
    "Attendance": 85,
    "Credits": 4
  }
]
```

![Student Records Items](screenshots/listing-items.png)
*Figure 3: Student records displayed in the DynamoDB console*

## Operations Guide

### Basic Operations
- **Create**: Add new student records with all required attributes
- **Read**: Query by student ID or scan with filters
- **Update**: Modify grades, attendance, or credits
- **Delete**: Remove individual records or entire table

![Query Operation](screenshots/running-query.png)
*Figure 4: Running a query to find all courses for student S101*

![Scan Operation](screenshots/running-scan.png)
*Figure 5: Running a scan operation with filters to find high-performing students*

### Advanced Features
- **PartiQL Queries**: SQL-like syntax for complex operations
- **GSI Queries**: Alternative access patterns for course analysis
- **Batch Operations**: Efficient bulk data processing
- **Conditional Updates**: Prevent data conflicts

![PartiQL Query](screenshots/partiQL.png)
*Figure 6: Using PartiQL to query the main table with SQL-like syntax*

![PartiQL with GSI](screenshots/partiQL-with-index.png)
*Figure 7: Using PartiQL to query the Global Secondary Index for course rankings*

## Security & Best Practices

### Access Control
- IAM-based permissions for DynamoDB operations
- Principle of least privilege for user access
- Resource-level permissions for fine-grained control

### Data Protection
- Point-in-Time Recovery for data safety
- Encryption at rest and in transit
- VPC endpoints for secure access

![PITR Configuration](screenshots/editing-pitr.png)
*Figure 8: Enabling Point-in-Time Recovery (PITR) for data protection*

### Performance Optimization
- Efficient key design for even data distribution
- GSI for alternative query patterns
- Appropriate read/write capacity provisioning

## Cost Optimization

### Free Tier Benefits
- 25GB of storage included
- 25 Read Capacity Units (RCUs)
- 25 Write Capacity Units (WCUs)
- No additional charges for basic operations

### Monitoring
- CloudWatch metrics for performance tracking
- Cost allocation tags for expense management
- Usage patterns analysis for optimization

## Troubleshooting

### Common Issues
- **Throttling**: Increase provisioned capacity or use on-demand billing
- **Hot Partitions**: Review partition key design for better distribution
- **Query Limitations**: Use GSI for alternative access patterns

### Best Practices
- Design partition keys for even distribution
- Use sort keys for range queries
- Implement proper error handling
- Monitor performance metrics regularly

## Future Enhancements

### Potential Improvements
- **Auto Scaling**: Dynamic capacity adjustment
- **DynamoDB Streams**: Real-time data processing
- **Lambda Integration**: Serverless data processing
- **API Gateway**: RESTful API interface

### Advanced Features
- **Multi-Region Replication**: Global table setup
- **Backup Automation**: Scheduled backup policies
- **Data Analytics**: Integration with AWS analytics services
- **Caching**: ElastiCache integration for improved performance

## Conclusion

This DynamoDB Student Records project demonstrates the power and flexibility of Amazon DynamoDB for modern application development. The implementation covers essential database operations while showcasing best practices for NoSQL design, query optimization, and data management in the AWS cloud environment.

The project serves as a foundation for understanding DynamoDB capabilities and can be extended to support more complex educational management systems or adapted for other domain-specific applications.
