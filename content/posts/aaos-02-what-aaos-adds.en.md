![AAOS Teardown #2 What AAOS Adds to Android](/blog/aaos-explainer/aaos_teardown_2.webp)

Hi, I'm Gnosis, a researcher at Out of Bounds. This is the second post in the AAOS Teardown series.

I ran the vehicle and phone emulators side by side and compared their lists of Binder services. The first time I counted, 18 service names appeared only on the vehicle emulator.

CarService, the service at the heart of AAOS, was missing.

I'd waited for Android to report that it had finished booting before collecting the list. When I checked again, `car_service` was there. When does CarService start, and what has to happen before it can register with the service manager?

That question led me to the components AAOS adds to Android. I compared what I saw on the Android 15 x86_64 SDK automotive emulator with the source at `android-automotiveos-15.0.0_lts5`.

---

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

### How Closely Does the Emulator Match the AOSP Source?

[AAOS releases](https://source.android.com/docs/automotive/start/releases) are named by year and quarter. For example, 26Q2 is the Android 17-based release for the second quarter of 2026. AOSP also maintains separate long-term support branches for automotive devices.

My vehicle emulator runs Android 15 with a security patch level of 2025-12-05. I chose the AOSP tag `android-automotiveos-15.0.0_lts5` as a reference because it has the same patch level. I'll call it lts5 from here on.

Did the code running on the emulator match lts5, too?

I pulled CarService and its related libraries from the emulator, decompiled them, and compared the method names and string constants in 11 classes against the lts5 source. I found no differences in 7 of the classes. The other 4 contained code I didn't find in lts5.

| Class | What differed on the emulator |
| --- | --- |
| `CarPackageManagerService` | The check for whether to block a screen while driving runs through the `onActivityCameOnTop` callback in lts5. On the emulator, it runs through task event handlers such as `handleTaskAppeared`. |
| `CarActivityService` | Two additional methods, `notifyTaskAppeared` and `notifyTaskInfoChanged`, report when a task appears or its information changes. |
| `CarUserService` | When `supportsSecurePassengerUsers()` returns true, the service checks storage for users with a screen lock. If the storage is unlocked, it locks it again before starting the user. |
| `CarMediaService` | It skips the call to `setPrimaryMediaSource` when the media source is `null`. |

The Android version and security patch level matched, but the code differed. I used lts5 to follow the implementation and checked the relevant code on the emulator to explain the behavior I observed.

### Is AAOS a Fork of Android?

Here's how Google describes AAOS[^1]:

> Android Automotive is Android. Android Automotive is not a fork or parallel development of Android. It is the same codebase and lives in the same repository as the Android shipped on phones, tablets, etc.

AAOS isn't a fork of Android. It shares the same codebase as Android on phones and tablets.

Does that mean a vulnerability found on a phone also affects AAOS?

The first question is where the code comes from.

| Code origin | Examples |
| --- | --- |
| Shared Android code | Bluetooth stack, media framework, kernel |
| AAOS additions | CarService, CarSettings, vehicle-specific system services |
| Manufacturer implementations | The manufacturer's VHAL implementation, apps, and services |

A vulnerability in shared Android code can affect AAOS, too. Whether it affects a particular vehicle depends on the code version, build configuration, and input path in that vehicle's software image. As I saw when I compared CarService with lts5, the Android version and patch level can match even when the implementations differ.

Where the code comes from doesn't tell you which security bulletin will list the fix. The [AAOS security bulletins](https://source.android.com/docs/security/bulletin/aaos) supplement the general Android Security Bulletins. Google lists vehicle manufacturers and SoC vendors alongside AOSP and the upstream Linux kernel as possible sources of AAOS patches.

Let's look at the vehicle emulator to see which components AAOS adds to Android.

---

## Vehicle Components

The name I was looking for in the list of Binder services was `car_service`. Is that also the name of the process that runs CarService?

I filtered the output of `ps` on the vehicle emulator to show vehicle-related processes. The two columns to watch are `PPID` (parent process ID) and `NAME`.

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

There's no `car_service` in the `NAME` column. Instead, `com.android.car` appears twice: once for user 0 (UID 1000) and once for user 10 (UID 1001000). The process for user 0 runs CarService. `car_service` is the name CarService registers with the Binder service manager, not the name of the process.

The `PPID` column splits the list into two groups:

- **PPID 1 (`init`)**: `init` launched native daemons such as `carwatchdogd`, `carpowerpolicyd`, and `evsmanagerd`, along with vehicle HALs including the VHAL.
- **PPID 418 (`zygote`)**: `zygote` forked both `com.android.car` processes, CarSettings, and the vehicle launcher.

When an app reads a vehicle property, which of these processes handle the request?

Suppose an app reads the temperature set for the front-left seat. Two processes in the `ps` output handle the request: CarService (PID 1229) and the Vehicle Hardware Abstraction Layer (VHAL, PID 218).

```text
App process (CarPropertyManager)
    ↓ Binder
com.android.car (user 0, PID 1229)
    CarPropertyService inside CarService
    ↓ Binder
VHAL process (PID 218)
    Property value held in memory
```

`CarPropertyManager` is part of the `android.car` library and runs in the app process. Despite the similar name, `CarPropertyService` runs in the `com.android.car` process for user 0. The request crosses two process boundaries over Binder: first from the app to CarService, then from CarService to the VHAL.

On this emulator, the VHAL returns a value it holds in memory. In a production vehicle, the manufacturer implements the VHAL. How it connects to the vehicle network varies by model. It might go through a gateway or a microcontroller (MCU), for example.

AAOS also uses Android's media, networking, and Bluetooth services, sometimes with additional controls for the vehicle. For example, `CarAudioService` inside CarService [organizes output devices into volume groups within each audio zone](https://source.android.com/docs/automotive/audio/volume-management).

Google's AAOS training material shows the shared Android services and the vehicle-specific services side by side.

![Car Framework: vehicle components in the Android stack](/blog/aaos-explainer/carfw-s06.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 6, "Car Framework." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

The left column shows the familiar Android stack: apps, Android APIs, System Server, and HALs. The right column adds vehicle apps, Car APIs, Car Service, the Vehicle HAL, and Car Watchdog. The small box between the columns is `CarServiceHelperService`, the component in `system_server` that starts CarService.

The figure puts System Server and Car Service in the same “Privileged” layer. On the emulator, both ran as UID 1000. What the figure leaves out is the SELinux domain. This device's policy permits direct Binder calls to the VHAL from CarService's `carservice_app` domain but not from `system_app`, the domain CarSettings runs in.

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

For the temperature setting, does the app have permission to read it? Does the property itself support reads? CarService checks the app's permission. The reference VHAL checks the access settings for the property and area.

---

## CarService Startup and Structure

To find out why `car_service` was missing from my first list, I traced startup from the moment `system_server` starts CarService to the point where its name appears in the service manager.

### The component that starts CarService

CarService does not start itself. During boot, `CarServiceHelperService` inside system_server binds to it with `bindService`, which starts it.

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

It binds as user 0 using the action `android.car.ICar` and package `com.android.car`. Because it specifies `BIND_AUTO_CREATE`, the service is created if it is not already running. The device shows the same behavior.

```text
$ dumpsys activity services com.android.car
  * ServiceRecord{e8fe3dd u0 com.android.car/.CarService c:android}
    intent={act=android.car.ICar pkg=com.android.car}
    app=ProcessRecord{49f8b52 1229:com.android.car/1000}
```

`c:` displays the package field for the package that most recently started or bound the service (`mRecentCallingPackage`). The entire line is cached the first time `toString()` is called, however. Because this field is filled when the service is first requested, the cached value is `android`, meaning system_server, the first requester. Elsewhere in the same dump, `recentCallingPackage=` shows the current value, `com.android.systemui`. The public training material [Car Framework Core](https://source.android.com/docs/automotive/car-framework-core) (PDF) shows the same sequence.

> Car Service is launched by System Server via CarServiceHelperService during the device boot phase.

![Car Service Inter-Process Communication: CarServiceHelperService and CarService](/blog/aaos-explainer/carfw-s12.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 12, "Communication between Car Service and System Server." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

The left side, step 1, is the completed bind: `onServiceConnected` receives the ICar Binder. The right side, step 2, calls methods from `ICar.aidl` through that Binder. The `bindToCarService` code and `c:android` in the dump correspond to the left side. The figure showing an app connecting to CarService, on page 11 of the same material, has the same structure with only the box name changed to `Car.java`.

Once connected, system_server calls `ICar.setSystemServerConnections`, method 0 of ICar, and passes its helper object. This method is part of the same `ICar` interface received by every app, so CarService blocks other callers inside the method.

```java
// packages/services/Car/service/src/com/android/car/ICarImpl.java
    public void setSystemServerConnections(ICarServiceHelper carServiceHelper,
            ICarResultReceiver resultReceiver) {
        ...
            assertCallingFromSystemProcess();
            mCarServiceHelperWrapper.setCarServiceHelper(carServiceHelper);
```

This is a concrete example of the rule that each callee method performs its own check. Methods intended for system_server and methods intended for apps are mixed in the same interface, and this one line distinguishes them. In lts5, this function checks only whether the caller UID is exactly `Process.SYSTEM_UID` (1000): `if (uid != Process.SYSTEM_UID) throw new SecurityException("Only allowed from system")`. Every user-0 process running as UID 1000 therefore passes, not just system_server; a system-UID app running as user 10, with UID 1001000, such as CarSettings, fails.

### Built-in and updatable packages

The `CarService` class in the `com.android.car` package is a shell.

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

Here, 31 is the configured maximum number of Binder threads. When I counted in Part 1, system_server had 32 Binder threads, but that was a count of threads actually running, so the two numbers measure different things.

When the parent class, `ServiceProxy`, starts, it loads the real implementation class, `CarServiceImpl`, from another package.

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

`UpdatablePackageContext.create` selects the package from which to load it.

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

Read in order, it obtains the package name from the `ro.android.car.carservice.package` system property, verifies that the package is a system app, and loads the package's code into its own process. The device values are:

```text
$ getprop ro.android.car.carservice.package
com.android.car.updatable
$ pm path com.android.car
package:/system/priv-app/CarService/CarService.apk
$ pm path com.android.car.updatable
package:/system/priv-app/CarServiceUpdatableNonModule/CarServiceUpdatableNonModule.apk
```

The two packages use different signing keys (`b4addb29` versus `d7f1f224`). `com.android.car.updatable` is a package with its own UID, 10168, yet its code runs inside a system-UID process. The trust judgment is exactly the one in the source comment: "UID is different but ok as the package is trustable system app." The check visible in the loader itself is the system-app state. Trust in that state depends on the original package protected by Verified Boot and on package-manager installation and update checks. Updates are subject to signing compatibility, including permitted key rotation, and installation policy. The loader therefore does not accept arbitrary normal-app code.

The Android reference describes the flag used here as follows.

> CONTEXT_IGNORE_SECURITY: ignore any security restrictions on the Context being requested, allowing it to always be loaded. For use with CONTEXT_INCLUDE_CODE to allow code to be loaded into a process even when it isn't safe to do so. Use with extreme care!

With `CONTEXT_INCLUDE_CODE` alone, loading another package's code into the current process is subject to a security restriction and raises `SecurityException` if it is unsafe. `CONTEXT_IGNORE_SECURITY` disables that restriction. A system-UID process is using a flag documented with "Use with extreme care!"; the substitute safeguard is the `isSystemApp() || isUpdatedSystemApp()` check above.[^3]

The structure also reveals something not visible from the AAOS documentation alone. The security document quoted earlier says that CarService is updated only through OTA or USB and cannot be sideloaded. The code accepts not only the original package on the system partition but also `isUpdatedSystemApp()`: an update APK installed over a system app. Such an update APK must still pass signing compatibility against the original key (`d7f1f224`) and installation policy. When I actually installed the device's own `CarServiceUpdatableNonModule.apk`, signed with the same key, as an update with `adb install`, it was accepted, and after CarService restarted it loaded its implementation from the update under `/data/app` instead of the system partition. Without going through OTA, an APK signed with the same key replaces the CarService implementation. This worked because the emulator build is signed with the public test keys; on a production car the manufacturer's signing key would be required.

In practical terms, analyzing CarService code requires examining `CarServiceUpdatableNonModule.apk`, not `CarService.apk`. The latter contains only the shell.

### Registration order

The real implementation's `CarServiceImpl.onCreate` performs the following work.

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

This explains the missing entry. `sys.boot_completed=1` tells me Android has finished booting. CarService sets `boot.car_service_created` to `1` only after it connects to the VHAL, initializes its internal services, and registers `car_service`.

A list collected between those two signals can still be missing `car_service`. When I compared the lists again, the number of names unique to the vehicle emulator had gone from 18 to 19. The only addition was `car_service`.

Registration also comes last in Google's startup diagram.

![Car Service startup sequence](/blog/aaos-explainer/carfw-s16.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 16, "Car Service." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

“Car Service Start” corresponds to the bind request from `CarServiceHelperService`. “Register to Service Manager” corresponds to the call to `addService`.

The slide says, “Car Service runs as 'com.android.car' process and is highly privileged.” It also says, “All permission checks for Car APIs are performed in Car Service.”

The code's `mVehicle.linkToDeath(mVehicleDeathRecipient)` registers to receive a notification if the VHAL process dies. The next events are shown by the training material's crash-recovery slide.

![Car Service Crash Recovery](/blog/aaos-explainer/carfw-s18.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 18, "Car Service Crash Recovery." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

According to "In the event that the vehicle HAL crashes, Car Service finishes and restarts." and "By default, all clients of Car Services are killed as there is no guarantee that an app will function properly after Car Service is restarted," a VHAL crash causes CarService to terminate itself and restart, and connected clients are also terminated by default.

This recovery design means a VHAL or CarService crash can also affect the availability of connected apps. I did not actually kill CarService, however, so I did not verify the set of apps terminated on this image or the recovery time. The memory layout after restart also requires separate measurement. If the process is recreated from the same zygote, the mappings inherited from zygote should remain stable, but the process whose mappings were actually compared across a restart is the Bluetooth app.

### The carservice_app domain

The `name=com.android.car` rule in `seapp_contexts` places both processes in the `carservice_app` domain. The source policy for the domain begins as follows.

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

`hal_client_domain(A, B)` is a macro that makes domain A a client of HAL B. The Android AIDL HAL documentation gives an example of the permissions produced by this macro pairing.

```text
 public/hal_foo.te:
 // allow binder connection from client to server
 binder_call(hal_foo_client, hal_foo_server)
 // allow client to find the service, allow server to register the service
 hal_attribute_service(hal_foo, hal_foo_service)
```

It permits Binder calls from the client set (`hal_foo_client`) to the server set (`hal_foo_server`), permits clients to find the service, and permits servers to register it.[^4] As this shows, find and call are permitted by separate rules. The single line `hal_client_domain(carservice_app, hal_vehicle)` is therefore the source of CarService's permission to send Binder calls to the VHAL. The AAOS native VHAL client documentation instructs a new daemon to use the same line, `hal_client_domain(my_native_daemon, hal_vehicle)`, when making it a VHAL client. The policy for CarSettings' `system_app` domain has no such line. Expanding the device policy likewise shows find and call allowed for `carservice_app`, but the call denied for `system_app`. Whether a process can call the VHAL directly is decided by its SELinux domain, not its UID.

---

## The CarService Binder Interface

Having established how CarService starts and is assembled, I now examine how an app connects and which Binder object it receives.

### Access conditions for car_service

CarService is declared in the manifest as follows.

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

It has `exported="true"` and no `android:permission` attribute. The Android manifest documentation makes the meaning of the two attributes explicit.

> android:exported — Whether components of other applications can invoke the service or interact with it. It's "true" if they can, and "false" if not.
>
> android:permission — If this attribute isn't set, the permission set by the `<application>` element's permission attribute applies to the service. If neither attribute is set, the service isn't protected by a permission.

Both conditions apply to CarService: other apps may bind to it, and binding requires no permission.[^5]

`singleUser="true"` means that even with multiple users, only one instance exists under user 0 and all users share it. The Android reference documentation for this attribute, however, says:

> Enabling single user mode forces "exported" of the component to be false, to help avoid introducing multi-user security bugs. This feature is only available to applications built in to the system image; you must hold the permission INTERACT_ACROSS_USERS in order to use this feature.

If the documentation described the implementation here, CarService would not be exported. The actual behavior differs. When `android:exported` is present, the lts5 manifest parser (`frameworks/base/core/java/com/android/internal/pm/pkg/component/ParsedServiceUtils.java`) uses that value directly (`service.setExported(sa.getBoolean(R.styleable.AndroidManifestService_exported, ...))`); `singleUser` merely enables `FLAG_SINGLE_USER`. There is no code in this parser that disables exported because of singleUser. The client list below, which includes a normal app under user 10, also proves that export remains enabled. When an ordinary app in user 10 actually bound to CarService with `bindService`, the connection succeeded and returned the `android.car.ICar` interface. `singleUser` does not block external binds. The documentation, manifest, parser, and live client list all have to be read together.[^6]

The app-side library, `Car.java` in `car-lib`, first looks up `car_service` in the service manager. If that fails, it binds with the action above. Both paths return the same object, `ICarImpl`. The processes connected to CarService on this emulator include:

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

The input-method app on the final line runs in the `untrusted_app` domain in the device's `ps` output (`u:r:untrusted_app:s0:c217,c256,c522,c768`). A normal app is therefore an actual CarService client. The door is open; each method inside decides what operation it will perform. The startup-sequence slide discussed earlier describes the same design by saying all Car API permission checks occur inside CarService.

### Internal services in one process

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

I counted 38 internal services in CarService. They are Java objects in one process, responsible for properties, power, users, audio, Bluetooth, the instrument cluster, diagnostics, device policy, and more. One of them is `CarDevicePolicyService`, the service associated with CVE-2025-26418.

An app passes a name to `ICar.getCarService("name")` and gets a Binder reference back. Names and objects don't map one to one. The `switch` in `ICarImpl.getCarService` has 37 explicit cases. Depending on the feature configuration, the `default` branch also handles `car_wifi_service` (`persistApSettings`), `car_display_compat_service`, and experimental feature names.

The Car Framework Core figure labels the `ICar.getCarService("class")` step with "Checks client permission," suggesting a permission check when the service object is handed out. The actual `switch` checks only some names.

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

Diagnostics, navigation, the instrument cluster (`cluster_service`, disabled on this emulator), VMS, and test services check permissions before returning the object. Property, power, and package services return it without a check. The HVAC, cabin, vehicle information, sensor, and vendor-extension names all return the same `CarPropertyService` object. To check this, I wrote a short Java experiment program that obtains a Binder object from `car_service` and sends requests to that object, and ran it from a root shell under a different UID. Even under the UID of a TTS app with no vehicle permissions, I obtained the property-service object; the read and write methods then denied the calls. The experiment process was in the `su` SELinux domain.

The training material draws this relationship across the app process and CarService process.

![Car Service and Car Managers](/blog/aaos-explainer/carfw-s08.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 8, "Car Service and Car Managers." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

Above the dashed line, in the "Client App Process," are `Car` and `CarXYZManager`. Below it, in the "Car Service Process," are `ICarImpl`, `CarXYZService`, `XYZHALService`, and `VehicleHal`. Only two arrows cross the process boundary: the `ICar Binder` and `ICarXYZService Binder`. The object returned by `getCarService("property")` is the `ICarXYZService Binder`, specifically `ICarProperty`; the `XYZHALService` beneath it is `PropertyHalService`. Page 10 of the same material emphasizes this separately: "Important Note: Every service within Car Service is not a separate process, but a separate object within the Car Service process."

If an attacker gains code execution in any one of these services, they obtain the identity of the entire CarService process: the system UID and `carservice_app` domain. There is no process boundary between the services. Manager classes visible on the app side, such as `CarPropertyManager` and `CarAudioManager`, are only client code running inside the app process. The boundary is the subsequent Binder call, not the manager.

### Service map

I measured which objects the `switch` statement returns to a UID with no vehicle permissions. I ran the same experiment program under the TTS app UID, 1010218, and sent `getCarService(name)` once per name. The process again ran in the `su` domain, so the results below reflect the UID-dependent decision. I tested 36 of the 37 case names. I sent the remaining one, `experimental_car_keyguard_service`, and the two default-branch names separately from an app with no permissions: `car_wifi_service` returned a Binder object, while `experimental_car_keyguard_service` and `car_display_compat_service` returned `null`, the same as a nonexistent name. The results for the 36 tested names split into three groups.

| Result | Names |
| --- | --- |
| Names returning a Binder reference (24) | `audio`, `app_focus`, `package`, `power`, `cabin`, `hvac`, `info`, `property`, `sensor`, `vendor_extension`, `projection`, `uxrestriction`, `car_media`, `car_occupant_zone_service`, `car_bugreport`, `car_user_service`, `car_watchdog`, `car_performance`, `android.car.input`, `car_device_policy_service`, `cluster_home_service`, `car_evs_service`, `car_telemetry_service`, `car_activity_service` |
| `SecurityException` (7) | `diagnostic` (`CAR_DIAGNOSTICS`, etc.), `car_navigation_service` (`CAR_NAVIGATION_MANAGER`), `vehicle_map_service`, `vehicle_map_subscriber_service` (VMS permissions), `car-service-test`, `storage_monitoring`, `drivingstate` (`CAR_DRIVING_STATE`) |
| `null` (5, feature disabled) | `cluster_service`, `occupant_awareness`, `car_occupant_connection_service`, `car_remote_device_service`, `car_remote_access_service` |

The `null` results come from the `mFeatureController.isFeatureEnabled(serviceName)` check on the first line of `getCarService`. These features are disabled on this emulator but may be enabled on a real vehicle, as with remote access. I received a Binder reference for 24 names. Six of them (`cabin`, `hvac`, `info`, `property`, `sensor`, and `vendor_extension`) refer to the same `CarPropertyService`. The count is of names, not distinct objects. Whether a method runs depends on its permission and argument checks. The power service, for example, differs from method to method.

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

I checked the protection levels in the device's `pm list permissions -g -f` output. `READ_CAR_POWER_POLICY` is normal, so an app that merely declares it in its manifest can read the current power policy.

The other direction (how each service reaches the VHAL) is visible in the `ICarImpl` constructor. `VehicleHal` contains nine internal HAL services that divide properties by purpose (`mAllServices` in `VehicleHal.java`), and `ICarImpl` passes them to the corresponding CarService services.

| Service inside VehicleHal | CarService service using it | Example VHAL properties handled |
| --- | --- | --- |
| `PropertyHalService` | `CarPropertyService` | General properties such as HVAC, doors, windows, and speed |
| `PowerHalService` | `CarPowerManagementService`, `CarRemoteAccessService` | `AP_POWER_STATE_REQ/REPORT`, brightness |
| `UserHalService` | `CarUserService` | `INITIAL_USER_INFO`, `SWITCH_USER`, `CREATE_USER`, etc. |
| `InputHalService` | `CarInputService` | Hardware keys and rotary input |
| `DiagnosticHalService` | `CarDiagnosticService` | OBD2 diagnostic frames |
| `ClusterHalService` | `ClusterHomeService` | Instrument-cluster display control |
| `EvsHalService` | `CarEvsService` | Rear-view camera requests |
| `VmsHalService` | (not passed directly by `ICarImpl`) | Vehicle Map Service messages |
| `TimeHalService` | (not passed directly by `ICarImpl`) | Vehicle time |

When `CarPropertyService` handles general properties, its check is based on the per-property permission table, `CarSvcProps.json`. The other services do not use that table; like the power service above, they make individual `assertPermission` calls in each method. The permission-checking mechanism thus differs among services even when they ultimately reach the same VHAL. Because the table reflects only the wiring in the `ICarImpl` constructor, it does not include paths that reach the VHAL indirectly through another service. One example is `CarDrivingStateService`, which subscribes to speed and gear through `CarPropertyService`.

### CarPerUserService

The earlier `ps` output showed one `com.android.car` process under user 0, UID 1000, and another under user 10, UID 1001000. The user-10 process is `CarPerUserService`.

```text
  * ServiceRecord{2d1f74a u10 com.android.car/.CarPerUserService c:com.android.car}
```

`c:com.android.car` means the user-0 CarService was the first requester that started this service. The manifest declares `exported="false"`, so other apps cannot bind to it. Its implementation has a short job list.

```java
// packages/services/Car/service/src/com/android/car/CarPerUserServiceImpl.java
    public void onCreate() {
        ...
        mCarPerUserServiceBinder = new CarPerUserServiceBinder();
        mCarBluetoothUserService = new CarBluetoothUserService(this);
        mLocationManagerProxy = new LocationManagerProxy(this);
```

It performs work that must run "as the current driver user," such as Bluetooth profile connections and location-related operations, on behalf of the user-0 CarService. The reason is stated directly in the Car Framework Core material.

> Car Service (com.android.car) runs as user 0 and can serve all users regardless of user switching.
>
> Another version (CarPerUserService) runs for user 10+. This is because Bluetooth and LocationManager only work for the current user.

Android's multi-user application documentation gives an example in which a component in the user's process calls a `singleUser` component in user 0.

> You might need to create proxy components that run in the user's process that then access the singleUser component in user 0.[^7]

CarService uses the opposite direction: its singleUser service in user 0 starts a helper service in user 10 and delegates operations that must run in the current user's context.

---

## VHAL

The VHAL, or Vehicle Hardware Abstraction Layer, is the interface that presents vehicle signals to Android. It handles signals such as speed, gear, HVAC temperature, and door locks as units called properties.

### Property structure

The complete property configuration known to CarService is available through `cmd car_service get-carpropertyconfig`. This emulator exposes 273 properties: 257 system properties and 16 vendor properties. One target HVAC temperature property looks like this.

```text
Property:HVAC_TEMPERATURE_SET(0x15600503), group:SYSTEM(0x10000000), areaType:SEAT(0x5000000), valueType:FLOAT(0x600000),
    access:READ_WRITE(0x3), changeMode:ON_CHANGE(0x1), configArray:[160, 280, 5, 608, 824, 9], ...
        areaId:ROW_1_LEFT(0x1), access:READ_WRITE(0x3), f min:16.000000, f max:28.000000, ...
        areaId:ROW_1_RIGHT(0x4), access:READ_WRITE(0x3), f min:16.000000, f max:28.000000, ...
        areaId:ROW_2_LEFT(0x10), ...
        areaId:ROW_2_RIGHT(0x40), ...
        areaId:ROW_2_CENTER(0x20), ...
```

The property ID `0x15600503` is itself a bit field. The output has already decoded it.

- Group `SYSTEM`, `0x10000000`: this is a standard property defined by Android. Manufacturer-defined properties use the `VENDOR` group, `0x20000000`.
- Area type `SEAT`, `0x05000000`: the property has separate values per seat. That is why five seat areas appear below it: front-left, front-right, rear-left, rear-right, and rear-center.
- Value type `FLOAT`, `0x00600000`: its value is a floating-point number.
- `0x0503`: the unique number assigned to this property.

The AAOS VHAL property-configuration documentation defines this structure.

> The property ID is constructed using bit-or of the following fields (right to left):
>
> 16 bits: A unique ID from range 0x0100 - 0xffff.
>
> 8 bits: Property types which defines the type for the property.
>
> 4 bits: Area types.
>
> 4 bits: VehiclePropertyGroup This is either SYSTEM (0x10000000) or VENDOR (0x20000000).

From right to left, these are the 16-bit unique ID, the 8-bit data type, the 4-bit area type, and the 4-bit group. The documentation's example is `INFO_VIN (0x11100100) = 0x00000100 | STRING (0x00100000) | GLOBAL (0x01000000) | SYSTEM (0x10000000)`. The same page provides the value-type table, from STRING `0x00100000` through MIXED `0x00e00000`, so the value format can be derived from the ID alone.[^8]

The remaining fields also carry meaning. `access` says whether the property can be read or written. `changeMode:ON_CHANGE` means an event is emitted only when the value changes, while continuously changing values such as speed use CONTINUOUS. The documentation defines the modes as: "STATIC means the property value never changes after a system boot. ON_CHANGE means the VHAL must report when the value changes. CONTINUOUS means the property value changes continuously and VHAL must report based on the subscription sample rate." Each area has a minimum and maximum, here 16 to 28 degrees. According to the documentation, this is a static range established at boot: "Optional minimum and maximum value for Float type properties at boot time." The VHAL configuration file determines the initial value. The emulator VHAL reads `/vendor/etc/automotive/vhalconfig/DefaultProperties.json`, where this property's default is `17.0`.

### Between CarService and the VHAL

At startup, CarService selects which VHAL to use.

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

It looks first for the AIDL VHAL, `android.hardware.automotive.vehicle.IVehicle/default`, then falls back to the older HIDL form if none is found. This matches the VHAL overview.

> In Android 13 and higher, VHAL migrated to AIDL at IVehicle.aidl. In Android 12 and lower, VHAL is defined with HIDL language in IVehicle.hal.
>
> CarService and Android native components support HIDL and AIDL backend and prefer the AIDL backend when it's available.[^9]

The version table in the VHAL interface documentation identifies V3 as the latest VHAL for Android 15. This matches `<version>3</version>` in the device's vendor manifest. Android 16 adds four methods in V4.[^10]

On userdebug or eng builds, the presence of a particular enable file makes CarService substitute its internal fake VHAL, `FakeVehicleStub`. Production user builds do not take this branch. This CarService-side fake VHAL does not appear in the VHAL documentation I read. The fake implementation described there is the VHAL-side `FakeVehicleHardware` discussed below.

From the VHAL side, a value has the following structure. This is a VHAL debug dump from a root shell.

```text
$ dumpsys android.hardware.automotive.vehicle.IVehicle/default --get 0x15600503
1-0: VehiclePropValue{timestamp: 148197881556, areaId: 1, prop: 358614275, status: AVAILABLE, value: RawPropValues{int32Values: [], floatValues: [24.000000], int64Values: [], byteValues: [], stringValue: }}
1-1: VehiclePropValue{timestamp: 15414553063, areaId: 4, prop: 358614275, status: AVAILABLE, value: RawPropValues{int32Values: [], floatValues: [17.000000], ...}}
...
```

A property ID, 358614275 or `0x15600503`, an area, a status, and arrays for each possible data type (`int32Values`, `floatValues`, `int64Values`, `byteValues`, and `stringValue`) form one unit. The front-left value in area 1 is 24.0 because I wrote the HVAC temperature with the experiment program. A list of these units crosses Binder as the AIDL type `VehiclePropValues`. If it is large, it is carried in a shared-memory file through a mechanism named `LargeParcelable`. The interface documentation says:

> All structures named XXXs, such as VehiclePropConfigs, SetValueRequests, and VehiclePropValues are called LargeParcelable (or, StableLargeParcelable). Each represents a list of values used to pass large data that might exceed binder limitations (4KB in the LargeParcelable library implementation) across binder boundaries.

Small lists are carried directly in `payloads`; once they exceed 4 KB, they are serialized into `sharedMemoryFd`, a shared-memory file descriptor. The same documentation says that `maxSharedMemoryFileCount` on `subscribe` is unused. CarService still passes `2` (`mAidlVehicle.subscribe(this, options, /* maxSharedMemoryFileCount= */ 2)`), while the reference implementation ignores the argument with `[[maybe_unused]]`. The documentation and reference implementation agree, while CarService continues to pass an unused value.

### Setting and events: both directions

In the downward direction, CarService reads and writes values through the VHAL's `getValues` and `setValues`. In the upward direction, the VHAL notifies CarService about property changes. It invokes the callback CarService previously registered with `subscribe`.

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

It reconstructs the VHAL data from shared memory (`reconstructStableAIDLParcelable`), converts each item to the internal representation, and sends the list upward. The interface documentation calls this callback "Callback for reporting property update events" and says, for `sharedMemoryFileCount`, "SharedMemoryFileCount is always 0." Even so, CarService retains code to handle a shared-memory payload. This code runs under the system UID inside CarService, making it an input path into CarService for an attacker who controls the VHAL or a lower vehicle-side implementation. The source shows that this reconstruction copies the entire shared memory region as-is into `Parcel.unmarshall` and leaves format checking to the target class's AIDL-generated `readFromParcel`. There is no separate check on the shared memory size or the size fields inside it.

### Caller checks in the reference VHAL

What does `checkWritePermission` in the reference VHAL check? Its helper, `checkPermissionHelper`, looks at both the property-wide configuration and the configuration for the requested area.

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

This function checks whether the `access` field in either the property configuration or the requested area's configuration permits writing. It does not check the Android permissions granted to the app's UID. By contrast, `checkDumpPermission` checks the caller UID directly for debug dumps.

```cpp
bool DefaultVehicleHal::checkDumpPermission() {
    uid_t uid = AIBinder_getCallingUid();
    return uid == AID_ROOT || uid == AID_SHELL || uid == AID_SYSTEM;
}
```

The wording of the documentation can therefore be misleading. The reference-implementation page lists this as one task performed by `DefaultVehicleHal`:

> Checks permissions. (See the checkReadPermission and checkWritePermission functions).

Here, “permissions” refers to the `access` settings for the property and area, not the caller's Android permissions. The same page explains that the lower `FakeVehicleHardware` "uses an in-memory map to store property value and does not communicate with an actual vehicle bus" and directs manufacturers to replace it with vehicle-bus logic rather than use it unchanged.[^11]

The VHAL native-client documentation explains who can call the VHAL.

> Car Service is the only Java client for VHAL. For car apps, use the Car APIs (for example, CarPropertyManager) to access VHAL properties instead of directly communicating with the VHAL. In fact, SELinux blocks direct access.[^12]

The VHAL debugging page demonstrates debug dumps from a root environment with commands such as `adb root && adb shell dumpsys android.hardware.automotive.vehicle.IVehicle/default`. The code admits root, shell, and system UIDs, but SELinux must also permit the calling domain to invoke the VHAL. The shell domain and an ordinary `system_app` are blocked; `carservice_app` is allowed. The dumps in this post were run from a root shell on the userdebug build.[^13]

An application request mediated by CarService receives a vehicle-property permission check. A client that calls the VHAL directly does not pass through that check, but SELinux must allow its Binder call. In the device policy, 12 domains may find the VHAL service, and none of them is an ordinary app domain. An ordinary app cannot use this direct path.

### VHAL implementations by environment

- **Booted Android 15 x86_64 SDK automotive emulator**: the vendor emulator service (`android.hardware.automotive.vehicle@V3-emulator-service`) runs without seccomp under the `vehicle_network` UID, 1054. Its binary contains the names `EmulatedVehicleHardware` and `FakeVehicleHardware`. This is a reference-implementation family that holds values in memory, with no connection to a real vehicle.
- **26Q2 Cuttlefish**: the VHAL resides in a vendor APEX, a signed modular package, and communicates with a host gRPC server named `vhal_proxy_server`. During a boot attempt, I observed this host-side server terminate because it could not bind to the bridge address. This is the configuration described by the reference-implementation documentation: "Starting in Android 16, GRPCVehicleHardware provides another reference IVehicleHardware implementation ... The VHAL running on AAOS devices acts as a proxy that forwards requests to the remote server."
- **A real vehicle**: the manufacturer implements the VHAL for its own vehicle-communication system. The path from the VHAL to a vehicle microcontroller (MCU) or gateway differs by vehicle.

---

## Native Vehicle Daemons

These are the actual init configurations of the vehicle daemons started directly by init.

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

`user` and `group` set the daemon's UID and groups, while `capabilities` lists the Linux capabilities it retains. Their roles are:

- `carwatchdogd`, Car Watchdog, monitors whether other services respond and whether they consume excessive resources. The `readproc` group lets it read other processes' `/proc` information, and `SYS_NICE` lets it change scheduling priority. Its measured `CapEff` is `0x800000`, bit 23 or SYS_NICE. The documentation says, "The Watchdog module consists of a native daemon and a CarService component," and names "the health of the core services and vehicle hardware abstraction layer (VHAL) service" among its monitoring targets. It explicitly distinguishes this AAOS module from Watchdog in phone Android.[^14]
- `carpowerpolicyd` decides which components remain on or off in vehicle power states such as ignition on, parked, and parked maintenance. According to the documentation, power policy can be changed by the "VHAL, or system-privileged vendor services," so values from the VHAL also feed Android-side power decisions.[^15]
- `evsmanagerd`, the EVS manager, receives external camera feeds such as a rear-view camera and distributes them to multiple clients. The 26Q2 release page says: "Deprecated the Extended View System (EVS): Deprecated EVS APIs to reduce fragmentation and unify the camera API surface. OEMs should instead use the Camera2 APIs." The earlier Camera2 migration page still uses the future wording, "We plan to deprecate EVS APIs."[^16]

The `Seccomp` value in `/proc/<pid>/status` was `Seccomp: 0` for both `carwatchdogd` and `evsmanagerd`, so, like the VHAL, they ran without a seccomp system-call filter. `carpowerpolicyd` also showed `Seccomp: 0`. The PPID-1 side of the earlier process list contains vehicle HALs as well as these daemons: the EVS camera HAL, the vehicle-display proxy (`cardisplayproxyd`), the Controller Area Network (CAN) HAL (`hal_can_socketcan`), the emulator vehicle-bus HAL, the IVN HAL, and the remote-access HAL. When I checked, these HALs all showed `Seccomp: 0` as well; among native processes started by init, only the three media codec processes had a filter.

The In-Vehicle Network (IVN) HAL provides information about other Android devices on the vehicle's network. In the documentation's words, remote access "enables partners to remotely wake up Android in a vehicle to execute specific tasks": it wakes Android in a powered-off vehicle to perform work, and the manufacturer supplies the components outside Android ("Android doesn't define or provide implementation for non-Android components").[^17] Remote access, CAN, IVN, and the VHAL all use the `vehicle_network` UID. Their SELinux domains remain distinct despite the shared UID.

---

## Multiple Users and the User HAL

The vehicle uses user 0 as a headless system user and user 10 as the driver (`ro.fw.mu.headless_system_user=true`). On a phone, the Settings app runs as UID 1000 and the Bluetooth app as 1002; in the vehicle, they run under user 10 as 1001000 and 1001002.

Android documentation and AAOS documentation describe user 0 differently. In the general Android documentation, the system user is the person who first uses the device.

> System user: First user added to a device. The system user cannot be removed except by factory reset and is always running even when other users are in the foreground.[^18]

The same page separately defines a configuration in which no person uses user 0.

> Headless system user: First user added to a device if the device is configured to run in headless system user mode (by setting ro.fw.mu.headless_system_user=true). The headless system user always runs in the background, so such devices require additional foreground users to enable user interaction.

According to the AAOS documentation, vehicles use this configuration and place every actual driver in a secondary user.

> Headless system user. The headless system user runs in the background and hosts all system services. For Automotive, the system user isn't intended to be used, nor directly accessed, by a physical person. ... In Automotive, all regular users are secondary users.[^19]

The statement that all system services reside under user 0 matches CarService's placement there. Another AAOS page says the default maximum number of simultaneously running users is three: the system user, one foreground user, and one background user, configured by `config_multiuserMaxRunningUsers`.[^20]

The general Android multi-user documentation uses two names for the same property. Its user-type description says `ro.fw.mu.headless_system_user=true`, while its setup instructions say "Set ro.fw.headless_system_user to true." The name actually present on the device is the former.[^18]

This configuration interacts with CarService as follows. Because CarService declares `singleUser="true"`, it has one user-0 instance, and apps under user 10 also bind to that instance. The earlier client list includes user-10 apps such as the launcher (`u10a174`) and Settings (`u10s1000`) bound to the user-0 CarService. Android's multi-user application documentation describes the behavior this way:

> The system instantiates that component in the process running as user 0 only. Any requests to connect to that provider or service, or to broadcast to that receiver, from any user is routed to the process in user 0.[^7]

A normal app can cross the user boundary to this user-0 component because the service declared itself singleUser. In the opposite direction, directly accessing another user's data or service requires `INTERACT_ACROSS_USERS` or `INTERACT_ACROSS_USERS_FULL`. The same documentation gives their protection levels as signature|system and signature, respectively, but the values in lts5 `frameworks/base/core/res/AndroidManifest.xml` are `signature|privileged|development|role` and `signature|installer|module|role`. `development` means the shell can grant the permission with `pm grant` to an app that declares it in its manifest. CarService runs under the system UID, holds these permissions, and acts on behalf of every user. The documentation recommends that a singleUser component identify the invoking user by extracting the user handle from Binder calls with `UserHandle.getCallingUserId()`. This makes it important to determine whether CarService's user-related methods derive the user from the caller UID or trust a user number supplied as an argument.

```text
$ cmd user list
Users:
	UserInfo{0:Driver:813} running
	UserInfo{10:Driver:412} running
```

An occupant zone is the AAOS concept that ties this user arrangement to displays and input. The documentation says, "The concept of an occupant zone maps a user to a set of displays," and "Each occupant zone is assigned an Android user."[^21] In other words, each occupant zone is assigned a group of displays and one Android user. On this emulator, user 10 is assigned to the driver zone, zone 0, together with the main display and instrument-cluster display.

```text
$ dumpsys car_service --services CarOccupantZoneService
 zoneId=0 info=OccupantZoneInfo{zoneId=0 type=0 seat=1}
 zoneId=0 config={userId=10 displays={displayId=0 displayType=1}{displayId=3 displayType=2} audioZoneId=0}
hasDriverZone: true
```

In a multi-user, multi-display (MUMD) configuration that shows a separate user on the passenger display at the same time, there are multiple occupant zones. AAOS also provides an API for the same app to communicate across occupant zones.[^21] That creates a cross-user surface. This emulator has only the single driver zone, zone 0, shown above. The setting that enables MUMD (`config_multiuserVisibleBackgroundUsers`) is also off, so MUMD behavior could not be measured.

### User HAL

There is a path that asks the vehicle side which Android user should start at boot. This is the User HAL.

> INITIAL_USER_INFO (read/write). This property is called by the Android system to determine which Android user the system starts when the device boots or resumes from Suspend-to-RAM (STR). ... If the HAL doesn't respond, the default behavior is to execute after a timeout period (five seconds by default).[^22]

The same sequence appears in the training material.

![Boot User Initialization: asking the User HAL for the initial user](/blog/aaos-explainer/carfw-s27.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 27, "Boot User Initialization." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

The slide says, "During Car Service's initialization, Car Service queries the User HAL to determine the initial (boot) user." During initialization, CarService asks the User HAL for the initial user; if the HAL does not respond or the feature is unavailable, it starts the last active user. The User HAL is enabled on this emulator.

```text
$ dumpsys car_service --services CarUserService
Initial user: UserHandle{10}
User HAL: supported=true, timeout=15000ms
```

The 15-second timeout in this output differs from the documentation's default. CarService uses the system property `android.car.user_hal_timeout` when present and falls back to five seconds only when it is absent (`CarSystemProperties.getUserHalTimeout().orElse(5_000)` in `CarUserService`). When I read the property on this emulator, `/system/build.prop` set `android.car.user_hal_timeout=15000`, which is where the 15 seconds in the output comes from.

All related VHAL properties (`INITIAL_USER_INFO`, `SWITCH_USER`, `CREATE_USER`, `REMOVE_USER`, and `USER_IDENTIFICATION_ASSOCIATION`) appear in this emulator's VHAL property list. In the earlier service map, `CarUserService` uses `UserHalService` to handle them. Signals from the vehicle side therefore influence Android user selection, creation, and switching. An attacker controlling the vehicle side below the VHAL may be able to influence which user boots and whether a user is created or switched. These properties are absent from the general property permission table, `CarSvcProps.json`, because apps do not call them directly through CarService; they pass only between CarService and the VHAL.

---

## Driving State and UX Restrictions

A vehicle-specific control absent from phones is the restriction of on-screen interaction while driving. It blocks keyboard input, video, and complex settings screens while the vehicle is moving. Three services inside CarService work together. `CarDrivingStateService` determines the current driving state, `CarUxRestrictionsManagerService` selects restrictions for that state, and `CarPackageManagerService` decides whether the current activity is permitted under those restrictions. The training material summarizes this flow in one figure.

![UXRestriction Lifecycle: from driving state to screen blocking](/blog/aaos-explainer/carfw-s36.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 36, "UXRestriction Lifecycle: Type 2." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

> Car Service receives driving state changes from CarDrivingStateService. CarUXReService computes restrictions from the UXRe mapping config and the driving state. CarPackageManagerService determines if the current activity is distraction optimized. If the current activity is not distraction optimized, then an ActivityBlockingActivity is launched that blocks the offending activity.

Driving state is derived from vehicle signals. `CarDrivingStateService` subscribes to three required properties (speed, gear, and parking brake) and also subscribes to the optional ignition-state property, `IGNITION_STATE`, when available.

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

`isCarManualTransmissionTypeLocked()` treats a vehicle as having a manual transmission when PARK is absent from its supported-gear list. The rules in `inferDrivingStateLocked()` can be summarized as follows.

1. If the gear is PARK, the vehicle is parked.
2. In a manual-transmission vehicle whose supported gears do not include PARK, an engaged parking brake also means parked. In a vehicle that supports PARK, the parking brake is not used for this decision.
3. Otherwise, speed zero means idling and nonzero speed means moving. If the speed value is unavailable, ignition state LOCK, ACC, or OFF means parked; any other state is unknown.

A comment inside `inferDrivingStateLocked()` describes rule 2 without the transmission condition: "if parking brake is applied, then Driving state is parked." The actual decision first applies the manual-transmission check shown above.

The AAOS documentation uses the same three states: "Parked. Gear in Park. / Idling. Gear not in Park and speed is zero. / Moving. Gear not in Park and speed isn't zero."[^23]

I tested the transition in the emulator. Through the VHAL debug interface, I released the parking brake, selected a drive gear, and set speed to 10. The driving state changed. The emulator's supported-gear list (`Supported gears: 4 1 2 8 ...`) contains PARK, value 4, so the parking brake does not participate in the decision.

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
Display id: 0 UXR: DO: true UxR: 255                          # Main display changed to restricted state
```

The main display changed from `DO: false UxR: 0` to the restricted state `DO: true UxR: 255`. From an attacker's perspective, the first point to examine is that the driving-state decision takes VHAL properties as input. If an attacker controlling the VHAL or a lower path can falsify the speed, gear, and other properties used for the decision, they may be able to make a moving vehicle appear parked and remove the driving restrictions; the reverse is also possible. The decision uses four inputs: speed (`PERF_VEHICLE_SPEED`), gear (`GEAR_SELECTION`), parking brake (`PARKING_BRAKE_ON`), and ignition state (`IGNITION_STATE`). Which ECUs supply them in a real car differs by model. The next question is what the screen blocker relies on. To remain available in a restricted state, an activity must declare itself `distractionOptimized` in the manifest.

> The platform looks only at the declared information before determining if the activity can be permitted to run (or not) in the restricted state.[^24]

On a user build, however, `CarPackageManagerService` also filters this declaration by installation source. Unless an app is a system app, its declaration is honored only if it came from an allowed installer. The allowlist is the CarService resource `R.array.allowedAppInstallSources`, populated by a manufacturer resource overlay. The AOSP default is an empty array; the GMS overlay on this emulator contains one entry, `com.android.vending`, the Play Store.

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

The first condition, `!isDebugBuild()`, means this check runs only on user builds. This emulator is a userdebug build, so it does not filter by the overlay value even though the value is present. The list is constructed with `Arrays.asList(...)` and cannot be null, making the `!= null` test always pass. For a non-system app reaching this manifest-check branch, the default AOSP empty array therefore causes its distraction-optimized declaration to be rejected. With an overlay such as the GMS one, the app must meet the listed installation-source condition, here installation from the Play Store. The device's CarService code shows that a non-system app is filtered by this installation-source check even if it is on the configured allowlist. On a user build, a sideloaded app can avoid blocking only through the temporary allowlist or a client policy allowlist, and registering either requires the `signature|privileged` permission `CONTROL_APP_BLOCKING`. An attacker's goal here would be to defeat the block: keep a screen visible when it should be blocked, or bypass `ActivityBlockingActivity`.

---

## Power State

When vehicle power state changes, AAOS and attached components enter low-power states or shut down. An input-handling component must therefore be examined together with when it is actually powered. A controller on the vehicle side, the Vehicle Master Control Unit (VMCU), requests AAOS power-state transitions through VHAL properties, and Android responds.

> State transitions are triggered by the Vehicle Master Control Unit (VMCU). ... When the driver is finished with driving, the VHAL tells AAOS to enter the Pre Shutdown Prepare phase by sending SHUTDOWN_PREPARE.[^25]

Major states include ON, memory-retaining sleep (Suspend-to-RAM), parked maintenance (Garage Mode), and Shutdown Prepare. According to the training material's resume slide, when the system wakes from Suspend-to-RAM, CarService continues without reconnecting to the VHAL or registering again. Resume follows a different path from boot.

![Car Service at Resume: cold-boot and resume sequences](/blog/aaos-explainer/carfw-s17.png)

*Source: Google, "Car Framework Core" (Google Automotive Partner Bootcamp material), page 17, "Car Service at Resume." [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

The cold-boot path on the left repeats the startup sequence shown earlier (connect to VHAL, initialize, register) while the resume path on the right says "No reconnection to VHAL / No Car Service init / No registration to ServiceManager." From an attacker's perspective, the distinct initialization paths make it worth looking for checks performed only during boot and skipped during resume. When I triggered a simulated suspend and resume on the emulator, the CarService and VHAL processes stayed up and were not reinitialized, and only the Bluetooth and Wi-Fi processes went down and came back up according to the power policy. A resume in which the kernel actually enters RAM sleep can only be observed on hardware.

Android-side state transitions use the VHAL properties `AP_POWER_STATE_REQ`, for vehicle-to-Android requests, and `AP_POWER_STATE_REPORT`, for Android-to-vehicle reports. Both properties exist on this emulator.

```text
$ dumpsys android.hardware.automotive.vehicle.IVehicle/default --get 0x11410a00 0x11410a01
1: ... prop: 289475072 (AP_POWER_STATE_REQ) ... int32Values: [0, 0]
2: ... prop: 289475073 (AP_POWER_STATE_REPORT) ... int32Values: [6, 0]
```

The request's first value, 0, is ON in `VehicleApPowerStateReq`; the report's first value, 6, is ON in `VehicleApPowerStateReport`. The vehicle requested that Android remain on, and Android reported that it was on.

Garage Mode, the parked-maintenance state, is a window before or after the vehicle powers off during which scheduled work such as application updates and log cleanup runs.

> To provide periods of idle time in vehicles, Garage Mode keeps the system awake so that jobs in JobScheduler constrained with idleness can be executed. ... Unlike a phone, when a car isn't being used, it's turned off, which means the car has no idle time window.[^26]

The power policy determines which components remain on in this mode. The state of the power-policy daemon, `carpowerpolicyd`, shows that the "no user interaction" policy keeps Wi-Fi, cellular, Ethernet, and the CPU on while disabling the display, audio, and Bluetooth.

```text
$ dumpsys android.frameworks.automotive.powerpolicy.ICarPowerPolicyServer/default
  No user interaction power policy: system_power_policy_no_user_interaction(
    enabledComponents: WIFI, CELLULAR, ETHERNET, TRUSTED_DEVICE_DETECTION, CPU,
    disabledComponents: AUDIO, MEDIA, DISPLAY, BLUETOOTH, PROJECTION, NFC, INPUT, ...)
```

This policy can keep Wi-Fi, cellular, and Ethernet enabled while the display and audio are off. When I put the emulator into Garage Mode, the power policy stayed `system_power_policy_all_on`, and the network interfaces, addresses, open sockets, and running processes were the same as in normal operation. The usual input paths stay open while the car is parked.

AAOS also contains a feature designed to receive work while it is powered off. The remote-access feature below lets a telematics control unit wake AAOS and then deliver a task.

> TCU receives remote tasks from remote server. If the app processor (AP) running AAOS is off, TCU uses the vehicle processor (VP) to wake up the AP. Car Service receives tasks from TCU.[^17]

The telematics control unit (TCU), the vehicle's communications module, wakes a powered-off vehicle and delivers a task to CarService. The feature was introduced in Android 14. The remote-access service, `car_remote_access_service`, is an optional feature that is not in CarService's default allowlist, so it is disabled on this emulator (`null` in the earlier service map). The remote-access HAL is running, but receiving remote tasks requires a TCU and a manufacturer server. On a real vehicle where it is enabled, a parked and powered-off vehicle still has a network-reachable surface.

---

## Protecting Vehicle Communications Below the Framework

It is common to place a gateway or separate microcontroller (MCU) between the infotainment system and a vehicle network such as CAN. This device filters requests from Android before forwarding them to electronic control units (ECUs), the controllers responsible for the engine, HVAC, doors, and other systems. In the automotive-device security model, Section 2.5.5 of the Android 17 Compatibility Definition Document (CDD) connects to Section 9.14 and imposes two requirements.

> Automotive device implementations:
>
> [9.14/A-0-1] MUST gatekeep messages from Android framework vehicle subsystems (e.g., allowlisting permitted message types and message sources).
>
> [9.14/A-0-2] MUST watchdog against denial of service attacks from the Android framework or third-party apps. This guards against malicious software flooding the vehicle network with traffic, which may lead to malfunctioning vehicle subsystems.

Section 9.14 of the CDD describes one possible placement for these controls.

> Android Automotive devices are expected to exchange data with critical vehicle subsystems by using the vehicle HAL to send and receive messages over vehicle networks such as CAN bus. The data exchange can be secured by implementing security features below the Android framework layers to prevent malicious or unintentional interaction with these subsystems.[^27]

The Android 17 CDD requires implementations to filter messages from vehicle subsystems in the Android framework and monitor for denial-of-service attacks from the framework or third-party apps. It gives allowlisting message types and sources as an example, not a prescribed mechanism. The AAOS security documentation cited earlier likewise says the VHAL layer can verify sources and limit the transmission rate.

> Vehicle HAL level. Allows for an additional layer of protection and assurance that messages sent to vehicle subsystems originate from a legitimate source. Can also be used to rate limit messages, preventing malicious apps from flooding the CAN bus and potentially interfering with vehicle subsystems.

The reference implementation's `setValues` does not perform a per-app vehicle-permission check based on UID, though its `PendingRequestPool` limits the number of pending requests per client. Limiting outstanding requests is different from limiting the rate of CAN messages or checking their source. A manufacturer can implement message filtering and DoS monitoring in the VHAL or in a gateway or MCU below it. If a gateway or MCU filters messages independently of Android, it checks them after they leave the VHAL. In the experiment, changing the HVAC temperature changed an in-memory value in the emulator VHAL. There is no lower vehicle layer in this emulator, so the experiment did not produce physical actuation.

---

## Closing

What was missing from my first list was the name `car_service`. After `com.android.car` starts, CarService still has to connect to the VHAL and initialize its internal services before registering that name. `ps` tells me which processes are running. The Binder service list tells me which names have been registered.

Even a single temperature setting involves several decisions. CarService checks the app's permission. For a write, the reference VHAL checks the access settings for the property and area, along with the requested value. Data flows the other way, too: driving and power states reported through the VHAL can change how Android behaves.

When I changed the temperature, the last place I could observe the new value was in the emulator's VHAL memory. Which components carry a setting from there to a physical climate control unit depends on the manufacturer's implementation.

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
