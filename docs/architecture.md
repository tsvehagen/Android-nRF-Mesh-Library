# Architecture

The Android nRF Mesh Library is split into two Gradle modules:

- `mesh/` – the protocol library published to Maven Central (`no.nordicsemi.android:mesh`). All production code lives under `mesh/src/main/java/no/nordicsemi/android/mesh`.
- `app/` – the sample application that wires the library into the Nordic Android BLE Library and provides a UI for provisioning and controlling nodes.

```
+------------------------------+            +---------------------+
| Your BLE stack (GattClient)  |<--notify-->| MeshManagerApi      |
| (Android BLE Library, etc.)  |--write---->|  - Provisioning     |
+------------------------------+            |  - Proxy/Transport  |
                                             |  - Persistence      |
                                             +---------------------+
                                                   |            
                                                   v            
                                 +----------------+  +---------------------+
                                 | MeshTransport  |  | MeshNetworkDb (Room)|
                                 | Access/Upper/  |  |  DAOs, entities      |
                                 | Lower/Network  |  +---------------------+
                                 +----------------+
``` 

## Facade layer

`MeshManagerApi` ([MeshManagerApi.java](https://github.com/NordicSemiconductor/Android-nRF-Mesh-Library/blob/main/mesh/src/main/java/no/nordicsemi/android/mesh/MeshManagerApi.java)) is the only class that application code has to instantiate. It:

- Owns a `MeshProvisioningHandler` for PB-ADV/PB-GATT, OOB handling, and Device Key derivation.
- Owns a `MeshMessageHandler` that acts as the Configuration Client and Access Layer entry point.
- Integrates with Android BLE by exposing `handleNotifications()` and `handleWriteCallbacks()` to feed incoming/outgoing Proxy PDUs.
- Surfaces events via callbacks defined in `MeshManagerCallbacks`, `MeshProvisioningStatusCallbacks`, and `MeshStatusCallbacks` interfaces.
- Persists network state by delegating to `MeshNetworkDb` (Room database backed by DAOs in `mesh/src/main/java/no/nordicsemi/android/mesh/data`).

Because the manager wires Security Providers, the Room database, and asynchronous handlers in its constructor, you only need a `Context` to get started.

## Provisioning subsystem

Classes under `mesh/src/main/java/no/nordicsemi/android/mesh/provisionerstates` implement the Bluetooth Mesh Provisioning state machine. `MeshProvisioningHandler` sequences those states:

1. Invitation (`ProvisioningInviteState`) with optional attention timer via `identifyNode()`.
2. Exchange of Capabilities, Public Keys, and authentication values (`ProvisioningCapabilitiesState`, `ProvisioningPublicKeyState`, `ProvisioningRandomConfirmationState`).
3. Selecting the authentication method (`startProvisioning*` overloads for Static, Input, Output OOB).
4. Data distribution (`ProvisioningDataState`) which allocates unicast addresses, NetKey/AppKey indexes, and IV Index.
5. Completion or failure callbacks via `MeshProvisioningStatusCallbacks`.

The handler publishes intermediate states through `MeshProvisioningStatusCallbacks` and updates the `MeshNetwork` model so that `MeshManagerApi` can immediately persist and use the newly provisioned node.

## Transport and model layers

Everything below the manager lives in the `transport`, `models`, and `opcodes` packages:

- `MeshTransport` chains the Access, Upper, Lower, and Network layers. It performs segmentation, reassembly, MIC calculation, and encryption using Application Keys or Device Keys.
- `AccessLayer` builds instructions from `MeshMessage` implementations (Configuration, Generic, Lighting, Vendor, Sensor, Scene, Time, Scheduler, Firmware Update, BLOB Transfer, Mesh Private Beacon, etc.).
- `LowerTransportLayer`, `UpperTransportLayer`, and `NetworkLayer` implement the Bluetooth Mesh transport specifications, including replay protection, TTL handling, and friend/relay interactions.
- `Control` messages such as block acknowledgements, heartbeats, and proxy filter changes sit in `mesh/src/main/java/no/nordicsemi/android/mesh/control`.
- The `models` package captures SIG/Vendor model metadata (`SigModel`, `VendorModel`) and utility classes for each SIG client/server.
- `opcodes` centralizes opcode constants for Access, Configuration, Proxy, and Transport control PDUs.

The sample app exposes model controls by instantiating the relevant message class (for example `GenericOnOffSet`, `LightCtlSet`, or `SceneRecall`) and passing it to `MeshManagerApi.createMeshPdu()`.

## Persistence and configuration

`MeshNetwork` ([MeshNetwork.java](https://github.com/NordicSemiconductor/Android-nRF-Mesh-Library/blob/main/mesh/src/main/java/no/nordicsemi/android/mesh/MeshNetwork.java)) keeps the in-memory representation of:

- Provisioners (address ranges, allocated group/scene ranges, sequence numbers).
- NetKeys, AppKeys, Device Keys, and the current IV Index/IV Update flag.
- Nodes (`ProvisionedMeshNode`) with their elements, models, bindings, publications, and subscriptions.
- Groups, Scenes, and configuration metadata (default TTL, transmission settings, etc.).

`MeshNetworkDb` persists those structures with Room entities/DAOs under `mesh/src/main/java/no/nordicsemi/android/mesh/data`. The database includes migrations up to version 12 and can be replaced or observed by providing custom DAOs if you fork the library.

## Import/export utility

`ImportExportUtils` serializes the `MeshNetwork` into the Mesh Configuration Database JSON defined by the Bluetooth SIG. `MeshManagerApi.exportMeshNetwork()` and `importMeshNetwork()` wrap that helper so that you can back up, share, or restore networks from other provisioners. The exporter supports filtering via `NetworkKeysConfig`, `ApplicationKeysConfig`, `NodesConfig`, `ProvisionersConfig`, `GroupsConfig`, and `ScenesConfig` if you only need subsets.

## Logging

`MeshLogger` uses Android's `Log` utility and is sprinkled throughout the provisioning and transport layers. Enable tag `MeshLogger` in Logcat to inspect raw PDUs, segmentation decisions, and provisioning progress without instrumenting the library yourself.
