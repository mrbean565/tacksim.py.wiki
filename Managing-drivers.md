## Adding and removing drivers

### Adding a driver
> [`.add()`](https://github.com/itzJOHv/tracksim.js/blob/master/src/lib/DriverManager.ts#L20) returns the [Driver](https://docs.tracksim.app/docs/api/endpoints#response-1) object which can be used, for example, to assign driver's username in your database.
```py
driver = tracksim.drivers.add("DRIVER-STEAM-ID-HERE")
print(driver["username"])
```

### Removing a driver
> [`.remove()`](https://github.com/itzJOHv/tracksim.js/blob/master/src/lib/DriverManager.ts#L40) returns 200 when succeed.
```py
result = tracksim.drivers.remove("DRIVER-STEAM-ID-HERE")
print(result)
```