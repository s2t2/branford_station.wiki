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