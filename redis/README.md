# Redis

Redis data structures, caching, commands, and operations.

## Quick reference
- Set TTLs and define invalidation behavior for cached data.
- Use `SCAN` instead of `KEYS *` on busy production servers.
- Do not put passwords in command arguments.

## Notes

```text
SET session:123 value EX 3600
GET session:123
HSET user:42 name "Ada"
HGETALL user:42
LPUSH jobs job-1
LRANGE jobs 0 -1
TTL session:123
SCAN 0 MATCH session:* COUNT 100
```

Redis supports strings, hashes, lists, sets, sorted sets, and streams. `FLUSHDB` removes data in the selected database; `FLUSHALL` removes data from every database. Use neither casually. Store authentication secrets securely and avoid command-line password arguments.

## Documentation
- [https://redis.io/docs/latest/develop/](https://redis.io/docs/latest/develop/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Consolidated from the original note. Existing details and examples are retained; some older commands may be version-specific. Credential values have been replaced with dummy placeholders.

Redis (Remote Dictionary Server)


### Caching Services (also known as in-memory databases) like Redis and Memcached are being heavily used in today’s web applications.
  These in-memory databases are faster than traditional databases like MySQL, Oracle, MongoDB, CouchDB, etc. for one important reason
  that this data is stored in RAM rather than on Harddisks. Both Redis and Memcached are accessible via their REST APIs.

-- An in-memory database (IMDB; also main memory database system or MMDB) is stored in a computer's main memory (RAM), and is managed
   by an in-memory database management system. Traditional databases are stored on disk drives.

-- Both Memcached and Redis belong to the NoSQL family of databases, and both are based on a key-value data model. Structure of information
   stored in these databases can be matched to the JSON documents.

-- Referring to the features, Redis is more feature rich database than Memcached.

#### Redis (Remote Dictionary Server) is a fast open-source, in-memory database that you can use as a key-value store for a highly scalable
   and performance-oriented system.

-- It is often referred to as a DATA STRUCTURE SERVER since keys can contain `STRINGS`, `HASHES`, `LISTS`, `SETS`, and `SORTED SETS`.

-- Redis Use Cases
   1. Caching
   2. High-Speed Transactions
   3. Real-Time Analytics
   4. Live Notifications
   5. Machine Learning
   6. Searching
   7. Queue/Job Processing
   8. Session Storage
   9. Rate Limiter
   10. Counter

-- Since Redis is an in-memory key-value store, its performance makes it suitable for caching data in your application.

-- Caching is storing data temporarily in a high-speed storage layer (for example, in a computer RAM) to serve data faster when clients make
   the same future requests. This enhances the re-use of previously computed data instead of fetching it each time from the disk.


### Install redis
sudo apt install redis-server
redis-server -v

sudo vim /etc/redis/redis.conf
supervised systemd
bing 127.0.0.1 ::1
requirepass dummy-password

sudo systemctl status redis-server
sudo systemctl restart redis-server
ss -an | grep 6379
default redis port 6379

### To go to redis cli use `redis-cli` command on localhost
127.0.0.1:6379>
auth dummy-password
ping
exit
config get requirepass
config get supervised

### Run Commands on the Remote Server
redis-cli -h host -p port -a password
redis-cli -h 127.0.0.1 -p 6379 -a "dummy-password" (or)

redis-cli -h 127.0.0.1 -p 6379
>auth dummy-password
>ping


### Uninstall redis-server
sudo systemctl stop redis – Stops the Redis service.
sudo apt-get purge –auto-remove redis-server – Uninstalls the Redis server.
sudo rm -r /etc/redis/ – Removes Redis configuration files.
sudo rm -r /var/lib/redis/ – Removes Redis data files.
sudo deluser redis – Deletes the Redis user.
sudo delgroup redis – Deletes the Redis group.
sudo apt-get update – Updates the package database.

### install redis usig docker and cli in ubuntu
1. Need to redis image from docker hub repository
   docker pull redis:latest
2. Run or Create a redis container using run command with redis pulled image
   docker run --name nags-redis -p 6379:6379 -d redis
3. Access or Execute redis container
   docker exec -it nags-redis redis-cli


### selecting a redis database
-- A Redis server has 16 databases by default. The databases are zero-indexed, with the first database being 0.
-- You can check the actual number by running
	redis-cli config get databases
	redis-cli -h 127.0.0.1 -p 6379 -a "dummy-password" config get databases
	result : 1) "databases" 2) "16"
