### enable request
set alarm to 08:00 and enable it
```
4143010800450000000000000000000000000000
A C ? 0800E
```
### disable request
set alarm to 08:00 and disable it
```
4143010800440000000000000000000000000000
A C ? 0800D
```
### response
```
4143014f4b000000000000000000000000000000
A C ? O K
```

Probably, third byte means number of the alarm, but it needs further investigation.