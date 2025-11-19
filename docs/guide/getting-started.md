# Getting Started

This guide walks through adding the Android nRF Mesh Library to an app and wiring the central `MeshManagerApi` instance to your BLE stack.

## 1. Add the dependency

```groovy
dependencies {
    implementation 'no.nordicsemi.android:mesh:3.3.8'
    implementation 'no.nordicsemi.android:ble:2.7.1' // recommended companion library
}
```

The Maven artifact exposes the `mesh` module only. The sample application in this repository shows how to combine it with the Nordic Android BLE Library for transport convenience, but any BLE stack that gives you access to the Mesh Proxy (0x1828) and Provisioning (0x1827) services will work.

## 2. Instantiate `MeshManagerApi`

```kotlin
class MeshRepository(context: Context) :
    MeshManagerCallbacks,
    MeshStatusCallbacks,
    MeshProvisioningStatusCallbacks {

    private val meshManager = MeshManagerApi(context.applicationContext).apply {
        setMeshManagerCallbacks(this@MeshRepository)
        setMeshStatusCallbacks(this@MeshRepository)
        setProvisioningStatusCallbacks(this@MeshRepository)
    }

    init {
        meshManager.loadMeshNetwork()
    }
}
```

The manager asynchronously loads (or creates) the last selected mesh network from the bundled Room database. When the network is ready, `MeshManagerCallbacks.onNetworkLoaded(MeshNetwork)` fires.

## 3. Bridge BLE traffic

Forward Mesh PDUs from your `BluetoothGattCallback` to the manager and vice versa:

```kotlin
override fun onCharacteristicChanged(gatt: BluetoothGatt, characteristic: BluetoothGattCharacteristic) {
    if (MeshManagerApi.MESH_PROXY_UUID == characteristic.service.uuid) {
        meshManager.handleNotifications(mtuSize = gatt.mtu, data = characteristic.value)
    } else if (MeshManagerApi.MESH_PROVISIONING_UUID == characteristic.service.uuid) {
        meshManager.parseProvisioningNotifications(characteristic.value)
    }
}

fun sendProxyPdu(pdu: ByteArray) {
    proxyDataOutCharacteristic.value = pdu
    gatt.writeCharacteristic(proxyDataOutCharacteristic)
}

meshManager.callbacks = object : InternalTransportCallbacks {
    override fun sendPdu(pdu: ByteArray) = sendProxyPdu(pdu)
}
```

- `handleNotifications()` expects Proxy PDUs and performs GATT segmentation/reassembly if necessary.
- `handleWriteCallbacks()` should be invoked with the bytes that were actually sent over GATT so that the SAR state machine can continue.
- `parseProvisioningNotifications()` takes raw PDUs from the Mesh Provisioning service during PB-GATT.

## 4. Work with the network model

`MeshManagerApi.getMeshNetwork()` returns the in-memory `MeshNetwork` once it has been loaded. Use it to inspect or mutate keys, nodes, and configurations.

```kotlin
val meshNetwork = meshManager.meshNetwork
val provisioner = meshNetwork?.selectedProvisioner
val nextAddress = meshNetwork?.nextAvailableUnicastAddress(elements, provisioner!!)
```

`MeshNetworkCallbacks` lets you observe when nodes, keys, groups, or scenes change in the model. You can register it by calling `meshNetwork.setCallbacks(callbacks)` once `onNetworkLoaded()` fires.

## 5. Provision and configure devices

The provisioning flow is described in detail in the [Provisioning guide](provisioning.md), but the basic structure is:

```kotlin
val node = UnprovisionedMeshNode(deviceUuid)
meshManager.identifyNode(deviceUuid, attentionTimer = 5)
meshManager.startProvisioning(node)
```

When provisioning completes, `MeshProvisioningStatusCallbacks.onProvisioningCompleted()` provides a `ProvisionedMeshNode`. From there you can configure the node by creating and sending configuration messages (NetKey bind, AppKey bind, publication, subscriptions, etc.).

## 6. Send and receive mesh messages

To issue a Generic OnOff command:

```kotlin
val appKey = meshNetwork!!.getAppKeys().first()
val message = GenericOnOffSet(appKey, state = true, tid = Random.nextInt())
meshManager.createMeshPdu(dst = groupAddress, meshMessage = message)
```

Incoming model states arrive through `MeshStatusCallbacks`. For example `onGenericOnOffStatusReceived()` includes the source address, present/target states, and transition time data so you can update UI elements.

## 7. Import/export networks

Call `meshManager.exportMeshNetwork()` to obtain the official Bluetooth Mesh JSON that can be shared among provisioners. Conversely, `importMeshNetwork(Uri)` reads and replaces the current network with the JSON contents.

## 8. Persisting and observing

The embedded Room database persists all changes automatically. You do not need to call `save()`; mutating a `MeshNetwork` entity triggers `MeshNetworkCallbacks.onNetworkUpdated()` and eventually `MeshNetworkDb.update()`. If you need to integrate with your own persistence layer, consider importing and exporting JSON or forking the library to replace `MeshNetworkDb` with your implementation.

Continue with the provisioning and messaging guides for deeper dives into each topic.
