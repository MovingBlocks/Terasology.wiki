# Record and Replay Code Details

## The "recording" package

### CharacterStateEventPositionMap

When a `CharacterMoveInputEvent` is sent, a new `CharacterStateEvent` is created and processed without passing through the EventSystem. Since this event is important to reproduce the player's location, the `CharacterStateEventPositionMap` was created to record its `position` attribute and update it during a Replay.

### DirectionAndOriginPosRecorder

During Record and Replay development, it was noticed that sometimes holding the right or left mouse button caused some issues in a recording. The temporary solution to this problem was to record the `direction` and `originPos` attributes in the `activateTargetOrOwnedEntity` method of the `LocalPlayer` and `onAttackRequest` method in the `CharacterSystem` class. These attributes are recorded in the `DirectionAndOriginPosRecorder`.

### DirectionAndOriginPosRecorderList

Since each class can only have access to one `DirectionAndOriginPosRecorder` and currently two classes uses it, it was necessary to create `DirectionAndOriginPosRecorderList` to store the instances of `DirectionAndOriginPosRecorder`

###

###

###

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
