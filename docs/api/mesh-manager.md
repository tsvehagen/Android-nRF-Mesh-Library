# MeshManagerApi

`MeshManagerApi` (see `mesh/src/main/java/no/nordicsemi/android/mesh/MeshManagerApi.java`) is the main facade of the library. It orchestrates provisioning, message creation, persistence, and BLE interaction. This page summarizes its responsibilities and the most commonly used APIs.

## Construction

```kotlin
val meshManager = MeshManagerApi(context).apply {
    setMeshManagerCallbacks(meshManagerCallbacks)
    setMeshStatusCallbacks(meshStatusCallbacks)
    setProvisioningStatusCallbacks(provisioningCallbacks)
}
meshManager.loadMeshNetwork()
```

- The constructor inserts the SpongyCastle security provider, spins up background handlers, and opens the Room database (`MeshNetworkDb`).
- `loadMeshNetwork()` asynchronously loads the last selected `MeshNetwork` from storage and triggers `MeshManagerCallbacks.onNetworkLoaded()`.
- Call `createMeshNetwork()` if you want to discard the current network and regenerate fresh keys/provisioner ranges.

## Callback interfaces

| Interface | Declared in | Purpose |
|-----------|-------------|---------|
| `MeshManagerCallbacks` | `mesh/src/main/java/no/nordicsemi/android/mesh/MeshManagerCallbacks.java` | Receives lifecycle events (load/update/import failures) and raw PDUs that need to go out over BLE (`sendProvisioningPdu`, `onMeshPduCreated`). Also exposes `getMtu()` so the manager can pick SAR settings. |
| `MeshProvisioningStatusCallbacks` | `mesh/src/main/java/no/nordicsemi/android/mesh/MeshProvisioningStatusCallbacks.java` | Notified for every provisioning state transition, completion, or failure. Used to show UI and collect OOB input/output. |
| `MeshStatusCallbacks` | `mesh/src/main/java/no/nordicsemi/android/mesh/MeshStatusCallbacks.java` | Receives Access/Configuration status messages, proxy acknowledgements, heartbeat/control events, and decryption errors. |

## Network management

- `MeshNetwork getMeshNetwork()` – The current network model (null until `loadMeshNetwork()` completes). Each network exposes helpers such as `getGroups()`, `getNetKeys()`, `nextAvailableUnicastAddress()`, `getScenes()`, `getLabelUuid()`, etc.
- `void createMeshNetwork()` – Generates a new UUID, NetKey, provisioner, and default ranges (see `generateMeshNetwork()` in the source). Automatically stored in the database.
- `void deleteMeshNetworkFromDb(MeshNetwork network)` – Removes an entry from persistent storage.
- `void resetMeshNetwork()` / `void replaceMeshNetwork(MeshNetwork)` (internal methods) – Used when importing JSON to swap models.
- `MeshNetworkCallbacks` (set on the `MeshNetwork` instance) provide a second layer of observation at the model level (node, key, group, scene changes). Use this to update UI when entities mutate.

## Provisioning APIs

| Method | Notes |
|--------|-------|
| `void identifyNode(UUID deviceUuid)` / `identifyNode(UUID, int attentionTimer)` | Sends a Provisioning Invite with the Attention Timer parameter filled. |
| `void startProvisioning(UnprovisionedMeshNode node)` | No-OOB provisioning using ECDH shared secret only. |
| `void startProvisioningWithStaticOOB(UnprovisionedMeshNode node)` | Use when the node exposes a static value printed on its housing or similar. |
| `void startProvisioningWithOutputOOB(UnprovisionedMeshNode node, OutputOOBAction action)` | Device outputs a value (numeric, alphanumeric, blinks, etc.) and the user types it into the app. |
| `void startProvisioningWithInputOOB(UnprovisionedMeshNode node, InputOOBAction action)` | Phone shows a value; user enters it on the device. |
| `void parseProvisioningNotifications(byte[] pdu)` | Feed with data from the Mesh Provisioning service characteristic. |
| `void handleWriteCallbacks(int mtu, byte[] data)` | Inform the SAR engine that a provisioning PDU was just written at the GATT level. |

