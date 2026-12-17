![AAOS Teardown #2 AAOS가 Android에 더한 것](/blog/aaos-explainer/aaos_teardown_2.webp)

안녕하세요, Out of Bounds의 연구원 Gnosis입니다. AAOS Teardown 연재의 두 번째 글입니다.

차량 에뮬레이터와 폰 에뮬레이터를 나란히 띄우고 Binder 서비스 목록을 비교했다. 처음 셌을 때 차량 에뮬레이터에만 있는 이름은 18개였다.

그런데 정작 `car_service`가 보이지 않았다. CarService가 Android의 Binder 서비스 매니저에 등록하는 이름이다.

Android가 부팅을 마쳤다는 신호까지 확인하고 받은 목록이었다. 잠시 뒤 다시 보니 이번에는 `car_service`가 있었다. CarService는 어떤 준비를 마친 뒤에야 자기 이름을 등록할까?

[1편](/ko/blog/aaos-01-android-basics)에서 쓴 Android 15 x86_64 차량 에뮬레이터(`AAI5.260516.001.A1`, userdebug)를 다시 띄웠다. Android 오픈소스 프로젝트(AOSP)에서 CarService가 시작되는 순서를 따라가며 에뮬레이터에서 본 동작과 비교했다.

## AAOS, Android Auto, GAS

이름부터 헷갈리기 쉽다. Google 문서[^1]에서는 셋을 이렇게 구분한다.

- **AAOS**(Android Automotive OS)는 차량의 인포테인먼트 하드웨어에서 직접 실행되는 Android다. 이 연재에서 다루는 운영체제다.
- **Android Auto**는 폰에서 실행하는 앱의 화면을 차량 디스플레이에 띄운다. 차는 화면을 보여주고 사용자 입력을 폰으로 돌려보낸다. 차의 운영체제가 AAOS일 필요는 없다.
- **GAS**(Google Automotive Services)는 지도, 어시스턴트, Play 스토어 같은 Google 앱과 서비스의 묶음이다. AAOS를 쓰는 자동차 제조사는 Google과 라이선스 계약을 맺고 GAS를 탑재할지 선택할 수 있다.

내가 띄운 차량 에뮬레이터의 운영체제는 AAOS다. `/system/priv-app/AndroidAutoReceiverStubPrebuilt/`에는 Android Auto 수신부 자리에 스텁 APK가 들어 있었다. 이 이미지에는 GAS도 들어 있다. `ps`에서 런처, 어시스턴트, Google Play 서비스의 프로세스 이름을 확인했다.

```text
com.android.car.carlauncher
com.google.android.carassistant:search
com.google.android.carassistant:interactor
com.google.android.gms
```

### 에뮬레이터와 AOSP 소스는 얼마나 같을까?

[AAOS 릴리스](https://source.android.com/docs/automotive/start/releases)에는 연도와 분기를 붙인다. 예를 들어 26Q2는 Android 17을 기반으로 한 2026년 2분기 릴리스다. AOSP에는 자동차용 장기 지원 브랜치도 따로 있다.

차량 에뮬레이터의 Android 버전은 15, 보안 패치 수준은 2025-12-05다. 패치 수준이 같은 AOSP 태그 `android-automotiveos-15.0.0_lts5`를 비교 기준으로 골랐다. 여기서는 lts5라고 줄여 부르겠다.

에뮬레이터에서 실행되는 코드도 lts5와 같을까?

에뮬레이터에서 CarService와 관련 라이브러리를 꺼내 디컴파일한 뒤 클래스 11개의 메서드 이름과 문자열 상수를 lts5와 비교했다. 이 두 가지가 모두 일치한 클래스는 7개였다. 나머지 4개는 다음과 같이 달랐다.

| 클래스 | 에뮬레이터에서 확인한 차이 |
| --- | --- |
| `CarPackageManagerService` | 주행 중 activity를 화면에 계속 띄워도 되는지 검사하는 경로가 다르다. lts5에서는 `onActivityCameOnTop`이, 에뮬레이터에서는 `handleTaskAppeared` 같은 태스크 이벤트 핸들러가 검사를 시작한다. |
| `CarActivityService` | 태스크가 나타나거나 정보가 바뀌면 이를 알리는 `notifyTaskAppeared`와 `notifyTaskInfoChanged`가 추가됐다. |
| `CarUserService` | `supportsSecurePassengerUsers()`가 참이면 화면 잠금을 설정한 사용자의 저장소를 확인한다. 잠금이 풀려 있으면 사용자를 시작하기 전에 다시 잠근다. |
| `CarMediaService` | 미디어 소스가 `null`이면 `setPrimaryMediaSource` 호출을 건너뛴다. |

패치 수준은 같아도 코드까지 같지는 않았다. 그래서 호출 순서는 lts5 소스에서 따라가되, 차이가 보이는 곳은 에뮬레이터의 코드와 대조했다.

### AAOS는 Android를 포크한 운영체제일까?

Google은 AAOS를 이렇게 설명한다.[^1]

> Android Automotive is Android. Android Automotive is not a fork or parallel development of Android. It is the same codebase and lives in the same repository as the Android shipped on phones, tablets, etc.

그렇다면 폰의 Android에서 발견한 버그가 AAOS를 쓰는 차에도 있을까? 둘이 실제로 어떤 코드를 공유하는지부터 봐야 한다.

| 코드 출처 | 예시 |
| --- | --- |
| Android 공통 코드 | 블루투스 스택, 미디어 프레임워크, 커널 |
| AAOS에서 추가한 코드 | CarService, CarSettings, 차량용 시스템 서비스 |
| 제조사가 구현한 코드 | 차량 하드웨어 추상화 계층(Vehicle Hardware Abstraction Layer, VHAL) 구현체, 앱, 서비스 |

공통 코드에 버그가 있으면 양쪽 모두 영향을 받을 수 있다. 실제로는 각 이미지에 들어간 코드의 버전과 설정에 따라 달라진다. 앞서 본 CarService도 보안 패치 수준은 같았지만 코드는 달랐다.

Google은 일반 Android 보안 공지 외에 [AAOS 보안 공지](https://source.android.com/docs/security/bulletin/aaos)도 따로 낸다. [1편의 Settings 사례](/ko/blog/aaos-01-android-basics#높은-권한에-닿는-세-경로)처럼 같은 문제가 양쪽 공지에 실리기도 한다.

## 차량 프로세스

처음에 보이지 않던 `car_service`로 돌아가 보자. [서비스 매니저](/ko/blog/aaos-01-android-basics#서비스-매니저)는 Binder 서비스를, `ps`는 프로세스를 나열한다. 프로세스 목록에서는 어떤 이름으로 보일까?

`ps` 출력에서 차량 관련 프로세스만 추렸다. 각 프로세스를 누가 띄웠는지 보려고 parent 프로세스의 ID(`PPID`)도 남겼다.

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

`NAME` 열에 `car_service`는 없다. 대신 `com.android.car`가 두 번 나온다. PID 1229는 사용자 0의 CarService로 UID가 1000이다. PID 1126은 사용자 10으로 실행되며 UID는 1001000이다. 둘의 [appId](/ko/blog/aaos-01-android-basics#uid-계산)는 1000으로 같다.

parent가 누구냐에 따라 프로세스 15개가 두 그룹으로 나뉜다.

- **PPID 1(`init`):** VHAL, `carwatchdogd`, `carpowerpolicyd`, `evsmanagerd`를 비롯한 네이티브 프로세스 11개다.
- **PPID 418(`zygote`):** `com.android.car` 두 개와 CarSettings, 런처다.

앱이 앞줄 왼쪽 좌석의 설정 온도를 읽는다고 해 보자. 이 목록에서 요청을 처리하는 프로세스는 CarService(PID 1229)와 VHAL(PID 218) 두 개다.

```text
App process (CarPropertyManager)
    ↓ Binder
com.android.car (user 0, PID 1229)
    CarPropertyService inside CarService
    ↓ Binder
VHAL process (PID 218)
    Property value held in memory
```

이름은 비슷하지만 `CarPropertyManager`는 앱 안에서, `CarPropertyService`는 CarService 안에서 실행된다. 요청은 Binder를 타고 프로세스 경계를 두 번 넘는다. 앱에서 CarService로 한 번, CarService에서 VHAL로 한 번이다.

이 에뮬레이터에서 VHAL은 메모리에서 설정 온도를 읽는다. 양산차라면 게이트웨이나 마이크로컨트롤러를 거쳐 차량 네트워크와 통신할 수도 있다.

AAOS도 Android의 미디어, 네트워크, 블루투스 서비스를 쓴다. 여기에 차량용 제어 기능을 덧붙이기도 한다. 예를 들어 CarService 안의 `CarAudioService`는 [오디오 zone별로 출력 장치를 볼륨 그룹으로 묶는다](https://source.android.com/docs/automotive/audio/volume-management).

Google의 AAOS 교육 자료에는 Android 공통 서비스와 차량용 서비스가 나란히 나온다.

![Car Framework: Android 스택 안의 차량 구성요소](/blog/aaos-explainer/carfw-s06.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 6쪽 "Car Framework". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

그림 왼쪽은 Android 스택이다. 오른쪽의 차량용 앱은 Car API로 CarService와 통신한다. 그럼 CarService는 누가 띄울까? 두 열 사이에 `CarServiceHelperService`가 보인다.

Google의 차량 시스템 격리 문서는 각 계층의 역할을 이렇게 설명한다.[^2]

> To ensure car system integrity, Android Automotive protects incoming data at these levels:
>
> Apps. System verifies an app has permission to talk to Car subsystems.
>
> Well-defined APIs. Generic APIs do not accept arbitrary data blobs (APIs must be well defined).
>
> Car Service. Updates allowed only through OTA (or USB), with full-disk encryption and verified boot. Can't be sideloaded.
>
> Vehicle HAL. Verifies specific messages are allowed.

설정 온도를 읽을 때는 두 검사를 구분해야 한다. CarService는 앱에 읽기 권한이 있는지 확인한다. VHAL 참조 구현은 해당 좌석에서 이 속성을 읽을 수 있는지 검사한다.

## CarService가 시작되는 과정

여기까지는 CarService가 이미 떠 있을 때 얘기다. 첫 목록에 왜 `car_service`가 없었는지 보려고 부팅 순서부터 따라가 봤다.

### 첫 연결

부팅 중에 `system_server` 안의 `CarServiceHelperService`가 CarService에 바인딩한다. lts5에서는 이렇게 호출한다.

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

이 헬퍼는 사용자 0으로 `com.android.car`에 바인딩한다. 액션은 `android.car.ICar`다. `BIND_AUTO_CREATE` 플래그가 있으므로 서비스가 아직 실행 중이 아니면 Android가 시작한다. 에뮬레이터에서 서비스 기록을 확인했다.

```text
$ dumpsys activity services com.android.car
  * ServiceRecord{e8fe3dd u0 com.android.car/.CarService c:android}
    intent={act=android.car.ICar pkg=com.android.car}
    app=ProcessRecord{49f8b52 1229:com.android.car/1000}
```

PID 1229가 다시 나온다. 서비스 기록의 `u0`는 사용자 0을 뜻하고 intent도 코드와 일치한다. Google의 [Car Framework Core](https://source.android.com/docs/automotive/car-framework-core) 교육 자료에도 같은 순서가 나온다.

> Car Service is launched by System Server via CarServiceHelperService during the device boot phase.

![Car Service Inter-Process Communication: CarServiceHelperService와 CarService](/blog/aaos-explainer/carfw-s12.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 12쪽 "Communication between Car Service and System Server". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

그림 왼쪽에서 `system_server`는 `onServiceConnected`에서 `ICar` Binder 참조를 받는다. 오른쪽에서는 이 참조로 CarService를 호출한다.

그중 `setSystemServerConnections`는 CarService에 헬퍼를 넘겨준다. 앱도 같은 `ICar` 인터페이스를 받는데, CarService는 누가 호출했는지 어떻게 구분할까?

```java
// packages/services/Car/service/src/com/android/car/ICarImpl.java
    public void setSystemServerConnections(ICarServiceHelper carServiceHelper,
            ICarResultReceiver resultReceiver) {
        ...
            assertCallingFromSystemProcess();
            mCarServiceHelperWrapper.setCarServiceHelper(carServiceHelper);
```

lts5의 `assertCallingFromSystemProcess()`는 [caller의 UID](/ko/blog/aaos-01-android-basics#calling-identity)를 `Process.SYSTEM_UID`(1000)와 비교한다. 프로세스 이름은 보지 않는다. 이 검사만 놓고 보면 `system_server`가 아니더라도 UID가 1000이면 통과한다.

예를 들어 CarSettings의 appId는 시스템과 같은 1000이다. 하지만 사용자 10으로 실행 중이라 전체 UID는 1001000이다. 이 UID로는 검사를 통과하지 못한다.

### 기본 패키지와 업데이트 가능한 패키지

시작 코드가 있을 줄 알고 `CarService.java`를 열었다. 그런데 생성자는 상위 클래스인 `ServiceProxy`에 클래스 이름을 넘기고 Binder 스레드 수에 상한을 설정할 뿐이었다.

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

`31`은 CarService가 `setMaxThreads`에 넘기는 상한값이다. [1편](/ko/blog/aaos-01-android-basics#system-service)에서는 다른 프로세스인 `system_server`의 Binder 스레드를 런타임에 직접 세어 봤다. 그때는 32개였다.

`ServiceProxy`는 다른 패키지에서 `CarServiceImpl`을 불러온다.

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

`UpdatablePackageContext.create`는 해당 패키지를 찾아 시스템 앱인지, 아니면 시스템 앱을 업데이트한 버전인지 확인한다.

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

어떤 패키지를 불러오는지 지정한 시스템 속성과 두 APK의 경로를 확인했다.

```text
$ getprop ro.android.car.carservice.package
com.android.car.updatable
$ pm path com.android.car
package:/system/priv-app/CarService/CarService.apk
$ pm path com.android.car.updatable
package:/system/priv-app/CarServiceUpdatableNonModule/CarServiceUpdatableNonModule.apk
```

구현 코드는 `CarServiceUpdatableNonModule.apk`에 있다. 이 패키지(`com.android.car.updatable`)의 [UID는 10168](/ko/blog/aaos-01-android-basics#권한을-정의하는-쪽)이고, [두 패키지의 서명 키도 다르다](/ko/blog/aaos-01-android-basics#signature-권한). 그런데 `ServiceProxy`가 이 코드를 불러오는 곳은 사용자 0의 `com.android.car` 프로세스다. 그 안에서 코드는 UID 1000으로 실행된다.

그래서 `CONTEXT_IGNORE_SECURITY`가 눈에 들어왔다. Android 레퍼런스에는 이렇게 적혀 있다.[^3]

> CONTEXT_IGNORE_SECURITY: ignore any security restrictions on the Context being requested, allowing it to always be loaded. For use with CONTEXT_INCLUDE_CODE to allow code to be loaded into a process even when it isn't safe to do so. Use with extreme care!

`CONTEXT_INCLUDE_CODE`는 Android에 패키지의 코드도 불러오라고 요청하는 플래그다. 두 패키지의 UID가 달라서 `CONTEXT_IGNORE_SECURITY`도 함께 지정한다.

### 이름은 언제 목록에 나타날까?

처음 품었던 의문의 답은 `CarServiceImpl.onCreate()`에 있었다. `addService` 호출은 거의 끝에 나온다.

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

CarService는 VHAL에 연결하고 내부 서비스 초기화를 마친 뒤에야 `car_service`를 등록한다. 바로 다음 줄에서 `boot.car_service_created`를 `1`로 설정한다.

첫 목록을 뽑을 때는 `sys.boot_completed`가 `1`이 될 때까지 기다렸다. 이 [시스템 속성](/ko/blog/aaos-01-android-basics#시스템-속성)은 Android가 부팅을 마쳤다는 신호다. CarService가 이름을 등록했다는 뜻은 아니다.

두 번째로 셌을 때 차량 에뮬레이터의 Binder 서비스 이름은 285개였다. 그중 266개는 폰에도 있었다. 차량 에뮬레이터에만 있는 이름은 처음의 18개에서 19개로 늘었다. 새로 보인 이름은 `car_service` 하나였다.

Google의 시작 순서도에서 등록 시점을 찾아봤다.

![Car Service 시작 순서](/blog/aaos-explainer/carfw-s16.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 16쪽 "Car Service". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

그림은 등록으로 끝난다. 코드에서는 `addService` 바로 앞의 `mVehicle.linkToDeath(...)` 호출도 눈에 띄었다. VHAL 프로세스가 종료되면 CarService에 알려 달라고 Binder에 요청하는 부분이다.

![Car Service Crash Recovery](/blog/aaos-explainer/carfw-s18.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 18쪽 "Car Service Crash Recovery". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

Google의 복구 순서도를 보면 VHAL이 비정상 종료된 뒤 CarService도 종료됐다가 다시 시작한다. 별도 설정이 없으면 Android가 연결된 클라이언트도 종료한다고 적혀 있다.

### SELinux 도메인이 중요한 이유

`com.android.car` 프로세스 두 개는 모두 `carservice_app` 도메인에서, CarSettings는 `system_app` 도메인에서 실행된다. VHAL을 호출할 때 이 차이가 어떤 의미인지 보려고 lts5의 `carservice_app` 정책을 열었다.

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

`hal_client_domain(carservice_app, hal_vehicle)`가 `carservice_app`을 VHAL 클라이언트 그룹에 넣는다. Android의 AIDL 문서는 `foo`라는 HAL을 예로 들어 이 규칙을 설명한다.[^4]

```text
 public/hal_foo.te:
 // allow binder connection from client to server
 binder_call(hal_foo_client, hal_foo_server)
 // allow client to find the service, allow server to register the service
 hal_attribute_service(hal_foo, hal_foo_service)
```

SELinux는 서비스를 찾는 동작과 호출하는 동작을 구분한다. [이 에뮬레이터의 SELinux 정책](/ko/blog/aaos-01-android-basics#기기에서-본-label)은 `carservice_app`의 VHAL 호출을 허용하고 `system_app`의 호출은 막는다. CarSettings와 CarService는 appId가 같아도 도메인이 다르다.

## CarService의 Binder 인터페이스

`car_service`가 목록에 나타난 시점은 확인했다. 그럼 앱이 CarService에 연결하고 나면 실제로 뭘 할 수 있을까?

### CarService에 연결하기

기본 패키지의 매니페스트에서 서비스 선언을 찾았다.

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

이 서비스는 외부에 공개돼 있다. Android는 바인딩에 필요한 권한을 먼저 서비스 선언에서 찾는다. 거기에 없으면 애플리케이션에 지정한 권한을 쓴다.[^5] 여기서는 양쪽 모두 권한을 지정하지 않았다.

다른 속성은 `singleUser="true"`다. 어느 사용자가 요청하든 사용자 0에서 실행되는 인스턴스 하나에 연결된다. 외부에 공개한 서비스에 이 설정을 쓴 게 의외였다. Android 레퍼런스에는 이렇게 적혀 있다.[^6]

> Enabling single user mode forces "exported" of the component to be false, to help avoid introducing multi-user security bugs. This feature is only available to applications built in to the system image; you must hold the permission INTERACT_ACROSS_USERS in order to use this feature.

lts5에서 매니페스트를 읽는 `ParsedServiceUtils`를 보니 `exported` 값을 읽는 코드와 `FLAG_SINGLE_USER`를 설정하는 코드가 따로 있었다. 여기서는 플래그를 설정해도 명시해 둔 `exported="true"` 값이 바뀌지 않는다.

Car API 라이브러리는 먼저 서비스 매니저에서 `car_service`를 찾는다. 찾지 못하면 `android.car.ICar` 액션으로 바인딩을 시도한다. 두 경로 모두 `ICarImpl`로 이어진다. 에뮬레이터에서 어떤 클라이언트가 바인딩했는지 확인했다.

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

마지막 줄은 사용자 10의 입력기다. `untrusted_app` 도메인에서 실행 중인 이 입력기도 CarService에 연결돼 있었다. 연결한 뒤에 caller가 뭘 할 수 있는지는 메서드 안을 봐야 한다.

### 서비스 이름 하나 뒤에 있는 객체들

Binder 서비스 목록에서 CarService는 한 줄이었다. 그런데 CarService 안의 서비스 목록을 열어 보니 훨씬 길었다.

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

전체 덤프에서 내가 센 내부 서비스는 38개였다. 위에 추린 20개는 모두 같은 CarService 프로세스 안에 있는 Java 객체다.

이 중 `CarDevicePolicyService`에서는 [CVE-2025-26418](/ko/blog/aaos-01-android-basics#높은-권한에-닿는-세-경로)이 나왔다. `setUserDisclaimerAcknowledged`에 권한 검사가 빠져 있던 버그로, 관리 기기에서 사용자가 안내문을 확인하지 않아도 앱이 대신 확인 처리를 할 수 있었다.

앱은 이 중 하나를 어떻게 골라서 요청할까? `ICar.getCarService`에 이름을 넘긴다. lts5 구현에서 명시적으로 나열한 `case`를 세어 보니 37개였다.

두 숫자가 다른 건 세는 대상이 다르기 때문이다. 여러 이름이 같은 객체를 가리키기도 하고, `default` 분기에서 처리하는 이름도 있다. 이름에 따라서는 조회할 때부터 권한을 검사한다.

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

진단과 내비게이션은 참조를 반환하기 전에 권한을 검사한다. 전원은 바로 참조를 돌려준다. `cabin`, `hvac`, `info`, `property`, `sensor`, `vendor_extension` 여섯 이름은 모두 같은 `CarPropertyService`를 가리킨다.

Google은 매니저와 서비스 사이의 프로세스 경계를 이렇게 그렸다.

![Car Service and Car Managers](/blog/aaos-explainer/carfw-s08.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 8쪽 "Car Service and Car Managers". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

점선 위는 앱, 아래는 CarService다. 위쪽의 `CarXYZManager`는 `CarPropertyManager` 같은 클라이언트 클래스를 뜻한다. 아래쪽에서는 `ICarImpl`이 실제로 요청을 처리하는 서비스의 Binder 참조를 돌려준다. `property`를 요청하면 `ICarProperty` 인터페이스를 받는다.

매니저는 앱의 UID와 권한으로 실행된다. 점선 아래의 서비스는 같은 프로세스에서 UID 1000과 `carservice_app` 도메인을 공유한다. 서비스끼리는 프로세스 경계를 넘지 않는다.

### 직접 조회한 결과

이름을 하나씩 조회할 때는 앞서 본 입력기와 별개로 테스트 프로그램을 돌렸다. [음성 합성(TTS) 앱의 UID](/ko/blog/aaos-01-android-basics#uid-계산)인 1010218로 실행했고 차량 관련 권한은 없었다. UID는 [1편의 서비스 매니저 실험](/ko/blog/aaos-01-android-basics#서비스-매니저) 때와 같지만 SELinux 도메인은 달랐다. 그때는 `untrusted_app`이었고 이번에는 `su`였다.

이 조건으로 `case`에 명시된 이름 37개 중 36개를 조회했다.

| 결과 | 이름 |
| --- | --- |
| Binder 참조(24개) | `audio`, `app_focus`, `package`, `power`, `cabin`, `hvac`, `info`, `property`, `sensor`, `vendor_extension`, `projection`, `uxrestriction`, `car_media`, `car_occupant_zone_service`, `car_bugreport`, `car_user_service`, `car_watchdog`, `car_performance`, `android.car.input`, `car_device_policy_service`, `cluster_home_service`, `car_evs_service`, `car_telemetry_service`, `car_activity_service` |
| `SecurityException`(7개) | `diagnostic`, `car_navigation_service`, `vehicle_map_service`, `vehicle_map_subscriber_service`, `car-service-test`, `storage_monitoring`, `drivingstate` |
| `null`(5개) | `cluster_service`, `occupant_awareness`, `car_occupant_connection_service`, `car_remote_device_service`, `car_remote_access_service` |

Binder 참조를 받은 24개에는 `CarPropertyService`를 가리키는 이름 여섯 개가 모두 들어 있다. 객체 대신 이름을 센 이유다. `null`도 `SecurityException`과 따로 셌다. 기능이 꺼져 있을 때 `null`이 나올 수는 있지만, 반환값만 보고 원인을 알 수는 없다.

나머지 이름 세 개는 차량 관련 권한이 없는 앱에서 조회했다. caller가 달라서 표에는 넣지 않았다. 소스에 명시된 이름 중 마지막으로 남은 `experimental_car_keyguard_service`는 `null`을 반환했다. `default` 분기에서 처리하는 이름 두 개 중 `car_wifi_service`는 Binder 참조를, `car_display_compat_service`는 `null`을 반환했다.

그럼 `power`의 참조를 받아서 할 수 있는 일은 뭘까? `CarPowerManagementService`의 [메서드별 권한 검사](/ko/blog/aaos-01-android-basics#callee의-권한-검사)를 확인했다.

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

`getCurrentPowerPolicy`가 검사하는 `READ_CAR_POWER_POLICY`는 앱이 매니페스트에서 요청할 수 있는 normal 권한이다. `applyPowerPolicy`가 검사하는 `CONTROL_CAR_POWER_POLICY`는 보호 수준이 더 높다.

### 어떤 서비스가 VHAL과 통신할까?

CarService 안의 `VehicleHal`은 속성을 용도별로 묶는다. `VehicleHal.mAllServices`에서 핸들러를 세어 보니 9개였다. `ICarImpl` 생성자는 그중 7개를 표 가운데 열에 적은 서비스에 직접 넘긴다. 나머지 2개는 `VmsHalService`와 `TimeHalService`다.

| `VehicleHal` 안의 핸들러 | `ICarImpl`에서 직접 넘겨받는 서비스 | 처리하는 항목의 예 |
| --- | --- | --- |
| `PropertyHalService` | `CarPropertyService` | 냉난방(HVAC), 문, 창문, 속도 등 일반 속성 |
| `PowerHalService` | `CarPowerManagementService`, `CarRemoteAccessService` | `AP_POWER_STATE_REQ`, `AP_POWER_STATE_REPORT`, 밝기 |
| `UserHalService` | `CarUserService` | `INITIAL_USER_INFO`, `SWITCH_USER`, `CREATE_USER` |
| `InputHalService` | `CarInputService` | 하드웨어 키와 회전식 조작 장치 입력 |
| `DiagnosticHalService` | `CarDiagnosticService` | OBD2 진단 프레임 |
| `ClusterHalService` | `ClusterHomeService` | 계기판 화면 제어 |
| `EvsHalService` | `CarEvsService` | 후방 카메라 요청 |
| `VmsHalService` | `ICarImpl`이 직접 넘기지 않음 | 차량 지도 서비스(Vehicle Map Service) 메시지 |
| `TimeHalService` | `ICarImpl`이 직접 넘기지 않음 | 차량 시각 |

다른 서비스를 거쳐 연결되는 경우는 표에서 뺐다. 예를 들어 `CarDrivingStateService`는 `CarPropertyService`를 거쳐 속도와 기어 변화를 전달받는다.

일반 속성을 다루는 `CarPropertyService`는 `CarSvcProps.json`에 적힌 속성별 권한 규칙을 쓴다. 반면 `CarPowerManagementService`는 메서드마다 권한을 검사한다.

### CarPerUserService

그럼 `ps`에 두 번째로 나온 `com.android.car` 프로세스(PID 1126)는 뭘 할까? 사용자 10의 서비스 기록을 열어 봤다.

```text
  * ServiceRecord{2d1f74a u10 com.android.car/.CarPerUserService c:com.android.car}
```

`u10` 기록에 나온 이름은 `CarPerUserService`다. 매니페스트에는 `exported="false"`로 선언돼 있다. 이 서비스가 CarService를 대신해 무슨 일을 하는지 코드를 열어 봤다.

```java
// packages/services/Car/service/src/com/android/car/CarPerUserServiceImpl.java
    public void onCreate() {
        ...
        mCarPerUserServiceBinder = new CarPerUserServiceBinder();
        mCarBluetoothUserService = new CarBluetoothUserService(this);
        mLocationManagerProxy = new LocationManagerProxy(this);
```

블루투스와 위치 API는 현재 사용자에 따라 동작이 달라진다. Google의 Car Framework Core 자료는 두 서비스를 나눈 이유를 이렇게 설명한다.

> Car Service (com.android.car) runs as user 0 and can serve all users regardless of user switching.
>
> Another version (CarPerUserService) runs for user 10+. This is because Bluetooth and LocationManager only work for the current user.

Android의 다중 사용자 문서에는 사용자의 프로세스에서 프록시가 사용자 0의 서비스를 호출하는 예가 나온다.

> You might need to create proxy components that run in the user's process that then access the singleUser component in user 0.[^7]

여기서는 호출 방향이 반대다. 사용자 0의 CarService가 사용자 10에서 실행되는 `CarPerUserService`에 블루투스와 위치 관련 작업을 맡긴다.

## VHAL

VHAL에서 설정 온도를 읽으려면 ID를 두 개 넘겨야 한다. 속성 ID로는 무엇을 읽을지, area ID로는 어느 좌석의 값을 읽을지 정한다.

### 속성 하나와 좌석 다섯 개

`cmd car_service get-carpropertyconfig` 출력에서 [차량 속성 273개](/ko/blog/aaos-01-android-basics#높은-권한에-닿는-세-경로)를 셌다. `SYSTEM` 그룹에 257개, `VENDOR` 그룹에 16개였다. 그중 `HVAC_TEMPERATURE_SET`의 설정을 보자.

```text
Property:HVAC_TEMPERATURE_SET(0x15600503), group:SYSTEM(0x10000000), areaType:SEAT(0x5000000), valueType:FLOAT(0x600000),
    access:READ_WRITE(0x3), changeMode:ON_CHANGE(0x1), configArray:[160, 280, 5, 608, 824, 9], ...
        areaId:ROW_1_LEFT(0x1), access:READ_WRITE(0x3), f min:16.000000, f max:28.000000, ...
        areaId:ROW_1_RIGHT(0x4), access:READ_WRITE(0x3), f min:16.000000, f max:28.000000, ...
        areaId:ROW_2_LEFT(0x10), ...
        areaId:ROW_2_RIGHT(0x40), ...
        areaId:ROW_2_CENTER(0x20), ...
```

첫 줄에 속성 ID `0x15600503`을 풀어 쓴 값이 나온다. 왼쪽부터 네 부분으로 나뉜다.

- `0x10000000`(`SYSTEM`): Android가 정의한 속성이다. 제조사가 직접 정의한 속성은 `VENDOR` 그룹에 넣는다.
- `0x05000000`(`SEAT`): 좌석마다 값이 다를 수 있다.
- `0x00600000`(`FLOAT`): 값은 부동소수점 수다.
- `0x0503`: 이 속성의 고유 번호다.

그룹과 area 유형은 각각 4비트, 값의 자료형은 8비트, 속성 번호는 16비트다.[^8] 좌석마다 온도를 따로 설정할 수 있다는 건 속성 ID를 보면 알 수 있다. 어느 좌석을 지원하는지는 설정에 나온다. 이 에뮬레이터에서는 앞줄 두 자리와 뒷줄 세 자리다.

앞줄 왼쪽 좌석(`0x1`)은 `READ_WRITE`라서 읽기와 쓰기를 모두 지원한다. 설정 범위는 16°C부터 28°C까지다. `ON_CHANGE`는 속도처럼 일정한 간격으로 값을 보내지 않고 값이 바뀔 때 VHAL이 알려준다는 뜻이다.

에뮬레이터의 `DefaultProperties.json`에서 설정 온도의 기본값은 `17.0`이다.

### CarService가 VHAL에 연결하는 방법

CarService는 시작할 때 `VehicleStub.newVehicleStub()`을 호출해 사용할 인터페이스를 고른다.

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

CarService는 먼저 AIDL 서비스인 `android.hardware.automotive.vehicle.IVehicle/default`에 연결을 시도한다. 사용할 수 없으면 HIDL로 넘어간다. VHAL 문서에 적힌 순서도 같다.

> In Android 13 and higher, VHAL migrated to AIDL at IVehicle.aidl. In Android 12 and lower, VHAL is defined with HIDL language in IVehicle.hal.
>
> CarService and Android native components support HIDL and AIDL backend and prefer the AIDL backend when it's available.[^9]

에뮬레이터의 vendor 매니페스트에서 `<version>3</version>`을 확인했다. Android 15의 AIDL VHAL 버전과 일치한다.[^10]

userdebug나 eng 빌드에서는 CarService가 AIDL 클라이언트를 `FakeVehicleStub`으로 감쌀 수 있다. 이 래퍼는 CarService 안에서 실행된다. 이름이 비슷한 `FakeVehicleHardware`는 Binder 호출의 반대편인 VHAL 프로세스에 있다.

### 설정 온도를 바꾸고 다시 읽어 보기

먼저 root로 앞줄 왼쪽 좌석의 설정 온도를 읽었다. 테스트 프로그램의 출력은 `area=0x1 status=0 java.lang.Float 17.0`이었다. 런처에는 [`CONTROL_CAR_CLIMATE` 권한](/ko/blog/aaos-01-android-basics#privileged-권한과-allowlist)이 있다. 이번에는 런처의 UID(1010174)로 같은 프로그램을 실행해 설정 온도를 24°C로 바꿨다.

다시 [userdebug 에뮬레이터](/ko/blog/aaos-01-android-basics#빌드-종류)의 root 셸에서 VHAL에 저장된 값을 확인했다.

```text
$ dumpsys android.hardware.automotive.vehicle.IVehicle/default --get 0x15600503
1-0: VehiclePropValue{timestamp: 148197881556, areaId: 1, prop: 358614275, status: AVAILABLE, value: RawPropValues{int32Values: [], floatValues: [24.000000], int64Values: [], byteValues: [], stringValue: }}
1-1: VehiclePropValue{timestamp: 15414553063, areaId: 4, prop: 358614275, status: AVAILABLE, value: RawPropValues{int32Values: [], floatValues: [17.000000], ...}}
...
```

두 줄 모두 설정 온도를 바꾼 뒤에 읽은 값이다. 속성 ID는 `358614275`(16진수로 `0x15600503`)로 같다. 앞줄 왼쪽 좌석(area 1)은 `24.0`, 오른쪽 좌석(area 4)은 `17.0`이었다.

각 줄은 `VehiclePropValue` 하나다. 속성 ID, area ID, 타임스탬프, 상태, 값이 들어 있다. AIDL에서는 이런 값 여러 개를 `VehiclePropValues` 목록으로 묶는다. 인터페이스 문서는 Binder로 이 목록을 주고받는 방식을 설명한다.

> All structures named XXXs, such as VehiclePropConfigs, SetValueRequests, and VehiclePropValues are called LargeParcelable (or, StableLargeParcelable). Each represents a list of values used to pass large data that might exceed binder limitations (4KB in the LargeParcelable library implementation) across binder boundaries.

목록이 작으면 `payloads`에 담아 보낸다. 4KB를 넘으면 보내는 쪽에서 목록을 직렬화해 공유 메모리에 넣고 `sharedMemoryFd`로 파일 디스크립터를 넘긴다. 이 기준은 `LargeParcelable` 라이브러리에서 정한 값이다. Binder 전체에 적용되는 제한은 아니다.[^10]

### 값이 바뀌면 CarService는 어떻게 알까?

CarService는 `getValues`로 속성을 읽고 `setValues`로 쓴다. 변경 알림을 구독할 수도 있다. 구독한 속성의 값이 바뀌면 VHAL이 CarService를 호출한다.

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

`onPropertyEvent`가 목록을 복원하고 각 값을 CarService 내부 형식으로 변환한다. 읽거나 쓸 때와는 Binder 호출 방향이 반대다.

### VHAL은 무엇을 검사할까?

VHAL 참조 구현에서 `checkWritePermission`을 보고 의문이 들었다. 앱의 권한을 여기서 또 검사할 이유가 있을까? 답은 `checkPermissionHelper`에 있었다.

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

이 함수는 해당 속성이나 요청한 area에 값을 쓸 수 있는지 검사한다. 앱의 Android 권한은 보지 않는다. caller의 UID를 검사하는 `checkDumpPermission`과 비교해 보자.

```cpp
bool DefaultVehicleHal::checkDumpPermission() {
    uid_t uid = AIBinder_getCallingUid();
    return uid == AID_ROOT || uid == AID_SHELL || uid == AID_SYSTEM;
}
```

둘을 구분하고 나니 참조 구현 문서의 이 한 줄이 이해됐다.

> Checks permissions. (See the checkReadPermission and checkWritePermission functions).

여기서 말하는 “permissions”는 속성이나 area의 접근 설정이다. VHAL 참조 구현은 `setValues`에서 값도 검증한다. 어느 쪽도 `CarPropertyService`에서 했던 앱 권한 검사를 반복하지 않는다.[^11]

앱이 VHAL과 직접 통신하지 않고 CarService를 거치는 이유는 네이티브 클라이언트 문서에 나온다.

> Car Service is the only Java client for VHAL. For car apps, use the Car APIs (for example, CarPropertyManager) to access VHAL properties instead of directly communicating with the VHAL. In fact, SELinux blocks direct access.[^12]

[1편](/ko/blog/aaos-01-android-basics#서비스-매니저)에서 일반 앱의 identity를 흉내 내서 조회해 보니 `car_service`는 보였지만 VHAL은 보이지 않았다. 이번 글에 실은 VHAL 덤프는 root 셸에서 받았다.[^13]

### VHAL 뒤에는 무엇이 있을까?

`ps`에 나온 VHAL은 Android 15 SDK 에뮬레이터용 서비스다. 바이너리 안에 `EmulatedVehicleHardware`와 `FakeVehicleHardware`라는 이름이 들어 있다. 참조 구현 문서에 따르면 `FakeVehicleHardware`는 메모리에 값을 저장하고 차량 버스와 통신하지 않는다.[^11]

같은 문서에는 Android 16부터 쓸 수 있는 다른 구성도 나온다. `GRPCVehicleHardware`를 쓰면 VHAL이 요청을 원격 서버로 전달한다. 양산차에서는 제조사가 차량과 연결하는 부분을 구현한다.

## 차량용 네이티브 데몬

앞서 `init`이 띄운 프로세스를 11개 셌다. VHAL을 포함해 그중 네 개의 `init` 설정 파일을 열어 봤다.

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

마지막 항목이 VHAL이다. 나머지 셋은 하는 일이 제각각이다. `user`, `group`, `capabilities` 줄을 보면 시작할 때 어떤 권한을 받는지 알 수 있다.

- `carwatchdogd`는 VHAL 같은 서비스가 정상적으로 동작하는지 감시하고 자원 사용량을 추적한다.[^14] `readproc` 그룹에 속해 다른 프로세스의 `/proc` 항목을 읽을 수 있다. [1편에서 다룬 리눅스 capability](/ko/blog/aaos-01-android-basics#capability) 중 하나인 `SYS_NICE`로 스케줄링 우선순위도 조정할 수 있다.
- `carpowerpolicyd`는 어떤 구성요소를 켜 두고 어떤 구성요소를 끌지 정하는 전원 정책을 관리한다. VHAL과 권한이 있는 vendor 서비스가 정책 변경을 요청할 수 있다.[^15]
- `evsmanagerd`는 후방 카메라 등의 영상을 Extended View System(EVS) 클라이언트에 전달한다. 이 Android 15 이미지에서는 실행 중이었다. Google은 26Q2부터 EVS API를 지원 중단 대상으로 지정하고 Camera2 사용을 권장한다.[^16]

처음에는 `disabled`가 눈에 걸렸다. `ps`에서 `carwatchdogd`와 `evsmanagerd`가 둘 다 실행 중인 걸 봤기 때문이다. `evsmanagerd.rc`의 주석에 답이 있었다. `disabled`는 `init`이 같은 클래스의 서비스를 한꺼번에 시작할 때 이 서비스는 빼라는 뜻이다. 따로 요청하면 시작할 수 있다.

앞서 추린 `ps` 출력에서 `vehicle_network`(UID 1054)로 실행되는 프로세스는 다섯 개였다. VHAL, 에뮬레이터의 차량 버스 서비스, CAN(Controller Area Network) HAL, IVN(In-Vehicle Network) HAL, 원격 접근 HAL이다. 다섯 프로세스의 SELinux 도메인은 모두 다르다.

## 사용자와 User HAL

두 번째 `com.android.car` 프로세스와 CarSettings, 런처는 모두 사용자 10으로 실행 중이었다. 이 에뮬레이터에는 `ro.fw.mu.headless_system_user=true`가 설정돼 있다. 사용자 0은 백그라운드에서 실행된다.

Android에서는 이런 사용자를 *헤드리스 시스템 사용자*(headless system user)라고 부른다.[^18] 그럼 운전자는 어떤 계정을 쓸까? AAOS 문서에는 이렇게 나온다.

> Headless system user. The headless system user runs in the background and hosts all system services. For Automotive, the system user isn't intended to be used, nor directly accessed, by a physical person. ... In Automotive, all regular users are secondary users.[^19]

AAOS의 기본 설정에서는 사용자 세 명을 동시에 실행할 수 있다. 시스템 사용자, 포그라운드 사용자, 그리고 백그라운드 사용자 한 명이다.[^20]

앞서 클라이언트 목록에서 런처(`u10a174`)와 CarSettings(`u10s1000`)가 모두 사용자 0의 CarService에 연결된 걸 봤다. `singleUser`가 이렇게 동작한다.

> The system instantiates that component in the process running as user 0 only. Any requests to connect to that provider or service, or to broadcast to that receiver, from any user is routed to the process in user 0.[^7]

Android가 호출을 사용자 0으로 보내도 [caller의 UID](/ko/blog/aaos-01-android-basics#calling-identity)에는 요청을 보낸 사용자의 번호가 남는다. Android는 이 번호를 알아낼 때 `UserHandle.getCallingUserId()`를 쓰도록 권장한다.[^7]

에뮬레이터에서 실행 중인 사용자는 두 명이었다.

```text
$ cmd user list
Users:
	UserInfo{0:Driver:813} running
	UserInfo{10:Driver:412} running
```

둘 다 이름이 `Driver`다. 그럼 운전석 디스플레이는 누가 쓸까? AAOS는 사용자와 디스플레이를 *occupant zone*으로 묶는다.[^21] 에뮬레이터의 설정을 열어 봤다.

```text
$ dumpsys car_service --services CarOccupantZoneService
 zoneId=0 info=OccupantZoneInfo{zoneId=0 type=0 seat=1}
 zoneId=0 config={userId=10 displays={displayId=0 displayType=1}{displayId=3 displayType=2} audioZoneId=0}
hasDriverZone: true
```

에뮬레이터에는 zone이 하나뿐이었다. zone 0에 사용자 10이 배정돼 있었고 디스플레이는 메인 화면(0)과 계기판(3) 두 개였다.

### Android는 처음 시작할 사용자를 어떻게 고를까?

부팅할 때 CarService는 User HAL을 거쳐 차량에 어느 사용자를 시작할지 물어볼 수 있다.

> INITIAL_USER_INFO (read/write). This property is called by the Android system to determine which Android user the system starts when the device boots or resumes from Suspend-to-RAM (STR). ... If the HAL doesn't respond, the default behavior is to execute after a timeout period (five seconds by default).[^22]

Google의 부팅 순서도에서 CarService가 이 요청을 보내는 시점을 찾았다.

![Boot User Initialization: User HAL에 초기 사용자를 묻는 흐름](/blog/aaos-explainer/carfw-s27.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 27쪽 "Boot User Initialization". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

CarService를 초기화하는 도중이다. 에뮬레이터의 `CarUserService` 기록을 확인했다.

```text
$ dumpsys car_service --services CarUserService
Initial user: UserHandle{10}
User HAL: supported=true, timeout=15000ms
```

초기 사용자는 10이었다. 그런데 문서에서 기본값이 5초라던 대기 시간이 왜 15초일까? lts5의 `CarUserService`는 `CarSystemProperties.getUserHalTimeout().orElse(5_000)`을 호출한다. 설정값이 없을 때 쓰는 값이 5초다. 이 이미지의 `/system/build.prop`에는 `android.car.user_hal_timeout=15000`이 들어 있었다.

`CarUserService`는 `UserHalService`를 거쳐 요청을 보낸다. 덤프를 보면 어느 사용자가 시작됐는지는 알 수 있다. 하지만 HAL이 그 사용자를 골랐는지, Android가 기본값을 썼는지는 나오지 않는다.

## 주행 상태와 UX 제한

첫 표에서 본 `CarPackageManagerService`는 주행 중에 어떤 activity를 화면에 남겨도 되는지 검사한다. 그럼 Android는 차가 달리고 있다는 걸 어떻게 알까? VHAL에서 올라온 값을 보자.

![UXRestriction Lifecycle: 주행 상태에서 화면 차단까지](/blog/aaos-explainer/carfw-s36.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 36쪽 "UXRestriction Lifecycle: Type 2". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

`CarDrivingStateService`가 주행 상태를 판단하면 `CarUxRestrictionsManagerService`가 그 상태에 맞는 제한을 고른다. 그다음 `CarPackageManagerService`가 activity를 화면에 계속 띄워도 되는지 검사한다.

먼저 `CarDrivingStateService`가 어떤 값을 받는지 봤다. lts5에서는 필수 속성이 세 개, 선택 속성이 한 개다.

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

이 서비스는 `PARK`를 지원하지 않으면 수동변속기로 간주한다. `inferDrivingStateLocked()`의 두 번째 단계에서 이 구분이 쓰인다.

1. 선택한 기어가 `PARK`면 주차 상태다.
2. `PARK`를 지원하지 않는 차라면 주차 브레이크가 걸려 있을 때도 주차 상태로 본다.
3. 그 외에는 속도를 확인한다. 0이면 정차, 0이 아니면 주행이다.

속도를 알 수 없으면 시동 상태를 본다. `LOCK`, `ACC`, `OFF` 중 하나라면 주차 상태다. 여기까지 확인해도 판단할 수 없으면 미상으로 남는다. UX 제한 가이드에서 다루는 상태는 주차(parked), 정차(idling), 주행(moving) 세 가지다.[^23]

에뮬레이터의 지원 기어 목록에는 `PARK`(4)가 있어서 주차 브레이크는 판단에 영향을 주지 않았다. 기어를 `DRIVE`로 선택하고 속도를 10 m/s로 설정했다. 아래 기록에는 `CURRENT_GEAR`에 값을 쓴 줄도 있다. 서비스가 주차 여부를 판단할 때 보는 속성은 `CURRENT_GEAR`가 아니라 `GEAR_SELECTION`이다.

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

로그를 보면 주차(0)에서 정차(1)로, 다시 주행(2)으로 상태가 두 번 바뀌었다. 주행 상태에서 디스플레이 0을 보니 `DO: true`였고 제한 비트 마스크는 `255`였다. 운전자의 주의 분산을 줄이도록 설계한 activity(Distraction Optimized, DO)만 화면에 남을 수 있다는 뜻이다.

어떤 activity가 이 조건을 충족할까? 가이드라인에는 앱 매니페스트의 `distractionOptimized` 선언이 나온다.

> The platform looks only at the declared information before determining if the activity can be permitted to run (or not) in the restricted state.[^24]

lts5의 user 빌드에서는 시스템 앱이 아니면 설치 출처도 검사한다. `CarPackageManagerService`가 앱의 매니페스트를 읽을 때 설치 프로그램의 패키지 이름을 `R.array.allowedAppInstallSources` 목록과 대조한다.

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

AOSP의 목록은 비어 있다. 에뮬레이터의 오버레이에는 설치 프로그램으로 `com.android.vending`(Play 스토어) 하나가 들어 있었다. 그런데 첫 조건이 `!isDebugBuild()`다. 내가 쓴 userdebug 같은 디버그 빌드에서는 이 검사를 건너뛴다.

## 전원 상태

차량 마스터 제어 장치(Vehicle Master Control Unit, VMCU)는 VHAL을 거쳐 Android에 전원 상태를 바꿔 달라고 요청할 수 있다. Android는 자신의 상태를 차량에 보고한다.

> State transitions are triggered by the Vehicle Master Control Unit (VMCU). ... When the driver is finished with driving, the VHAL tells AAOS to enter the Pre Shutdown Prepare phase by sending SHUTDOWN_PREPARE.[^25]

Google의 그림은 콜드 부팅과 절전 모드에서 복귀하는 과정을 나란히 보여 준다. 후자는 RAM에 상태를 남겨 두고 다시 깨어나는 경우다.

![Car Service at Resume: 콜드 부팅과 재개 순서](/blog/aaos-explainer/carfw-s17.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 17쪽 "Car Service at Resume". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

콜드 부팅 때는 CarService가 VHAL에 연결하고 내부 서비스를 초기화한 다음 `car_service`를 등록한다. 그림의 절전 복귀 과정에서는 CarService가 이미 실행 중이라 다시 등록할 필요가 없다.

에뮬레이터에서 두 속성을 읽어 봤다. `AP_POWER_STATE_REQ`는 차량이 요청한 상태이고, `AP_POWER_STATE_REPORT`는 Android가 보고한 상태다.

```text
$ dumpsys android.hardware.automotive.vehicle.IVehicle/default --get 0x11410a00 0x11410a01
1: ... prop: 289475072 (AP_POWER_STATE_REQ) ... int32Values: [0, 0]
2: ... prop: 289475073 (AP_POWER_STATE_REPORT) ... int32Values: [6, 0]
```

요청은 `0`인데 보고는 `6`이다. 두 속성이 서로 다른 열거형을 써서 그렇다. `VehicleApPowerStateReq`에서는 `ON`이 `0`이고, `VehicleApPowerStateReport`에서는 `ON`이 `6`이다.

### 주차 중에도 켜져 있는 건 뭘까?

Garage Mode는 운전자가 차를 쓰지 않는 동안 Android가 예약된 작업을 실행할 시간을 확보해 준다.

> To provide periods of idle time in vehicles, Garage Mode keeps the system awake so that jobs in JobScheduler constrained with idleness can be executed. ... Unlike a phone, when a car isn't being used, it's turned off, which means the car has no idle time window.[^26]

어떤 구성요소를 켜 둘지는 전원 정책이 정한다. `carpowerpolicyd` 덤프에서 다음과 같은 정책 정의를 찾았다.

```text
$ dumpsys android.frameworks.automotive.powerpolicy.ICarPowerPolicyServer/default
  No user interaction power policy: system_power_policy_no_user_interaction(
    enabledComponents: WIFI, CELLULAR, ETHERNET, TRUSTED_DEVICE_DETECTION, CPU,
    disabledComponents: AUDIO, MEDIA, DISPLAY, BLUETOOTH, PROJECTION, NFC, INPUT, ...)
```

`system_power_policy_no_user_interaction` 정책은 디스플레이와 오디오를 끄고 Wi-Fi, 이동통신, 이더넷, CPU는 켜 둔다. 이 발췌만으로는 Garage Mode에서 이 정책을 쓰고 있었는지 알 수 없다.

원격 접근은 별개 기능이다. 이 기능을 지원하는 차에서는 텔레매틱스 제어 장치(TCU)가 애플리케이션 프로세서를 깨워 작업을 전달할 수 있다.

> TCU receives remote tasks from remote server. If the app processor (AP) running AAOS is off, TCU uses the vehicle processor (VP) to wake up the AP. Car Service receives tasks from TCU.[^17]

`ps`에는 원격 접근 HAL이 떠 있었는데 `getCarService`로 `car_remote_access_service`를 조회하니 `null`이 돌아왔다. HAL이 떠 있는 것과 CarService에서 이 기능을 제공하는 건 별개다. 이 caller가 왜 참조를 받지 못했는지는 반환값에 나오지 않는다.

## Android 프레임워크 아래에서는 무슨 일이 일어날까?

내가 바꾼 설정 온도 24°C는 에뮬레이터의 VHAL까지 따라갈 수 있었다. 양산차에서는 Android와 차량 네트워크 사이에서 어떤 일이 일어날까? Android 17 호환성 정의 문서(CDD) 2.5.5절에서 요구사항 두 가지를 살펴봤다.

> Automotive device implementations:
>
> [9.14/A-0-1] MUST gatekeep messages from Android framework vehicle subsystems (e.g., allowlisting permitted message types and message sources).
>
> [9.14/A-0-2] MUST watchdog against denial of service attacks from the Android framework or third-party apps. This guards against malicious software flooding the vehicle network with traffic, which may lead to malfunctioning vehicle subsystems.

9.14절은 제조사가 이런 기능을 어디에 구현할 수 있는지 예를 든다.

> Android Automotive devices are expected to exchange data with critical vehicle subsystems by using the vehicle HAL to send and receive messages over vehicle networks such as CAN bus. The data exchange can be secured by implementing security features below the Android framework layers to prevent malicious or unintentional interaction with these subsystems.[^27]

요구사항은 Android 프레임워크의 차량 하위 시스템에서 오는 메시지를 걸러내고 서비스 거부 공격을 감시하라는 것이다. 허용 목록은 그 방법의 한 예다. Google의 차량 시스템 격리 문서에는 VHAL이 할 수 있는 일도 나온다.[^2]

> Vehicle HAL level. Allows for an additional layer of protection and assurance that messages sent to vehicle subsystems originate from a legitimate source. Can also be used to rate limit messages, preventing malicious apps from flooding the CAN bus and potentially interfering with vehicle subsystems.

VHAL 참조 구현의 `PendingRequestPool`은 클라이언트 하나가 동시에 응답을 기다릴 수 있는 요청 수를 제한한다. 이 수가 CAN 버스에 메시지를 보내는 빈도를 정하지는 않는다. 제조사는 VHAL이나 별도의 게이트웨이에서 전송 빈도를 제한할 수 있다.

## 마치며

차량 에뮬레이터에만 있는 이름이 18개에서 19개로 늘어난 건 그사이에 CarService가 `car_service`를 등록했기 때문이다. 나는 Android의 부팅 완료 신호인 `sys.boot_completed`를 기다렸다. 그런데 CarService가 이름을 등록하려면 먼저 VHAL에 연결하고 내부 서비스도 초기화해야 했다.

내 테스트 프로그램은 `power`의 Binder 참조를 받았다. 그럼 전원 정책도 바꿀 수 있을까? 코드를 보니 전원 정책을 읽을 때와 바꿀 때 필요한 권한이 달랐다. 공격자 입장에서는 caller의 UID와 SELinux 도메인뿐 아니라 메서드마다 어떤 권한을 검사하는지까지 봐야 한다.

Android는 VHAL에서 올라온 값으로 주행 상태를 판단한다. 에뮬레이터에서 주행 상태가 주차, 정차, 주행 순으로 바뀌었다. 주행 중에 메인 디스플레이를 보니 DO 요건을 충족한 activity만 화면에 남을 수 있었다.

설정 온도는 반대로 Android에서 VHAL로 내려간다. 앞줄 왼쪽 좌석의 설정 온도를 17°C에서 24°C로 바꾸고 VHAL에서 다시 읽어 보니 24°C가 나왔다. 에뮬레이터에서는 VHAL이 새 설정값을 메모리에 저장하는 데서 끝난다. 이 값을 받아 동작할 실제 냉난방 장치는 없다.

읽어주셔서 감사합니다.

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
