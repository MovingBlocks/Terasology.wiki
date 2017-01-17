Unlike in single player, in multiplayer, the client and the server reside on different instances. Therefore, components and entities have to be appropriately configured to ensure that they work as intended in a multiplayer setting.

### @Replicate

Replication between 2 instances A and B essentially means that any changes made to the field in instance A will be reflected accordingly in instance B as well.

`@Replicate` is an annotation used to mark fields to indicate that the values of these fields should be replicated between the server and the client. While `@Replicate` is not limited to component fields alone, this page will focus on component fields and how they are replicated by the server.

`@Replicate` contains 2 annotation type elements: `FieldReplicateType` and `initialOnly`.

The `FieldReplicateType` element determines the circumstances under which the field will be replicated from server to client.

 `FieldReplicateType` | Description
--------|-------------
**SERVER_TO_CLIENT**   | The field will be replicated by the server to all clients connected to the server. This is the default `FieldReplicateType`.
**SERVER_TO_OWNER**    | The field will be replicated by the server to the client only if the client is the owner (i.e. the client belongs to the entity containing the component).
**OWNER_TO_SERVER**    | Functionally the same as **OWNER_TO_SERVER_TO_CLIENT**
**OWNER_TO_SERVER_TO_CLIENT**  | The field will be replicated from the owner to the server. It will be then be replicated by the server to all connected clients that are not the owner.

If set to true, `initialOnly` specifies that the field will only be replicated once when the entity containing the component first becomes relevant to the client. It is false by default.

Therefore, the server will send replicated fields only when:

1. It is the initial send of the component field
2. The field is replicated from Server to Client
3. The field is replicated from Server to Owner and the client owns the entity
4. The field is replicated from owner and the client doesn't own the entity  

The exception to this is when `initialOnly` is set to true and it isn't the inital send of the component field.

**Take note**: The `@NoReplicate` annotation is the opposite of `@Replicate` annotation, in that it specifies that a component field should **not** be replicated. By default, all fields except Event fields are not replicated.

### NetworkComponent

However, for the component fields of an entity to be replicated in the first place, the entity needs to be registered on the network. **Component fields annotated with `@Replicate` can only be replicated to and from entities registered on the network**. 

When `NetworkSystem` is first initialised, all entities containing a `NetworkComponent` are registered on the network as network entities and given a network ID. While entities might have different IDs each time, network entities are linked to their respective entities through the network IDs, allowing these entities to survive dropping in and out of relevance. 

Similar to `FieldReplicateType`, the `ReplicateMode` enum determines which clients the entity should be replicated to (i.e. which clients the entity is registered on).

 `ReplicateMode` | Description
--------|-------------
**ALWAYS** | The entity will always replicated to all clients connected to the server.
**RELEVANT** | The entity will only be replicated to clients where it was relevant (within a certain distance).
**OWNER** | The entity will always be replicated to its owner.