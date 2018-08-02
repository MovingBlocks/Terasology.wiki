# Record and Replay Code Details

## The "recording" package

### CharacterStateEventPositionMap

When a `CharacterMoveInputEvent` is caught by `ServerCharacterPredictionSystem`, a new `CharacterStateEvent` is created and processed without passing through the EventSystem. Since this event is important to reproduce the player's location, the `CharacterStateEventPositionMap` was created to record its `position` attribute and update it during a Replay.

### DirectionAndOriginPosRecorder

During Record and Replay development, it was noticed that sometimes holding the right or left mouse button caused some issues in a recording. The temporary solution to this problem was to record the `direction` and `originPos` attributes in the `activateTargetOrOwnedEntity` method of the `LocalPlayer` and `onAttackRequest` method in the `CharacterSystem` class. These attributes are recorded in the `DirectionAndOriginPosRecorder`.

### DirectionAndOriginPosRecorderList

Since each class should only have access to one `DirectionAndOriginPosRecorder` and currently two classes uses it, it was necessary to create `DirectionAndOriginPosRecorderList` to store the instances of `DirectionAndOriginPosRecorder`

### EventCatcher

Gets the events sent in the `EventSystem` and adds their copies to the `RecordedEventStore` if they are of a type selected to be recorded.

### EventCopier

Responsible for making deep copies of the events to be recorded. It is necessary to record copies instead of the events themselves since the events can change during the game.

### EventSystemReplayImpl

Event System used during a replay. It works almost the same as `EventSystemImpl`, with most methods being exactly the same, with the exception of 'send' and 'process'. On the 'process' method, the recorded events are loaded from a file to the `RecordedEventStore` and then they are processed for a certain amount of time. The 'send' filters which events can be sent by the engine during a replay. This is important to ensure that the recorded events are replayed correctly and that the player does not interfere with the replay.

### RecordAndReplayCurrentStatus

Stores the current `RecordAndReplayStatus`.

### RecordAndReplaySerializer

Responsible for serializing and deserializing every data important to Record and Replay.

### RecordAndReplayStatus

An enum with the status of Record and Replay. There are six statuses: 
- NOT_ACTIVATED: Neither Record nor Replay is activated.
- PREPARING_RECORD: The game is in a state where the classes and variables necessary for a recording to work is being initialized.
- RECORDING: Recording is activated and the events selected to record are being recorded as the game is played.
- PREPARING_REPLAY: The game is in a state where the classes and variables necessary for a replay to work is being initialized.
- REPLAYING: Replay is activated and a recording should be replayed during this state.
- REPLAY_FINISHED: The Replay finished but the game world in which the Replay was played is still open.

### RecordAndReplayUtils

Saves some variables important for Record and Replay. These variables are:
- `gameTitle`: The title of the game that is being recorded.
- `shutdownRequested`: If a game shutdown was requested.
- `fileCount`: The number of the current event file that is being recorded or replayed.
- `fileAmount`: The total amount of event files of a record or replay.

### RecordedEntityRef

This class is used instead of other EntityRef types during RecordedEvent deserialization because, during `RecordedEvent` deserialization, it is not possible to correctly deserialize EntityRef fields since they do not exist yet, so `RecordedEntityRef` is responsible for saving its id and then try to get the real EntityRef when it is necessary.

### RecordedEvent

Saves a recorded event, the id of the entity it was sent against, the component it was sent with, the timestamp in which it was sent and its index. This is the class that's serialized and deserialized in the "event files".

### RecordedEventSerializer

Serializes and Deserializes events of the type to be recorded.

### RecordedEventStore

Stores the `RecordedEvents`.

## Other Record and Replay classes outside of the "recording" package

### ReplayScreen

Contains the logic of the Replay Screen.

### RecordScreen

Contains the logic of the Record Screen.

### InitialiseRecordAndReplay

`LoadProcess` responsible for initializing the Record and Replay.

## Recording and Replay workflow

### Recording a Game

When the user clicks on the "Record" button in the main menu, the `RecordAndReplayCurrentStatus` is set to  PREPARING_RECORD. When a game is selected to be loaded from the "Record Screen" and the game is completely loaded, the `RecordAndReplayCurrentStatus` will be set to RECORDING by the `InitialiseRecordAndReplay` load process, which will make the `EventSystemImpl` call the `EventCatcher` every time an event is sent. The RECORDING status will also make the `DirectionAndOriginPosRecorder` and `CharacterStateEventPositionMap` record the data they are supposed to. Every time the game is saved during the recording, `SaveTransaction`'s `saveRecordingData()` is called and the events in the `RecordedEventStore` are saved in an "event file", reseting the store and updating `RecordAndReplayUtils`. When the game shutdowns with the RECORDING status, the `RecordAndReplayUtils`'s `shutdownRequested` is set to true and then every recorded data that was not stored yet will be serialized and stored once `SaveTransaction`'s `saveRecordingData()` method is called right after the game is saved. Once this is done, the `RecordAndReplayCurrentStatus` is set to NOT_ACTIVATED.

### Replaying a Recording

When the user clicks on the "Replay" button in the main menu, the `RecordAndReplayCurrentStatus` is set to PREPEARING_REPLAY. During the load process of a Replay, the `InitialiseWorld` class gets the game path from the "recordings" folder instead of the "saves" one, and the `EntitySystemSetupUtil` creates an `EventSystemReplayImpl` instead of `EventSystemImpl`. When the game is loading, the `InitialiseRecordAndReplay` load process will set `RecordAndReplayCurrentStatus` to REPLAYING and deserialize the recorded data, updating `RecordedEventStore`, `RecordAndReplayUtils`, `CharacterStateEventPositionMap` and `DirectionAndOriginPosRecorderList`. With the game loaded and the status as REPLAYING, the `EventSystemReplayImpl` will load the events from the `RecordedEventStore` and play them according to the timestamp, while blocking these events from being sent normally by the user. When the event system replays every event in the store, it checks to see if there are more "event files". If there are, the store is updated and the event system continues to replay the events. It is important to notice that the REPLAYING status also makes the `DirectionAndOriginPosRecorderList` and `CharacterStateEventPositionMap` to replace some variables for the recorded ones. Once there is no more events to be replayed, the `CurrentRecordAndReplay` status is set to REPLAY_FINISHED and the `EventSystemReplayImpl` will work exactly like `EventSystemImpl`. When the game is shutdown during this state, `RecordAndReplayUtils`'s `shutdownRequested` variable is set to true, and then when `SaveTransaction`'s `run()` method is called, the `RecordAndReplay` current status will be set to NOT_ACTIVATED and the `RecordAndReplayUtils` will be reset. It is important to know that during the REPLAYING and REPLAY_FINISHED state the game is not saved since this is blocked by those statuses.

## Record and Replay classes in the Context

### Added on `TerasologyEngine`

- CharacterStateEventPositionMap
- DirectionAndOriginPosRecorderList
- RecordAndReplayCurrentStatus
- RecordAndReplayUtils

### Added on `EntitySystemSetupUtil`

- EventSystem (`EventSystemReplayImpl` if it's a Replay)
- RecordAndReplaySerializer
