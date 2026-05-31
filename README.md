# 🏨 Hotel Management System (Java & Oracle DB)

A comprehensive and robust desktop application designed for hotel management. It automates room booking, customer management, billing, event scheduling, and hall reservations. The system features a secure architecture with automated **Database Backups**, **Audit Logs (Triggers)**, and strict **Data Integrity Constraints**.

---

## 🛠️ Prerequisites & Tech Stack

Before running the project, make sure you have the following installed:
*   **Java JDK 8** or higher.
*   **NetBeans IDE** (or any IDE that supports Java Swing and JDBC).
*   **Oracle Database 11g Express Edition (XE)**.

---

## ⚡ Database Installation & Setup

1. **Download & Install Oracle 11g XE:**
   - Download the database and set it up.
   - During installation, set the schema credentials to:
     *   **Username:** `FLORY`
     *   **Password:** `FLORY`

2. **Database Demo Data (Fast Setup):**
   - We have provided a full database dump/script file named `hotel_db.sql` in this repository.
   - Open **SQL Plus** or **SQL Developer**, log in as `FLORY/FLORY`, and run the script:
     ```sql
     @path_to_project/hotel_db.sql
     ```
   - This will instantly create all tables, insert demo data, and apply triggers, so you can test the application immediately! 🎉
   - *Note: If you want to start with an empty database, do not run `hotel_db.sql`.*

---

## 🗄️ Database Architecture & PL/SQL Implementation

Below is the technical implementation showing how the Oracle Database backend is structured:

### 1. Data Integrity & Constraints
We enforce strict business rules directly inside the database using custom constraints:
```sql
-- Ensure unique names and a minimum price for booking halls
ALTER TABLE halls ADD CONSTRAINT unique_hall_name UNIQUE (hall_name);
ALTER TABLE halls ADD CONSTRAINT check_min_price CHECK (price_per_hour >= 100);

-- Validate Egyptian mobile numbers (must be exactly 11 digits)
ALTER TABLE customer ADD CONSTRAINT CK_MOBILENUMBER CHECK(LENGTH(MOBILENUMBER) = 11);

-- Enforce minimum room pricing
ALTER TABLE room ADD CONSTRAINT CK_price CHECK (PRICE >= 300);
2. Auto-Increment Sequences
Used to automatically generate unique primary keys for events:
CREATE SEQUENCE event_id_sequnc
START WITH 1
INCREMENT BY 1
NOCACHE
NOCYCLE;
3. Automated Backup Tables
For security and disaster recovery, we created backup tables. Data is preserved here automatically if deleted from main tables:
CREATE TABLE room_backup AS SELECT * FROM room WHERE 1=2;
CREATE TABLE customer_backup AS SELECT * FROM customer WHERE 1=2;
CREATE TABLE halls_backup AS SELECT * FROM halls WHERE 1=2;
4. Advanced Audit & Backup Triggers
Every major action (INSERT, UPDATE, DELETE) is captured automatically. If a record is deleted, it is instantly backed up:
CREATE OR REPLACE TRIGGER trg_log_halls
AFTER INSERT OR UPDATE OR DELETE ON halls
FOR EACH ROW
DECLARE
    v_user_email VARCHAR2(200);
    v_time VARCHAR2(100);
    v_op VARCHAR2(10);
BEGIN
    v_user_email := SYS_CONTEXT('USERENV', 'CLIENT_IDENTIFIER');

    IF INSERTING THEN
        v_op := 'INSERT';
    ELSIF UPDATING THEN
        v_op := 'UPDATE';
    ELSIF DELETING THEN
        v_op := 'DELETE';

        -- Automatic Backup on Delete
        INSERT INTO halls_backup VALUES (
            :OLD.id, :OLD.hall_name, :OLD.price_per_hour, :OLD.status
        );
    END IF;

    v_time := TO_CHAR(SYSDATE, 'DD-MON-YYYY HH24:MI:SS');

    -- Insert into security audit log
    INSERT INTO user_action_log (id, user_email, table_name, operation_type, action_time)
    VALUES (user_action_seqer.NEXTVAL, v_user_email, 'halls', v_op, v_time);
END;
/
5. Useful Verification Queries
You can run these queries to verify that auditing and backups are functioning correctly:
-- View all rooms sorted by number
SELECT * FROM room ORDER BY roomno ASC;

-- View backed up customer data (after a delete action)
SELECT * FROM customer_backup;

-- Track all database actions made by users
SELECT * FROM user_action_log;
💻 Running the Java Desktop Application
Open NetBeans IDE.
Clone or Import this project into your workspace.
Open the connection class and ensure the JDBC URL matches your database configurations:
Username: FLORY
Password: FLORY
Clean and Build the project, then press Run!
