# MySQL

SQL, schema design, queries, indexes, and administration.

## Quick reference
- Use parameterized queries, transactions, and measured indexes.
- Use `caching_sha2_password` on supported versions.
- Use `-p` to prompt for passwords; back up and test restores.

## Notes

### Query example

```sql
SELECT c.name, COUNT(o.id) AS order_count
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.id
WHERE c.active = 1
GROUP BY c.id, c.name
HAVING COUNT(o.id) > 0
ORDER BY order_count DESC
LIMIT 20;
```

Clause order: `SELECT → FROM/JOIN → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT`. Use keys and constraints for integrity; use `EXPLAIN` to investigate measured query plans. Group related writes in `START TRANSACTION` / `COMMIT`, or `ROLLBACK` on failure. In application code use prepared statements. Connect with `mysql -u app_user -p app_db`; back up with `mysqldump -u app_user -p app_db > backup.sql`.

## Documentation
- [https://dev.mysql.com/doc/](https://dev.mysql.com/doc/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Consolidated from the original note. Existing details and examples are retained; some older commands may be version-specific. Credential values have been replaced with dummy placeholders.

/*** DBMS (Database Management System) ***/

https://www.mysqltutorial.org/mysql-basics/


https://www.scaler.com/topics/dbms/
https://www.scaler.com/topics/dbms/joins-in-dbms/ -- joins in dbms
https://www.scaler.com/topics/sql/cascade-in-sql/  -- on delete/update cascade
https://stackoverflow.com/questions/409286/should-i-use-the-datetime-or-timestamp-data-type-in-mysql

-- Data -> Information or any fact that can be recorded.
-- Database -> It's a collection related data.
-- Data Wharehouse -> Its stores very large or huge data.
-- DBMS (Database Management System) -> It's a software (or) set of programs which are used to define,
construct and mainpulate (add, edit, update and delete) database.
-- The collection of (DB+DBMS) is called DBS(Database Systems).

##### Database Level
1. Conceptual Level (ER Model)
2. Representation Level (Relational Model)
3. Physical Level. ()


/*** ER - Model  (Entity Relationship Model) ***/
-- A basic ER model is composed of entity types and specifies relationships that can exist between entities (instances of those entity types).
-- The ER model becomes an abstract data model, that defines a data or information structure
   which can be implemented in a database, typically a relational database.
-- Entity - any object or thing in our real world which can be recorded in your db
-- Reationship - A relationship type represents the association between entity types. . association among entities.(verbs)
-- Attributes - Attributes are the properties which define the entity type.
-- Entities and relationships can both have attributes.
-- ER-Model develops a conceptual design for the database.

##### Strong entity
It can exist without any other entity. Strong entities are also called independent entities.
Example
Customer(customerid, name, surname)

##### Weak entity
Weak entities are also called dependent entities, since it's existence depends on other entities.
Such entities are represented by a double outline rectangle in the E-R diagram..
Example
Address(addressid, addressName, customerid)


English grammar structure	ER structure
Common noun  	--	Entity type
Proper noun  	--	Entity
Transitive verb   --	Relationship type
Intransitive verb -- 	Attribute type
Adjective		-- 	Attribute for entity
Adverb		--	Attribute for relationship


/*** Relational Model ***/
-- Most popular representational model is Relational DBMS.
-- After designing the conceptual model of Database using ER diagram, we need to convert the conceptual model in
   the relational model which can be implemented using any RDBMS languages like Oracle SQL, MySQL etc.
-- The relational model in DBMS is an abstract model used to organize and manage the data stored in a database.
-- It stores data in two-dimensional inter-related tables, also known as relations in which each row represents
   an entity and each column represents the properties of the entity.
-- Relational Model represents how data is stored in Relational Databases.
-- A relational database stores data in the form of relations (Two-dimensional tables)
-- Each row in the relation is known as tuple.
-- The number of attributes in the relation is known as degree of the relation.
-- The number of tuples in a relation is known as cardinality.
-- The value which is not known or unavailable is called NULL value. It is represented by blank space.


-- Relation : Two-dimensional table used to store a collection of data elements.
-- Tuple : Row of the relation, depicting a real-world entity.
-- Attribute/Field : Column of the relation, depicting properties that define the relation.
-- Attribute Domain : Set of pre-defined atomic values that an attribute can take i.e., it describes the legal values that an attribute can take.
-- Degree : It is the total number of attributes present in the relation.
-- Cardinality : It specifies the number of entities involved in the relation i.e., it is the total number of rows present in the relation.
-- Relational Schema : It is the logical blueprint of the relation i.e., it describes the design and the structure of the relation. It contains the table name, its attributes, and their types:
-- Relational Instance : It is the collection of records present in the relation at a given time.
-- Relation Key : It is an attribute or a group of attributes that can be used
   to uniquely identify an entity in a table or to determine the relationship between two tables. 6 types
	1. Candidate Key
	2. Super Key
	3. Composite Key
	4. Primary Key
	5. Alternate Key
	6. Foreign Key

##### Cascade Syntax In Sql With Code Examples
DELETE Rules:
1. ON DELETE NO ACTION
2. ON DELETE CASCADE
3. ON DELETE SET NULL
4. ON DELETE SET DEFAULT
UPDATE Rules:
1. ON UPDATE NO ACTION
2. ON UPDATE CASCADE
3. ON UPDATE SET NULL
4. ON UPDATE SET DEFAULT


##### Constraints in Relational Model
SQL constrains are used to specify rules for the data and limit the type of data that is entered into a table.
These constraints are checked before performing any operation (insertion, deletion and updation) in database.
If there is a violation in any of constrains, operation will fail.

Domain Constraints: These are attribute level constraints. An attribute can only take values which lie inside the domain range.
			  e.g,; If a constrains AGE>0 is applied on STUDENT relation, inserting negative value of AGE will result in failure.

Key Integrity: Every relation in the database should have atleast one set of attributes which defines a tuple uniquely.
		   Those set of attributes is called key. e.g.; ROLL_NO in STUDENT is a key. No two students can have same
		   roll number. So a key has two properties:
		-- It should be unique for all tuples.
		-- It can’t have NULL values.

Referential Integrity: When one attribute of a relation can only take values from other attribute of same relation or any other relation,
			     it is called referential integrity.


Types of SQL Constraints
1. NOT NULL -- Records in a column cannot have a NULL value. Every field in this column always has a non-Null value.
		   A null value means that a particular field has been left empty, and values such as zero or blank space do not come under Null values.
2. CHECK -- It ensures that the values in a column statifies a specific conditon/rule given. This constraint limits the values.
3. UNIQUE -- It ensures that the particular column accepts only unique values, and repetitive values are not allowed.
		 We can create multiple UNIQUE constraints on various columns in a table. A UNIQUE constraint allows NULL values to be entered.
4. PRIMARY KEY -- Primary key on a column ensures that the values are NOT NULL and Unique. We can use this to uniquely identify a row in the table.
5. FOREIGN KEY -- This constraint helps the data in one table to establish a relationship with the data in another table in the database.
			Foreign Key can be a single column or a set of columns. Foreign key on a column refers to the primary key
			of the another table.
6. DEFAULT -- This constraint is used to specify the default value for a particular column in the table.
		  This way, if there is no value inserted for that column explicitly, the database engine
		  can always refer to the default value specified and insert that in the column.
7. INDEX --  It is used to create index which helps to retrieve data from the database quickly.


/*** PHP PDO (PHP Data Objects) PHP Extension ***/

https://phpdelusions.net/pdo
https://stackoverflow.com/questions/1179874/what-is-the-difference-between-bindparam-and-bindvalue


-- PDO is a Database access abstraction layer.
-- Works with multiple databases. Especially for OOPS.
-- PDO is db driver (or) PHP extension

##### PDO benefits
-- Multiple databased
-- Security/Prepared statements (data prevents from sql injection, separates sql instruction from data)
-- Usability (many helper functions to automate routine operations).
-- Reusability (unified API to access multitude of databases, from SQLite to Oracle).
-- Excellent Error Handling.

##### Main PDO Classes
-- PDO : Represents a connection between PHP and Database
-- PDOStatement : Represents a prepared statement and after executed an associated result.
-- PDOException : Represents errors raised by PDO.

##### Creating a PDO instance

try {

$host = 'localhost';
$dbuser = 'root';
$dbpass = '';
$dbname = 'posts';
//set  DSN - Domain Source Name (string).
$dsn = "mysql:host=$host;dbname=$dbname";  // database driver, host, db(schema) name.

$options = [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION, PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_OBJ];  //this is optional

$pdo = new PDO($dsn,$dbuser,$dbpass,$options);
$pdo->setAttribute(PDO::ATTR_DEFAULT_FETCH_MODE,PDO::FETCH_OBJ); // PDO::FETCH_OBJ , PDO::FETCH_ASSOC

-- There are two ways to run a query in PDO. // $pdo->query() and $pdo->prepare()
-- If no variables or placeholders are going to be used in the query, you can use PDO::query().
PDO Query ::
$stmt = $pdo->query('select * from posts');
print_r($stmt->fetchAll()); // get all records at once
while($row = $stmt->fetch(PDO::FETCH_ASSOC))
{
		print_r($row);
}

PDO prepared statements. Pretection from SQL injections ::

-- FLOW :: new PDO($dsn,$dbuser,$dbpass,$options)->prepare($query)->execute($placeholders)->fetch/fetchAll();
-- Note that PDO supports positional(?) and named(:) placeholders.
-- You cannot mix positional and named placeholders in the same query.
-- Having a query with placeholders, you have to prepare it, using the PDO::prepare() method. This function will return PDOStatement.
-- if you want to get the number of affected rows : $count = $stmt->rowCount();

	A. POSITIONAL placeholders (or) params  (sensitive to the order of arguments)
		$stmt = $pdo->prepare('select * from posts where id = ?');
		$stmt->execute([5]);
		print_r($stmt->fetch());

		$stmt = $pdo->prepare('select * from posts where id = ? && title = ?');
		$stmt->execute([3,'testtt']); // basic or regular array
		print_r($stmt->fetch());

	B. NAMED placeholders (or) params (more verbose, allow random binding order).
	1. add record
	$title = 'test4567';
	$body = 'test4567 body goes here.....';
	$author = 'author4567';
	$stmt = $pdo->prepare('insert into posts (title,body,author) values (:titlevar, :bodyvar, :authorvar)');
	$stmt->execute(['titlevar'=>$title,'bodyvar'=>$body,'authorvar'=>$author]); // associative array

	2. read record
		$stmt = $pdo->prepare('select * from posts where id = :id && title = :title');
		$stmt->execute(['id'=>3,'title'=>'testtt']);
		print_r($stmt->fetch());

		$stmt = $pdo->prepare('select * from posts');
		$stmt->execute([]);
		print_r($stmt->fetchAll(PDO::FETCH_ASSOC));

		$stmt = $pdo->prepare('select * from posts order by id desc');
		$stmt->execute([]);
		print_r($stmt->fetchAll());

	3. update recored

		var_dump($stmt);

	// GET ROW COUNT
		$sql = 'select * from posts where is_published = ?';
		$stmt = $pdo->prepare($sql);
		$stmt->execute([1]);
		echo 'Rows count '.$stmt->rowCount();

	search data
	$search = '%test%';
	$stmt = $pdo->prepare('select * from posts where title like ?');
	$stmt->execute([$search]);
	print_r($stmt->fetchAll());


 } catch (PDOException $e) {
    // throw new pdoDbException($e);
    echo $e->getMessage();
    // print_r($e);
}

##### Fetch modes in PDO
PDO::FETCH_NUM returns enumerated array
PDO::FETCH_ASSOC returns associative array
PDO::FETCH_BOTH - both of the above
PDO::FETCH_OBJ returns object
PDO::FETCH_LAZY allows all three (numeric associative and object) methods without memory overhead.
PDO::FETCH_CLASS  create an object of particular class
PDOStatement::fetchAll() returns an array that consists of all the rows returned by the query.


-- Note that default mode is PDO::FETCH_BOTH, but you can change it using PDO::ATTR_DEFAULT_FETCH_MODE configuration option
   as shown in the connection example. Thus, once set, it can be omitted most of the time.
   $pdo->setAttribute(PDO::ATTR_DEFAULT_FETCH_MODE,PDO::FETCH_OBJ);

Getting a column:
$data = $pdo->query('SELECT name FROM users')->fetchAll(PDO::FETCH_COLUMN);
/* array (
  0 => 'John',
  1 => 'Mike',
  2 => 'Mary',
  3 => 'Kathy',
)*/


Getting key-value pairs.
-- Also extremely useful format, when we need to get the same column, but indexed not by numbers in order
   but by another field. Here goes PDO::FETCH_KEY_PAIR constant:
-- Note that you have to select only two columns for this mode, first of which has to be unique.
$data = $pdo->query('SELECT id, name FROM users')->fetchAll(PDO::FETCH_KEY_PAIR);
/* array (
  104 => 'John',
  110 => 'Mike',
  120 => 'Mary',
  121 => 'Kathy',
)*/

-- Getting rows indexed by unique field : PDO::FETCH_UNIQUE
-- Getting rows grouped by some field
   PDO::FETCH_GROUP will group rows into a nested array, where indexes will be unique values from the first column,
   and values will be arrays similar to ones returned by regular fetchAll().


Error handling. Exceptions
$dbh->setAttribute( PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION );

-- Getting row count with PDO: PDOstatement::rowCount()
   $stmt->rowCount() , used to check resulted query count.
   One should never use the rowCount() to count rows in database!. For rows count in db use count(*) in sql query.

-- Prepared statements and LIKE clause
   $search = "%$search%";
   $stmt  = $pdo->prepare("SELECT * FROM table WHERE name LIKE ?");
   $stmt->execute([$search]);
   $data = $stmt->fetchAll();


##### Binding methods
-- To set data type explicitly
-- For explicit binding we have two methods.  bindValue() and bindParam().
https://stackoverflow.com/questions/1179874/what-is-the-difference-between-bindparam-and-bindvalue

Unlike PDOStatement::bindValue(), the variable is bound as a reference and will only be evaluated at the time that PDOStatement::execute() is called.
Use bindParam to insert multiple rows with one time binding:
bindParam: reference
bindValue: variable


/*** MySqli (MySql Improved) PHP Extension ***/
-- MYSQLi doesn't support named placeholders(parameters). It only supports positional params (or) placeholders.

https://phpdelusions.net/mysqli
https://websitebeaver.com/prepared-statements-in-php-mysqli-to-prevent-sql-injection


//Procedural style query without variables
$mysqli = mysqli_connect(host, username, password, dbname, port, socket);
$mysqli = mysqli_connect($host,$username,$password,$dbname);
$execute_query = mysqli_query($mysqli,$query);

//Procedural MYSQLi Prepared Statement: (with positional placeholders (???));
https://www.wdb24.com/php-mysqli-procedural-prepared-statements-beginners/

-- mysqli_prepare($connection, $query) : Prepares the SQL query, and returns a statement handle to be used for further operations on the statement.
						     It takes 2 parameters. $connection is a connection string and $query is a sql query.
-- mysqli_stmt_bind_param($stmt,$types. $variable1) : Binds variables to a prepared statement as parameters.$stmt is a statement identifier. $types is a string that
									contain string type for corresponding bind variables. List of string type is given below.
									$variable1 is a number of variable and length of a string $types.
   									variable types (sidb) -> (string,integer,double,blob).
-- mysqli_stmt_execute($stmt) : 	Executes a prepared Query
-- mysqli_stmt_bind_result($stmt,$variable1) : Binds variables to a prepared statement for result storage. $stmt is a statement identifier. $variable1 is a variable to be found.
-- mysqli_stmt_get_result($stmt) : Gets a result set from a prepared statement. $stmt is a statement identifier
-- mysqli_stmt_fetch($stmt) : Fetch results from a prepared statement into the bound variables.$stmt is a statement identifier
Fetch all records :
<?php
$qry = 'select * from customers';
$allUserStatement = mysqli_prepare($conn,$qry);
mysqli_stmt_execute($allUserStatement);
$getResult = mysqli_stmt_get_result($allUserStatement);
while($rows = mysqli_fetch_assoc($getResult))
{
	print_r($rows);
}
?>


Fetch Single record without bind_result:
<?php
$userName = "Conner";
$qry = 'select id, first_name,last_name from customers where first_name = ?';
$userStatement = mysqli_prepare($conn, $qry);
mysqli_stmt_bind_param($userStatement, 's',$userName);
mysqli_stmt_execute($userStatement);
$result = mysqli_stmt_get_result($userStatement);
$getData = mysqli_fetch_assoc($result);

echo "id: ".$getData['id'];
echo "<br>";
echo "First name: ".$getData['first_name'];
echo "<br>";
echo "Last name: ".$getData['last_name'];
echo "<br>";
?>


Fetch Single record with bind_result:
<?php
$userName = "Conner";
$qry = 'select id, first_name,last_name from customers where first_name = ?';
$userStatement = mysqli_prepare($conn, $qry);
mysqli_stmt_bind_param($userStatement, 's',$userName);
mysqli_stmt_execute($userStatement);
mysqli_stmt_bind_result($userStatement, $id, $first_name, $last_name);
mysqli_stmt_fetch($userStatement);

echo "id: ".$id;
echo "<br>";
echo "First name: ".$first_name;
echo "<br>";
echo "Last name: ".$last_name;
echo "<br>";
?>

Fetch Single record with multiple bind_param column:
<?php
$id = 93;
$firstName = "Conner";
$lastName = "Krajcik";
$qry = 'select * from customers where id = ? and first_name = ? and last_name = ? ';
$userStatement = mysqli_prepare($conn, $qry);
mysqli_stmt_bind_param($userStatement, 'iss',$id,$firstName,$lastName);
mysqli_stmt_execute($userStatement);
$result = mysqli_stmt_get_result($userStatement);
$getData = mysqli_fetch_assoc($result);
print_r($getData);
?>


//Object oriented style without PHP variables
// $mysqli = new mysqli(host, username, password, dbname, port, socket);
$mysqli = new mysqli($host, $username, $password, $dbname);
$result = $mysqli->query($query);

When a query is entirely hardcoded, i.e. no PHP variables are used in it, one can use the query() function.
It already returns the mysqli_result object, so the code can be much simpler, like

$menu = $db->query("SELECT * FROM menu")->fetch_all();
$count = $db->query("SELECT count(*) FROM users")->fetch_row()[0];

without variables
$mysqli = new mysqli($host, $username, $password, $dbname);
$query = "select * from posts";
$result = $mysqli->query($query);
print_r($result->fetch_all(MYSQLI_ASSOC));

$query = "select * from posts where is_published = 1";
$result = $mysqli->query($query);
print_r($result->fetch_assoc());
print_r($result->fetch_object());

Number of rows affected by data modification queries
$db->query("DELETE FROM users");
echo $db->affected_rows();
To get result rows count SELECT count(*) must be used instead of num_rows.


##### Executing queries with PHP variables. MYSQLI OBJECT PREPARED STATEMENTS
1. Prepare -> Execute -> Get Result -> Fetch (OR)
2. Prepare -> Bind -> Execute -> Get Result -> Fetch

we need to get the query result so it can be used to fetch the returned data
$con = new mysqli($host, $username, $password, $dbname);
$stmt = $con->prepare($query)
$stmt->bind_param()
$stmt->execute()
$result = $stmt->get_result();
echo $result->num_rows; // return result rows


To fetch rows or data
-- fetch_row() returns enumerated array, to fetch just a single row
-- fetch_assoc() returns associative array, to fetch just a single row
-- fetch_object() returns an object, to fetch just a single row
-- fetch_all return all result
   $result->fetch_all(MYSQLI_ASSOC) : returns associative array data
   $result->fetch_all(MYSQLI_BOTH) :  returns associative and enumerated array

$stmt = $mysqli->prepare($query);
$stmt->bind_param('is', $ReleaseID, $initialType);
$stmt->execute();
$res = $stmt->get_result();
$row = $res->fetch_all(MYSQLI_BOTH);
return $row;


Get array of objects
$result_object_array = [];
while($row = $result->fetch_object()){
	$result_object_array[] = $row;
}
print_r($result_object_array);


Getting multiple rows in a loop
$users = [];
$sql = "SELECT * FROM users ORDER BY id DESC LIMIT 0, 10";
$result = $db->query($sql);
while ($row = $result->fetch_assoc()) {
    $users[] = $row;
}

--------------------------------------------------------------------------------------------------------------------------------

/***   MySql Queries Notes   ***/
https://dev.mysql.com/doc/refman/8.0/en/tutorial.html
https://www.educba.com/data-science/data-science-tutorials/mysql-tutorial/
https://www.mysqltutorial.org/mysql-basics/

--->>> MySQL is a free, open-source Relational Database Management System (RDBMS) that uses Structured Query Language (SQL) <<<---
--->>> SQL is a standard language for accessing and manipulating databases <<<---

What Can SQL do?
SQL can execute queries against a database
SQL can retrieve data from a database
SQL can insert records in a database
SQL can update records in a database
SQL can delete records from a database
SQL can create new databases
SQL can create new tables in a database
SQL can create stored procedures in a database
SQL can create views in a database
SQL can set permissions on tables, procedures, and views


-- What is the best column type for a United States ZIP code?
	1. valid US zip codes (12345-6789  or 12345).
	2. use MEDIUMINT (5) UNSIGNED ZEROFILL  for 5 digit zip codes. This preserves any leading 0s and it only uses 3 bytes.
	   The ZEROFILL option is necessary for zip codes with leading zeros.
	3. VARCHAR data type because in some countries zip codes are used as alphanumeric and in other places as an integer.
	   varchar(10).
https://stackoverflow.com/questions/15843688/what-is-the-best-column-type-for-a-united-states-zip-code#:~:text=Zip%20codes%20are%20always%205,CHAR%20datatype%2C%20rather%20than%20VARCHAR.

-- What data type should I use to store U.S States inside MySQL databse?
	1. valid US states consists of two characters (NM, AL, AK etc.,)
	2. use CHAR(2)

-- To get data from multiple tables we joins or unions

-- UNION Clause
    query_block UNION [ALL | DISTINCT] query_block
    [UNION [ALL | DISTINCT] query_block]
    [...]
	https://www.guru99.com/unions.html

--------------------------------------------------------------------------------------------------------------------------------------

##### Mysql Functions
1. String Functions
-- ASCII() - The ASCII() function returns the ASCII value for the specific character.
-- BIN() - Returns a binary for a integer
-- BIT_LENGTH(str) - Returns the length of the string str in bits. Returns NULL if str is NULL.
	1 byte = 8 bits
	1 char = 1 byte (8 bits)
-- LENGTH() - Returns the length of the string measured in bytes.
-- CHAR_LENGTH() - Returns the length of the string measured in characters.
-- CONCAT() - Concatenate two or more strings into a single string
-- INSTR() - Return the position of the first occurrence of a substring in a string
-- LENGTH() - Get the length of a string in bytes and in characters
-- LOWER() or LCASE() - Convert a string to lowercase
-- UPPER() or UCASE() - Convert a string to uppercase
-- LTRIM() - Remove all leading spaces from a string
-- RTRIM() - Remove all trailing spaces from a string
-- REPLACE() - Search and replace a substring in a string
-- TRIM() - Remove spaces from leading and trailing spaces


2. Date Time Functions
-- NOW()
-- CURRENT_DATE() - Returns the current date
-- CURRENT_TIME() - Returns the current time
-- CURRENT_TIMESTAMP - Returns the current date and time
-- DATEDIFF() - Returns the number of days between two date values
-- TIMEDIFF() - Returns the difference between two time/datetime expressions
-- UTC_DATE() - Return the current UTC date
-- UTC_TIME() - Return the current UTC time
-- UTC_TIMESTAMP() - Returns the current UTC date and time
-- ADDDATE() or DATE_ADD() - Add time values (intervals) to a date value
-- SUBDATE() or DATE_SUB() - Subtract a time value (interval) from a date
-- DAY() or DAYOFMONTH()
-- MONTH() and MONTHNAME()
-- YEAR()
-- HOUR()
-- MINUTE()


3. Aggregate Functions
-- AVG() - Return the average of non-NULL values.
-- COUNT() - Return the number of rows in a group, including rows with NULL values.
-- MIN() - Return the lowest value (minimum) in a set of non-NULL values.
-- MAX() - Return the highest value (maximum) in a set of non-NULL values.
-- SUM() - Return the summation of all non-NULL values a set.

4. Math Functions
-- ABS() - Returns the absolute value of a number
-- CEIL() - Returns the smallest integer value greater than or equal to the input number (n).
-- FLOOR() - Returns the largest integer value not greater than the argument
-- MOD() - Returns the remainder of a number divided by another
-- ROUND() - Rounds a number to a specified number of decimal places.
-- TRUNCATE() - Truncates a number to a specified number of decimal places

5. Window Functions
--


6. JSON functions --  https://www.digitalocean.com/community/tutorials/working-with-json-in-mysql
-- Create a JSON type column
	car_properties JSON not null
#### Insert JSON data into json column or field
insert into cars(car_name, car_properties) values ('audi', '{"color":"blue","seater":"5","price":"600000"}');
insert into cars(car_name, car_properties) values ('audi', JSON_OBJECT("color","red","seater","7","price","900000"));
insert into cars(car_name, car_properties) values ('audi', JSON_OBJECT("color","violate","color","green","price","900000"));
insert into cars(car_name, car_properties) values ('audi', JSON_ARRAY("color","white","seater","4","price","400000"));
insert into cars(car_name, car_properties) values ('lambo', JSON_OBJECT("color",JSON_ARRAY("green","orange","violate"),"seater","7","price","900000"));
insert into cars(car_name, car_properties) values ('ferrari', JSON_MERGE_PRESERVE('{"color":"purple"}', '{"seater":"6"}'));
insert into cars(car_name, car_properties) values ('ferrari', JSON_MERGE_PRESERVE(JSON_OBJECT("color","yellow"), JSON_OBJECT("seater","9")));

-- In MySQL, when you pass multiple same keys into JSON data, the last occurrence of the key will overwrite the previous ones.
-- To get json data type of a column
	SELECT JSON_TYPE(car_properties) FROM cars;
	SELECT JSON_TYPE(car_properties) FROM cars where car_id = 2;
-- To get json object keys and to get length of json object
	select JSON_KEYS('{"name":"raj","age":33,"salary":30000}');
	select JSON_KEYS('["name","raj","age",33,"salary",30000]');
	select JSON_TYPE('{"name":"raj","age":33,"salary":30000}');
	select JSON_TYPE('["name","raj","age",33,"salary",30000]');
	select JSON_LENGTH('["name","raj","age",33,"salary",30000]');
	select JSON_LENGTH('{"name":"raj","age":33,"salary":3000.33, "sub":false, "abc":null}');

#### Reading the Data from the JSON Field
-- select rows using a JSON field, Path expressions use a dollar sign symbol ($) and the target object keys.
-- When used in combination with the JSON_EXTRACT function, you can retrieve the values for the specified column.
	select JSON_EXTRACT(car_properties, '$.color') from cars where car_id = 5;
	select JSON_EXTRACT(`car_properties`, '$.color[2]') from cars where car_id = 5;
-- Alternatively, the JSON_EXTRACT function has the alias -> that you can use to make your queries more readable
	select car_properties -> '$.color' as colorrrr from cars where car_id = 5;
	select car_properties -> '$.color.color2' from cars where car_id = 9;
-- Need to implement practically
	SELECT JSON_ARRAYAGG(
    	JSON_OBJECT('brand', c.brand, 'model', c.model,
        'owner', JSON_OBJECT('id', o.id, 'firstname', o.firstname, 'lastname', o.lastname)
	    )
	)
	FROM cars AS c
	JOIN owners AS o ON o.id = c.owner_id

#### Updating Data in the JSON Field
-- You can update data in JSON fields with the JSON_INSERT, JSON_REPLACE, and JSON_SET functions. These functions also require
   a path expression to specify which parts of the JSON object to modify. The output of these functions is a valid JSON object
   with the changes applied.
-- All of these functions seem identical but there is a difference in the way they behave.
	1. The JSON_INSERT function will only add the property to the object if it does not exists already. New key:value pair
	2. The JSON_REPLACE function substitutes the property only if it is found.
	3. The JSON_SET function will add the property if it is not found else replace it.
   update cars set car_properties = JSON_REPLACE(car_properties, '$.names33333', null) where car_id = 5;
   update cars set car_properties = JSON_SET(car_properties, '$.names55555', "namessssss") where car_id = 5;

#### Deleting Data from the JSON Field
-- You can delete data in JSON fields with the JSON_REMOVE function and DELETE.
-- JSON_REMOVE allows you to delete a certain key/value from your JSON columns.
	update cars set car_properties = JSON_REMOVE(car_properties, '$.names', '$.seater', '$.names22') where car_id = 5;
	update cars set car_properties = JSON_REMOVE(car_properties, '$.color[2]') where car_id = 5;


-- CONCAT(str1,str2,...) : Returns the string that results from concatenating the arguments. May have one or more arguments.
   CONCAT() returns NULL if any argument is NULL.
   SELECT CONCAT('My', 'S', 'QL');  -> 'MySQL'
   SELECT CONCAT('My', NULL, 'QL'); -> NULL
   SELECT CONCAT('My', '---', 'QL'); ->
   select 'a' 'b' 'c' as name; -> 'abc';

-- CONCAT_WS(separator,str1,str2,...) : CONCAT_WS() stands for Concatenate With Separator and is a special form of CONCAT().
   The first argument is the separator for the rest of the arguments. The separator is added between the strings to be concatenated.
   If the separator is NULL, the result is NULL.
   select concat_ws(', ', 518124,'Kurnool','AP') as AddressLine;
   CONCAT_WS() does not skip empty strings. However, it does skip any NULL values after the separator argument.


-- unsigned-integer : A specific data type that uses all its bits to represent an integer value, consequently only 0 or a positive number.


Select rows with even or odd values in SQL
https://tableplus.com/blog/2019/09/select-rows-odd-even-value.html
-- To find and return the records with the odd or even values, the most simple way is to check the remainder when we divide the column value by 2.
   When the remainder is 0, that’s an even number, otherwise, that’s an odd number.
-- In PostgreSQL, My SQL, and Oracle, we use MOD function to check the remainder.
-- To find rows where a specified column has even values:
SELECT * FROM table_name WHERE mod(column_name,2) = 0;
-- To find rows where a specified column has odd values:
SELECT * FROM table_name WHERE mod(column_name,2) <> 0;


Mysql replace() function ::
-- REPLACE [INTO] table_name(column_list) VALUES(value_list);
-- REPLACE works exactly like INSERT, except that if an old row in the table has the same value as a new row for a PRIMARY KEY or a UNIQUE index,
the old row is deleted before the new row is inserted
-- UPDATE c2m_core_config_data SET columnName = REPLACE(columnName, 'old value', 'new value') WHERE INSTR(columnName, 'old value') > 0;
-- UPDATE c2m_core_config_data SET value = REPLACE(value, 'c2msrvr.i95-dev.com/sudh236', 'c2msrvr.i95-dev.com/naga236') WHERE INSTR(value, 'c2msrvr.i95-dev.com/naga236') > 0;

$mysqli = new mysqli($host, $username, $password, $dbname);

$query = "select * from employee";
$query = "update employee set salary = replace(salary,'8000','9000')";
$query = "update employee set salary = replace(salary,'3000','8000') where salary=3000";
$query = "update employee set dept = replace(dept,'mec','mechanical') where dept like 'mec'";
$result = $mysqli->query($query);

SELECT CURRENT_TIMESTAMP() (or) select NOW();  both same --> 2023-03-24 10:35:43 ;
select UTC_TIMESTAMP();
SELECT TIMEDIFF(NOW(), UTC_TIMESTAMP) as GMT_TIME_DIFF;  --> 05:30:00
select VERSION(); --> 8.0.32-0ubuntu0.22.04.2
SELECT @@system_time_zone;  --> IST


timestamp vs datetime
timestamp -- Timestamps in MySQL are generally used to track changes to records, and are often updated every time the record is changed
datetime -- If you want to store a specific (custom) value you should use a datetime field.
DATETIME does not support timezone information, while TIMESTAMP can store timezone information. This means that if you need to store date and time values with timezone information, TIMESTAMP would be the better choice.
In terms of performance, TIMESTAMP is generally faster than DATETIME.  timestamp takes less bytes;

---------------------------------------------------------------------------------------------------------------------------------------
##### Mysql command types
https://www.geeksforgeeks.org/sql-ddl-dql-dml-dcl-tcl-commands/
DDL -> Data Definition Language (CREATE, DROP, ALTER, TRUNCATE, RENAME)
DML -> Data Manipulation Language (INSERT, UPDATE, DELETE)
DQL -> Data Query Language (SELECT)
DCL -> Data Control Language (GRANT, REVOKE)
TCL -> Transaction Control Language (COMMIT, ROLLBACK, SAVE POINT)


dec(p,d) -> https://www.mysqltutorial.org/mysql-decimal/
ALTER TABLE materials MODIFY cost DECIMAL(19,4) zerofill;

#### sql complete select query order follows ::
SELECT DISTINCT column, AGG_FUNC(column_or_expression), …
FROM mytable
    JOIN another_table
    ON mytable.column = another_table.column
    WHERE constraint_expression
    GROUP BY column
    HAVING constraint_expression
    ORDER BY column ASC/DESC
    LIMIT count OFFSET COUNT;

SELECT column_name(s) or expression(s)
FROM table_name
JOIN(s) on condition
WHERE condition
GROUP BY column_name(s)
HAVING condition
ORDER BY column_name(s)
LIMIT offset;


sample create table
CREATE TABLE IF NOT EXISTS cart
(
    item_id INT(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    quantity INT NOT NULL,
    price DEC(4,2) NOT NULL,  42.34  45.64
    sales_tax DEC(5,2) NOT NULL DEFAULT 0.1,   345.20
    department_id int(11) not null,
    CHECK(quantity > 0),
    CHECK(sales_tax >= 0),
    created_at datetime default current_timestamp,
    updated_at datetime default current_timestamp on update current_timestamp,
    FOREIGN KEY (department_id) REFERENCES departments (department_id)
);

amount DECIMAL(6,2); -> 9999.99 to -9999.99

CREATE TABLE IF NOT EXISTS checklists (
    todo_id INT AUTO_INCREMENT,
    task_id INT,
    todo VARCHAR(255) NOT NULL,
    is_completed boolean NOT NULL DEFAULT FALSE,
    PRIMARY KEY (todo_id , task_id),
    FOREIGN KEY (task_id) REFERENCES tasks (task_id) ON UPDATE RESTRICT ON DELETE CASCADE
);

create table project (
id int auto_increment primary key,
title varchar(20) not null unique,
description text(255),
created_at timestamp not null default current_timestamp,
updated_at timestamp not null default current_timestamp on update current_timestamp
);

create table issues(
id int auto_increment primary key,
title varchar(20) not null,
project_id int not null,
description text(255),
created_at timestamp not null default current_timestamp,
updated_at timestamp not null default current_timestamp on update current_timestamp,
foreign key(project_id) references project(id)
);

insert into project (title,description) values
('docsmit','docsmit description'),
('tracksmit','tracksmit description'),
('devdoc','devdoc description'),
('localdoc','localdoc description');

insert into issues (title,project_id,description ) values
('design issue',1,'design changes required'),
('mail setup',2,'mail setup issue'),
('validation',4,'validation issue');

select i.title,i.description,p.title from issues i join project p on p.id = i.project_id;

select i.title as issue_title,i.description as issue_des,p.title as project_title from issues i
join project p on p.id = i.project_id where p.id = 3;


##### Mysql built-in VARIABLES
1. sql_mode
2. foreign_key_checks  -- You can enable and disable foreign key checks (0:disable  1:enable)
SET foreign_key_checks = 0;
SET foreign_key_checks = 1;


##### Add and Change schema column.

-- ADD COLUMN
ALTER [ONLINE | OFFLINE] [IGNORE] TABLE table_name alter_specifications... ADD [COLUMN] (col_name column_definition,...)
column_definition:
   data_type [NOT NULL | NULL] [DEFAULT default_value]
   [AUTO_INCREMENT] [UNIQUE [KEY] | [PRIMARY] KEY]
   [COMMENT 'string']
   [COLUMN_FORMAT {FIXED|DYNAMIC|DEFAULT}]
   [STORAGE {DISK|MEMORY|DEFAULT}]
   [reference_definition]

-- ADD MULTIPLE COLUMNS
ALTER TABLE table_name
    ADD new_column_name column_definition
    [FIRST | AFTER column_name],
    ADD new_column_name column_definition
    [FIRST | AFTER column_name],
    ...;


Ex :
ALTER TABLE testing_table ADD created_at datetime;
alter table testing_table add column if not exists class_name text(255) not null;
ALTER TABLE testing_table ADD COLUMN testing_id int(11) NOT NULL AUTO_INCREMENT PRIMARY KEY COMMENT 'studentid' FIRST;
ALTER TABLE testing_table ADD COLUMN published CHAR(1) NULL DEFAULT('Y') FIRST;
ALTER TABLE testing_table ADD student_name text(255) NOT NULL DEFAULT 'dummy-name' COMMENT 'studentcomment';
ALTER TABLE testing_table ADD COLUMN age tinyint(3) NOT NULL DEFAULT 1 COMMENT 'studentage' AFTER `id`;
ALTER TABLE testing.testing_table add column `STATUS` ENUM('A', 'D') default 'A' AFTER `H_TYPE`;

ALTER TABLE testing.testing_table ADD COLUMN cart_item_id INT(11) NOT NULL;

alter table orders add foreign key (customer_id) references customers(id);
alter table orders drop foreign key orders_ibfk_1;
ALTER TABLE testing.testing_table ADD CONSTRAINT fk_cart FOREIGN KEY (cart_item_id) REFERENCES cart_items(item_id);


-- MODIFY COLUMN (Can change a column definition but not its name)
https://stackoverflow.com/questions/14767174/modify-column-vs-change-column

ALTER TABLE table_name
MODIFY column_name column_definition
[ FIRST | AFTER column_name];


ALTER TABLE table_name
    MODIFY column_name column_definition
    [ FIRST | AFTER column_name],
    MODIFY column_name column_definition
    [ FIRST | AFTER column_name],
    ...;

alter table project modify column updated_at datetime not null default current_timestamp on update current_timestamp;


-- CHANGE COLUMN (Can change a column name or definition, or both)

ALTER TABLE table_name
    CHANGE COLUMN original_name new_name column_definition
    [FIRST | AFTER column_name];


-- DROP COLUMN
ALTER TABLE testing_table DROP id;
ALTER TABLE testing_table DROP COLUMN age, DROP COLUMN  STATUS;
alter table orders drop foreign key orders_ibfk_1;


-- RENAME COLUMN (from MySQL 8.0)
ALTER TABLE t1 RENAME COLUMN b TO a
alter table customers rename column customerid to customer_id


*** Sql Queries Examples :
RENAME TABLE cartt TO cartt_updated;
ALTER TABLE table_name RENAME TO new_table_name;
check table testing_table;

CREATE TABLE new_table_name LIKE pricerules; (Use LIKE to create an empty table based on the definition of another table).

SELECT VERSION();
SELECT DATABASE();  To show current or selected database
SHOW INDEXES FROM parties;
SHOW KEYS FROM recentcontacts WHERE Key_name = 'PRIMARY';
SHOW VARIABLES LIKE 'sql_mode';


-- MySQL CASE expression is a control flow structure that allows you to add if-else logic to a query.
-- We can use CASE with SELECT, WHERE and ORDER BY clauses.
-- The CASE expression has two forms: simple CASE and searched CASE

-- Simple CASE expression:
	CASE value
	   WHEN value1 THEN result1
	   WHEN value2 THEN result2
	   …
	   [ELSE else_result]
	END

-- Searched CASE expression
	CASE
	   WHEN expression1 THEN result1
	   WHEN expression2 THEN result2
	   …
	   [ELSE else_result]
	END


select name, case gender
	when 'M' then 'Male'
    when 'F' then 'Female'
    else 'Other'
    end as gender
from users;

ORDER BY
    CASE
        WHEN m.SRSent >= m.NSRSent
            THEN  m.SRSent
            ELSE  m.NSRSent
    END
    DESC;

select name, case
    when gender = 'M' then 'Male'
    when gender = 'F' then 'Female'
    else 'Other'
    end as gender
from users;

SELECT OrderID, Quantity,
CASE WHEN Quantity > 30 THEN 'The quantity is greater than 30'
WHEN Quantity = 30 THEN 'The quantity is 30'
ELSE 'The quantity is under 30'
END AS QuantityText
FROM OrderDetails;

---------------------------------------------------------------------------------------------------------------------------------
				MySql Variables

1. User-defined variables (prefixed with @)
2. Local Variables (no prefix) (using DECLARE statement)
3. Server System Variables (prefixed with @@)


 https://stackoverflow.com/questions/11754781/how-to-declare-a-variable-in-mysql

------------------------------------------------------------------------------------------------------------------------------

##### mysql host or server connect

mysql -hlocalhost -uroot -p
mysql -h127.0.0.1 -uroot -p
mysql -u root -p


##### Mysql database import and export
https://www.thegeekstuff.com/2008/09/backup-and-restore-mysql-database-using-mysqldump/#more-184

Export (Backup MySQL database) :  mysqldump -u root -p[root_password] [database_name] > dumpfilename.sql
Example : mysqldump -u root -p login_procedural > login_procedural.sql
	  mysqldump -u root -p college > /home/nagamaiah/db-backups/clz234.sql
	  mysqldump -hlocalhost  -uroot -pdummy-password clz > /home/nagamaiah/db-backups/clz888.sql

Import (Restore MySQL database) :  mysql -u root -p[root_password] [database_name] < dumpfilename.sql
Example : mysql -u root -p login_procedural < /var/www/html/php-procedural-login/login_procedural.sql
	  mysql -u root -pdummy-password clz < /home/nagamaiah/db-backups/clz234.sql
	  mysql -hlocalhost  -uroot -pdummy-password clz < /home/nagamaiah/db-backups/clz888.sql
	  mysql -h127.0.0.1  -uroot -pdummy-password college < /home/nagamaiah/db-backups/clz234.sql

Using mysqladmin command
mysqladmin -u [UserName] -p[Pasword] create [New_DB_Name]
mysqladmin -u [Username] -p[Password] drop [DB_Name]
mysqladmin -u root -p create  college
mysqladmin -u root -pdummy-password drop college;

-----------------------------------------------------------------------------------


##### Mysql users and authentication
-- As of MySQL 8.0.34, the mysql_native_password authentication plugin is deprecated and subject to removal in a future version of MySQL.
-- In MySQL 8.0, `caching_sha2_password` is the default authentication plugin rather than mysql_native_password.
-- The server-side caching_sha2_password plugin is built into the server and it does not need to be loaded explicitly.

-- The default authentication plugin is defined by the default_authentication_plugin system variable.
   We can use the SHOW VARIABLES statement to determine which authentication plugin is default.
       SHOW VARIABLES LIKE 'default_authentication_plugin';

-- The default authentication plugin can be changed in MySQL configuration file. After that, MySQL server must be restarted.
    default_authentication_plugin=mysql_native_password

-- The authentication plugin which will be used to authenticate the user is stored in the mysql.user system table.
     SELECT user, host, plugin, authentication_string FROM mysql.user;

-- create and update users & password
	CREATE USER 'myuser'@'localhost' IDENTIFIED BY 'dummy-password';
	CREATE USER 'myuser'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'dummy-password';
	ALTER USER 'myuser'@'localhost' IDENTIFIED WITH mysql_native_password BY 'dummy-password';
	create user 'MySql'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'dummy-password';


SELECT user,authentication_string,plugin,host FROM mysql.user;

ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'your_secure_password';

CREATE USER 'magento2'@'localhost' IDENTIFIED BY 'your_secure_password';
GRANT ALL PRIVILEGES ON *.* TO 'magento2'@'localhost' WITH GRANT OPTION;

CREATE USER jazz_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE jazz_music TO jazz_user;


-- To reload the grant tables in MySQL
	FLUSH PRIVILEGES;

https://lindevs.com/change-default-authentication-plugin-in-mysql

----------------------------------------------------------------------------------------


##### Mysql joins and types
-- https://www.devart.com/white-papers-landing/types-of-joins-in-mysql.html
-- A JOIN clause is used to combine rows from two or more tables, based on a related column between them.
-- Types of joins
	1. Inner Join (or) Join
	2. Outer Joins
	   a. left outer join (or) left join
	   b. right outer join (or) right join
	3. Full outer join (Inner Joins + remaining from left + remaining right)
	4. Cross Join
	5. Self Join
	6. Natural Join


-- In MySQL, there is no direct support for a full outer join. We achieve using left join, right join with UNION clause.

movies (id, name, release_date, budget, language, rating, genre)
directors (id, name, remuniration )
actors (id, name, gender, age, remuniration, pan_india_star)

--------------------------------------------------------------------------------------------------------------------

##### Mysql storage engines and types
-- Database engines are MySQL components that can handle SQL operations like create, read, update data from a database. There are two types of engines in
   MySQL:  transactional and non-transactional. `InnoDB` is the default engine for MySQL 5.5 and above versions

-- MyISAM :
	 It is the default engine for MySQL DBMS versions prior to 5.5. MyISAM is a high-speed storage and retrieval storage engine.
	 It doesn’t support transactions.
-- InnoDB :
	InnoDB is a storage engine for DBMS MySQL and MariaDB.It is the default storage engine for MySQL versions 5.5 and higher.
	It replaced MyISAM as the default engine.
-- MEMEORY :
	It is considered to be the fastest engine used to usually create temporary tables in memory (also known as HEAP).
	Thus data is lost when the database is restarted.
-- CSV :
	It is used to store CSV format in a text file. It is always compiled into the MySQL server.
	It is lightweight and can be easily imported into spreadsheet programs.


https://www.geeksforgeeks.org/what-are-the-different-mysql-database-engines/


##### MariaDB vs Mysql
https://www.guru99.com/mariadb-vs-mysql.html


-- Types of mysql upgrade
1. Inplace-Upgrade
Over writing with latest sql version.
2. Side By Side
BACKUP(export) db from old sql server and RESTORE(import) in new sql server. And connect to new server


Crack Concepts ::

https://www.youtube.com/watch?v=RZc4QSRRk98

https://www.youtube.com/watch?v=s1QkS4PfiFg


create table table_two (
    id int not null auto_increment primary key,
    name varchar(22) not null,
    phone_number varchar(10) not null,
    created_at timestamp default current_timestamp
);

select distinct name from (select * from table_one union all select * from table_two) as sub;


create table employee (
    emp_id int not null auto_increment primary key,
    emp_name varchar(22) not null,
    salary int(6) not null,
    created_at timestamp not null default current_timestamp,
    updated_at timestamp not null default current_timestamp on update current_timestamp
);

insert into employee (emp_name, salary) value ('raju', 3000), ('sanju', 6000), ('maju', 4000), ('kaju', 1000), ('haiud', 2000);

select * from employee;

select salary from (select salary from employee order by salary asc limit 4) as custom order by salary desc limit 1;

-----------------------------------------------------------------------------------------------
##### Mysql Indexes [ PRIMARY KEY, UNIQUE, INDEX, FULLTEXT ]

-- Indexes are used to find rows with specific column values quickly.
-- Without an index, MySQL must begin with the first row and then read through the entire table to find the relevant rows.
   The larger the table, the more this costs.
-- In SQL, an index key refers to one or more columns in a table that are used to create an index.
-- An index is a data structure that provides a quick lookup of rows in a table based on the values in the indexed columns.
-- It helps improve the performance of SELECT queries, as it allows the database to locate and retrieve specific rows more efficiently.

-- Indexes allow a new access method to the same data. Indices are stored on disk, not memory.
-- MySQL indexes (PRIMARY KEY, UNIQUE, INDEX, and FULLTEXT) are stored in B-trees.

-- Input/Output(I/O) cost is reduced by indexing.

-- An index is usually maintained as a B+ Tree on disk & in-memory, and any index is stored in blocks on disk.
   These blocks are called index blocks. The entries in the index block are always sorted on the index/search key.
   The leaf index block of the index contains a row locator

-- Cardinality : Cardinality refers to the uniqueness of data values in a column or set of columns within a table.
   It represents the number of distinct values in a column compared to the total number of rows in the table.
   3 Types : High Cardinality, Medium Cardinality, Low Cardinality

-- Full-text indexes are created on text-based columns (CHAR, VARCHAR, or TEXT columns) to speed up queries and DML operations on data
   contained within those columns.
-- A full-text index is defined as part of a CREATE TABLE statement or added to an existing table using ALTER TABLE or CREATE INDEX.

-- Spatial Index


-- Index Commands
	show index from project.users;
	create index email_index on project.users(email);
	drop index email_index on project.users;


https://www.freecodecamp.org/news/database-indexing-at-a-glance-bb50809d48bd

duplicate names
Jason Beatty
Hilda Mills
Mabelle Bayer

----------------------------------------------------------------------------------------------------------------------------
				MySql Views
-- A database view is a virtual table or logical table which is defined as a SQL SELECT query with joins.
-- When the data of the table changes, the view reflects that changes as well.

### Advantages of database view :
  1. A database view allows you to simplify complex queries.
  2. A database view helps limit data access to specific users.
  3. A database view provides extra security layer.
  4. A database view enables computed columns.
  5. Database view enables backward compatibility
