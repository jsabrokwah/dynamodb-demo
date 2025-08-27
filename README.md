# DynamoDB Student Records Lab

A hands-on demonstration of Amazon DynamoDB core features through a practical Student Records management system.

## 🎯 What This Project Demonstrates

- **Table Creation** with composite primary keys
- **Global Secondary Index (GSI)** implementation
- **Query & Scan Operations** with filtering
- **PartiQL** SQL-like queries
- **Point-in-Time Recovery (PITR)** setup
- **Best Practices** for NoSQL design

## 📁 Project Structure

```
dynamodb-lab/
├── README.md              # This file - project overview
├── LAB-MANUAL.md          # Step-by-step instructions
├── DOCUMENTATION.md       # Comprehensive technical documentation
└── screenshots/           # Visual proof of implementation
    ├── createing-table.png
    ├── creating-global-index.png
    ├── listing-items.png
    ├── running-query.png
    ├── running-scan.png
    ├── partiQL.png
    ├── partiQL-with-index.png
    └── editing-pitr.png
```

## 🚀 Quick Start

### Prerequisites
- AWS Account with DynamoDB permissions
- Web browser for AWS Console access

### Getting Started
1. **Follow the Lab**: Start with [LAB-MANUAL.md](LAB-MANUAL.md) for step-by-step instructions
2. **Reference Documentation**: Use [DOCUMENTATION.md](DOCUMENTATION.md) for technical details
3. **View Results**: Check screenshots folder for expected outcomes

## 📋 Lab Overview

### Database Schema
- **Table**: `StudentRecords`
- **Primary Key**: `StudentId` (Partition) + `CourseName` (Sort)
- **GSI**: `CourseGrades-GSI` for course-based queries
- **Attributes**: Grade, Attendance, Credits

### Operations Covered
1. **Table Management**: Create table and GSI
2. **Data Operations**: Insert, update, query student records
3. **Advanced Queries**: PartiQL for SQL-like operations
4. **Backup Setup**: Enable Point-in-Time Recovery
5. **Cleanup**: Resource deletion

## 🔍 Navigation Guide

### For Beginners
→ Start with **LAB-MANUAL.md** - provides clear step-by-step instructions

### For Technical Reference
→ Use **DOCUMENTATION.md** - comprehensive architecture and implementation details

### For Visual Confirmation
→ Check **screenshots/** - see expected results at each step

## 💡 Key Learning Outcomes

- Understand DynamoDB table design patterns
- Learn efficient query strategies with GSI
- Practice NoSQL data modeling
- Implement backup and recovery strategies
- Master AWS Console DynamoDB operations

## 🛠️ Technologies Used

- **Amazon DynamoDB** - NoSQL database service
- **AWS Management Console** - Web interface
- **PartiQL** - SQL-compatible query language

## 📊 Sample Data

The lab uses student academic records with:
- Student IDs (S101, S102, etc.)
- Course names (Mathematics, Physics)
- Grades, attendance percentages, and credit hours

## 🎓 Perfect For

- AWS certification preparation
- NoSQL database learning
- DynamoDB hands-on practice
- Cloud database architecture understanding

---

**Ready to start?** Open [LAB-MANUAL.md](LAB-MANUAL.md) and begin your DynamoDB journey!