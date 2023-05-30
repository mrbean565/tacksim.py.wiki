First things first, you need an API key. More info on how to obtain one can be found on the official [TrackSim Documentation](https://docs.tracksim.app/docs/api/authentication#how-to-get-an-api-key).

After you got the key you can pass it to the TrackSim class constructor options:
```py
from TrackSim import TrackSim

# pass key as a string
tracksim = TrackSim("API-KEY-HERE")
```

Wicked! Now that you have initialized a new TrackSim class, you can do everything else... As long as the key is correct 

You can check if it's correct by calling [`.company()`](https://github.com/itzJOHv/tracksim.js/blob/master/src/lib/TrackSim.ts#L38), that will give you some details about your VTC.
```py
company = tracksim.company()
print(company)
```