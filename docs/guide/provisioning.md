# Provisioning Guide

Provisioning turns an unprovisioned device into a managed node by exchanging capabilities, keys, and addresses. The Android nRF Mesh Library implements the full PB-ADV and PB-GATT procedure. This guide shows how to drive it from your application.

## Terminology

- **Unprovisioned device** – advertises the Mesh Provisioning service UUID (`00001827-0000-1000-8000-00805F9B34FB`).
- **Provisioner** – the phone/tablet running this library. Address ranges and key indexes come from `Provisioner` objects stored in `MeshNetwork`.
- **MeshManagerApi** – entry point that wraps `MeshProvisioningHandler` ([MeshProvisioningHandler.java](https://github.com/NordicSemiconductor/Android-nRF-Mesh-Library/blob/main/mesh/src/main/java/no/nordicsemi/android/mesh/MeshProvisioningHandler.java)).

## Workflow overview

1. Discover an unprovisioned node via BLE scan and read its Device UUID.
2. Create an `UnprovisionedMeshNode` and pass it to the manager.
3. Optionally call `identifyNode()` to make the target blink/beep.
4. Call one of the `startProvisioning*` methods that matches the device's OOB capabilities.
5. Handle `MeshProvisioningStatusCallbacks` events to display progress and request user input/output when needed.
6. When `onProvisioningCompleted()` fires, obtain the resulting `ProvisionedMeshNode` and bind/configure it with Configuration Client messages.

## Discovering capabilities

After you connect to the Mesh Provisioning service and enable notifications on the Provisioning Data In characteristic, forward all PDUs to `meshManager.parseProvisioningNotifications(pdu)`. The manager reacts by emitting callback events such as:

- `onProvisioningStateChanged(state, data)` – Raw state transitions from `ProvisioningState` subclasses under `mesh/provisionerstates`.
- `onProvisioningCapabilitiesReceived(capabilities)` – Provides element count, supported algorithms, supported public key types, and available static/input/output OOB actions.

Use `ProvisioningCapabilities` to decide which provisioning API to call.

## Attention timer

Call `meshManager.identifyNode(deviceUuid)` or `identifyNode(deviceUuid, attentionTimerSeconds)` before provisioning to make the device visually/audibly indicate itself. This is optional but recommended when multiple unprovisioned nodes are nearby.

## Starting provisioning

```kotlin
val node = UnprovisionedMeshNode(deviceUuid).apply {
    setDeviceName("LED Panel")
    setRssi(scanResult.rssi)
    // optional: setOobInfo(), setProvisionerAddress(), etc.
}

// No OOB authentication
meshManager.startProvisioning(node)

// Static OOB
meshManager.startProvisioningWithStaticOOB(node)

// Output OOB (device shows value, user types it)
meshManager.startProvisioningWithOutputOOB(node, OutputOOBAction.NUMERIC)

// Input OOB (phone displays value, user enters on device)
meshManager.startProvisioningWithInputOOB(node, InputOOBAction.PUSH)
```

When using Output/Input OOB, the provisioning callbacks will prompt you to deliver or capture the numeric/string value:

```kotlin
override fun onOutputOobAuthRequired(action: OutputOOBAction, size: Int) {
    // Display UI telling the user what to look for on the device (blinks, numeric code, etc.).
}
```

## Key and address allocation

During `ProvisioningDataState`, the manager:

- Picks the next available unicast address based on `meshNetwork.nextAvailableUnicastAddress(elementCount, provisioner)`.
- Uses the currently selected NetKey/AppKey indexes and IV Index stored in `MeshNetwork`.
- Generates a Device Key for the node and stores it inside `ProvisionedMeshNode.deviceKey`.

If you need to override those values (for example to match a factory database), mutate the `MeshNetwork` before starting provisioning.

## Handling success and failure

Implement `MeshProvisioningStatusCallbacks`:

```kotlin
override fun onProvisioningCompleted(unprovisionedMeshNode: UnprovisionedMeshNode?, provisionedMeshNode: ProvisionedMeshNode) {
    // Persisted automatically, but you can update UI or start configuration here.
}

override fun onProvisioningFailed(unprovisionedMeshNode: UnprovisionedMeshNode?, failure: ProvisioningFailedState) {
    // Inspect failure.state or failure.errorCode.
}
```

Common failure causes include:

- Mismatched OOB actions or lengths.
- Insufficient unicast/group/scene ranges allocated to the provisioner.
- Missing ECDH public key if the node only supports OOB public keys.

## Transition to configuration

Once provisioning succeeds:

1. Make sure you are connected to the Mesh Proxy service (0x1828) and not the Provisioning service anymore.
2. Bind the node's primary element to the Configuration Client model on your phone.
3. Send configuration messages using `meshManager.createMeshPdu(dst, ConfigMessage)` to add NetKeys/AppKeys, set publication/subscription, relay, proxy, heartbeat, etc.
4. Update your `MeshNetwork` UI by observing `MeshNetworkCallbacks.onNodeUpdated(node)`.

## Tips

- Use `MeshManagerApi.resetMeshNetwork()` during development to wipe the database and regenerate keys.
- You can import/export provisioning data using `meshManager.exportMeshNetwork()` and `importMeshNetwork(uri)` to share it across phones.
- When provisioning over PB-ADV, the phone must advertise as a bearer. The library handles bearer selection automatically; you only need to ensure BLE advertising permissions are granted.
