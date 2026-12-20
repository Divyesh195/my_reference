## SQL vs NoSQL 

### SQL Databases.
1. Strong consistency: ACID transactions keep related changes correct, which is essential for payments, orders, inventory, and banking.
2. Complex queries: Joins, aggregations, filtering, and reporting are natural in SQL.
3. Clear data model: Tables, rows, columns, and foreign keys make relationships explicit and easier to validate.
4. Mature ecosystem: SQL is widely understood, supported by many tools, and well suited for analytics and BI.
5. Used in E-commerce

### NoSQL Databases
1. Flexible schema: You can add or change fields without a rigid table structure, which speeds iteration.
2. Horizontal scaling: Add more servers/nodes to handle more traffic and data; many NoSQL systems are designed for this.
3. High throughput: Good for heavy read/write workloads, caching, sessions, feeds, catalogs, and IoT-style data.
4. Used on social media feed or product catalog

##### In 2019, Amazon the online shopping retail sutdown their last oracle database abd completed migration to DynamoDB. They had 75000 oracle databases with 75 Petabytes of data. With DynamoDB they reduced cost by 60% and latency by 40%.

## ACID Transaction

Property	  -    Meaning
A – Atomicity	Either all operations succeed or none of them are applied.
C – Consistency	The database moves from one valid state to another valid state.
I – Isolation	Concurrent transactions do not improperly interfere with each other.
D – Durability	Once a transaction is committed, its changes survive system failures.