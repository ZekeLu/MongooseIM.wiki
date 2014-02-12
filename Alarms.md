OTP alarm handler
-----------------

```erlang
alarm_handler:set_alarm({alarm_id, alarm_info}).
alarm_handler:clear_alarm(alarm_info).
alarm_handler:get_alarms().
```

Default `alarm_handler` pushes events into a list.

Basic alarm server:

```erlang
alarms_server:start().
```

Useful links:

- [Unused alarm server from our dependencies](https://github.com/chrzaszcz/alarms/blob/master/src/alarms_server.erl)
- [RabbitMQ's version of alarm_handler](https://github.com/rabbitmq/rabbitmq-server/blob/master/src/rabbit_alarm.erl)
- [Monitor free memory](https://github.com/rabbitmq/rabbitmq-server/blob/master/src/vm_memory_monitor.erl)
- [Ten things to monitor by bitly](http://word.bitly.com/post/74839060954/ten-things-to-monitor) and [comments](https://news.ycombinator.com/item?id=7212935)
  
Things to monitor
-----------------
  
- Disk space for logs
- Log event rate
- Open and available file descriptors
- MySQL response time (SELECT 1)
- Routing time
- Difference between `now()` on all nodes of the cluster
  
TODO
----
  
- Replace default alarm_handler;
- Start alarms_server.