The provisioning handler uses `Provisioner` ranges from the selected network to allocate addresses (`MeshNetwork.nextAvailableUnicastAddress()`), adds the new `ProvisionedMeshNode` to the database, and notifies callbacks when done.

## Proxy and transport bridging

- `void handleNotifications(int mtu, byte[] data)` – Accepts PDUs from the Mesh Proxy Data In characteristic. The method desegments packets automatically and forwards them to `MeshMessageHandler`.
- `void handleWriteCallbacks(int mtu, byte[] data)` – Should be called once your BLE stack confirms a proxy packet has been written. Required for SAR bookkeeping.
- `void setMtu(int mtu)` is inferred via `MeshManagerCallbacks.getMtu()`; make sure your callback returns the negotiated ATT MTU.

## Messaging

| Method | Description |
|--------|-------------|
| `void createMeshPdu(int dst, MeshMessage meshMessage)` | Builds the Access or Configuration PDU for the provided message instance, encrypts it with the correct key, and triggers `MeshManagerCallbacks.onMeshPduCreated()` so you can write it via BLE. Automatically chooses Device Key vs AppKey based on the message type and the binding on the destination model. |
| `void createMeshPdu(int dst, boolean segments, MeshMessage message)` | Overload that lets you control segmentation (used mainly by the stack internally). |
| `void onMeshPduCreated(byte[] pdu)` (callback) | Hook to actually transmit the bytes. |
| `MeshMessageHandler` | Internal component that parses incoming Access/Configuration status messages and routes them to `MeshStatusCallbacks`. |

`MeshMessage` implementations live under `mesh/src/main/java/no/nordicsemi/android/mesh/transport`. Instantiate the class that represents the opcode you want to send and pass it to `createMeshPdu()`.

## Import/export

| Method | Usage |
|--------|-------|
| `String exportMeshNetwork()` | Returns the full Mesh Configuration Database JSON for the current network. |
| `String exportMeshNetwork(NetworkKeysConfig, ApplicationKeysConfig, NodesConfig, ProvisionersConfig, GroupsConfig, ScenesConfig)` | Partial exports. Each config lets you include/exclude specific entries. |
| `void importMeshNetwork(Uri jsonUri)` | Reads the JSON via `ContentResolver` and replaces the existing network. |
| `void importMeshNetwork(String json)` | Same as above but accepts raw text. |

All import failures are reported via `MeshManagerCallbacks.onNetworkImportFailed(String)`.

## Testing helpers

- `boolean isIvUpdateTestModeActive()` / `setIvUpdateTestModeActive(boolean)` – Forces the IV Update procedure for QA scenarios.
- `void allowIvIndexRecoveryOver42(boolean)` – Disables the safety guard that normally prevents IV Indexes from jumping more than 42 steps.
- `void setProvisionerOobPublicKey(byte[] key)` (if you implement OOB ECDH) – Guarded with feature flags.

## Error handling

- `IllegalArgumentException` is thrown when addresses are invalid, label UUIDs cannot be found, or provisioning prerequisites are missing. Catch and surface these errors in your UI.
- `ExtendedInvalidCipherTextException` signals a decryption/authentication failure in the transport layer. It propagates to `MeshStatusCallbacks.onMessageDecryptionFailed()`.
- Database import/export problems are returned via the callback layer instead of thrown exceptions to keep the BLE threads clean.

## Threading model

- BLE callbacks arrive on binder threads; as soon as you call `handleNotifications()` or `parseProvisioningNotifications()` the library forwards work to dedicated Handler instances running on the main looper.
- Persistence work (`MeshNetworkDb.insertNetwork`, `loadNetwork`, `update`) is executed on an `ExecutorService` defined in the DB class.

Understanding these responsibilities will help you reason about the other sections of the documentation (provisioning, messaging, persistence).
