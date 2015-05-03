How to get last modified version for each feed?

```` sql
-- HOSTED FEEDS (row per feed)
SELECT
  f.id AS feed_id
  -- ,f.name AS feed_name
  ,f.source_url AS feed_source_url
  ,h.id AS host_id
  ,h.name AS host_name
  ,v.last_modified_at AS feed_last_modified_at
  -- ,v.etag AS feed_last_modification_etag
  ,v.last_checked_at AS feed_last_checked_at
FROM feed_hosts h
JOIN feeds f ON f.host_id = h.id
JOIN (
  -- FEED LAST MODIFIED AT (row per feed)
  SELECT 
    feed_id
    ,max(last_modified_at) AS feed_last_modified_at
  FROM feed_versions
  GROUP BY feed_id
) lm ON lm.feed_id = f.id
JOIN feed_versions v ON lm.feed_id = v.feed_id AND v.last_modified_at = lm.feed_last_modified_at
````

How to get destination_stop_identifier for a given departure?

```` sql
SELECT
/*
 t.id AS trip_id
 ,t.identifier
 ,t.route_identifier
 ,t.service_identifier
 ,st.id AS stop_time_id
 ,st.trip_identifier
 ,st.stop_identifier
 ,st.stop_sequence
 ,st.arrival_time
 ,st.departure_time
 */
 st.stop_identifier
FROM trip_versions t
JOIN stop_time_versions st ON st.trip_identifier = t.identifier
WHERE t.id = 1
ORDER BY stop_sequence DESC
LIMIT 1
````

OR...

```` sql
-- row per trip per destination stop (8369 rows? why more than 7799?) -- there is a bug in the feed consumer...
SELECT
  mss.*
  ,st.stop_identifier AS destination_stop_identifer
  ,s.name
FROM (
    -- row per trip (7799 rows)
    SELECT 
	  t.version_id
	  ,t.id AS trip_id
	  ,t.identifier AS trip_identifier
	  ,max(st.stop_sequence) AS max_stop_sequence
	FROM trip_versions t
	JOIN stop_time_versions st ON st.trip_identifier = t.identifier AND st.version_id = t.version_id
	GROUP BY 1,2,3
) mss
JOIN stop_time_versions st ON mss.version_id = st.version_id AND mss.trip_identifier = st.trip_identifier AND mss.max_stop_sequence = st.stop_sequence
JOIN stop_versions s ON s.version_id = st.version_id AND s.identifier = st.stop_identifier
````

Which services are running today?

```` sql
SELECT
  curdate() AS today
  ,lower(dayname(curdate())) AS today_name
  ,c.service_identifier
  ,str_to_date(c.start_date, '%Y%m%d') AS start_on
  ,str_to_date(c.end_date, '%Y%m%d') AS end_on
  ,c.monday
  ,c.tuesday
  ,c.wednesday
  ,c.thursday
  ,c.friday
  ,c.saturday
  ,c.sunday
  ,CASE 
    WHEN lower(dayname(curdate())) = "monday" THEN monday
    WHEN lower(dayname(curdate())) = "tuesday" THEN tuesday
    WHEN lower(dayname(curdate())) = "wednesday" THEN wednesday
    WHEN lower(dayname(curdate())) = "thursday" THEN thursday
    WHEN lower(dayname(curdate())) = "friday" THEN friday
    WHEN lower(dayname(curdate())) = "saturday" THEN saturday
    WHEN lower(dayname(curdate())) = "sunday" THEN sunday
    ELSE "ERROR"
   END day_name_matcher
FROM calendar_versions c
HAVING today BETWEEN start_on AND end_on -- this is technically unnecessary if only querying "latest versions"
  AND day_name_matcher = 1
````

What are the upcoming departures from a given station?

```` sql
SELECT
  -- now(),
  curtime()
  ,@@system_time_zone -- todo: convert to timezone of departure stop
  ,"..." AS stop_time_zone -- todo: get timezone of the departure stop
  ,r.long_name AS route_name
  ,t.identifier AS trip_name
  ,t.service_identifier
  ,t.headsign
  ,s.name AS departure_stop
  ,"todo" AS destination_stop
  ,st.arrival_time
  ,st.departure_time
FROM stop_versions s
JOIN stop_time_versions st ON st.stop_identifier = s.identifier AND st.version_id = s.version_id
JOIN trip_versions t ON t.identifier = st.trip_identifier AND t.version_id = st.version_id
JOIN route_versions r ON r.identifier = t.route_identifier AND r.version_id = t.version_id
JOIN calendar_versions c ON c.service_identifier = t.service_identifier AND c.version_id = t.version_id
  AND curdate() BETWEEN str_to_date(c.start_date, '%Y%m%d') AND str_to_date(c.end_date, '%Y%m%d')
  AND CASE 
    WHEN lower(dayname(curdate())) = "monday" THEN monday
    WHEN lower(dayname(curdate())) = "tuesday" THEN tuesday
    WHEN lower(dayname(curdate())) = "wednesday" THEN wednesday
    WHEN lower(dayname(curdate())) = "thursday" THEN thursday
    WHEN lower(dayname(curdate())) = "friday" THEN friday
    WHEN lower(dayname(curdate())) = "saturday" THEN saturday
    WHEN lower(dayname(curdate())) = "sunday" THEN sunday
    ELSE "ERROR"
   END = 1
WHERE s.id = 174
  AND time_to_sec(st.departure_time) >= time_to_sec(now())
ORDER BY time_to_sec(st.departure_time)

````