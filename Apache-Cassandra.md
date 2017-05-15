* Apple has 75,000+ nodes running Cassandra in 2015
* Data replication in same datacenter takes 150ms
* Data replication from US to Asia takes 750ms
* Don't store large files. Cassandra has a 2GB limit per row. In reality, you should test and probably work with 100MB chunk size files.


```
CREATE KEYSPACE killrvideo WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};
USE killrvideo;
CREATE TABLE videos (
 video_id timeuuid,
 added_date timestamp,
 description text,
 title text,
 user_id uuid,
 PRIMARY KEY ((video_id)));
COPY videos FROM 'labwork/exercise-2/videos.csv' WITH HEADER=true;
SELECT COUNT(*) FROM videos;
SELECT * FROM videos LIMIT 10;
```