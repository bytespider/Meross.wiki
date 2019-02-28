MQTT runs TLSv1 on port 2001.

The stock firmware uses username authentication but that's not required for our own servers.

The device publishes to `/appliance/<device uuid>/publish` and subscribes to `/appliance/<device uuid>/subscribe` topics.

