### Задание 1

Screenshot
![alt text](image.png)

### Задание 2

Scrennshot
![alt text](image-1.png)

> Queries:

`100 - ((node_filesystem_avail_bytes{mountpoint="/"} * 100) / node_filesystem_size_bytes{mountpoint="/"})`

`node_memory_MemAvailable_bytes`

`100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)`

`node_load1`

`node_load5`

`node_load15`

### Задание 3
