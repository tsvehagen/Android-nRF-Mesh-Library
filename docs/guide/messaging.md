# Messaging and Models

Once a node is provisioned you can communicate with it via **Configuration** messages (device management) or **Access** messages (model operations). This guide covers how messages move through the stack and how to create or interpret them.

## Message flow

```
MeshMessage (e.g., GenericOnOffSet)
        |
        v
MeshManagerApi.createMeshPdu()
        |
MeshMessageHandler -> MeshTransport -> Access/Upper/Lower/Network layers
        |
InternalTransportCallbacks.sendPdu()
        |
BLE Proxy Write (0x1828 Data Out)
```

In the opposite direction, notifications from the Proxy Data In characteristic go into `MeshManagerApi.handleNotifications()`, which forwards them to `MeshMessageHandler` for parsing. When a full message is decoded, the library calls the relevant `MeshStatusCallbacks` method.

## Choosing addresses and keys

- **Destination** (`dst`): 16-bit value. Use `MeshAddress.isValidUnicastAddress()` or `MeshAddress.isValidGroupAddress()` from `mesh/src/main/java/no/nordicsemi/android/mesh/utils/MeshAddress.java` for validation. Virtual addresses require the label UUID stored in `MeshNetwork.getLabelUuid(address)`.
- **Source** (`src`): automatically set to the currently selected provisioner's address.
- **Security**: Most Access messages require an `ApplicationKey`. Configuration messages use the Device Key from the remote node.

## Sending configuration messages

```kotlin
val configMessage = ConfigModelAppBind(
    elementAddress = node.unicastAddress,
    appKeyIndex = appKey.keyIndex,
    modelIdentifier = MeshModel.MODEL_ID_GENERIC_ON_OFF_SERVER
)
meshManager.createMeshPdu(node.unicastAddress, configMessage)
```

Use these messages to:

- Add/remove NetKeys (`ConfigNetKeyAdd`, `ConfigNetKeyUpdate`).
- Bind AppKeys to models (`ConfigModelAppBind`, `ConfigModelAppUnbind`).
- Configure publication/subscription (`ConfigModelPublicationSet`, `ConfigModelSubscriptionAdd`, etc.).
- Control relay, proxy, friendship, heartbeat, and transmission settings.

## Sending access/model messages

Each SIG model has corresponding client/server message classes under `mesh/src/main/java/no/nordicsemi/android/mesh/transport`. Examples:

```kotlin
val appKey = meshNetwork!!.appKeys.first()
val message = GenericLevelSet(appKey, level = 0x4000, tid = Random.nextInt(), transitionSteps = 5, transitionResolution = 1, delay = 0)
meshManager.createMeshPdu(groupAddress, message)
```

Lighting models (CTL, HSL, LC, XYL), Sensor models, Scene/Scheduler, Time, Firmware Update, BLOB Transfer, Private Beacon, and Vendor models follow the same pattern.

### Reliability and segmentation

- Acknowledged messages (e.g., `GenericOnOffSet`) expect a status reply. The library retries automatically based on the TTL/Retransmit settings inside the message class.
- Unacknowledged variants (e.g., `GenericOnOffSetUnacknowledged`) return immediately.
- The lower transport layer handles segmentation for payloads larger than the current MTU. You only need to supply the payload; `MeshManagerApi` takes care of SAR timers and block acknowledgements.

### TTL and retransmit

Many message constructors accept TTL and retransmit parameters, or you can set them globally in `MeshNetwork` (`getDefaultTtl()`, `NetworkSettings`, `NetworkTransmitSettings`, `RelaySettings`). These values determine how far messages travel and how often they are retransmitted by relays.

## Receiving statuses

Implement `MeshStatusCallbacks` to learn about incoming messages. For example:

```kotlin
override fun onGenericOnOffStatusReceived(src: Int, presentState: Boolean, targetState: Boolean?, transitionSteps: Int, transitionResolution: Int) {
    // Update UI or data store.
}
```

