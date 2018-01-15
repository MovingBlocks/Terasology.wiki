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



`@RegisterSystem(RegisterMode.AUTHORITY)`

Current available modes:
* Singleplayer
* Headless-Server
* 

* Rmote client
Authority
  * Headless-Server
  * 
* Singleplayer
* Client
*

