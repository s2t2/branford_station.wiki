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

How to identify upcoming departures from a given station?

```` sql
-- what are the upcoming departures at branford station?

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
  ,"..." AS destination_stop -- todo: get Destination Stop Name
  ,st.arrival_time
  ,st.departure_time
  ,time_to_sec(st.departure_time) >= time_to_sec(now()) AS is_upcoming
FROM stop_versions s
JOIN stop_time_versions st ON st.stop_identifier = s.identifier
JOIN trip_versions t ON t.identifier = st.trip_identifier
JOIN route_versions r ON r.identifier = t.route_identifier
WHERE s.id = 174
  AND t.service_identifier = "WE" #todo: find out what this should be dynamically based on today's date or day of week
  -- AND time_to_sec(st.departure_time) >= time_to_sec(now())
HAVING is_upcoming
ORDER BY time_to_sec(st.departure_time)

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