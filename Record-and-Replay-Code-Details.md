# Record and Replay Code Details

## The "recording" package

### CharacterStateEventPositionMap

When a `CharacterMoveInputEvent` is sent, a new `CharacterStateEvent` is created and processed without passing through the EventSystem. Since this event is important to reproduce the player's location, the `CharacterStateEventPositionMap` was created to record its `position` attribute and update it during a Replay.

### DirectionAndOriginPosRecorder

During Record and Replay development, it was noticed that sometimes holding the right or left mouse button caused some issues in a recording. The temporary solution to this problem was to record the `direction` and `originPos` attributes in the `activateTargetOrOwnedEntity` method of the `LocalPlayer` and `onAttackRequest` method in the `CharacterSystem` class. These attributes are recorded in the `DirectionAndOriginPosRecorder`.

### DirectionAndOriginPosRecorderList

Since each class can only have access to one `DirectionAndOriginPosRecorder` and currently two classes uses it, it was necessary to create `DirectionAndOriginPosRecorderList` to store the instances of `DirectionAndOriginPosRecorder`

### EventCatcher

This class is responsible for getting the events sent in the `EventSystem` and adding their copies to the `RecordedEventStore` if they are of a type selected to be recorded.

### EventCopier

This class is responsible for making deep copies of the events to be recorded. It is necessary to record copies instead of the events themselves since the events change through side effect during the game.

### EventSystemReplayImpl

Event System used during a replay. It works almost the same as `EventSystemImpl`, with most methods being exactly the same, with the exception of 'send' and 'process'. On the 'process' method, the recorded events are loaded from a file to the `RecordedEventStore` and then they are processed for a certain amount of time. The 'send' filters which events can be sent by the engine during a replay. This is important to ensure that the recorded events are replayed correctly and that the player does not interfere with the replay.

###

###

###

###

###

###

###

###

## Other Record and Replay classes not on the "recording" package

###

###

###

## Recording and Replay workflow

### Recording a Game

### Replaying a Recording

## Record and Replay classes in the Context
