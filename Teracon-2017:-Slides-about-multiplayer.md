## Introduction

Simplified in a multiplayer game you have:
* A server
* Multiple clients

However it is better to see it role wise:
* Authority
* Client:
  * Visual + Audio output
  * Masking of delay till server confirmed action
    
Example:
* Client: Handles left click by sending "attack request" to authority
* Authority: Authority determines outcome of "attack request" and informs clients

While we have only 2 roles, terasology has 4 modes it can run in:
* Headless / dedicated server:
  * Roles: Authority
* Remove client
  * Roles: Client
* Single player:
  * Roles: Authority and Client
* Listen server:
  * Roles: Authority and Client


Code Wise:

```
public enum RegisterMode {
    /**
     * Always
     */
    ALWAYS(true, true, true),
    /**
     * Only if the application is acting as the authority (single player, listen or dedicated server)
     */
    AUTHORITY(true, false, true),
    /**
     * Only if the application is hosting a player (single player, remote client or listen server)
     */
    CLIENT(true, true, false),
    /**
     * Only if the application is a remote client.
     */
    REMOTE_CLIENT(false, true, false);
```