All Configuration Status messages (e.g., `ConfigModelPublicationStatus`, `ConfigNetKeyStatus`) also enter through this interface. The callback signatures mirror the PDU contents defined by the Bluetooth Mesh specification.

## Groups, scenes, and virtual addresses

- Groups (`Group` entities) are stored in `MeshNetwork.getGroups()` and can be assigned to subscriptions or publications using configuration messages.
- Scenes (`Scene` and `SceneRegisterStatus`) allow recalling predefined combinations of model states. Use the `Scene*` message classes under `transport/`.
- Virtual addresses derive from UUIDs; the helper `MeshAddress.generateVirtualAddress(uuid)` lets you compute them from label UUIDs stored on publications/subscriptions.

## Debugging tools

- Enable the `MeshLogger` tag to inspect Access and Provisioning PDUs.
- `MeshMessageHandler` throws `ExtendedInvalidCipherTextException` when decryption fails; catch and surface it if you need to diagnose key mismatches.
- The sample app under `app/` contains ready-made UI fragments for Generic OnOff, Generic Level, Lighting, and Sensor models. Use it as both verification and inspiration when building your own UI.

## GATT Proxy filtering

When a phone or tablet acts as a Proxy Client it can limit which mesh messages it receives by programming the Proxy Server’s filter. This is useful when you only want traffic from a particular group or unicast address.

### Filter types

- `ProxyFilterType.INCLUSION_LIST_FILTER` (a.k.a. whitelist) – only messages whose destination address appears in the list are forwarded over GATT.
- `ProxyFilterType.EXCLUSION_LIST_FILTER` (a.k.a. blacklist) – all messages except the listed ones are forwarded.

`MeshNetwork.getProxyFilter()` returns the last known filter, but remember that the Proxy Server resets to an empty whitelist whenever you reconnect, so you must explicitly reconfigure it.

### Setting the filter type

Send a `ProxyConfigSetFilterType` message to the Proxy Server (the node you are connected to via the Mesh Proxy service). The destination address should be the server’s unicast address:

```kotlin
val proxyNode = meshNetwork!!.nodes.first { it.isProxyFeatureSupported }
val filterType = ProxyFilterType(ProxyFilterType.INCLUSION_LIST_FILTER)
val setFilter = ProxyConfigSetFilterType(filterType)
meshManager.createMeshPdu(proxyNode.unicastAddress, setFilter)
```

When the Proxy Server responds with `ProxyConfigFilterStatus`, `MeshStatusCallbacks.onMeshMessageReceived()` receives the status object. The library also updates `MeshNetwork.setProxyFilter()` internally so you can inspect `meshNetwork.proxyFilter`.

### Adding or removing addresses

Use `ProxyConfigAddAddressToFilter` and `ProxyConfigRemoveAddressFromFilter` to change the address list. Each message accepts one or more `AddressArray` instances. Helper methods in `MeshAddress` validate that an address is allowed inside a proxy filter (`MeshAddress.isValidProxyFilterAddress()`).

```kotlin
val groupAddress = 0xC002
require(MeshAddress.isValidProxyFilterAddress(groupAddress))
val low = (groupAddress and 0xFF).toByte()
val high = ((groupAddress shr 8) and 0xFF).toByte()
val addressArray = AddressArray(low, high)

val addMessage = ProxyConfigAddAddressToFilter(listOf(addressArray))
meshManager.createMeshPdu(proxyNode.unicastAddress, addMessage)

val removeMessage = ProxyConfigRemoveAddressFromFilter(listOf(addressArray))
meshManager.createMeshPdu(proxyNode.unicastAddress, removeMessage)
```

After each add/remove operation the proxy responds with another `ProxyConfigFilterStatus` describing the current filter type and address count. Update your UI when you receive this status so users can see which groups are being proxied.

### Targeting group traffic

To only receive messages for a specific group, switch to the inclusion filter and add the group address (or its virtual label UUID). All other traffic will be dropped before it reaches your BLE link, reducing bandwidth and battery usage on the gateway device.
