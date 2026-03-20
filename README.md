# SQL Practice Guide 📚

Welcome to your SQL learning journey! This branch contains progressive SQL exercises to help you build from basics to intermediate concepts.

## 📖 Structure

The exercises are organized by difficulty level:

### Level 1: Basics (`01_basics.sql`)
**What you'll learn:**
- SELECT and FROM clauses
- WHERE clause for filtering
- ORDER BY for sorting
- LIMIT for limiting results
- DISTINCT for unique values
- COUNT, AVG, SUM, MAX, MIN aggregate functions
- GROUP BY for grouping results

**Best for:** Understanding fundamental queries and working with single tables

### Level 2: Joins & Grouping (`02_joins.sql`)
**What you'll learn:**
- INNER JOIN (matching rows from both tables)
- LEFT JOIN (all rows from left table + matching from right)
- GROUP BY with aggregate functions
- HAVING clause for filtering grouped data
- Combining data from multiple tables

**Best for:** Working with related data across tables

### Level 3: Intermediate (`03_intermediate.sql`)
**What you'll learn:**
- CASE WHEN for conditional logic
- Subqueries (nested queries)
- UNION for combining query results
- Complex multi-step analysis
- Revenue calculations and data categorization

**Best for:** Real-world data analysis tasks

## 🎯 How to Use

1. **Pick a SQL tool** - Choose any of these (all are free):
   - SQLite (simplest, no setup needed)
   - PostgreSQL
   - MySQL
   - Online: sqliteonline.com or db-fiddle.com

2. **Start with Level 1**
   - Open `01_basics.sql`
   - The sample data is included in comments
   - Run each exercise query one at a time
   - Understand what each one returns
   - Try the bonus challenges!

3. **Move to Level 2 when ready**
   - Same process with `02_joins.sql`
   - Sample data is in the comments
   - These are more complex - take your time

4. **Finish with Level 3**
   - Most challenging exercises
   - Real-world analysis scenarios
   - Combine multiple concepts

## 💡 Tips for Success

- **Run queries one at a time** - Don't try to understand everything at once
- **Modify the sample data** - Try changing values and see how results change
- **Read error messages** - They often tell you exactly what's wrong
- **Start with SELECT *** - When confused, see what data you have first
- **Use comments** - Write notes explaining what each query does
- **Practice often** - SQL is a skill, like programming—repetition helps
- **Bonus challenges first** - They're designed to make you think creatively

## 🔗 Quick SQL Reference

### Basic Keywords
```sql
SELECT column1, column2 FROM table_name;
WHERE condition = value;
ORDER BY column ASC/DESC;
LIMIT number;
DISTINCT column_name;
```

### Aggregate Functions
```sql
COUNT(*)           -- Count rows
SUM(column)        -- Add values
AVG(column)        -- Average
MAX(column)        -- Highest value
MIN(column)        -- Lowest value
```

### Joins
```sql
INNER JOIN table2 ON table1.id = table2.id;
LEFT JOIN table2 ON table1.id = table2.id;
```

### Grouping
```sql
GROUP BY column;
HAVING aggregate_function > value;
```

### Conditional Logic
```sql
CASE 
    WHEN condition THEN result
    ELSE other_result
END
```

## 📚 Additional Resources

- **SQLZoo** (sqlzoo.net) - Interactive SQL tutorials
- **LeetCode SQL** (leetcode.com/problemset/database) - Practice problems
- **Mode Analytics SQL Tutorial** (mode.com/sql-tutorial) - Great explanations
- **W3Schools SQL** (w3schools.com/sql) - Quick reference

## ✅ Progression Checklist

- [ ] Level 1: Completed and understood all exercises
- [ ] Level 1: Completed all bonus challenges
- [ ] Level 2: Comfortable with JOINs
- [ ] Level 2: Completed all bonus challenges
- [ ] Level 3: Understand subqueries
- [ ] Level 3: Completed all bonus challenges
- [ ] Created own practice queries combining concepts

## 🚀 Next Steps After This

Once you've completed all three levels:

1. **Create your own database** - Design a small project (e.g., a library, restaurant, etc.)
2. **Write your own queries** - Ask questions of your data and answer them with SQL
3. **Explore advanced topics** - Window functions, CTEs (Common Table Expressions), transactions
4. **Connect to Python** - Use sqlite3 or SQLAlchemy to query databases from Python code

---

**Happy learning!** 🎉 Feel free to create new branches to experiment with different concepts.