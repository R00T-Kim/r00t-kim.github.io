![AAOS Teardown #2 What AAOS Adds to Android](/blog/aaos-explainer/aaos_teardown_2.webp)

Hi, I'm Gnosis, a researcher at Out of Bounds. This is the second post in the AAOS Teardown series.

I ran a vehicle emulator and a phone emulator side by side and compared their lists of Binder services. On my first pass, I counted 18 names that appeared only on the vehicle emulator.

I expected to see `car_service`, the name CarService registers with Android's Binder service manager. It wasn't there.

I'd waited for Android to report that it had finished booting. When I checked again, `car_service` was there. What had to happen before CarService could register its name?

I used the same Android 15 x86_64 vehicle emulator as in [Part 1](/en/blog/aaos-01-android-basics) (`AAI5.260516.001.A1`, userdebug). I followed the startup sequence in the Android Open Source Project (AOSP) and compared it with what I saw on the emulator.

## AAOS, Android Auto, and GAS

These three names are easy to mix up. Here's how Google's documentation[^1] distinguishes them:

- **AAOS** (Android Automotive OS) is Android running directly on a vehicle's infotainment hardware. It's the subject of this series.
- **Android Auto** projects an app's interface from a phone onto the vehicle's display. The app runs on the phone. The vehicle displays the interface and sends user input back to the phone. The vehicle doesn't need to run AAOS.
- **GAS** (Google Automotive Services) is a bundle of apps and services that includes Maps, Assistant, and the Play Store. Automakers that use AAOS can choose whether to license GAS from Google.

My vehicle emulator runs AAOS. In `/system/priv-app/AndroidAutoReceiverStubPrebuilt/`, I found a placeholder APK for the Android Auto receiver. The image also includes GAS. Here are the process names I saw in `ps` for the launcher, Assistant, and Google Play services:

```text
com.android.car.carlauncher
com.google.android.carassistant:search
com.google.android.carassistant:interactor
com.google.android.gms
```

### How closely does the emulator match AOSP?

[AAOS releases](https://source.android.com/docs/automotive/start/releases) are named by year and quarter. For example, 26Q2 is the Android 17-based release for the second quarter of 2026. AOSP also maintains separate long-term support branches for automotive devices.

My vehicle emulator runs Android 15 with a security patch level of 2025-12-05. I chose the AOSP tag `android-automotiveos-15.0.0_lts5` as a reference because it has the same patch level. I'll call it lts5 from here on.

Did the code running on the emulator match lts5, too?

I decompiled CarService and its libraries from the emulator and compared 11 classes with lts5. Seven matched on the two things I checked: method names and string constants. Here's what differed in the other four.

| Class | What differed on the emulator |
| --- | --- |
| `CarPackageManagerService` | In lts5, `onActivityCameOnTop` triggers a check to see whether an activity can stay on screen while driving. On the emulator, task event handlers such as `handleTaskAppeared` trigger that check. |
| `CarActivityService` | Two extra methods, `notifyTaskAppeared` and `notifyTaskInfoChanged`, report when a task appears or its details change. |
| `CarUserService` | When `supportsSecurePassengerUsers()` returns true, the service checks storage for users with a screen lock. If the storage is unlocked, it locks it again before starting the user. |
| `CarMediaService` | The emulator skips `setPrimaryMediaSource` when the media source is `null`. |

The patch levels matched, but the code didn't. I used lts5 to follow the calls and checked the emulator's code wherever I found a difference.

### Is AAOS a fork of Android?

Here's how Google describes AAOS[^1]:

> Android Automotive is Android. Android Automotive is not a fork or parallel development of Android. It is the same codebase and lives in the same repository as the Android shipped on phones, tablets, etc.

So if a bug affects Android on a phone, does it also affect a car running AAOS? It depends on which code the two actually share.

| Code origin | Examples |
| --- | --- |
| Shared Android code | Bluetooth stack, media framework, kernel |
| AAOS additions | CarService, CarSettings, vehicle-specific system services |
| Manufacturer implementations | Vehicle Hardware Abstraction Layer (VHAL) implementations, apps, and services |

A bug in shared code can affect both. Whether it does depends on the version and configuration in each image. As I saw with CarService, matching version numbers alone don't settle that question.

The [AAOS security bulletins](https://source.android.com/docs/security/bulletin/aaos) supplement the Android bulletins. A single issue can appear in both, as the [Settings example in Part 1](/en/blog/aaos-01-android-basics#three-paths-to-high-privilege) shows.

## Vehicle processes

I went back to the missing `car_service` entry. The [service manager](/en/blog/aaos-01-android-basics#service-manager) lists Binder services, but `ps` lists processes. What name would I find there?

I filtered `ps` for vehicle processes and kept the parent process ID (`PPID`) to see where each one came from.

```text
LABEL                              USER            UID      PID  PPID NAME
u:r:carwatchdogd:s0                system          1000      188     1 carwatchdogd
u:r:automotive_display_service:s0  graphics        1003      190     1 cardisplayproxyd
u:r:hal_evs_default:s0             graphics        1003      191     1 android.hardware.automotive.evs-aidl-default-service
u:r:evsmanagerd:s0                 automotive_evs  1062      194     1 evsmanagerd
u:r:hal_vehicle_default:s0         vehicle_network 1054      218     1 android.hardware.automotive.vehicle@V3-emulator-service
u:r:hal_vehiclebus_default:s0      vehicle_network 1054      427     1 android.device.generic.car.emulator@1.0-protocanbus-service
u:r:hal_can_socketcan:s0           vehicle_network 1054      429     1 android.hardware.automotive.can@1.0-service
u:r:hal_ivn_default:s0             vehicle_network 1054      479     1 android.hardware.automotive.ivn@V1-default-service
u:r:hal_remoteaccess_default:s0    vehicle_network 1054      486     1 android.hardware.automotive.remoteaccess@V2-default-service
u:r:carpowerpolicyd:s0             system          1000     1079     1 carpowerpolicyd
u:r:procfsinspector:s0             nobody          9999     1732     1 com.android.car.procfsinspector
u:r:carservice_app:s0              system          1000     1229   418 com.android.car
u:r:carservice_app:s0              u10_system   1001000     1126   418 com.android.car
u:r:system_app:s0                  u10_system   1001000     3445   418 com.android.car.settings
u:r:platform_app:s0:c522,c768      u10_a174     1010174     2071   418 com.android.car.carlauncher
```

There's no `car_service` in the `NAME` column. Instead, `com.android.car` appears twice. PID 1229 runs CarService for user 0 (UID 1000). PID 1126 runs under user 10 (UID 1001000). Both processes have the same [appId](/en/blog/aaos-01-android-basics#calculating-a-uid), 1000.

The parent IDs split the 15 processes into two groups:

- **PPID 1 (`init`):** 11 native processes, including the VHAL, `carwatchdogd`, `carpowerpolicyd`, and `evsmanagerd`.
- **PPID 418 (`zygote`):** the two `com.android.car` processes, CarSettings, and the launcher.

Say an app reads the temperature setting for the front-left seat. Two processes in this list handle the request: CarService (PID 1229) and the VHAL (PID 218).

```text
App process (CarPropertyManager)
    ↓ Binder
com.android.car (user 0, PID 1229)
    CarPropertyService inside CarService
    ↓ Binder
VHAL process (PID 218)
    Property value held in memory
```

`CarPropertyManager` runs in the app. Despite the similar name, `CarPropertyService` runs inside CarService. The request crosses two process boundaries over Binder: first from the app to CarService, then from CarService to the VHAL.

On this emulator, the VHAL reads the setting from memory. In a production car, the VHAL might communicate with a vehicle network through a gateway or a microcontroller.

AAOS also uses Android's media, networking, and Bluetooth services, sometimes with additional controls for the vehicle. For example, `CarAudioService` inside CarService [organizes output devices into volume groups within each audio zone](https://source.android.com/docs/automotive/audio/volume-management).

Google's AAOS training material shows the shared Android services and the vehicle-specific services side by side.

![Car Framework: vehicle components in the Android stack](/blog/aaos-explainer/carfw-s06.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 6, "Car Framework." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

The left column shows the Android stack. On the right, the vehicle apps use Car APIs to talk to CarService. The box between the columns, `CarServiceHelperService`, was my first clue about who starts CarService.

Google's documentation on vehicle system isolation describes the role of each layer:[^2]

> To ensure car system integrity, Android Automotive protects incoming data at these levels:
>
> Apps. System verifies an app has permission to talk to Car subsystems.
>
> Well-defined APIs. Generic APIs do not accept arbitrary data blobs (APIs must be well defined).
>
> Car Service. Updates allowed only through OTA (or USB), with full-disk encryption and verified boot. Can't be sideloaded.
>
> Vehicle HAL. Verifies specific messages are allowed.

For the temperature setting, two checks matter here. CarService checks whether the app has permission to read it. The reference VHAL checks whether the property supports reads for that seat.

## How CarService starts

That explains how a running CarService handles a request. To find out why `car_service` was missing from my first list, I went back to the boot sequence.

### The first connection

During boot, `CarServiceHelperService` in `system_server` binds to CarService. Here's the call in lts5:

```java
// frameworks/opt/car/services/updatableServices/src/com/android/internal/car/updatable/
//   CarServiceHelperServiceUpdatableImpl.java
    private void bindToCarService() {
        Intent intent = new Intent(CAR_SERVICE_INTERFACE).setPackage(CAR_SERVICE_PACKAGE);
        Context userContext = mContext.createContextAsUser(UserHandle.SYSTEM, /* flags= */ 0);
        ...
        if (!userContext.bindService(
                intent, Context.BIND_AUTO_CREATE, this, mCarServiceConnection)) {
            Slogf.wtf(TAG, "cannot start car service");
        }
    }
```

The helper binds to `com.android.car` as user 0, using the action `android.car.ICar`. The `BIND_AUTO_CREATE` flag tells Android to start the service if it isn't running. I checked the service record on the emulator:

```text
$ dumpsys activity services com.android.car
  * ServiceRecord{e8fe3dd u0 com.android.car/.CarService c:android}
    intent={act=android.car.ICar pkg=com.android.car}
    app=ProcessRecord{49f8b52 1229:com.android.car/1000}
```

There's PID 1229 again. The `u0` in the service record puts it under user 0, and the intent matches the one in the code. Google's [Car Framework Core](https://source.android.com/docs/automotive/car-framework-core) training material describes the same sequence:

> Car Service is launched by System Server via CarServiceHelperService during the device boot phase.

![Car Service Inter-Process Communication: CarServiceHelperService and CarService](/blog/aaos-explainer/carfw-s12.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 12, "Communication between Car Service and System Server." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

On the left, `system_server` gets an `ICar` Binder reference in `onServiceConnected`. On the right, it uses that reference to call CarService.

One of those calls, `setSystemServerConnections`, passes a helper back to CarService. Apps get the same `ICar` interface. How does CarService tell who's calling?

```java
// packages/services/Car/service/src/com/android/car/ICarImpl.java
    public void setSystemServerConnections(ICarServiceHelper carServiceHelper,
            ICarResultReceiver resultReceiver) {
        ...
            assertCallingFromSystemProcess();
            mCarServiceHelperWrapper.setCarServiceHelper(carServiceHelper);
```

In lts5, `assertCallingFromSystemProcess()` checks the [caller's UID](/en/blog/aaos-01-android-basics#calling-identity) against `Process.SYSTEM_UID` (1000). It doesn't check the process name. Any caller with UID 1000 passes this check, not just `system_server`.

CarSettings, for instance, has the system appId (1000). But it runs under user 10, so its full UID is 1001000. That wouldn't pass this check.

### Built-in and updatable packages

I expected to find the startup code in `CarService.java`. Instead, the constructor passes a class name to its superclass, `ServiceProxy`, and sets a limit on Binder threads.

```java
// packages/services/Car/service-builtin/src/com/android/car/CarService.java
public class CarService extends ServiceProxy {
    // Binder threads are set to 31. system_server is also using 31.
    private  static final int MAX_BINDER_THREADS = 31;

    public CarService() {
        super(UpdatablePackageDependency.CAR_SERVICE_IMPL_CLASS);
        // Increase the number of binder threads in car service
        BinderInternal.setMaxThreads(MAX_BINDER_THREADS);
    }
```

Here, `31` is the limit CarService passes to `setMaxThreads`. In [Part 1](/en/blog/aaos-01-android-basics#system-services), I counted 32 Binder threads at runtime in a different process, `system_server`.

`ServiceProxy` loads `CarServiceImpl` from another package.

```java
// packages/services/Car/service-builtin/src/com/android/car/ServiceProxy.java
    private void init() {
        mUpdatablePackageContext = UpdatablePackageContext.create(this);
        try {
            mRealServiceClass = mUpdatablePackageContext.getClassLoader().loadClass(
                    mRealServiceClassName);
            Constructor constructor = mRealServiceClass.getConstructor();
            mRealService = (ProxiedService) constructor.newInstance();
```

`UpdatablePackageContext.create` looks up the package and checks whether it's a system app or an update to one.

```java
// packages/services/Car/service-builtin/src/com/android/car/UpdatablePackageContext.java
    public static UpdatablePackageContext create(Context baseContext) {
        ...
            PackageInfo info = findUpdatableServicePackage(baseContext);
            if (info == null || info.applicationInfo == null || !(info.applicationInfo.isSystemApp()
                    || info.applicationInfo.isUpdatedSystemApp())) {
                throw new IllegalStateException(...);
            }
            ...
            // CONTEXT_IGNORE_SECURITY: UID is different but ok as the package is trustable system
            // app
            packageContext = baseContext.createPackageContext(info.packageName,
                    Context.CONTEXT_INCLUDE_CODE | Context.CONTEXT_IGNORE_SECURITY);

    private static PackageInfo findUpdatableServicePackage(Context baseContext) {
        ...
        String packageName = SystemProperties.get(
                PROPERTY_CAR_SERVICE_PACKAGE_NAME, /*def=*/null);
```

I checked the property that names the package and the paths of both APKs:

```text
$ getprop ro.android.car.carservice.package
com.android.car.updatable
$ pm path com.android.car
package:/system/priv-app/CarService/CarService.apk
$ pm path com.android.car.updatable
package:/system/priv-app/CarServiceUpdatableNonModule/CarServiceUpdatableNonModule.apk
```

The implementation lives in `CarServiceUpdatableNonModule.apk`. Its package, `com.android.car.updatable`, has [UID 10168](/en/blog/aaos-01-android-basics#the-package-that-defines-a-permission). The [two packages have different signing keys](/en/blog/aaos-01-android-basics#signature-permissions). Yet `ServiceProxy` loads the implementation into the `com.android.car` process for user 0, where it runs as UID 1000.

That's why `CONTEXT_IGNORE_SECURITY` caught my eye. Here's how the Android reference describes it:[^3]

> CONTEXT_IGNORE_SECURITY: ignore any security restrictions on the Context being requested, allowing it to always be loaded. For use with CONTEXT_INCLUDE_CODE to allow code to be loaded into a process even when it isn't safe to do so. Use with extreme care!

`CONTEXT_INCLUDE_CODE` tells Android to load the package's code. Because the two packages have different UIDs, the loader also specifies `CONTEXT_IGNORE_SECURITY`.

### When does the name appear?

I found the answer to my original question in `CarServiceImpl.onCreate()`. The call to `addService` comes near the end:

```java
// packages/services/Car/service/src/com/android/car/CarServiceImpl.java
    public void onCreate() {
        ...
        mVehicle = VehicleStub.newVehicleStub();                 // 1. Connect to VHAL
        ...
        mICarImpl = new ICarImpl.Builder()
                .setServiceContext(this)
                .setBuiltInContext(getBuiltinPackageContext())
                .setVehicle(mVehicle)
                ...
                .build();
        mICarImpl.init();                                         // 2. Initialize all internal services
        mVehicle.linkToDeath(mVehicleDeathRecipient);
        ServiceManagerHelper.addService("car_service", mICarImpl);  // 3. Register with service manager
        SystemPropertiesHelper.set("boot.car_service_created", "1");
```

CarService connects to the VHAL and initializes its internal services before it registers `car_service`. The very next line sets `boot.car_service_created` to `1`.

I'd waited for `sys.boot_completed` to read `1` before collecting my first list. That [system property](/en/blog/aaos-01-android-basics#system-properties) tells me Android has finished booting. It says nothing about whether CarService has registered yet.

On the second pass, I counted 285 Binder service names on the vehicle emulator. I found 266 of them on the phone as well. That left 19 names unique to the vehicle emulator, up from 18. The only addition was `car_service`.

Google's startup diagram shows where registration fits:

![Car Service startup sequence](/blog/aaos-explainer/carfw-s16.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 16, "Car Service." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

The diagram ends with registration. In the code, one more call caught my eye just before `addService`: `mVehicle.linkToDeath(...)`. It asks Binder to notify CarService if the VHAL process dies.

![Car Service Crash Recovery](/blog/aaos-explainer/carfw-s18.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 18, "Car Service Crash Recovery." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

Google's recovery diagram shows CarService exiting and restarting after a VHAL crash. It also says Android terminates connected clients by default.

### Why the SELinux domain matters

Both `com.android.car` processes run in `carservice_app`. CarSettings runs in `system_app`. To see what that difference means for a call to the VHAL, I looked at the lts5 policy for `carservice_app`:

```text
# packages/services/Car/car_product/sepolicy/private/carservice_app.te
app_domain(carservice_app);
hal_client_domain(carservice_app, hal_audiocontrol)
hal_client_domain(carservice_app, hal_health)
hal_client_domain(carservice_app, hal_vehicle)
hal_client_domain(carservice_app, hal_remoteaccess)
hal_client_domain(carservice_app, hal_evs)
hal_client_domain(carservice_app, hal_ivn)
set_prop(carservice_app, system_prop)
add_service(carservice_app, carservice_service)
allow carservice_app {
    accessibility_service
    activity_service
    ...
```

The line `hal_client_domain(carservice_app, hal_vehicle)` puts `carservice_app` in the VHAL client group. Android's AIDL documentation illustrates the rule with a HAL named `foo`:[^4]

```text
 public/hal_foo.te:
 // allow binder connection from client to server
 binder_call(hal_foo_client, hal_foo_server)
 // allow client to find the service, allow server to register the service
 hal_attribute_service(hal_foo, hal_foo_service)
```

SELinux treats looking up a service and calling it as separate operations. The [SELinux policy on this emulator](/en/blog/aaos-01-android-basics#labels-observed-on-the-device) allows `carservice_app` to call the VHAL but blocks `system_app`. CarSettings and CarService share an appId, but they run in different domains.

## The CarService Binder interface

Once `car_service` appeared, I had a different question. If an app can connect to CarService, what can it actually do?

### Connecting to CarService

Here's how the built-in package declares the service:

```xml
<!-- packages/services/Car/service-builtin/AndroidManifest.xml -->
        <service android:name=".CarService"
             android:singleUser="true"
             android:exported="true">
            <intent-filter>
                <action android:name="android.car.ICar"/>
            </intent-filter>
        </service>
```

The service is exported. Android looks for a binding permission on the service and falls back to the application's permission if the service doesn't specify one.[^5] Neither declaration sets one here.

The other attribute, `singleUser="true"`, routes connections to one instance under user 0. That combination surprised me. The Android reference says:[^6]

> Enabling single user mode forces "exported" of the component to be false, to help avoid introducing multi-user security bugs. This feature is only available to applications built in to the system image; you must hold the permission INTERACT_ACROSS_USERS in order to use this feature.

In the lts5 manifest parser, `ParsedServiceUtils` reads `exported` and sets `FLAG_SINGLE_USER` separately. Setting the flag doesn't clear an explicit `exported="true"` here.

The Car API library first looks up `car_service` in the service manager. If the lookup fails, it tries to bind to the service using `android.car.ICar`. Both paths lead to `ICarImpl`. I checked which clients were bound on the emulator:

```text
$ dumpsys activity services com.android.car   (only clients connected to CarService)
system/1000                                         ← system_server
com.android.systemui/u0a223
com.android.car.cluster.home/u0a148
com.android.car.carlauncher/u10a174
com.android.car.settings/u10s1000
com.android.car.media/u10a160
com.android.car.messenger/u10a169
com.google.android.carassistant:interactor/u10a211
com.google.android.gms/u10a212
com.google.android.apps.automotive.inputmethod/u10a217   <- untrusted_app domain
...
```

The last client in this excerpt is an input method running under user 10 in the `untrusted_app` domain. The list tells me it connected. To see what CarService lets a caller do, I had to look at the methods themselves.

### What's behind a service name?

A single entry in the Binder service list led me to a much longer list inside CarService:

```text
$ dumpsys car_service --list
com.android.car.oem.CarOemProxyService
com.android.car.hal.VehicleHal
com.android.car.CarFeatureController
com.android.car.CarPropertyService
com.android.car.CarDrivingStateService
com.android.car.CarOccupantZoneService
com.android.car.CarUxRestrictionsManagerService
com.android.car.am.CarActivityService
com.android.car.pm.CarPackageManagerService
com.android.car.user.CarUserService
...
com.android.car.power.CarPowerManagementService
com.android.car.bluetooth.CarBluetoothService
com.android.car.CarInputService
com.android.car.audio.CarAudioService
com.android.car.cluster.ClusterNavigationService
com.android.car.CarDiagnosticService
com.android.car.admin.CarDevicePolicyService
com.android.car.evs.CarEvsService
com.android.car.telemetry.CarTelemetryService
com.android.car.wifi.CarWifiService
...
```

I counted 38 internal services in the full dump. The 20 shown here are all Java objects in the same CarService process.

One of those services, `CarDevicePolicyService`, was the subject of [CVE-2025-26418](/en/blog/aaos-01-android-basics#three-paths-to-high-privilege). A missing permission check in `setUserDisclaimerAcknowledged` let an app acknowledge a managed device's disclaimer without the user's confirmation.

So how does an app ask for one of those services? It passes a name to `ICar.getCarService`. I counted 37 explicit `case` labels in the lts5 implementation.

The two counts measure different things. Several names can point to the same object, and the `default` branch handles more names. Some lookups also require a permission:

```java
// packages/services/Car/service/src/com/android/car/ICarImpl.java, getCarService()
            case Car.DIAGNOSTIC_SERVICE:
                CarServiceUtils.assertAnyDiagnosticPermission(mContext);
                return mCarDiagnosticService;
            case Car.POWER_SERVICE:
                return mCarPowerManagementService;
            case Car.CABIN_SERVICE:
            case Car.HVAC_SERVICE:
            case Car.INFO_SERVICE:
            case Car.PROPERTY_SERVICE:
            case Car.SENSOR_SERVICE:
            case Car.VENDOR_EXTENSION_SERVICE:
                return mCarPropertyService;
            case Car.CAR_NAVIGATION_SERVICE:
                CarServiceUtils.assertNavigationManagerPermission(mContext);
                return mClusterNavigationService;
```

The diagnostic and navigation cases check permissions before returning a reference. The power case returns one directly. Six names, `cabin`, `hvac`, `info`, `property`, `sensor`, and `vendor_extension`, all lead to the same `CarPropertyService`.

Google's diagram draws the process boundary between the managers and the services:

![Car Service and Car Managers](/blog/aaos-explainer/carfw-s08.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 8, "Car Service and Car Managers." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

The dashed line separates the app from CarService. Above it, `CarXYZManager` stands for a client class such as `CarPropertyManager`. Below it, `ICarImpl` returns a Binder reference to the service that does the work. For `property`, the interface is `ICarProperty`.

The manager runs with the app's identity. The services below the line share one process, UID 1000, and the `carservice_app` domain. There's no process boundary between them.

### What the lookups returned

I used a test program for these lookups, not the input method from the client list. It ran with [the text-to-speech (TTS) app's UID](/en/blog/aaos-01-android-basics#calculating-a-uid) (1010218) and had no vehicle permissions. I used the same UID in [the service manager test in Part 1](/en/blog/aaos-01-android-basics#service-manager). This time the SELinux domain was `su` rather than `untrusted_app`.

I tried 36 of the 37 names in the explicit `case` labels with that setup:

| Result | Names |
| --- | --- |
| Binder reference (24) | `audio`, `app_focus`, `package`, `power`, `cabin`, `hvac`, `info`, `property`, `sensor`, `vendor_extension`, `projection`, `uxrestriction`, `car_media`, `car_occupant_zone_service`, `car_bugreport`, `car_user_service`, `car_watchdog`, `car_performance`, `android.car.input`, `car_device_policy_service`, `cluster_home_service`, `car_evs_service`, `car_telemetry_service`, `car_activity_service` |
| `SecurityException` (7) | `diagnostic`, `car_navigation_service`, `vehicle_map_service`, `vehicle_map_subscriber_service`, `car-service-test`, `storage_monitoring`, `drivingstate` |
| `null` (5) | `cluster_service`, `occupant_awareness`, `car_occupant_connection_service`, `car_remote_device_service`, `car_remote_access_service` |

All six names for `CarPropertyService` are among the 24 that returned a Binder reference. That's why I counted names rather than objects. I also kept `null` separate from `SecurityException`. A disabled feature can return `null`, but the return value alone doesn't tell me why.

I tried three other names from an app without vehicle permissions. I kept these results out of the table because the caller was different. The remaining explicit case, `experimental_car_keyguard_service`, returned `null`. Of the two names I tried in the `default` branch, `car_wifi_service` returned a Binder reference and `car_display_compat_service` returned `null`.

What did the reference for `power` let me do? To find out, I looked at the [permission checks](/en/blog/aaos-01-android-basics#permission-checks-by-the-callee) in `CarPowerManagementService`:

```java
// packages/services/Car/service/src/com/android/car/power/CarPowerManagementService.java
    public void requestShutdownOnNextSuspend() {
        CarServiceUtils.assertPermission(mContext, Car.PERMISSION_CAR_POWER);   // signature|privileged|vendorPrivileged
    ...
    public void scheduleNextWakeupTime(int seconds) {
        CarServiceUtils.assertPermission(mContext, Car.PERMISSION_CAR_POWER);
    ...
    public CarPowerPolicy getCurrentPowerPolicy() {
        CarServiceUtils.assertPermission(mContext, Car.PERMISSION_READ_CAR_POWER_POLICY);  // normal
    ...
    public void applyPowerPolicy(String policyId) {
        CarServiceUtils.assertPermission(mContext, Car.PERMISSION_CONTROL_CAR_POWER_POLICY);  // signature|privileged|vendorPrivileged
```

`getCurrentPowerPolicy` checks `READ_CAR_POWER_POLICY`, a normal permission an app can request in its manifest. `applyPowerPolicy` checks `CONTROL_CAR_POWER_POLICY`, which has a higher protection level.

### Which services talk to the VHAL?

Inside CarService, `VehicleHal` groups properties by purpose. I counted nine handlers in `VehicleHal.mAllServices`. The `ICarImpl` constructor passes seven of them directly to the services in the middle column. The two exceptions are `VmsHalService` and `TimeHalService`.

| Handler inside `VehicleHal` | Direct recipient in `ICarImpl` | Examples |
| --- | --- | --- |
| `PropertyHalService` | `CarPropertyService` | General properties such as HVAC, doors, windows, and speed |
| `PowerHalService` | `CarPowerManagementService`, `CarRemoteAccessService` | `AP_POWER_STATE_REQ`, `AP_POWER_STATE_REPORT`, brightness |
| `UserHalService` | `CarUserService` | `INITIAL_USER_INFO`, `SWITCH_USER`, `CREATE_USER` |
| `InputHalService` | `CarInputService` | Hardware keys and rotary input |
| `DiagnosticHalService` | `CarDiagnosticService` | OBD2 diagnostic frames |
| `ClusterHalService` | `ClusterHomeService` | Instrument-cluster display control |
| `EvsHalService` | `CarEvsService` | Rear-view camera requests |
| `VmsHalService` | (not passed directly by `ICarImpl`) | Vehicle Map Service messages |
| `TimeHalService` | (not passed directly by `ICarImpl`) | Vehicle time |

The table leaves out indirect connections. For example, `CarDrivingStateService` gets speed and gear updates through `CarPropertyService`.

For general properties, `CarPropertyService` uses the per-property permission rules in `CarSvcProps.json`. `CarPowerManagementService`, by contrast, checks permissions in individual methods.

### CarPerUserService

That still leaves PID 1126, the second `com.android.car` process in the `ps` output. I checked which service Android had started for user 10:

```text
  * ServiceRecord{2d1f74a u10 com.android.car/.CarPerUserService c:com.android.car}
```

The `u10` record names `CarPerUserService`. Its manifest sets `exported="false"`. The code shows what this helper does for CarService:

```java
// packages/services/Car/service/src/com/android/car/CarPerUserServiceImpl.java
    public void onCreate() {
        ...
        mCarPerUserServiceBinder = new CarPerUserServiceBinder();
        mCarBluetoothUserService = new CarBluetoothUserService(this);
        mLocationManagerProxy = new LocationManagerProxy(this);
```

Bluetooth and location APIs depend on the current user. Google's Car Framework Core material explains the split:

> Car Service (com.android.car) runs as user 0 and can serve all users regardless of user switching.
>
> Another version (CarPerUserService) runs for user 10+. This is because Bluetooth and LocationManager only work for the current user.

Android's multi-user documentation gives an example of a proxy in the user's process calling a service in user 0:

> You might need to create proxy components that run in the user's process that then access the singleUser component in user 0.[^7]

In this case, the call goes the other way. CarService runs as user 0 and delegates Bluetooth and location work to `CarPerUserService` running as user 10.

## The VHAL

For the temperature setting, the VHAL needs two IDs. The property ID tells it which setting the app wants. The area ID tells it which seat.

### One property, five seats

I counted [273 vehicle properties](/en/blog/aaos-01-android-basics#three-paths-to-high-privilege) in the output of `cmd car_service get-carpropertyconfig`: 257 in the `SYSTEM` group and 16 in `VENDOR`. Here's the configuration for `HVAC_TEMPERATURE_SET`:

```text
Property:HVAC_TEMPERATURE_SET(0x15600503), group:SYSTEM(0x10000000), areaType:SEAT(0x5000000), valueType:FLOAT(0x600000),
    access:READ_WRITE(0x3), changeMode:ON_CHANGE(0x1), configArray:[160, 280, 5, 608, 824, 9], ...
        areaId:ROW_1_LEFT(0x1), access:READ_WRITE(0x3), f min:16.000000, f max:28.000000, ...
        areaId:ROW_1_RIGHT(0x4), access:READ_WRITE(0x3), f min:16.000000, f max:28.000000, ...
        areaId:ROW_2_LEFT(0x10), ...
        areaId:ROW_2_RIGHT(0x40), ...
        areaId:ROW_2_CENTER(0x20), ...
```

The first line decodes the property ID, `0x15600503`. Reading from left to right, I get four fields:

- `0x10000000` (`SYSTEM`): Android defines this property. Manufacturers use the `VENDOR` group for their own properties.
- `0x05000000` (`SEAT`): the value can differ from seat to seat.
- `0x00600000` (`FLOAT`): the value is a floating-point number.
- `0x0503`: the property's unique number.

The group and area type each take 4 bits, the value type takes 8, and the property number takes 16.[^8] The ID tells me that the setting can vary by seat. The configuration tells me which seats: two in front and three in the back.

For the front-left seat (`0x1`), `READ_WRITE` means the property supports both reads and writes. The range is 16 to 28°C. `ON_CHANGE` tells the VHAL to report changes rather than send samples at regular intervals as it would for speed.

The emulator's `DefaultProperties.json` gives the temperature setting a default of `17.0`.

### How CarService connects to the VHAL

The call to `VehicleStub.newVehicleStub()` at startup is where CarService chooses an interface:

```java
// packages/services/Car/service/src/com/android/car/VehicleStub.java
    public static VehicleStub newVehicleStub() throws IllegalStateException {
        VehicleStub stub = new AidlVehicleStub();
        if (stub.isValid()) {
            if ((BuildHelper.isUserDebugBuild() || BuildHelper.isEngBuild())
                    && FakeVehicleStub.doesEnableFileExist()) {
                try {
                    return new FakeVehicleStub(stub);
                } ...
            }
            return stub;
        }
        Slogf.i(CarLog.TAG_SERVICE, "No AIDL vehicle HAL found, fall back to HIDL version");
        stub = new HidlVehicleStub();
```

CarService tries the AIDL service, `android.hardware.automotive.vehicle.IVehicle/default`, before falling back to HIDL. That's the order in the VHAL documentation, too:

> In Android 13 and higher, VHAL migrated to AIDL at IVehicle.aidl. In Android 12 and lower, VHAL is defined with HIDL language in IVehicle.hal.
>
> CarService and Android native components support HIDL and AIDL backend and prefer the AIDL backend when it's available.[^9]

I found `<version>3</version>` in the emulator's vendor manifest. That matches the AIDL VHAL version for Android 15.[^10]

On userdebug or eng builds, CarService can wrap the AIDL client in `FakeVehicleStub`. That wrapper runs inside CarService. `FakeVehicleHardware` runs on the other side of the Binder call, in the VHAL process.

### Reading the setting back

I first read the front-left temperature setting as root. My test program reported `area=0x1 status=0 java.lang.Float 17.0`. The launcher [has the `CONTROL_CAR_CLIMATE` permission](/en/blog/aaos-01-android-basics#privileged-permissions-and-the-allowlist). I ran the same program under the launcher's UID (1010174) and changed the setting to 24°C.

Back in a root shell on the [userdebug emulator](/en/blog/aaos-01-android-basics#build-types), I checked what the VHAL had stored:

```text
$ dumpsys android.hardware.automotive.vehicle.IVehicle/default --get 0x15600503
1-0: VehiclePropValue{timestamp: 148197881556, areaId: 1, prop: 358614275, status: AVAILABLE, value: RawPropValues{int32Values: [], floatValues: [24.000000], int64Values: [], byteValues: [], stringValue: }}
1-1: VehiclePropValue{timestamp: 15414553063, areaId: 4, prop: 358614275, status: AVAILABLE, value: RawPropValues{int32Values: [], floatValues: [17.000000], ...}}
...
```

Both rows show readings taken after the write, one for each front seat. They have the same property ID, `358614275` (`0x15600503` in hex). The front-left setting (area 1) now reads `24.0`. The front-right setting (area 4) reads `17.0`.

Each row is a `VehiclePropValue`. It includes the property ID, area ID, timestamp, status, and value. AIDL bundles a list of them into `VehiclePropValues`. The interface guide explains how those lists travel over Binder:

> All structures named XXXs, such as VehiclePropConfigs, SetValueRequests, and VehiclePropValues are called LargeParcelable (or, StableLargeParcelable). Each represents a list of values used to pass large data that might exceed binder limitations (4KB in the LargeParcelable library implementation) across binder boundaries.

For small lists, the values travel in `payloads`. Above the library's 4 KB threshold, the sender puts the serialized list in shared memory and passes a file descriptor in `sharedMemoryFd`. The threshold belongs to `LargeParcelable`, not to Binder in general.[^10]

### How changes get back to CarService

CarService calls `getValues` to read properties and `setValues` to write them. It can also subscribe to updates. When a property changes, the VHAL calls back into CarService:

```java
// packages/services/Car/service/src/com/android/car/AidlVehicleStub.java
        public void onPropertyEvent(VehiclePropValues propValues, int sharedMemoryFileCount)
                throws RemoteException {
            VehiclePropValues origPropValues = (VehiclePropValues)
                    LargeParcelable.reconstructStableAIDLParcelable(propValues,
                            /* keepSharedMemory= */ false);
            ArrayList<HalPropValue> values = new ArrayList<>(origPropValues.payloads.length);
            for (VehiclePropValue value : origPropValues.payloads) {
                values.add(mBuilder.build(value));
            }
            mCallback.onPropertyEvent(values);
        }
```

`onPropertyEvent` reconstructs the list and converts each value to CarService's internal format. The direction of the Binder call has reversed: the VHAL now calls CarService.

### What does the VHAL check?

When I saw `checkWritePermission` in the reference VHAL, I wondered why it would check the app's permission a second time. The answer was in `checkPermissionHelper`:

```cpp
// hardware/interfaces/automotive/vehicle/aidl/impl/vhal/src/DefaultVehicleHal.cpp
VhalResult<void> DefaultVehicleHal::checkWritePermission(const VehiclePropValue& value) const {
    return checkPermissionHelper(value, VehiclePropertyAccess::WRITE);
}
...
VhalResult<void> DefaultVehicleHal::checkPermissionHelper(
        const VehiclePropValue& value, VehiclePropertyAccess accessToTest) const {
    ...
    const VehiclePropConfig& config = result.value();
    const VehicleAreaConfig* areaConfig = getAreaConfig(value, config);
    ...
    if (!hasRequiredAccess(config.access, accessToTest) &&
        (areaConfig == nullptr || !hasRequiredAccess(areaConfig->access, accessToTest))) {
        return StatusError(StatusCode::ACCESS_DENIED) << ...
```

This check asks whether the property or the requested area allows writes. It doesn't ask which Android permissions the app holds. Compare that with `checkDumpPermission`, which does check the caller's UID:

```cpp
bool DefaultVehicleHal::checkDumpPermission() {
    uid_t uid = AIBinder_getCallingUid();
    return uid == AID_ROOT || uid == AID_SHELL || uid == AID_SYSTEM;
}
```

The distinction helped me make sense of this line in the reference implementation guide:

> Checks permissions. (See the checkReadPermission and checkWritePermission functions).

Here, “permissions” refers to the access settings for a property or an area. The reference VHAL also validates the value in `setValues`. Neither check repeats the app permission check in `CarPropertyService`.[^11]

The native client guide explains why an app uses CarService rather than talking to the VHAL directly:

> Car Service is the only Java client for VHAL. For car apps, use the Car APIs (for example, CarPropertyManager) to access VHAL properties instead of directly communicating with the VHAL. In fact, SELinux blocks direct access.[^12]

[In Part 1](/en/blog/aaos-01-android-basics#service-manager), I could find `car_service` but not the VHAL when I simulated an ordinary app's identity. I used a root shell for the VHAL dumps in this post.[^13]

### What's behind the VHAL?

The VHAL process in my `ps` output is the Android 15 SDK emulator service. Its binary contains the names `EmulatedVehicleHardware` and `FakeVehicleHardware`. The reference implementation guide says `FakeVehicleHardware` stores values in memory and doesn't communicate with a vehicle bus.[^11]

The same guide describes a different setup starting in Android 16. With `GRPCVehicleHardware`, the VHAL forwards requests to a remote server. In a production car, the manufacturer supplies the connection to the vehicle.

## Native vehicle daemons

The VHAL was one of 11 processes in my list whose parent was `init`. I checked the `init` files for four of them:

```text
# /system/etc/init/carwatchdogd.rc
service carwatchdogd /system/bin/carwatchdogd
    class core
    user system
    group system readproc
    capabilities SYS_NICE
    disabled

# /system/etc/init/carpowerpolicyd.rc
service carpowerpolicyd /system/bin/carpowerpolicyd
    class early_hal
    user system
    group system

# /system/etc/init/evsmanagerd.rc
service evsmanagerd /system/bin/evsmanagerd
    class early_hal
    priority -20
    user automotive_evs
    group automotive_evs system
    disabled # will not automatically start with its class; must be explicitly started.

# /vendor/etc/init/vhal-emulator-service.rc
service vendor.vehicle-hal-emulator /vendor/bin/hw/android.hardware.automotive.vehicle@V3-emulator-service
    class early_hal
    user vehicle_network
    group system inet
```

The last entry is the VHAL. The other three have quite different jobs. The `user`, `group`, and `capabilities` lines tell me which privileges each gets at startup.

- `carwatchdogd` monitors the health of services such as the VHAL and tracks resource use.[^14] The `readproc` group lets it read other processes' `/proc` entries. It can adjust scheduling priority with `SYS_NICE`, one of the [Linux capabilities discussed in Part 1](/en/blog/aaos-01-android-basics#capabilities).
- `carpowerpolicyd` manages policies that tell components when to stay on or turn off. Both the VHAL and privileged vendor services can request policy changes.[^15]
- `evsmanagerd` distributes camera feeds, such as the rear-view camera, to clients of the Extended View System (EVS). It's running on this Android 15 image. Google deprecated the EVS APIs in 26Q2 in favor of Camera2.[^16]

The `disabled` lines puzzled me at first. Both `carwatchdogd` and `evsmanagerd` were running in `ps`. The comment in `evsmanagerd.rc` explains why: `disabled` means `init` won't start the service automatically with its class. It can still start the service on request.

I counted five processes running as `vehicle_network` (UID 1054) in the `ps` excerpt. Two are the VHAL and the emulator's vehicle bus service. The other three are the Controller Area Network (CAN), In-Vehicle Network (IVN), and remote access HALs. Each runs in a different SELinux domain.

## Users and the User HAL

The second `com.android.car` process, CarSettings, and the launcher all ran under user 10. On this emulator, `ro.fw.mu.headless_system_user=true`. User 0 runs in the background.

Android calls this a *headless system user*.[^18] The AAOS documentation spells out what that means for the driver:

> Headless system user. The headless system user runs in the background and hosts all system services. For Automotive, the system user isn't intended to be used, nor directly accessed, by a physical person. ... In Automotive, all regular users are secondary users.[^19]

By default, AAOS can run three users at once: the system user, a foreground user, and one other background user.[^20]

The client list showed both the launcher (`u10a174`) and CarSettings (`u10s1000`) connected to CarService in user 0. That's the effect of `singleUser`:

> The system instantiates that component in the process running as user 0 only. Any requests to connect to that provider or service, or to broadcast to that receiver, from any user is routed to the process in user 0.[^7]

Android routes the call to user 0, but the [caller's UID](/en/blog/aaos-01-android-basics#calling-identity) still identifies the user who made it. Android recommends `UserHandle.getCallingUserId()` for that purpose.[^7]

I found two users running on the emulator:

```text
$ cmd user list
Users:
	UserInfo{0:Driver:813} running
	UserInfo{10:Driver:412} running
```

Both are named `Driver`. Which one gets the driver's display? In AAOS, an *occupant zone* maps a user to a set of displays.[^21] I checked the zone assignments:

```text
$ dumpsys car_service --services CarOccupantZoneService
 zoneId=0 info=OccupantZoneInfo{zoneId=0 type=0 seat=1}
 zoneId=0 config={userId=10 displays={displayId=0 displayType=1}{displayId=3 displayType=2} audioZoneId=0}
hasDriverZone: true
```

The emulator has one zone with two displays. Zone 0 assigns both the main display (0) and the instrument cluster (3) to user 10.

### How Android picks the initial user

At boot, CarService can ask the vehicle which user to start. It does that through the User HAL:

> INITIAL_USER_INFO (read/write). This property is called by the Android system to determine which Android user the system starts when the device boots or resumes from Suspend-to-RAM (STR). ... If the HAL doesn't respond, the default behavior is to execute after a timeout period (five seconds by default).[^22]

Google's boot diagram shows when CarService asks:

![Boot User Initialization: asking the User HAL for the initial user](/blog/aaos-explainer/carfw-s27.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 27, "Boot User Initialization." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

The query runs during CarService initialization. Here's what `CarUserService` reported on the emulator:

```text
$ dumpsys car_service --services CarUserService
Initial user: UserHandle{10}
User HAL: supported=true, timeout=15000ms
```

The initial user was 10. Why was the timeout 15 seconds when the documentation says five? In lts5, `CarUserService` calls `CarSystemProperties.getUserHalTimeout().orElse(5_000)`. Five seconds is the fallback. On this image, `/system/build.prop` sets `android.car.user_hal_timeout=15000`.

`CarUserService` sends the request through `UserHalService`. The dump shows which user started, but not whether the HAL chose that user or Android fell back to a default.

## Driving state and UX restrictions

In the first table, I mentioned that `CarPackageManagerService` checks whether an activity can stay on screen while driving. That decision starts with data from the VHAL.

![UXRestriction Lifecycle: from driving state to screen blocking](/blog/aaos-explainer/carfw-s36.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 36, "UXRestriction Lifecycle: Type 2." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

`CarDrivingStateService` determines the driving state. `CarUxRestrictionsManagerService` picks the restrictions for that state. `CarPackageManagerService` then checks whether the activity can stay on screen.

I started with the inputs to `CarDrivingStateService`. In lts5, three properties are required and one is optional:

```java
// packages/services/Car/service/src/com/android/car/CarDrivingStateService.java
    private static final int[] REQUIRED_PROPERTIES = {
            VehicleProperty.PERF_VEHICLE_SPEED,
            VehicleProperty.GEAR_SELECTION,
            VehicleProperty.PARKING_BRAKE_ON,
    };
    ...
    private static final int[] OPTIONAL_PROPERTIES = {
            VehicleProperty.IGNITION_STATE
    };
    ...
    private boolean isVehicleKnownToBeParkedLocked() {
        // If we know the gear is in park, return true
        if (isPropertyStatusAvailable(mLastGear) && mLastGear.getValue()
                .equals(VehicleGear.GEAR_PARK)) {
            return true;
        } else if (isPropertyStatusAvailable(mLastParkingBrake)) {
            // if gear is not in park or unknown, look for status of parking brake if transmission
            // type is manual.
            if (isCarManualTransmissionTypeLocked()) {
                return (boolean) mLastParkingBrake.getValue();
            }
        }
        ...
        return false;
    }
```

The service treats a transmission as manual if it doesn't support `PARK`. That distinction matters in the second step of `inferDrivingStateLocked()`:

1. If the selected gear is `PARK`, the car is parked.
2. If the car doesn't support `PARK`, an engaged parking brake also counts as parked.
3. Otherwise, the service checks speed. Zero means idling. Any other speed means moving.

If speed is unavailable, the service checks the ignition state. `LOCK`, `ACC`, or `OFF` means parked. If none of these checks resolves the state, it stays unknown. The UX restrictions guide covers the three known states: parked, idling, and moving.[^23]

The emulator lists `PARK` (4) as a supported gear, so the parking brake didn't decide the result. I selected `DRIVE` and set the speed to 10 m/s. The transcript also shows a write to `CURRENT_GEAR`. The service uses `GEAR_SELECTION`, not `CURRENT_GEAR`, for the parking check.

```text
$ dumpsys android.hardware.automotive.vehicle.IVehicle/default --set 0x11200402 -i 0   # PARKING_BRAKE_ON = 0
$ dumpsys android.hardware.automotive.vehicle.IVehicle/default --set 0x11400400 -i 8   # GEAR_SELECTION = DRIVE
$ dumpsys android.hardware.automotive.vehicle.IVehicle/default --set 0x11400401 -i 16  # CURRENT_GEAR = GEAR_1
$ dumpsys android.hardware.automotive.vehicle.IVehicle/default --set 0x11600207 -f 10   # PERF_VEHICLE_SPEED = 10
$ dumpsys car_service --services CarDrivingStateService
11-03 13:31:10 CarDrivingStateService: changed from 0 to 1
11-03 13:31:10 CarDrivingStateService: changed from 1 to 2
Current Driving State: 2                                      # 2 = moving
$ dumpsys car_service --services CarUxRestrictionsManagerService
Display id: 0 UXR: DO: true UxR: 255                          # Main display while moving
```

The log shows two transitions: parked (0) to idling (1), then idling to moving (2). I checked display 0 after the second transition. `DO: true` means only distraction-optimized activities can stay on screen. The restriction mask was `255`.

How does an activity qualify? The guidelines point to the `distractionOptimized` declaration in the app's manifest:

> The platform looks only at the declared information before determining if the activity can be permitted to run (or not) in the restricted state.[^24]

In lts5, the manifest isn't the whole story. When `CarPackageManagerService` evaluates a non-system app's manifest on a user build, it also checks the installer against `R.array.allowedAppInstallSources`:

```java
// packages/services/Car/service/src/com/android/car/pm/CarPackageManagerService.java
        mAllowedAppInstallSources = Arrays.asList(
                res.getStringArray(R.array.allowedAppInstallSources));
    ...
        /* 2. If app is not listed in the config.xml check their Manifest meta-data to
          see if they have any Distraction Optimized(DO) activities.
          For non system apps, we check if the app install source was a permittable
          source. This prevents side-loaded apps to fake DO.  Bypass the check
          for debug builds for development convenience. */
        if (!isDebugBuild()
                && !PackageManagerHelper.isSystemApp(info.applicationInfo)
                && !PackageManagerHelper.isUpdatedSystemApp(info.applicationInfo)) {
            try {
                if (mAllowedAppInstallSources != null) {
                    String installerName = mPackageManager.getInstallerPackageName(
                            info.packageName);
                    if (installerName == null || (installerName != null
                            && !mAllowedAppInstallSources.contains(installerName))) {
                        Slogf.w(TAG, info.packageName + " not installed from permitted sources "
                                + (installerName == null ? "NULL" : installerName));
                        return null;
                    }
                }
            } catch (IllegalArgumentException e) {
                ...
```

The AOSP list is empty. The overlay on my emulator lists one installer, `com.android.vending` (the Play Store). But the first condition, `!isDebugBuild()`, excludes debug builds like my userdebug image.

## Power states

The Vehicle Master Control Unit (VMCU) can ask Android to change power states through the VHAL. Android reports its state back.

> State transitions are triggered by the Vehicle Master Control Unit (VMCU). ... When the driver is finished with driving, the VHAL tells AAOS to enter the Pre Shutdown Prepare phase by sending SHUTDOWN_PREPARE.[^25]

Cold boot and resume from suspend-to-RAM follow different paths. Google's diagram puts them side by side:

![Car Service at Resume: cold-boot and resume sequences](/blog/aaos-explainer/carfw-s17.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 17, "Car Service at Resume." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

On a cold boot, CarService connects to the VHAL, initializes its services, and registers `car_service`. In the resume sequence shown here, CarService is already running and doesn't need to register again.

I could see both sides of the power exchange on the emulator. `AP_POWER_STATE_REQ` carries the vehicle's request. `AP_POWER_STATE_REPORT` carries Android's response.

```text
$ dumpsys android.hardware.automotive.vehicle.IVehicle/default --get 0x11410a00 0x11410a01
1: ... prop: 289475072 (AP_POWER_STATE_REQ) ... int32Values: [0, 0]
2: ... prop: 289475073 (AP_POWER_STATE_REPORT) ... int32Values: [6, 0]
```

At first glance, the request (`0`) and the report (`6`) look like a mismatch. They use different enums. `0` means `ON` in `VehicleApPowerStateReq`, and `6` means `ON` in `VehicleApPowerStateReport`.

### What stays on while the car is parked?

Garage Mode gives Android time to run scheduled jobs while the driver isn't using the car.

> To provide periods of idle time in vehicles, Garage Mode keeps the system awake so that jobs in JobScheduler constrained with idleness can be executed. ... Unlike a phone, when a car isn't being used, it's turned off, which means the car has no idle time window.[^26]

The power policy determines which components stay on. I found this definition in the `carpowerpolicyd` dump:

```text
$ dumpsys android.frameworks.automotive.powerpolicy.ICarPowerPolicyServer/default
  No user interaction power policy: system_power_policy_no_user_interaction(
    enabledComponents: WIFI, CELLULAR, ETHERNET, TRUSTED_DEVICE_DETECTION, CPU,
    disabledComponents: AUDIO, MEDIA, DISPLAY, BLUETOOTH, PROJECTION, NFC, INPUT, ...)
```

The `system_power_policy_no_user_interaction` policy turns off the display and audio but keeps Wi-Fi, cellular, Ethernet, and the CPU on. This excerpt doesn't tell me whether Garage Mode was using that policy.

Remote access is a separate feature. On vehicles that support it, a telematics control unit (TCU) can wake the application processor to deliver a task:

> TCU receives remote tasks from remote server. If the app processor (AP) running AAOS is off, TCU uses the vehicle processor (VP) to wake up the AP. Car Service receives tasks from TCU.[^17]

The remote access HAL was running in `ps`, yet `getCarService` returned `null` for `car_remote_access_service`. The HAL and the CarService feature are separate. The lookup alone doesn't tell me why this caller got no reference.

## What happens below the Android framework?

I could follow the 24°C setting as far as the emulator's VHAL. What happens between Android and the vehicle network in a production car? I looked at two requirements in section 2.5.5 of the Android 17 Compatibility Definition Document (CDD):

> Automotive device implementations:
>
> [9.14/A-0-1] MUST gatekeep messages from Android framework vehicle subsystems (e.g., allowlisting permitted message types and message sources).
>
> [9.14/A-0-2] MUST watchdog against denial of service attacks from the Android framework or third-party apps. This guards against malicious software flooding the vehicle network with traffic, which may lead to malfunctioning vehicle subsystems.

Section 9.14 describes one place a manufacturer can put those controls:

> Android Automotive devices are expected to exchange data with critical vehicle subsystems by using the vehicle HAL to send and receive messages over vehicle networks such as CAN bus. The data exchange can be secured by implementing security features below the Android framework layers to prevent malicious or unintentional interaction with these subsystems.[^27]

The requirements are to filter messages from Android's vehicle subsystems and watch for denial of service. An allowlist is one example, not a required design. Google's vehicle system isolation guide also describes what the VHAL can do:[^2]

> Vehicle HAL level. Allows for an additional layer of protection and assurance that messages sent to vehicle subsystems originate from a legitimate source. Can also be used to rate limit messages, preventing malicious apps from flooding the CAN bus and potentially interfering with vehicle subsystems.

The reference VHAL's `PendingRequestPool` limits how many requests a client can have outstanding at once. That limit doesn't set a rate for messages on the CAN bus. A manufacturer could enforce a rate limit in the VHAL or in a separate gateway.

## Closing

The difference between 18 names and 19 was `car_service`. I'd waited for `sys.boot_completed`, but that told me nothing about registration. CarService first had to connect to the VHAL and initialize its services.

From an attacker's perspective, the next question is what a particular caller can do. My test program got a Binder reference for `power`, but reading and changing a power policy require different permissions. The answer depends on the caller's UID, its SELinux domain, and the checks in each method.

Data flows both ways. Android uses input from the VHAL to determine the driving state. I saw it go from parked to idling to moving. When I checked the main display in the moving state, it required distraction-optimized activities.

In the other direction, I changed the front-left temperature setting from 17°C to 24°C and read 24°C back from the VHAL. That confirmed the new setting on the emulator. It didn't tell me how a physical climate control unit would respond.

Thanks for reading.

[^1]: [What is Android Automotive?](https://source.android.com/docs/automotive/start/what_automotive)
[^2]: [Vehicle system isolation](https://source.android.com/docs/automotive/security/vehicle_system_isolation)
[^3]: [Context reference](https://developer.android.com/reference/android/content/Context#CONTEXT_IGNORE_SECURITY)
[^4]: [AIDL for HALs](https://source.android.com/docs/core/architecture/aidl/aidl-hals)
[^5]: [`<service>` manifest documentation](https://developer.android.com/guide/topics/manifest/service-element)
[^6]: [R.attr#singleUser](https://developer.android.com/reference/android/R.attr#singleUser)
[^7]: [Build multiuser-aware apps](https://source.android.com/docs/devices/admin/multiuser-apps)
[^8]: [VHAL property configurations](https://source.android.com/docs/automotive/vhal/property-configuration)
[^9]: [Vehicle HAL (VHAL) overview](https://source.android.com/docs/automotive/vhal)
[^10]: [AIDL VHAL interface](https://source.android.com/docs/automotive/vhal/vhal-interface)
[^11]: [Reference implementation](https://source.android.com/docs/automotive/vhal/reference-implementation)
[^12]: [Use VHAL with the native client](https://source.android.com/docs/automotive/vhal/native-client)
[^13]: [Debug VHAL](https://source.android.com/docs/automotive/vhal/vhal_debug)
[^14]: [Watchdog overview](https://source.android.com/docs/automotive/watchdog)
[^15]: [Power policy](https://source.android.com/docs/automotive/power/power_policy)
[^16]: [Android Automotive 26Q2](https://source.android.com/docs/automotive/start/releases/aaos-26q2), [Migrate to Camera2](https://source.android.com/docs/automotive/camera/acs/camera2-migration)
[^17]: [Set up remote access](https://source.android.com/docs/automotive/remote_access)
[^18]: [Support multiple users](https://source.android.com/docs/devices/admin/multi-user)
[^19]: [Multi-user support](https://source.android.com/docs/automotive/users_accounts/multi_user)
[^20]: [Foreground and background user system handling](https://source.android.com/docs/automotive/users_accounts/user_system)
[^21]: [Multi-Display Communications](https://source.android.com/docs/automotive/displays/multi-display-comms-api)
[^22]: [User HAL](https://source.android.com/docs/automotive/users_accounts/user_hal)
[^23]: [Car UX Restrictions rules](https://source.android.com/docs/automotive/driver_distraction/car_uxr)
[^24]: [Distraction-optimized guidelines](https://source.android.com/docs/automotive/driver_distraction/guidelines)
[^25]: [Power management](https://source.android.com/docs/automotive/power/power)
[^26]: [Garage Mode](https://source.android.com/docs/automotive/power/garage_mode)
[^27]: [Android 17 CDD](https://source.android.com/docs/compatibility/17/android-17-cdd)
