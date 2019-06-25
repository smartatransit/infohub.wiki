# Marta API Findings
This document will detail the semantics of the API that is currently housed in our MARTA data lake.

## Marta RealTime Train Schema
```
type Schedule struct {
	Destination    string `json:"DESTINATION"`
	Direction      string `json:"DIRECTION"`
	EventTime      string `json:"EVENT_TIME"`
	Line           string `json:"LINE"`
	NextArrival    string `json:"NEXT_ARR"`
	Station        string `json:"STATION"`
	TrainID        string `json:"TRAIN_ID"`
	WaitingSeconds string `json:"WAITING_SECONDS"`
	WaitingTime    string `json:"WAITING_TIME"`
}
```

| field          | description |
|----------------|-------------|
| Destination    | The station at the end of the line, where this train is heading            |
| Direction      | The direction that this train is heading on the line (N,E,S,W)            |
| EventTime      | The time that the event was recorded            |
| Line           | The line which this train is on (Red, Gold, Blue, Green)            |
| NextArrival    | The estimated time that the train will arrive at the station            |
| Station        | The station that pertains to all the metrics -- all other fields are in context to this            |
| TrainID        | A unique ID that identifies a Train            |
| WaitingSeconds | The estimated amount of seconds before the train arrives to the Station            |
| WaitingTime    | A user readable time that is shown on the arrival boards at the stations            |