-- full command
	$ redis-cli -u redis://<username>:<password>@<host>:<port>/<database-number>
	$ redis-cli -u redis://<password>@<host>:<port>/<database-number>

-- for info
	redis-cli -h 127.0.0.1 -p 6379 -a "dummy-password" info


-- ttl -> Time To Live
   ttl <key>

-- Use `redis-cli monitor` command to inspect redis-server read-write-delete operations

#### (PHP - REDIS) Connecting to redis server using php redis extension (or) php composer package
-- php redis extension
	In php.ini enable extension = redis.so
-- Or we can also use php redis module/extension using docker
       RUN pecl install redis \
          && docker-php-ext-enable redis;
       $redis = new Redis();
       $redis->connect('127.0.0.1', 6379);

-- we use `predis/predis` php package to use redis in php
-- redis connection url  -> 'tcp://127.0.0.1:6379?database=0',
-- // Parameters passed using a named array:
	$redis = new Predis\Client([
	    'scheme' => 'tcp',
	    'host'   => 'localhost',
	    'port'   => 6379,
	    'password' => 'dummy-password'
	]);

	// Same set of parameters, passed using an URI string:
	$client = new Predis\Client('tcp://10.0.0.1:6379');
-- TCP and IP are two separate computer network protocols. IP is the part that obtains the address to which data is sent.
   TCP is responsible for data delivery once that IP address has been found.
   TCP - Transmission Control Protocol
   IP  - Internet Protocol

#### redis flushall vs flushdb
-- FLUSHDB : Deletes all keys from the connection's current database.
-- FLUSHALL : Deletes all keys from all databases on current host.


#### Get redis stored values
datatype <key>
for "string": get <key>
for "hash": hgetall <key>
for "list": lrange <key> 0 -1
for "set": smembers <key>
for "zset": zrange <key> 0 -1 withscores


##### DATA STRUCTURE SERVER keys can contain
	`STRINGS`,
	`HASHES`,
	`LISTS`,
	`SETS`,
	`SORTED SETS`,
	`Streams`,
	`Geospatial indexes`,
	`Bitmaps`,
	`Bitfields`,
	`HyperLogLog`

1. STRINGS
-- Strings are the fundamental data type in Redis. They can store text, numerical values, serialized JSON or binary data up to 512MB in size.
-- Redis strings are often used for caching, session storage, counters, and storing serialized data structures.
	set user:5051:time-zone America/New_York
	set name "john"
	set age 25
	get name
	exists user:3092:visit-count
-- Commonly used for caching when combined with EXPIRE  (set users '{"name":"raj","age":35}' EX 3600)
-- We can store and manipulate numerical values (use incr and decr commands to play with numbers)
-- All commands used with redis strings
   set, get, mset, mget, del, incr, incrby, decr, decrby, exists
-- We can set expire time (ttl)
   MSET name king range bongu EX 5
   mget name range
-- To get keys
   keys <pattern>
   keys *
-- To get datatype of redis data
   TYPE <key_name>

2. HASHES
-- Hashes are a type of data structure that stores a mapping of keys to values. Collections of field-value pairs.
-- Hashes can store values that can be incremented or decremented if they can be interpreted as numbers
-- Hashes are mutable, meaning we can add, change, increment, or remove field-value pairs at any time
-- They store field values as strings, which means they are flat, and there are no nested arrays or objects.
-- While Redis hashes are schemeless, we can still think of them as lightweight objects or rows in a relational database table.
-- Redis Hashes all commands
   HSET, HMGET, HGET, HGETALL, HINCRBY, HKEYS, HVALS, HDEL
