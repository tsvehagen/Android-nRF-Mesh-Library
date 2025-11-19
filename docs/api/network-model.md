# Mesh Network Data Model

The in-memory representation of a Bluetooth Mesh network lives in `MeshNetwork` (`mesh/src/main/java/no/nordicsemi/android/mesh/MeshNetwork.java`). This page describes the most important entities so you know where to look when reading, editing, or exporting the model.

## MeshNetwork

`MeshNetwork` extends `BaseMeshNetwork` and is both a Room entity (`@Entity(tableName = "mesh_network")`) and a container for all other entities. Key properties:

- `meshUUID`, `meshName`, `timestamp`, `schema`, `version` – metadata and compatibility.
- `ivIndex` (`IvIndex` class) and `networkExclusions` – IV Update and replay protection state.
- Collections of `NetworkKey`, `ApplicationKey`, `Provisioner`, `ProvisionedMeshNode`, `Group`, and `Scene` objects.
- Convenience methods such as:
  - `nextAvailableUnicastAddress(elementCount, provisioner)` – finds the next free range inside the provisioner's allocation.
  - `getLabelUuid(address)` – returns the UUID that generated a virtual address.
  - `getProvisioners()`, `getNodes()`, `getGroups()`, `getScenes()` – immutable lists for consumption by the UI.
  - `selectProvisioner(provisioner)` – sets which provisioner is active when sending messages.

`MeshNetwork.setCallbacks(MeshNetworkCallbacks)` lets you observe edits at this level, separate from the high-level `MeshManagerCallbacks`.

## Keys

### NetworkKey (`mesh/src/main/java/no/nordicsemi/android/mesh/NetworkKey.java`)

- Holds the raw 128-bit key, key index, phase (Normal vs Key Refresh), and `isMinSecurity` flag.
- Used by the network and lower transport layers for encryption and privacy.
- Stored per network, not per node.

### ApplicationKey (`mesh/src/main/java/no/nordicsemi/android/mesh/ApplicationKey.java`)

- Same structure as `NetworkKey` but scoped to models.
- Includes bindings to NetKeys and exposes `getBoundNetKeyIndex()`.
- Message classes reference it when signing Access layer payloads.

### NodeKey (`mesh/src/main/java/no/nordicsemi/android/mesh/NodeKey.java`)

- Associates a key index with addition/update status for a specific node.
- Used internally when applying Configuration Client responses.

## Provisioner

`Provisioner` objects describe the addresses and scenes/ranges available to each phone/tablet. Fields worth noting:

- `allocatedUnicastRanges`, `allocatedGroupRanges`, `allocatedSceneRanges` – lists of `Allocated*Range` objects generated during `createMeshNetwork()`.
- `provisionerAddress` – required to send access messages; assign it before sending anything.
- `globalTtl` – default TTL used when `MeshNetwork` builds messages from this provisioner.
- `lastSelected` – indicates which provisioner the app was using last; helps in multi-provisioner databases.

## ProvisionedMeshNode

Defined in `mesh/src/main/java/no/nordicsemi/android/mesh/transport/ProvisionedMeshNode.java` and persisted in the Room table `nodes`.

Important properties:

- `uuid`, `nodeName`, `unicastAddress`, `deviceKey`, `ttl`, `sequenceNumber`.
- `mElements` – a `SparseArray` mapping element addresses to `Element` objects. Each element contains a location descriptor and a map of `MeshModel` instances (SIG or Vendor).
- `mAddedNetKeys` and `mAddedAppKeys` – lists of `NodeKey` entries tracking which keys are provisioned on the node.
- `nodeFeatures` (`Features` class) – indicates Relay/Friend/Low Power/Proxy support.
- `networkTransmitSettings` and `relaySettings` – include interval/count values as defined in the spec.

`ProvisionedMeshNode` exposes helper methods to:

- Check whether a given AppKey is bound to a model.
- Retrieve publication/subscription settings for models.
- Update scene, scheduler, or sensor states after receiving status messages.

## Groups and Scenes

- `Group` (`mesh/src/main/java/no/nordicsemi/android/mesh/Group.java`) represents multicast destinations. Creation helpers exist in `MeshNetwork`, and configuration messages assign models to groups.
- `Scene` (`mesh/src/main/java/no/nordicsemi/android/mesh/Scene.java`) stores scene numbers and friendly names. `SceneRegisterStatus` responses update these records.

Both entities are Room tables and include convenience functions to derive display names and virtual addresses.

## Elements and Models

- `Element` (`mesh/src/main/java/no/nordicsemi/android/mesh/transport/Element.java`) contains `locationDescriptor`, index, and a `Map<Integer, MeshModel>`.
- `MeshModel` is the abstract base class for both `SigModel` and `VendorModel`. It stores bindings, publication parameters (`PublicationSettings`), subscription list, and operation handlers.
- The `models/` package contains typed wrappers (e.g., `GenericOnOffClientModel`, `LightCtlServer`, `SensorSetupServer`) that describe opcodes, expected status messages, and metadata for each SIG model.

## Scenes, Schedulers, Sensors, and Time

Specialized state is encapsulated in utility classes under `mesh/src/main/java/no/nordicsemi/android/mesh/data` and `mesh/src/main/java/no/nordicsemi/android/mesh/sensorutils`. Examples include:

- `GenericTransitionTime`, `OnPowerUpState`, `ScheduleEntry`, `TimeZoneOffset`.
- Sensor property value objects (`Temperature`, `Humidity`, `Illuminance`, `Bool`, etc.).

When a status message arrives, the transport layer updates the relevant object inside the node's element/model, which then triggers `MeshNetworkCallbacks`.

## Scenes & ranges for provisioners

Address/scene range classes (`AllocatedUnicastRange`, `AllocatedGroupRange`, `AllocatedSceneRange`) implement `Parcelable` and include Room converters so they can be stored alongside provisioners. Utility methods help sort/merge ranges when importing JSON or editing them in the UI.

## IvIndex and sequence numbers

`IvIndex` stores the IV value, update flag, and last updated timestamp. `MeshNetwork` keeps a map of sequence numbers per unicast address so that `MeshTransport` can increment them atomically; see `MeshNetwork.loadSequenceNumbers()` and `MeshNetwork.saveSequenceNumbers()` for the persistence logic.

Understanding these classes makes it easier to extend the UI, implement custom import/export filtering, or troubleshoot why a node cannot be addressed.