-- Set and get data
   hset bike:9920 cc 125 model bs6 name "Honda CB Shine"
   hget bike:9920 name
   hmget bike:9920 name cc
   hgetall bike:9920
   type bike:9920  -- hash
   hkeys bike:9920
   hvals bike:9920
   hincrby bike:9920 cc 100
   HINCRBY bike:1 price -100

https://redis.io/glossary/redis-hashes/
https://redis.io/docs/latest/develop/data-types/hashes/


3. SETS
-- A Redis set is an unordered collection of unique strings (members). No duplicate values.
-- Commands
   SADD - adds a new member to a set.
   SMEMBERS - Gets all members present in set.
   SREM - removes the specified member from the set.
   SISMEMBER - tests a string for set membership. Checks if a member is in a Set
   SINTER - returns the set of members that two or more sets have in common (i.e., the intersection). Gives intersection of one or more sets
   SCARD - returns the size (a.k.a. cardinality) of a set. Gives how many members present in a set.
-- Set and get data
   sadd user:3091:tracking-number 33 44 55 66 77
   smembers user:3091:tracking-number
   SCARD user:3091:tracking-number  -- 5


https://redis.io/docs/latest/develop/data-types/sets/
https://www.youtube.com/watch?v=PKdCppSNTGQ&list=PL83Wfqi-zYZEnzA9nguVbC-USbBIlRG0y&index=5


4. SORTED SETS
--

https://redis.io/glossary/redis-sorted-sets/
https://redis.io/docs/latest/develop/data-types/sorted-sets/

5. LISTS
-- Redis Lists are simply lists of strings, sorted by insertion order. You can add elements in Redis lists in the head or the tail of the list.
-- Redis lists are linked lists of string values.
-- Commands
   LPUSH -
   RPUSH -
   LPOP -
   RPOP -
   LRANGE -
   LLEN -


### Cluster computing
-- Cluster computing defines several computers linked on a network and implemented like an individual entity. Each computer that is linked
   to the network is known as a node. Cluster computing provides solutions to solve difficult problems by providing faster computational
   speed, and enhanced data integrity.
-- Cluster computing is a collection of tightly or loosely connected computers that work together so that they act as a single entity.
-- The connected computers execute operations all together thus creating the idea of a single system. The clusters are generally connected
   through fast local area networks (LANs)


### Redis Cluster
-- The basic building block of ElastiCache for Redis is the cluster. A cluster is a collection of one or more cache nodes, all of which run
   an instance of the Redis cache engine software. When you create a cluster, you specify the engine and version for all of the nodes to use.

-- Redis Cluster is a distributed implementation of the Redis data store that allows data to be sharded across multiple Redis nodes. In a Redis
   Cluster, data is partitioned across multiple Redis nodes, so that each node only holds a portion of the total data set

-- Redis is an open-source, in-memory data structure store that is used to build caches and key-value NoSQL databases. Redis Cluster is a
   special version of Redis that helps improve the scalability and availability of your Redis database.


https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-redis-on-ubuntu-22-04
https://www.fosstechnix.com/how-to-install-redis-on-ubuntu-22-04-lts/

https://blog.eduonix.com/web-programming-tutorials/learn-use-php-redis-aws-elasticache/

https://www.digitalocean.com/community/tutorials/how-to-set-up-redis-as-a-cache-for-mysql-with-php-on-ubuntu-20-04
https://www.digitalocean.com/community/tutorials?q=%5Bredis%5D&hits_per_page=12

### redis-data types
https://redis.io/docs/latest/develop/data-types/

### redis magento 2
https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cache/redis/redis-pg-cache
