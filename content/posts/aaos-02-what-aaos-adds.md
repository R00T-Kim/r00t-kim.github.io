![AAOS Teardown #2 AAOS가 Android에 더한 것](/blog/aaos-explainer/aaos_teardown_2.webp)

안녕하세요, Out of Bounds의 연구원 Gnosis입니다. AAOS Teardown 연재의 두 번째 글입니다.

차량 에뮬레이터와 폰 에뮬레이터를 나란히 띄우고 Binder 서비스 목록을 비교했다. 처음 셌을 때 차량 에뮬레이터에만 있는 서비스 이름은 18개였다.

그런데 정작 AAOS의 중심이라는 CarService가 목록에 없었다.

부팅이 끝났다는 신호를 확인하고 받은 목록이었다. 나중에 다시 받아 보니 `car_service`가 추가돼 있었다. CarService는 언제 시작하고, 무엇을 준비한 뒤에야 서비스 매니저에 자신을 등록할까?

이번 글에서는 이 질문에서 출발해 AAOS가 Android에 더한 구성요소들을 살펴본다. Android 15 x86_64 차량 에뮬레이터에서 관찰한 결과를 `android-automotiveos-15.0.0_lts5` 소스와 비교했다.

---

## AAOS, Android Auto, GAS

세 이름이 자주 섞인다. Google의 공식 문서[^1]를 기준으로 구분하면 다음과 같다.

- **AAOS**(Android Automotive OS)는 차량의 인포테인먼트 하드웨어에서 직접 실행되는 Android다. 이 연재의 대상이다.
- **Android Auto**는 폰에서 실행되는 앱의 화면을 차량 디스플레이에 띄우는 방식이다. 앱 코드는 폰에서 실행되고 차량 쪽은 화면과 입력을 주고받는다. 차량의 운영체제가 AAOS일 필요는 없다.
- **GAS**(Google Automotive Services)는 지도, 어시스턴트, Play 스토어처럼 Google이 자동차 제조사에 라이선스하는 앱과 서비스 묶음이다. AAOS를 사용하더라도 GAS를 탑재할지는 제조사가 선택한다.

내가 띄운 차량 에뮬레이터의 운영체제는 AAOS다. `/system/priv-app/AndroidAutoReceiverStubPrebuilt/`에는 Android Auto 수신부의 자리를 표시하는 APK가 있다. GAS도 탑재돼 있다. `ps`에서 확인한 런처, 어시스턴트, Google Play 서비스의 프로세스 이름은 다음과 같다.

```text
com.android.car.carlauncher
com.google.android.carassistant:search
com.google.android.carassistant:interactor
com.google.android.gms
```

### 에뮬레이터와 AOSP 소스는 얼마나 같을까?

[AAOS 릴리스](https://source.android.com/docs/automotive/start/releases)에는 연도와 분기를 붙인다. 예를 들어 26Q2는 Android 17을 기반으로 한 2026년 2분기 릴리스다. AOSP에는 자동차용 장기 지원 브랜치도 따로 있다.

내가 사용한 차량 에뮬레이터는 Android 15이고 security patch level은 2025-12-05다. 같은 패치 수준의 AOSP 태그 `android-automotiveos-15.0.0_lts5`를 소스 비교 기준으로 골랐다. 이하 lts5라고 부른다.

그렇다면 에뮬레이터에서 실행되는 코드도 lts5와 같을까?

에뮬레이터에서 CarService와 관련 라이브러리를 꺼내 디컴파일하고, 클래스 11개의 메서드 이름과 문자열 상수를 lts5 소스와 비교했다. 7개에서는 차이를 찾지 못했고, 나머지 4개에는 lts5에 없는 코드가 있었다.

| 클래스 | 에뮬레이터에서 확인한 차이 |
| --- | --- |
| `CarPackageManagerService` | 주행 중 화면 차단 여부를 검사하는 경로가 다르다. lts5에서는 `onActivityCameOnTop` 콜백을 거치고, 에뮬레이터에서는 `handleTaskAppeared` 등으로 task 이벤트를 처리한다. |
| `CarActivityService` | task의 등장과 정보 변경을 알리는 `notifyTaskAppeared`와 `notifyTaskInfoChanged`가 추가됐다. |
| `CarUserService` | `supportsSecurePassengerUsers()`가 참이면 화면 잠금을 설정한 사용자의 저장소를 확인한다. 잠금이 풀려 있으면 사용자를 시작하기 전에 다시 잠근다. |
| `CarMediaService` | 미디어 소스가 `null`이면 `setPrimaryMediaSource` 호출을 건너뛴다. |

Android 버전과 security patch level이 같아도 실제 코드는 달랐다. 그래서 구현을 따라갈 때는 lts5 소스를 읽고, 에뮬레이터의 동작과 관련된 부분은 기기의 코드와 대조했다.

### AAOS는 Android의 fork인가?

Google은 AAOS를 이렇게 설명한다[^1].

> Android Automotive is Android. Android Automotive is not a fork or parallel development of Android. It is the same codebase and lives in the same repository as the Android shipped on phones, tablets, etc.

AAOS는 Android를 따로 fork해서 만든 운영체제가 아니다. 폰, 태블릿과 같은 코드베이스를 사용한다.

그렇다면 폰에서 발견된 취약점이 AAOS에도 그대로 있을까?

이 질문에 답하려면 먼저 코드의 출처를 구분해야 한다.

| 구분 | 대표적인 구성요소 |
| --- | --- |
| Android 공통 코드 | Bluetooth stack, 미디어 프레임워크, 커널 |
| AAOS에서 추가한 코드 | CarService, CarSettings, 차량용 시스템 서비스 |
| 제조사 구현 | 제조사의 VHAL 구현, 자체 앱과 서비스 |

Android 공통 코드에서 발견된 취약점이라면 AAOS에도 영향을 줄 수 있다. 특정 차량이 영향을 받는지 판단하려면 그 차량의 이미지에서 해당 코드의 버전과 빌드 구성, 입력 경로를 확인해야 한다. 앞서 CarService를 비교했을 때도 Android 버전과 패치 수준은 같았지만 구현은 달랐다.

코드의 출처만으로는 패치가 어느 보안 공지에 실릴지 알 수 없다. [AAOS 보안 공지](https://source.android.com/docs/security/bulletin/aaos)는 일반 Android 보안 공지를 보충한다. Google은 AAOS 패치의 출처로 AOSP와 Linux 커널뿐 아니라 자동차 제조사와 SoC 제조사도 명시한다.

이제 AAOS가 Android에 어떤 구성요소를 추가했는지 차량 에뮬레이터에서 직접 살펴보자.

---

## 차량 구성요소

처음 Binder 서비스 목록에서 찾던 이름은 `car_service`였다. 그렇다면 CarService를 실행하는 프로세스의 이름도 `car_service`일까?

차량 에뮬레이터에서 `ps`로 차량 관련 프로세스를 골라냈다. 여기서 눈여겨볼 열은 `PPID`(Parent Process ID)와 `NAME`이다.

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

`NAME` 열에 `car_service`는 없다. 대신 `com.android.car`가 두 개 보인다. 하나는 사용자 0(UID 1000), 다른 하나는 사용자 10(UID 1001000)에서 실행된다. CarService가 실행되는 쪽은 사용자 0이다. `car_service`는 프로세스 이름이 아니라 CarService가 서비스 매니저에 등록하는 Binder 서비스 이름이다.

`PPID`를 기준으로 나누면 두 그룹이 보인다.

- **PPID 1 (`init`)**: `carwatchdogd`, `carpowerpolicyd`, `evsmanagerd` 같은 네이티브 데몬과 VHAL을 비롯한 차량 HAL이 여기에 속한다.
- **PPID 418 (`zygote`)**: `com.android.car`, CarSettings, 차량 런처처럼 `zygote`에서 fork된 프로세스다.

그렇다면 앱이 차량 속성을 읽을 때 요청은 이 중 어떤 프로세스를 거칠까?

앱에서 앞줄 왼쪽 좌석의 공조 설정 온도를 읽는다고 하자. 위의 `ps` 출력에서 요청을 받는 쪽은 CarService(PID 1229)와 차량 HAL(VHAL, PID 218)이다.

```text
앱 프로세스 (CarPropertyManager)
    ↓ Binder
com.android.car (사용자 0, PID 1229)
    CarService 안의 CarPropertyService
    ↓ Binder
VHAL 프로세스 (PID 218)
    메모리에 저장된 속성값
```

`CarPropertyManager`는 `android.car` 라이브러리의 일부로 앱 프로세스 안에서 실행된다. 이름이 비슷한 `CarPropertyService`는 사용자 0의 `com.android.car` 프로세스 안에서 실행된다. 앱에서 CarService로, 다시 CarService에서 VHAL로 요청을 넘길 때마다 Binder를 사용한다. 그림의 화살표는 요청이 넘는 두 프로세스 경계를 표시한 것이다.

이 에뮬레이터에서는 VHAL이 메모리에 저장한 값을 돌려준다. 실제 차량에서는 제조사가 VHAL을 구현한다. 차량 네트워크에 연결하는 방식은 차마다 다르다. 예를 들어 게이트웨이나 MCU를 거칠 수 있다.

미디어, 네트워크, 블루투스는 AAOS에서도 Android 공통 서비스를 쓴다. 여기에 차량용 제어가 더해지기도 한다. 예를 들어 CarService 안의 `CarAudioService`는 [오디오 zone별로 출력 장치를 볼륨 그룹으로 묶어 관리한다](https://source.android.com/docs/automotive/audio/volume-management).

Google의 AAOS 교육 자료는 Android 공통 서비스와 차량용 서비스를 나란히 보여준다.

![Car Framework: Android 스택 안의 차량 구성요소](/blog/aaos-explainer/carfw-s06.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 6쪽 "Car Framework". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

왼쪽 열은 폰에서도 볼 수 있는 앱, Android API, System Server, HAL이다. 오른쪽 열에는 차량용 앱과 Car API, Car Service, Vehicle HAL, Car Watchdog이 있다. 두 열 사이의 작은 상자가 `CarServiceHelperService`다. `system_server` 안에서 CarService를 시작하는 역할을 맡는다.

그림에서 System Server와 Car Service는 모두 “Privileged”에 속한다. 에뮬레이터에서도 둘 다 UID 1000으로 실행됐다. 그림에 나오지 않는 차이는 SELinux 도메인이다. 이 기기의 정책은 CarService의 `carservice_app` 도메인에서 VHAL로 보내는 직접 Binder 호출은 허용하지만, CarSettings가 속한 `system_app` 도메인에서는 허용하지 않는다.

Google의 차량 시스템 격리 문서[^2]는 각 계층의 역할을 이렇게 나눈다.

> To ensure car system integrity, Android Automotive protects incoming data at these levels:
>
> Apps. System verifies an app has permission to talk to Car subsystems.
>
> Well-defined APIs. Generic APIs do not accept arbitrary data blobs (APIs must be well defined).
>
> Car Service. Updates allowed only through OTA (or USB), with full-disk encryption and verified boot. Can't be sideloaded.
>
> Vehicle HAL. Verifies specific messages are allowed.

공조 설정 온도를 예로 들면, 앱이 그 값을 읽을 권한이 있는지와 속성 자체가 읽기를 지원하는지는 서로 다른 질문이다. 전자는 CarService가 확인하고, 참조 VHAL은 속성과 area의 접근 설정을 확인한다.

---

## CarService의 시작과 구조

처음 서비스 목록에서 `car_service`가 보이지 않았던 이유를 알아보려고 `system_server`가 CarService를 시작하는 시점부터 서비스 매니저에 이름이 올라갈 때까지 따라갔다.

### CarService를 띄우는 쪽

CarService는 혼자 뜨지 않는다. system_server 안의 `CarServiceHelperService`가 부팅 중에 바인드(bindService)해서 띄운다.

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

액션 `android.car.ICar`, 패키지 `com.android.car`로 사용자 0에서 바인드하고, `BIND_AUTO_CREATE`라서 서비스가 없으면 만든다. 기기에서도 그렇게 보인다.

```text
$ dumpsys activity services com.android.car
  * ServiceRecord{e8fe3dd u0 com.android.car/.CarService c:android}
    intent={act=android.car.ICar pkg=com.android.car}
    app=ProcessRecord{49f8b52 1229:com.android.car/1000}
```

`c:`는 최근에 이 서비스를 시작하거나 바인드한 패키지 필드(`mRecentCallingPackage`)를 표시한다. 다만 이 줄 전체는 `toString()`이 처음 불릴 때 만들어져 그대로 남는다. 이 필드는 서비스가 처음 요청될 때 채워지므로 여기에는 처음 요청한 쪽인 `android`, 즉 system_server가 찍혀 있다. 같은 덤프의 `recentCallingPackage=`는 지금 값인 `com.android.systemui`다. source.android.com에 공개된 교육 자료 [Car Framework Core](https://source.android.com/docs/automotive/car-framework-core)(PDF)에도 같은 순서가 나온다.

> Car Service is launched by System Server via CarServiceHelperService during the device boot phase.

![Car Service Inter-Process Communication: CarServiceHelperService와 CarService](/blog/aaos-explainer/carfw-s12.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 12쪽 "Communication between Car Service and System Server". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

왼쪽(1)이 바인드가 끝나서 `onServiceConnected`로 ICar Binder를 받는 단계, 오른쪽(2)이 그 Binder로 `ICar.aidl` 메서드를 부르는 단계다. 위 `bindToCarService` 코드와 `dumpsys`의 `c:android`가 왼쪽 단계에 해당한다. 앱이 CarService에 연결하는 그림(같은 자료 11쪽)도 상자 이름만 `Car.java`로 바뀌고 구조가 똑같다.

연결되면 system_server는 `ICar.setSystemServerConnections`(ICar의 0번 메서드)를 불러서 자기 쪽 도우미 객체를 넘긴다. 이 메서드는 모든 앱이 받는 같은 `ICar` 인터페이스에 들어 있어서 CarService가 메서드 안에서 직접 막는다.

```java
// packages/services/Car/service/src/com/android/car/ICarImpl.java
    public void setSystemServerConnections(ICarServiceHelper carServiceHelper,
            ICarResultReceiver resultReceiver) {
        ...
            assertCallingFromSystemProcess();
            mCarServiceHelperWrapper.setCarServiceHelper(carServiceHelper);
```

"검사는 메서드마다 callee가 한다"는 원칙의 실제 예다. 같은 인터페이스 안에 system_server가 부를 메서드와 앱용 메서드가 섞여 있고 그 구분은 이 한 줄이 한다. lts5의 이 함수는 caller UID가 `Process.SYSTEM_UID`(1000)와 정확히 같은지만 본다(`if (uid != Process.SYSTEM_UID) throw new SecurityException("Only allowed from system")`). 그래서 system_server만이 아니라 user 0에서 UID 1000으로 도는 프로세스는 모두 통과하고, user 10에서 도는 system UID 앱(UID 1001000, 예: CarSettings)은 걸린다.

### builtin 패키지와 updatable 패키지

`com.android.car` 패키지의 `CarService` 클래스는 껍데기다.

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

여기 31은 Binder 스레드를 최대 몇 개까지 둘지 정하는 설정값이다. 1편에서 내가 셌을 때 system_server Binder 스레드는 32개였는데, 그것은 실제로 떠 있는 스레드 수라 이 설정값과는 세는 대상이 다르다.

parent 클래스 `ServiceProxy`가 시작할 때 다른 패키지에서 진짜 구현 클래스(`CarServiceImpl`)를 불러온다.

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

어느 패키지에서 불러오는지는 `UpdatablePackageContext.create`가 정한다.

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

순서대로 읽으면 이렇다. 시스템 속성 `ro.android.car.carservice.package`에서 패키지 이름을 읽고 그 패키지가 시스템 앱인지 확인한 다음 그 패키지의 코드를 자기 프로세스에 올린다. 기기 값은 이렇다.

```text
$ getprop ro.android.car.carservice.package
com.android.car.updatable
$ pm path com.android.car
package:/system/priv-app/CarService/CarService.apk
$ pm path com.android.car.updatable
package:/system/priv-app/CarServiceUpdatableNonModule/CarServiceUpdatableNonModule.apk
```

두 패키지는 서명 키가 다르다(`b4addb29` 대 `d7f1f224`). `com.android.car.updatable`은 자기 UID(10168)를 따로 가진 패키지인데 그 코드가 system UID 프로세스 안에서 돈다. 소스 주석대로 "UID는 다르지만 신뢰할 수 있는 시스템 앱이라 괜찮다"는 판단이다. 로더에 직접 보이는 검사는 시스템 앱 상태다. 그 상태의 신뢰는 Verified Boot가 보호하는 원본 패키지와 패키지 관리자의 설치, 업데이트 검사에 기대고 있다. 업데이트에는 허용된 키 회전을 포함한 서명 호환성과 설치 조건이 적용된다. 따라서 이 로더는 임의의 일반 앱 코드를 받아들이지 않는다.

여기 쓰인 플래그의 설명은 Android 참조 문서에 이렇게 실려 있다.

> CONTEXT_IGNORE_SECURITY: ignore any security restrictions on the Context being requested, allowing it to always be loaded. For use with CONTEXT_INCLUDE_CODE to allow code to be loaded into a process even when it isn't safe to do so. Use with extreme care!

`CONTEXT_INCLUDE_CODE`만 쓰면 남의 코드를 내 프로세스에 올릴 때 보안 제한이 걸리고 안전하지 않으면 `SecurityException`이 난다. `CONTEXT_IGNORE_SECURITY`는 그 제한을 끄는 플래그다. 문서가 "Use with extreme care!"라고 적은 플래그를 system UID 프로세스가 쓰고 있고, 그걸 대신하는 안전장치가 위의 `isSystemApp() || isUpdatedSystemApp()` 확인이다[^3].

AAOS 문서의 설명만으로는 보이지 않는 구조도 있다. 앞에서 인용한 보안 문서는 CarService를 "OTA(또는 USB)로만 갱신되고 사이드로드할 수 없다"고 설명한다. 그런데 코드는 시스템 파티션에 있는 원본뿐 아니라 `isUpdatedSystemApp()`, 즉 시스템 앱 위에 업데이트 APK가 설치된 경우도 받아들인다. 업데이트 APK도 원본 키(`d7f1f224`)와의 서명 호환성 및 설치 정책을 통과해야 한다. 실제로 기기에 있는 같은 키로 서명된 `CarServiceUpdatableNonModule.apk`를 `adb install`로 업데이트 설치해 보니 받아들여졌고, CarService를 다시 띄우자 구현을 시스템 파티션이 아니라 `/data/app` 아래 업데이트본에서 읽어 들였다. OTA를 거치지 않고도 같은 키로 서명한 APK면 CarService 구현이 바뀐다는 뜻이다. 이 에뮬레이터는 공개 테스트 키로 서명된 빌드라 가능했고, 양산 차에서는 제조사 서명 키가 있어야 한다.

실용적으로는 CarService 코드를 분석하려면 `CarService.apk`가 아니라 `CarServiceUpdatableNonModule.apk`를 봐야 한다. 앞의 것에는 껍데기만 있다.

### 등록 순서

진짜 구현 `CarServiceImpl.onCreate`가 하는 일이다.

```java
// packages/services/Car/service/src/com/android/car/CarServiceImpl.java
    public void onCreate() {
        ...
        mVehicle = VehicleStub.newVehicleStub();                 // 1. VHAL에 연결
        ...
        mICarImpl = new ICarImpl.Builder()
                .setServiceContext(this)
                .setBuiltInContext(getBuiltinPackageContext())
                .setVehicle(mVehicle)
                ...
                .build();
        mICarImpl.init();                                         // 2. 내부 서비스 전부 초기화
        mVehicle.linkToDeath(mVehicleDeathRecipient);
        ServiceManagerHelper.addService("car_service", mICarImpl);  // 3. 서비스 매니저에 등록
        SystemPropertiesHelper.set("boot.car_service_created", "1");
```

처음 받은 서비스 목록에 `car_service`가 없었던 이유가 여기 있다. `sys.boot_completed=1`은 Android가 부팅을 마쳤다는 뜻이다. CarService는 VHAL에 연결하고 내부 서비스를 초기화한 뒤 `car_service`를 등록하고 나서야 `boot.car_service_created`를 `1`로 설정한다.

두 신호 사이에 목록을 받으면 `car_service`가 아직 없을 수 있다. 내가 나중에 다시 비교했을 때 차량 에뮬레이터에만 있는 이름은 18개에서 19개로 늘었다. 새로 보인 이름은 `car_service` 하나였다.

Google의 시작 순서 그림에서도 서비스 매니저 등록은 맨 마지막이다.

![Car Service 시작 순서](/blog/aaos-explainer/carfw-s16.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 16쪽 "Car Service". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

그림에서 “Car Service Start”는 `CarServiceHelperService`가 바인드하는 시점이고, “Register to Service Manager”가 `addService`를 호출하는 시점이다.

그림 왼쪽에는 “Car Service runs as 'com.android.car' process and is highly privileged.”와 “All permission checks for Car APIs are performed in Car Service.”라고 적혀 있다.

코드의 `mVehicle.linkToDeath(mVehicleDeathRecipient)`는 VHAL 프로세스가 죽었을 때 알림을 받겠다는 등록이다. 그다음 일어나는 일은 교육 자료의 크래시 복구 슬라이드에 실려 있다.

![Car Service Crash Recovery](/blog/aaos-explainer/carfw-s18.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 18쪽 "Car Service Crash Recovery". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

"In the event that the vehicle HAL crashes, Car Service finishes and restarts."와 "By default, all clients of Car Services are killed as there is no guarantee that an app will function properly after Car Service is restarted."에 따르면 VHAL이 죽을 때 CarService도 스스로 끝나고 다시 뜨며, 연결된 클라이언트도 기본적으로 종료된다.

이 복구 방식에서는 VHAL이나 CarService의 크래시가 연결된 앱의 가용성에도 영향을 줄 수 있다. 다만 CarService를 실제로 죽여보지는 않았으므로, 이 이미지에서 종료되는 앱의 범위와 복구 시간은 확인하지 않았다. 재시작 뒤 memory layout도 별도 확인이 필요하다. 같은 zygote에서 다시 만들어진다면 zygote가 물려주는 매핑은 유지될 것으로 예상되지만, 재시작 전후 매핑을 실제로 비교한 대상은 블루투스 앱이다.

### carservice_app 도메인

`seapp_contexts`의 `name=com.android.car` 규칙 때문에 두 프로세스 모두 `carservice_app` 도메인이다. 이 도메인의 정책 원본은 이렇게 시작한다.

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

`hal_client_domain(A, B)`는 "도메인 A를 HAL B의 클라이언트로 만든다"는 매크로다. 이 매크로 짝이 무엇을 허용하는지는 Android의 AIDL HAL 문서에 예시로 나와 있다.

```text
 public/hal_foo.te:
 // allow binder connection from client to server
 binder_call(hal_foo_client, hal_foo_server)
 // allow client to find the service, allow server to register the service
 hal_attribute_service(hal_foo, hal_foo_service)
```

클라이언트 묶음(`hal_foo_client`)에서 서버 묶음(`hal_foo_server`)으로 Binder 호출을 허용하고, 클라이언트는 서비스를 찾고 서버는 등록하게 한다[^4]. 이처럼 찾기(find)와 호출(call)은 서로 다른 규칙으로 허용된다. 그러니 `hal_client_domain(carservice_app, hal_vehicle)` 한 줄이 VHAL에 Binder 호출을 보낼 수 있는 허가의 출처다. AAOS의 VHAL 네이티브 클라이언트 문서도 새 데몬을 VHAL 클라이언트로 만들 때 같은 줄(`hal_client_domain(my_native_daemon, hal_vehicle)`)을 쓰라고 안내한다. CarSettings의 `system_app` 정책에는 이 줄이 없다. 기기 정책을 풀어 계산한 결과도 `carservice_app`의 find, call 허용과 `system_app`의 거부를 보여준다. VHAL을 직접 부를 수 있는지는 UID가 아니라 SELinux 도메인이 가른다.

---

## CarService의 Binder 인터페이스

CarService의 시작과 구성을 확인했으니, 이제 앱이 어떻게 연결하고 어떤 Binder 객체를 받는지 본다.

### car_service의 접근 조건

CarService의 매니페스트 선언이다.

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

`exported="true"`이고 `android:permission` 속성이 없다. Android 매니페스트 문서의 두 속성 설명을 보면 뜻이 분명하다.

> android:exported — Whether components of other applications can invoke the service or interact with it. It's "true" if they can, and "false" if not.
>
> android:permission — If this attribute isn't set, the permission set by the `<application>` element's permission attribute applies to the service. If neither attribute is set, the service isn't protected by a permission.

CarService는 둘 다 해당한다. 다른 앱이 바인드할 수 있고 바인드에 필요한 권한도 없다[^5].

`singleUser="true"`는 사용자가 여럿이어도 사용자 0에 인스턴스 하나만 두고 모든 사용자가 그것을 같이 쓴다는 뜻이다. 그런데 이 속성의 Android 참조 문서에는 이런 문장이 있다.

> Enabling single user mode forces "exported" of the component to be false, to help avoid introducing multi-user security bugs. This feature is only available to applications built in to the system image; you must hold the permission INTERACT_ACROSS_USERS in order to use this feature.

문서대로라면 CarService는 export되지 않아야 한다. 실제는 다르다. lts5의 매니페스트 파서(`frameworks/base/core/java/com/android/internal/pm/pkg/component/ParsedServiceUtils.java`)는 `android:exported`가 적혀 있으면 그 값을 그대로 쓰고(`service.setExported(sa.getBoolean(R.styleable.AndroidManifestService_exported, ...))`), `singleUser`는 `FLAG_SINGLE_USER` 플래그만 켠다. 이 파서에는 singleUser 때문에 exported를 끄는 코드가 없고, 아래 클라이언트 목록에서 사용자 10의 일반 앱이 CarService에 붙어 있는 것도 export가 유지된다는 증거다. 실제로 사용자 10의 일반 앱에서 `bindService`로 CarService에 바인드해 보니 연결돼 `android.car.ICar` 인터페이스를 받았다. `singleUser`는 외부 바인드를 막지 않는다. 문서의 설명과 매니페스트, 파서, 실제 클라이언트 목록을 함께 봐야 하는 지점이다[^6].

앱 쪽 라이브러리(`car-lib`의 `Car.java`)는 먼저 서비스 매니저에서 `car_service`를 찾고 그게 안 되면 이 액션으로 바인드한다. 두 길 모두 같은 객체(`ICarImpl`)를 돌려준다. 실제로 이 에뮬레이터에서 CarService에 연결된 프로세스들을 보면 이렇다.

```text
$ dumpsys activity services com.android.car   (CarService에 연결된 클라이언트만 추림)
system/1000                                         ← system_server
com.android.systemui/u0a223
com.android.car.cluster.home/u0a148
com.android.car.carlauncher/u10a174
com.android.car.settings/u10s1000
com.android.car.media/u10a160
com.android.car.messenger/u10a169
com.google.android.carassistant:interactor/u10a211
com.google.android.gms/u10a212
com.google.android.apps.automotive.inputmethod/u10a217   ← untrusted_app 도메인
...
```

마지막 줄의 입력기 앱은 기기의 `ps`에서 `untrusted_app` 도메인(`u:r:untrusted_app:s0:c217,c256,c522,c768`)으로 도는 앱이다. 일반 앱도 실제로 CarService의 클라이언트다. 문은 열려 있고 무엇을 해줄지는 문 안쪽의 각 메서드가 검사한다. 이 구조를 두고 앞에서 본 시작 순서 슬라이드는 Car API의 권한 검사를 모두 CarService 안에서 한다고 적었다.

### 한 프로세스 안의 내부 서비스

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

내가 센 CarService 내부 서비스는 38개였다. 속성, 전원, 사용자, 오디오, 블루투스, 계기판, 진단, 기기 정책 등을 담당하는 Java 객체가 한 프로세스 안에 있다. CVE-2025-26418과 관련된 `CarDevicePolicyService`도 그중 하나다.

앱은 `ICar.getCarService("이름")`에 이름을 넘겨 Binder 참조를 받는다. 여기서 이름과 객체는 일대일로 대응하지 않는다. `ICarImpl.getCarService`의 `switch`에는 명시적인 `case`가 37개다. `default` 분기에서도 기능 설정에 따라 `car_wifi_service`(`persistApSettings`), `car_display_compat_service`, 실험 기능 이름 등을 처리한다.

Car Framework Core 자료의 그림은 `ICar.getCarService("class")` 단계에 "Checks client permission"이라고 적어둔다. 서비스 객체를 받을 때 권한을 본다는 뜻으로 읽힌다. 실제 `switch` 문을 보면 일부만 그렇다.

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

진단, 내비게이션, 계기판(`cluster_service`, 이 에뮬레이터에서는 꺼짐), VMS, 테스트 서비스 등은 객체를 넘기기 전에 권한을 본다. 속성, 전원, 패키지 서비스는 검사 없이 넘긴다. 공조(`HVAC_SERVICE`), 실내(`CABIN_SERVICE`), 차량 정보, 센서, 제조사 확장 이름도 전부 같은 `CarPropertyService` 객체를 돌려준다. 이를 확인하려고 `car_service`에서 Binder 객체를 받아 그 객체에 다시 요청을 보내는 짧은 Java 실험 프로그램을 만들어 root 셸에서 UID를 바꿔 실행했다. 차량 권한이 없는 TTS 앱의 UID로도 속성 서비스 객체는 받았고, 읽기, 쓰기 메서드를 호출할 때 거부됐다. 실험 프로세스의 SELinux 도메인은 `su`였다.

교육 자료는 이 관계를 앱 프로세스와 CarService 프로세스로 나눠 그린다.

![Car Service and Car Managers](/blog/aaos-explainer/carfw-s08.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 8쪽 "Car Service and Car Managers". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

점선 위 "Client App Process"에 `Car`와 `CarXYZManager`가 있고, 점선 아래 "Car Service Process"에 `ICarImpl`, `CarXYZService`, `XYZHALService`, `VehicleHal`이 있다. 두 프로세스를 잇는 건 `ICar Binder`와 `ICarXYZService Binder` 두 화살표뿐이다. `getCarService("property")`로 받는 객체가 오른쪽 `ICarXYZService Binder`(여기서는 `ICarProperty`)이고, 그 아래 `XYZHALService`가 `PropertyHalService`다. 같은 자료 10쪽은 "Important Note: Every service within Car Service is not a separate process, but a separate object within the Car Service process."라고 따로 강조한다.

공격자가 이 중 어느 하나에서 코드 실행을 얻으면 CarService 전체의 identity(system UID, `carservice_app`)을 얻는다. 서비스 사이에 프로세스 경계가 없다. 앱 쪽에서 보이는 `CarPropertyManager`, `CarAudioManager` 같은 매니저 클래스는 앱 프로세스 안에서 도는 클라이언트 코드일 뿐이다. 경계는 매니저가 아니라 그 뒤의 Binder 호출에 있다.

### 서비스 지도

위 `switch` 문이 차량 권한 없는 UID에 어떤 객체를 내주는지 재봤다. 같은 실험 프로그램을 TTS 앱 UID(1010218)로 실행해 `getCarService(이름)`을 이름마다 하나씩 보냈다. 이때도 `su` 도메인에서 실행했으므로 아래 결과는 UID에 따른 판정이다. case 이름 37개 중 36개를 시험했다. 나머지 하나인 `experimental_car_keyguard_service`와 `default` 분기의 두 이름은 권한 없는 앱에서 따로 보내 봤는데, `car_wifi_service`는 Binder 객체가 돌아왔고 `experimental_car_keyguard_service`와 `car_display_compat_service`는 없는 이름과 똑같이 `null`이었다. 시험한 36개의 결과는 셋으로 갈린다.

| 결과 | 이름 |
| --- | --- |
| Binder 참조를 받은 이름(24개) | `audio`, `app_focus`, `package`, `power`, `cabin`, `hvac`, `info`, `property`, `sensor`, `vendor_extension`, `projection`, `uxrestriction`, `car_media`, `car_occupant_zone_service`, `car_bugreport`, `car_user_service`, `car_watchdog`, `car_performance`, `android.car.input`, `car_device_policy_service`, `cluster_home_service`, `car_evs_service`, `car_telemetry_service`, `car_activity_service` |
| `SecurityException`(7개) | `diagnostic`(`CAR_DIAGNOSTICS` 등), `car_navigation_service`(`CAR_NAVIGATION_MANAGER`), `vehicle_map_service`, `vehicle_map_subscriber_service`(VMS 권한), `car-service-test`, `storage_monitoring`, `drivingstate`(`CAR_DRIVING_STATE`) |
| `null`(5개, 기능 꺼짐) | `cluster_service`, `occupant_awareness`, `car_occupant_connection_service`, `car_remote_device_service`, `car_remote_access_service` |

`null`은 `getCarService` 첫 줄의 `mFeatureController.isFeatureEnabled(serviceName)` 검사에서 걸린 것이다. 이 에뮬레이터에서 꺼진 기능이고 실제 차에서는 켜져 있을 수 있다(예를 들어 원격 접근). Binder 참조가 돌아온 이름은 24개였다. 그중 `cabin`, `hvac`, `info`, `property`, `sensor`, `vendor_extension`은 모두 같은 `CarPropertyService`를 가리킨다. 24개는 서로 다른 객체의 수가 아니다. 실제 메서드 실행 여부는 각 메서드 안의 권한 검사와 인자 검사에 달려 있다. 전원 서비스를 예로 들면 메서드마다 이렇게 다르다.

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

보호 수준은 기기의 `pm list permissions -g -f`에서 확인했다. `READ_CAR_POWER_POLICY`는 normal이라 매니페스트에 적기만 한 앱도 현재 전원 정책을 읽는다.

반대쪽, 즉 각 서비스가 VHAL에 어떻게 닿는지도 `ICarImpl` 생성자에서 보인다. `VehicleHal`은 속성을 용도별로 나눠 맡는 내부 HAL 서비스 9개를 갖고 있고(`VehicleHal.java`의 `mAllServices`), `ICarImpl`이 그중 하나씩을 CarService 서비스에 넘긴다.

| VehicleHal 안의 서비스 | 쓰는 CarService 서비스 | 맡는 VHAL 속성 예 |
| --- | --- | --- |
| `PropertyHalService` | `CarPropertyService` | 공조, 문, 창문, 속도 등 일반 속성 |
| `PowerHalService` | `CarPowerManagementService`, `CarRemoteAccessService` | `AP_POWER_STATE_REQ/REPORT`, 밝기 |
| `UserHalService` | `CarUserService` | `INITIAL_USER_INFO`, `SWITCH_USER`, `CREATE_USER` 등 |
| `InputHalService` | `CarInputService` | 하드웨어 키, 로터리 입력 |
| `DiagnosticHalService` | `CarDiagnosticService` | OBD2 진단 프레임 |
| `ClusterHalService` | `ClusterHomeService` | 계기판 화면 제어 |
| `EvsHalService` | `CarEvsService` | 후방 카메라 요청 |
| `VmsHalService` | (`ICarImpl`에서 직접 넘기는 곳 없음) | 차량 지도 서비스 메시지 |
| `TimeHalService` | (`ICarImpl`에서 직접 넘기는 곳 없음) | 차량 시각 |

`CarPropertyService`가 일반 속성을 다룰 때는 속성별 권한 표(`CarSvcProps.json`)가 검사 기준이다. 나머지 서비스들은 그 표를 쓰지 않고 위 전원 서비스처럼 메서드마다 따로 `assertPermission`을 부른다. 같은 VHAL로 내려가는 경로라도 검사 방식은 서비스마다 다르다. 이 표는 `ICarImpl` 생성자의 연결만 본 것이라, 서비스가 다른 서비스를 거쳐 간접으로 VHAL에 닿는 경로(예를 들어 `CarDrivingStateService`가 `CarPropertyService`를 통해 속도, 기어를 구독하는 것)는 따로 적지 않았다.

### CarPerUserService

앞의 `ps` 출력에서 `com.android.car`가 사용자 0(UID 1000)과 사용자 10(UID 1001000)에 하나씩 떠 있었다. 사용자 10 쪽은 `CarPerUserService`다.

```text
  * ServiceRecord{2d1f74a u10 com.android.car/.CarPerUserService c:com.android.car}
```

`c:com.android.car`, 즉 사용자 0의 CarService가 처음 이 서비스를 요청해서 띄웠다. 매니페스트에서는 `exported="false"`라 다른 앱은 바인드할 수 없다. 하는 일은 구현을 보면 짧다.

```java
// packages/services/Car/service/src/com/android/car/CarPerUserServiceImpl.java
    public void onCreate() {
        ...
        mCarPerUserServiceBinder = new CarPerUserServiceBinder();
        mCarBluetoothUserService = new CarBluetoothUserService(this);
        mLocationManagerProxy = new LocationManagerProxy(this);
```

블루투스 프로필 연결과 위치 관련 작업처럼 "현재 운전자 사용자로" 해야 하는 일을 사용자 0의 CarService 대신 해준다. 이유는 Car Framework Core 자료에 그대로 나온다.

> Car Service (com.android.car) runs as user 0 and can serve all users regardless of user switching.
>
> Another version (CarPerUserService) runs for user 10+. This is because Bluetooth and LocationManager only work for the current user.

Android의 다중 사용자 앱 문서는 사용자별 프로세스에서 사용자 0의 `singleUser` component를 호출하는 예를 든다.

> You might need to create proxy components that run in the user's process that then access the singleUser component in user 0.[^7]

CarService는 방향이 반대다. 사용자 0의 singleUser 서비스가 사용자 10에 보조 서비스를 띄워서 현재 사용자 기준 작업을 맡긴다.

---

## VHAL

VHAL(Vehicle HAL)은 차량 신호를 Android에 보여주는 HAL이다. 속도, 기어, 공조 온도, 문 잠금 같은 신호를 속성(property)이라는 단위로 다룬다.

### 속성의 구조

CarService가 아는 속성 설정 전체는 `cmd car_service get-carpropertyconfig`로 받을 수 있다. 이 에뮬레이터에는 273개가 있다(system 257개, vendor 16개). 공조 목표 온도 하나를 보면 이렇다.

```text
Property:HVAC_TEMPERATURE_SET(0x15600503), group:SYSTEM(0x10000000), areaType:SEAT(0x5000000), valueType:FLOAT(0x600000),
    access:READ_WRITE(0x3), changeMode:ON_CHANGE(0x1), configArray:[160, 280, 5, 608, 824, 9], ...
        areaId:ROW_1_LEFT(0x1), access:READ_WRITE(0x3), f min:16.000000, f max:28.000000, ...
        areaId:ROW_1_RIGHT(0x4), access:READ_WRITE(0x3), f min:16.000000, f max:28.000000, ...
        areaId:ROW_2_LEFT(0x10), ...
        areaId:ROW_2_RIGHT(0x40), ...
        areaId:ROW_2_CENTER(0x20), ...
```

속성 ID `0x15600503` 자체가 비트 필드다. 출력이 이미 풀어서 보여준다.

- `0x10000000` group SYSTEM: Android가 정의한 표준 속성이다. 제조사가 정의한 속성은 VENDOR(`0x20000000`)다.
- `0x05000000` areaType SEAT: 값이 좌석별로 따로 있다는 뜻이다. 그래서 아래에 좌석별 area가 다섯 개(앞줄 왼쪽, 오른쪽, 뒷줄 왼쪽, 오른쪽, 가운데) 있다.
- `0x00600000` valueType FLOAT: 값은 실수다.
- `0x0503`: 속성마다 붙는 고유 번호다.

AAOS의 VHAL 속성 설정 문서가 이 구조를 정의한다.

> The property ID is constructed using bit-or of the following fields (right to left):
>
> 16 bits: A unique ID from range 0x0100 - 0xffff.
>
> 8 bits: Property types which defines the type for the property.
>
> 4 bits: Area types.
>
> 4 bits: VehiclePropertyGroup This is either SYSTEM (0x10000000) or VENDOR (0x20000000).

오른쪽부터 고유 번호 16비트, 자료형 8비트, area 종류 4비트, 그룹 4비트다. 문서의 예는 `INFO_VIN (0x11100100) = 0x00000100 | STRING (0x00100000) | GLOBAL (0x01000000) | SYSTEM (0x10000000)`이다. 같은 문서에 자료형 값 표(STRING `0x00100000`부터 MIXED `0x00e00000`까지)가 있어서 ID만 보고 값의 형식을 알 수 있다[^8].

나머지 항목도 뜻이 있다. `access`는 읽기, 쓰기 가능 여부, `changeMode:ON_CHANGE`는 값이 바뀔 때만 알림을 보낸다는 뜻이다(속도처럼 계속 바뀌는 건 CONTINUOUS). 문서에서는 "STATIC means the property value never changes after a system boot. ON_CHANGE means the VHAL must report when the value changes. CONTINUOUS means the property value changes continuously and VHAL must report based on the subscription sample rate."라고 정의한다. area마다 최솟값, 최댓값(16~28도)이 있다. 문서에 따르면 이 값은 부팅 시점의 정적인 범위다("Optional minimum and maximum value for Float type properties at boot time"). 값의 초기값은 VHAL 설정 파일이 정한다. 에뮬레이터 VHAL은 `/vendor/etc/automotive/vhalconfig/DefaultProperties.json`을 읽는데 이 속성의 기본값이 `17.0`이다.

### CarService와 VHAL 사이

CarService는 시작할 때 어느 VHAL을 쓸지 고른다.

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

AIDL VHAL(`android.hardware.automotive.vehicle.IVehicle/default`)을 먼저 찾고, 없으면 예전 형식(HIDL)으로 내려간다. VHAL 개요 문서의 설명과 같다.

> In Android 13 and higher, VHAL migrated to AIDL at IVehicle.aidl. In Android 12 and lower, VHAL is defined with HIDL language in IVehicle.hal.
>
> CarService and Android native components support HIDL and AIDL backend and prefer the AIDL backend when it's available.[^9]

VHAL 인터페이스 문서의 버전 표에는 Android 15의 최신 VHAL이 V3로 적혀 있다. 기기의 vendor manifest(`<version>3</version>`)와 맞는다. Android 16에서는 V4가 되면서 메서드 4개가 더해졌다[^10].

userdebug나 eng 빌드에서 특정 활성화 파일이 있으면 CarService 안의 가짜 VHAL(`FakeVehicleStub`)로 바꾼다. 양산 user 빌드에서는 이 분기를 타지 않는다. 이 CarService 쪽 가짜 VHAL은 이번에 읽은 VHAL 문서들에는 나오지 않는다. 문서가 말하는 가짜 구현은 아래에서 볼 VHAL 쪽 `FakeVehicleHardware`다.

VHAL 쪽에서 본 값은 이런 구조다(VHAL 디버그 덤프, root 셸).

```text
$ dumpsys android.hardware.automotive.vehicle.IVehicle/default --get 0x15600503
1-0: VehiclePropValue{timestamp: 148197881556, areaId: 1, prop: 358614275, status: AVAILABLE, value: RawPropValues{int32Values: [], floatValues: [24.000000], int64Values: [], byteValues: [], stringValue: }}
1-1: VehiclePropValue{timestamp: 15414553063, areaId: 4, prop: 358614275, status: AVAILABLE, value: RawPropValues{int32Values: [], floatValues: [17.000000], ...}}
...
```

속성 ID(358614275 = `0x15600503`), area, 상태, 그리고 자료형별 배열(`int32Values`, `floatValues`, `int64Values`, `byteValues`, `stringValue`)이 한 묶음이다. 앞줄 왼쪽(area 1) 값이 24.0인 건 실험 프로그램으로 공조 온도를 써 봤기 때문이다. 이 묶음 여러 개가 AIDL 자료형(`VehiclePropValues`)으로 Binder를 지나간다. 크기가 크면 `LargeParcelable`이라는 방식으로 공유 메모리 파일에 담아 넘긴다. 인터페이스 문서의 설명은 이렇다.

> All structures named XXXs, such as VehiclePropConfigs, SetValueRequests, and VehiclePropValues are called LargeParcelable (or, StableLargeParcelable). Each represents a list of values used to pass large data that might exceed binder limitations (4KB in the LargeParcelable library implementation) across binder boundaries.

목록이 작으면 `payloads`에 바로 담고 4KB를 넘으면 `sharedMemoryFd`(공유 메모리 파일 descriptor)에 직렬화해서 넘긴다. 같은 문서에는 `subscribe`의 `maxSharedMemoryFileCount`가 쓰이지 않는다고 나와 있는데, CarService는 여전히 `2`를 넘기고(`mAidlVehicle.subscribe(this, options, /* maxSharedMemoryFileCount= */ 2)`) 참조 구현은 이 인자를 `[[maybe_unused]]`로 무시한다. 문서와 참조 구현은 맞고 CarService는 쓰이지 않는 값을 계속 넘긴다.

### 설정과 이벤트, 두 방향

아래 방향은 CarService가 VHAL에 값을 읽고 쓰는 것이다(`getValues`, `setValues`). 위 방향에서는 VHAL이 속성 변화를 CarService에 알려준다. CarService가 `subscribe`로 등록해둔 콜백을 VHAL이 부른다.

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

VHAL이 보낸 데이터를 공유 메모리에서 다시 꺼내고(`reconstructStableAIDLParcelable`), 하나씩 내부 형식으로 바꿔서 위로 넘긴다. 인터페이스 문서는 이 콜백을 "Callback for reporting property update events"라고 설명하고 `sharedMemoryFileCount`에는 "SharedMemoryFileCount is always 0"이라고 적어 두었다. 그래도 CarService에는 공유 메모리가 담겨 오는 경우를 처리하는 코드가 그대로 남아 있다. 이 코드는 system UID의 CarService 안에서 돌므로 VHAL이나 그 아래 차량 쪽 구현을 장악한 공격자에게는 이 경로가 CarService로 들어가는 입력이 된다. 소스를 보면 이 재구성은 공유 메모리 전체를 그대로 복사해 `Parcel.unmarshall`에 넘기고, 형식 검사는 대상 클래스의 AIDL 생성 코드(`readFromParcel`)에 맡긴다. 공유 메모리 크기나 그 안의 크기 필드에 대한 별도 검사는 없다.

### 참조 VHAL의 caller 검사

참조 VHAL의 `checkWritePermission`은 무엇을 검사할까? 이 함수가 호출하는 `checkPermissionHelper`를 보면 속성 전체의 설정과 area별 설정이 모두 나온다.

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

이 함수는 속성 설정의 `access`나 요청한 area 설정의 `access` 중 하나라도 쓰기를 허용하는지 본다. 앱의 UID에 부여된 Android 권한을 확인하는 검사는 아니다. 반면 디버그 덤프의 `checkDumpPermission`은 caller UID를 직접 확인한다.

```cpp
bool DefaultVehicleHal::checkDumpPermission() {
    uid_t uid = AIBinder_getCallingUid();
    return uid == AID_ROOT || uid == AID_SHELL || uid == AID_SYSTEM;
}
```

여기서는 문서 쪽 설명이 오해를 부를 수 있다. VHAL 참조 구현 문서는 `DefaultVehicleHal`이 하는 일 중 하나로 이것을 든다.

> Checks permissions. (See the checkReadPermission and checkWritePermission functions).

여기서 말하는 권한은 caller의 Android 권한이 아니라 속성과 area 설정의 `access`를 뜻한다. 같은 문서는 아래층 `FakeVehicleHardware`를 "uses an in-memory map to store property value and does not communicate with an actual vehicle bus"로 설명하고, 제조사는 이걸 그대로 쓰지 말고 차량 버스 로직을 넣으라고 한다[^11].

누가 VHAL을 부를 수 있는지는 VHAL 네이티브 클라이언트 문서에 나온다.

> Car Service is the only Java client for VHAL. For car apps, use the Car APIs (for example, CarPropertyManager) to access VHAL properties instead of directly communicating with the VHAL. In fact, SELinux blocks direct access.[^12]

디버그 덤프는 VHAL 디버그 문서가 `adb root && adb shell dumpsys android.hardware.automotive.vehicle.IVehicle/default`처럼 root를 전제로 안내한다. 코드의 UID 조건은 root, shell, system을 받고, 실제로 부르려면 SELinux도 그 도메인의 VHAL 호출을 허용해야 한다. shell 도메인과 일반 `system_app`은 막히고 `carservice_app`은 허용된다. 이 글의 덤프는 userdebug 빌드의 root 셸에서 실행했다[^13].

CarService를 경유하는 앱 요청은 차량 속성 권한 검사를 받는다. VHAL에 직접 요청하는 클라이언트는 그 검사를 거치지 않지만, SELinux가 Binder 호출을 허용해야 한다. 기기 정책에서 VHAL 서비스를 찾을 수 있는 도메인은 12개이고, 그중 일반 앱 도메인은 없다. 일반 앱은 이 직접 경로를 쓸 수 없다.

### 환경별 VHAL 구현

- **이 에뮬레이터**: vendor의 에뮬레이터용 서비스(`android.hardware.automotive.vehicle@V3-emulator-service`)가 `vehicle_network` UID(1054)로, seccomp 없이 돈다. 바이너리 안에 `EmulatedVehicleHardware`와 `FakeVehicleHardware` 이름이 들어 있다. 값을 메모리에 들고 있는 참조 구현 계열이고 실제 차와 이어지는 부분은 없다.
- **26Q2 Cuttlefish**: VHAL이 vendor APEX(서명된 모듈 패키지)에 들어 있고 호스트의 gRPC 서버(`vhal_proxy_server`)와 통신한다. 부팅을 시도했을 때 호스트 쪽 이 서버가 브리지 주소에 바인딩하지 못해 죽는 걸 확인했다. 참조 구현 문서에서 "Starting in Android 16, GRPCVehicleHardware provides another reference IVehicleHardware implementation ... The VHAL running on AAOS devices acts as a proxy that forwards requests to the remote server"라고 설명하는 것이 이 구성이다.
- **실제 차**: 제조사가 자기 차량 통신 방식에 맞게 구현한다. 차량 MCU나 게이트웨이와 어떤 통로로 이어지는지는 차마다 다르다.

---

## 차량 네이티브 데몬

init이 직접 띄우는 차량 데몬들의 실제 init 설정이다.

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

`user`와 `group`은 그 데몬의 UID와 그룹, `capabilities`는 남겨둘 capability다. 하는 일은 이렇다.

- `carwatchdogd`(Car Watchdog): 다른 서비스가 응답하는지, 자원을 과하게 쓰는지 감시한다. `readproc` 그룹으로 다른 프로세스의 `/proc` 정보를 읽고 `SYS_NICE`로 우선순위를 바꾼다. 실제 `CapEff`는 `0x800000`(23번 비트, SYS_NICE)이다. 문서는 "The Watchdog module consists of a native daemon and a CarService component"라고 적고, 감시 대상으로 "the health of the core services and vehicle hardware abstraction layer (VHAL) service"를 든다. 폰 Android의 Watchdog과는 다른 AAOS 전용 모듈이라고 따로 밝혀 둔다[^14].
- `carpowerpolicyd`: 차량 전원 상태(시동, 주차, 정차 중 유지보수 등)에 따라 어떤 구성요소를 켜고 끌지 정한다. 문서에 따르면 정책을 바꿀 수 있는 쪽이 "VHAL, or system-privileged vendor services"라서 VHAL이 보내는 값이 Android 쪽 전원 결정에도 들어간다[^15].
- `evsmanagerd`(EVS 매니저): 후방 카메라 같은 외부 카메라 영상을 받아 여러 클라이언트에 나눠준다. 26Q2 릴리스 페이지에는 "Deprecated the Extended View System (EVS): Deprecated EVS APIs to reduce fragmentation and unify the camera API surface. OEMs should instead use the Camera2 APIs."라고 나온다. 이전 안내 문서(Camera2 마이그레이션)는 아직 "We plan to deprecate EVS APIs"라는 예정 표현을 쓴다[^16].

`/proc/<pid>/status`의 `Seccomp` 값을 보면 `carwatchdogd`와 `evsmanagerd`는 VHAL과 마찬가지로 `Seccomp: 0`, 즉 seccomp 필터 없이 돌았다. `carpowerpolicyd`도 `Seccomp: 0`이었다. 앞의 프로세스 목록에서 init이 띄운 쪽(PPID 1)에는 이 데몬들 말고 차량 HAL들도 있다. EVS 카메라 HAL, 차량 디스플레이 프록시(`cardisplayproxyd`), CAN(Controller Area Network) HAL(`hal_can_socketcan`), 에뮬레이터용 차량 버스 HAL, IVN HAL, 원격 접근 HAL이다. 내가 확인했을 때 이 HAL들도 모두 `Seccomp: 0`이었고, init이 띄운 네이티브 프로세스 중 필터가 걸린 것은 미디어 코덱 계열 3개뿐이었다.

IVN(In-Vehicle Network) HAL은 차량 내부 네트워크에 연결된 다른 Android 기기의 정보를 제공한다. 원격 접근은 문서 표현으로 "enables partners to remotely wake up Android in a vehicle to execute specific tasks", 즉 꺼져 있는 차의 Android를 원격으로 깨워 작업을 시키는 기능이고, Android 밖의 구성요소는 제조사가 만든다("Android doesn't define or provide implementation for non-Android components")[^17]. 원격 접근, CAN, IVN, VHAL은 모두 `vehicle_network` UID다. UID가 같아도 SELinux 도메인은 서로 다르다.

---

## 다중 사용자와 User HAL

차는 사용자 0을 화면 없는 시스템 사용자로 쓰고 운전자는 사용자 10이다(`ro.fw.mu.headless_system_user=true`). 폰에서는 설정 앱이 UID 1000, 블루투스 앱이 1002로 돌지만 차에서는 사용자 10의 1001000, 1001002로 돈다.

사용자 0을 설명하는 방식이 Android 문서와 AAOS 문서에서 다르다. Android 문서의 시스템 사용자는 기기를 처음 쓰는 사람이 그대로 쓰는 사용자다.

> System user: First user added to a device. The system user cannot be removed except by factory reset and is always running even when other users are in the foreground.[^18]

같은 문서는 사용자 0을 사람이 쓰지 않는 구성도 따로 정의한다.

> Headless system user: First user added to a device if the device is configured to run in headless system user mode (by setting ro.fw.mu.headless_system_user=true). The headless system user always runs in the background, so such devices require additional foreground users to enable user interaction.

AAOS 문서에 따르면 차는 이 구성을 쓰고 실제 운전자는 모두 보조 사용자(secondary user)로 둔다.

> Headless system user. The headless system user runs in the background and hosts all system services. For Automotive, the system user isn't intended to be used, nor directly accessed, by a physical person. ... In Automotive, all regular users are secondary users.[^19]

모든 system service가 사용자 0에 있다는 설명이 CarService가 사용자 0에서 도는 이유와 맞는다. 다른 AAOS 문서는 동시에 돌 수 있는 사용자를 기본 3명(시스템 사용자 + 포그라운드 사용자 1 + 백그라운드 사용자 1, `config_multiuserMaxRunningUsers`)으로 둔다고 적는다[^20].

Android 쪽 다중 사용자 문서에서는 같은 속성이 두 이름으로 쓰인다. 사용자 종류를 설명하는 곳은 `ro.fw.mu.headless_system_user=true`, 설정 방법을 설명하는 곳은 "Set ro.fw.headless_system_user to true"다. 기기에 실제로 있는 이름은 앞의 것이다[^18].

이 구성이 CarService와 엮이는 방식은 이렇다. CarService는 `singleUser="true"`라서 사용자 0에 하나만 있고 사용자 10의 앱들도 이 인스턴스에 바인드한다. 앞에서 본 클라이언트 목록에서 `u10a174`(런처), `u10s1000`(설정)처럼 사용자 10의 앱이 사용자 0의 CarService에 붙어 있었다. Android의 다중 사용자 앱 문서는 이 동작을 이렇게 설명한다.

> The system instantiates that component in the process running as user 0 only. Any requests to connect to that provider or service, or to broadcast to that receiver, from any user is routed to the process in user 0.[^7]

일반 앱이 사용자 경계를 넘어 사용자 0의 component에 닿는 건 서비스 쪽이 singleUser로 선언했기 때문이다. 반대로 앱이 다른 사용자의 데이터나 서비스에 직접 닿으려면 `INTERACT_ACROSS_USERS`나 `INTERACT_ACROSS_USERS_FULL` 권한이 필요하다. 같은 문서는 보호 수준을 각각 signature|system, signature로 적지만 lts5 `frameworks/base/core/res/AndroidManifest.xml`의 값은 `signature|privileged|development|role`, `signature|installer|module|role`이다. `development`는 매니페스트에 이 권한을 적은 앱에 셸이 `pm grant`로 줄 수 있다는 뜻이다. system UID인 CarService는 이 권한을 갖고 모든 사용자를 대신해 일한다. 같은 문서는 singleUser component가 "Extract the user handle from incoming Binder calls: `UserHandle.getCallingUserId()`"로 호출한 사용자를 알아내라고 안내한다. CarService의 사용자 관련 메서드에서는 사용자를 caller UID에서 계산하는지, 아니면 caller가 인자로 넘긴 사용자 번호를 그대로 믿는지가 확인할 지점이 된다.

```text
$ cmd user list
Users:
	UserInfo{0:Driver:813} running
	UserInfo{10:Driver:412} running
```

occupant zone은 이 사용자 구성을 화면, 입력과 묶는 개념이다. AAOS 문서는 "The concept of an occupant zone maps a user to a set of displays.", "Each occupant zone is assigned an Android user."라고 적는다[^21]. occupant zone 하나에 화면 묶음과 Android 사용자 한 명이 배정된다는 뜻이다. 이 에뮬레이터의 occupant zone 설정을 보면 운전석 zone(zone 0)에 사용자 10이 배정되고 메인 화면과 계기판 화면이 묶여 있다.

```text
$ dumpsys car_service --services CarOccupantZoneService
 zoneId=0 info=OccupantZoneInfo{zoneId=0 type=0 seat=1}
 zoneId=0 config={userId=10 displays={displayId=0 displayType=1}{displayId=3 displayType=2} audioZoneId=0}
hasDriverZone: true
```

동승석 화면에 별도 사용자를 동시에 띄우는 다중 사용자, 다중 화면(MUMD) 구성에서는 occupant zone이 둘 이상이 되고 같은 앱이 occupant zone 사이에 통신하는 API[^21]도 있다. 그러면 사용자 사이를 넘나드는 표면이 생긴다. 이 에뮬레이터의 occupant zone은 위 출력처럼 운전석(zone 0) 하나뿐이다. MUMD를 켜는 설정(`config_multiuserVisibleBackgroundUsers`)도 꺼져 있어서 MUMD 동작은 실측할 수 없었다.

### User HAL

부팅할 때 어떤 Android 사용자로 시작할지를 차량 쪽에 묻는 경로가 있다. User HAL이다.

> INITIAL_USER_INFO (read/write). This property is called by the Android system to determine which Android user the system starts when the device boots or resumes from Suspend-to-RAM (STR). ... If the HAL doesn't respond, the default behavior is to execute after a timeout period (five seconds by default).[^22]

교육 자료에도 같은 순서가 실려 있다.

![Boot User Initialization: User HAL에 초기 사용자를 묻는 흐름](/blog/aaos-explainer/carfw-s27.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 27쪽 "Boot User Initialization". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

슬라이드에는 "During Car Service's initialization, Car Service queries the User HAL to determine the initial (boot) user."라고 나온다. CarService가 초기화할 때 User HAL에 초기 사용자를 묻고 응답이 없거나 기능이 없으면 마지막으로 쓰던 사용자로 시작한다. 이 에뮬레이터에서도 User HAL이 켜져 있다.

```text
$ dumpsys car_service --services CarUserService
Initial user: UserHandle{10}
User HAL: supported=true, timeout=15000ms
```

출력의 15초는 문서의 기본값과 다르다. CarService는 시스템 속성 `android.car.user_hal_timeout`이 있으면 그 값을 쓰고 없을 때만 5초를 쓴다(`CarUserService`의 `CarSystemProperties.getUserHalTimeout().orElse(5_000)`). 이 에뮬레이터에서 그 속성을 읽어 보니 `/system/build.prop`이 `android.car.user_hal_timeout=15000`으로 정해 두고 있었다. 출력의 15초는 이 값이다.

관련 VHAL 속성(`INITIAL_USER_INFO`, `SWITCH_USER`, `CREATE_USER`, `REMOVE_USER`, `USER_IDENTIFICATION_ASSOCIATION`)이 이 에뮬레이터의 VHAL 속성 목록에 모두 있다. 앞의 서비스 지도에서 `UserHalService`를 쓰는 `CarUserService`가 이 속성들을 다룬다. 차량 쪽 신호가 Android 사용자 선택과 생성, 전환에 영향을 준다. 차량 쪽(VHAL 아래)을 장악한 공격자는 어떤 사용자로 부팅할지, 사용자를 만들지 바꿀지에 개입할 여지가 있다. 이 속성들은 일반 속성 권한 표(`CarSvcProps.json`)에 없다. 앱이 CarService로 직접 부르는 속성이 아니라 CarService와 VHAL 사이에서만 오가기 때문이다.

---

## 주행 상태와 UX 제한

폰에 없는 차 고유의 통제가 주행 중 화면 제한이다. 키보드 입력, 영상, 복잡한 설정 화면을 주행 중에 막는다. CarService 안에서 세 서비스가 맞물려 돈다. `CarDrivingStateService`가 지금 주행 상태를 판정하고, `CarUxRestrictionsManagerService`가 그 상태에 맞는 제한을 정하고, `CarPackageManagerService`가 지금 화면이 그 제한에서 허용되는지 본다. 교육 자료가 이 흐름을 한 장에 그린다.

![UXRestriction Lifecycle: 주행 상태에서 화면 차단까지](/blog/aaos-explainer/carfw-s36.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 36쪽 "UXRestriction Lifecycle: Type 2". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

> Car Service receives driving state changes from CarDrivingStateService. CarUXReService computes restrictions from the UXRe mapping config and the driving state. CarPackageManagerService determines if the current activity is distraction optimized. If the current activity is not distraction optimized, then an ActivityBlockingActivity is launched that blocks the offending activity.

주행 상태는 차량 신호로 판정한다. `CarDrivingStateService`는 필수 속성 세 개(속도, 기어, 주차 브레이크)를 구독하고, 선택 속성인 시동 상태(`IGNITION_STATE`)가 있으면 그것도 구독한다.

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

`isCarManualTransmissionTypeLocked()`는 지원 기어 목록에 PARK가 없으면 수동변속기로 본다. 상태를 정하는 `inferDrivingStateLocked()`의 규칙을 정리하면 이렇다.

1. 기어가 PARK면 parked다.
2. 지원 기어에 PARK가 없는 수동변속기 차에서는 주차 브레이크가 걸려 있으면 parked다. PARK가 있는 차에서는 주차 브레이크를 보지 않는다.
3. 그 밖에는 속도가 0이면 idling, 0이 아니면 moving이다. 속도 값을 받을 수 없으면 시동 상태가 LOCK, ACC, OFF일 때 parked, 아니면 unknown이다.

`inferDrivingStateLocked()` 안의 주석은 2번을 변속기 구분 없이 "if parking brake is applied, then Driving state is parked"라고 적었지만, 실제 판정은 위 코드처럼 수동변속기 조건을 거친다.

AAOS 문서도 같은 세 상태로 나눈다. "Parked. Gear in Park. / Idling. Gear not in Park and speed is zero. / Moving. Gear not in Park and speed isn't zero."[^23]

에뮬레이터에서 VHAL 디버그로 주차 브레이크를 풀고, 기어를 주행에, 속도를 10으로 바꾸자 상태가 실제로 바뀌었다. 이 에뮬레이터의 지원 기어 목록(`Supported gears: 4 1 2 8 ...`)에는 PARK(4)가 있어서 주차 브레이크는 판정에 쓰이지 않는다.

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
Display id: 0 UXR: DO: true UxR: 255                          # 메인 화면이 제한 상태로 바뀜
```

메인 화면의 제한이 `DO: false UxR: 0`에서 `DO: true UxR: 255`로 바뀌었다. 공격자 관점에서 먼저 볼 것은 이 주행 상태 판정의 입력이 VHAL 속성이라는 점이다. VHAL이나 하위 경로에서 판정에 쓰는 속도, 기어 등의 입력을 위조할 수 있다면, 차가 달리고 있어도 "주차 중"으로 보이게 만들어 이 주행 중 제한을 풀 가능성이 생긴다(반대도 가능하다). 판정에 쓰는 입력은 속도(`PERF_VEHICLE_SPEED`), 기어(`GEAR_SELECTION`), 주차 브레이크(`PARKING_BRAKE_ON`), 시동 상태(`IGNITION_STATE`) 네 가지이고, 이 값들이 실제 차에서 어느 ECU에서 오는지는 차종마다 다르다. 다음으로 볼 것은 화면 차단이 무엇을 근거로 판단하는가다. 화면이 제한 상태에서 허용되려면 매니페스트에 `distractionOptimized` 표시가 있어야 한다.

> The platform looks only at the declared information before determining if the activity can be permitted to run (or not) in the restricted state.[^24]

그런데 `CarPackageManagerService`는 user 빌드에서 이 표시를 어디서 설치됐는지로도 거른다. 시스템 앱이 아니면 허용된 설치 출처에서 설치된 앱만 이 표시가 인정된다. 허용 출처 목록은 CarService의 리소스 `R.array.allowedAppInstallSources`이고 제조사가 리소스 오버레이로 채운다. AOSP 기본값은 빈 배열이고, 이 에뮬레이터의 GMS 오버레이에서는 `com.android.vending`(Play 스토어) 하나였다.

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

첫 조건이 `!isDebugBuild()`라서 이 검사는 user 빌드에서만 돈다. userdebug인 이 에뮬레이터는 오버레이 값이 있어도 거르지 않는다. 목록은 `Arrays.asList(...)`로 만들어 null이 될 수 없으므로 `!= null` 확인은 늘 통과한다. 따라서 이 매니페스트 검사 갈래에 들어온 비시스템 앱은 AOSP 기본값(빈 배열)에서는 DO 표시를 인정받지 못하고, GMS 오버레이처럼 Play 스토어를 넣으면 그 설치 출처 조건을 만족해야 한다. 기기의 CarService 코드를 보면 설정 허용 목록에 올라 있어도 비시스템 앱은 이 설치 출처 검사에서 걸러진다. 사이드로드 앱이 user 빌드에서 차단을 피하는 길은 임시 허용과 클라이언트 정책 허용 목록뿐인데, 둘 다 `signature|privileged`인 `CONTROL_APP_BLOCKING` 권한이 있어야 등록할 수 있다. 공격자가 노리는 건 이 차단을 뚫는 것, 즉 차단되어야 할 화면을 계속 띄우거나 `ActivityBlockingActivity`를 우회하는 쪽이다.

---

## 전원 상태

차량의 전원 상태가 바뀌면 AAOS와 주변 장치도 절전하거나 종료된다. 따라서 입력을 받는 구성요소뿐 아니라 그것이 언제 켜져 있는지도 확인해야 한다. AAOS 전원 상태는 차량 쪽 제어기(VMCU)가 VHAL 속성으로 요청하고 Android가 응답한다.

> State transitions are triggered by the Vehicle Master Control Unit (VMCU). ... When the driver is finished with driving, the VHAL tells AAOS to enter the Pre Shutdown Prepare phase by sending SHUTDOWN_PREPARE.[^25]

주요 상태는 ON, 메모리 유지 절전(Suspend-to-RAM), 정차 중 유지보수(Garage Mode), 종료 준비(Shutdown Prepare)다. 교육 자료의 재개(resume) 슬라이드에 따르면 절전에서 깨어날 때 CarService는 VHAL 재연결이나 재등록 없이 이어진다. 재개 경로는 부팅 경로와 다르다.

![Car Service at Resume: 콜드 부팅과 재개 순서](/blog/aaos-explainer/carfw-s17.png)

*출처: Google, "Car Framework Core"(Google Automotive Partner Bootcamp 자료) 17쪽 "Car Service at Resume". [source.android.com/docs/automotive/car-framework-core](https://source.android.com/docs/automotive/car-framework-core)*

왼쪽 콜드 부팅은 앞에서 본 시작 순서(VHAL 연결 → init → 등록)를 그대로 거치지만, 오른쪽 재개에는 "No reconnection to VHAL / No Car Service init / No registration to ServiceManager"라고 쓰여 있다. 공격자 관점에서는 두 경로의 초기화가 다르므로 부팅 때만 하는 검증을 재개 때는 건너뛰는 지점이 있는지 볼 가치가 있다. 에뮬레이터에서 모의 suspend로 재개를 걸어 보니 CarService와 VHAL 프로세스는 그대로 남고 다시 초기화되지 않았으며, 블루투스와 Wi-Fi 쪽 프로세스만 전원 정책에 따라 내려갔다가 다시 떴다. 커널이 실제로 RAM 절전에 들어가는 재개는 하드웨어에서만 볼 수 있다.

Android 쪽 상태 변화는 VHAL의 `AP_POWER_STATE_REQ`(차량 → Android 요청)와 `AP_POWER_STATE_REPORT`(Android → 차량 보고)로 오간다. 이 에뮬레이터에도 두 속성이 있다.

```text
$ dumpsys android.hardware.automotive.vehicle.IVehicle/default --get 0x11410a00 0x11410a01
1: ... prop: 289475072 (AP_POWER_STATE_REQ) ... int32Values: [0, 0]
2: ... prop: 289475073 (AP_POWER_STATE_REPORT) ... int32Values: [6, 0]
```

요청의 첫 값 0은 `VehicleApPowerStateReq`의 ON이고, 보고의 첫 값 6은 `VehicleApPowerStateReport`의 ON이다. 차량이 켜져 있으라고 요청했고 Android가 켜져 있다고 보고한 상태다.

정차 중 유지보수(Garage Mode)는 차가 꺼지기 전후에 예약된 작업(앱 업데이트, 로그 정리 등)을 돌리는 창이다.

> To provide periods of idle time in vehicles, Garage Mode keeps the system awake so that jobs in JobScheduler constrained with idleness can be executed. ... Unlike a phone, when a car isn't being used, it's turned off, which means the car has no idle time window.[^26]

이 모드에서 어떤 구성요소가 켜져 있는지는 전원 정책이 정한다. 전원 정책 데몬(`carpowerpolicyd`)의 상태를 보면 "사용자 상호작용 없음" 정책에서 Wi-Fi, 셀룰러, 이더넷, CPU는 켜고 화면, 오디오, 블루투스는 끄는 것을 볼 수 있다.

```text
$ dumpsys android.frameworks.automotive.powerpolicy.ICarPowerPolicyServer/default
  No user interaction power policy: system_power_policy_no_user_interaction(
    enabledComponents: WIFI, CELLULAR, ETHERNET, TRUSTED_DEVICE_DETECTION, CPU,
    disabledComponents: AUDIO, MEDIA, DISPLAY, BLUETOOTH, PROJECTION, NFC, INPUT, ...)
```

이 정책은 화면, 오디오를 끄면서도 Wi-Fi, 셀룰러, 이더넷을 켜둘 수 있게 한다. 에뮬레이터에서 Garage Mode에 들어가 보니 전원 정책은 `system_power_policy_all_on` 그대로였고, 네트워크 인터페이스, 주소, 열린 소켓, 실행 중인 프로세스가 평상시와 같았다. 주차 중에도 평소의 입력 경로가 그대로 열려 있다는 뜻이다.

AAOS가 꺼진 상태에서 작업을 받도록 설계된 기능도 있다. 아래 원격 접근 기능은 TCU가 AAOS를 깨운 뒤 작업을 전달하는 경로다.

> TCU receives remote tasks from remote server. If the app processor (AP) running AAOS is off, TCU uses the vehicle processor (VP) to wake up the AP. Car Service receives tasks from TCU.[^17]

텔레매틱스 장치(TCU, 차량의 통신 모듈)가 꺼진 차를 깨워서 CarService에 작업을 전달한다. Android 14부터 들어온 기능이다. 원격 접근 서비스(`car_remote_access_service`)는 선택 기능이라 CarService 기본 설정의 허용 목록에 없고, 그래서 이 에뮬레이터에서는 꺼져 있다(앞의 서비스 지도에서 `null`). 원격 접근 HAL은 떠 있지만 실제로 원격 작업을 받으려면 TCU와 제조사 서버가 있어야 한다. 실제 차에서 이 기능이 켜져 있으면 주차되고 꺼진 차도 네트워크로 닿는 표면이 된다.

---

## 프레임워크 아래의 차량 통신 보호

인포테인먼트 시스템과 차량 네트워크(CAN 등) 사이에는 게이트웨이나 별도 마이크로컨트롤러(MCU)를 두는 설계가 흔하다. 이 장치가 Android 쪽 요청을 걸러 각 ECU(엔진, 공조, 문 등을 맡는 제어기)로 전달한다. Android 호환성 정의 문서(CDD, Android 17 판)는 자동차 기기의 보안 모델(CDD 2.5.5절)에 CDD 9.14절과 이어지는 의무 두 개를 둔다.

> Automotive device implementations:
>
> [9.14/A-0-1] MUST gatekeep messages from Android framework vehicle subsystems (e.g., allowlisting permitted message types and message sources).
>
> [9.14/A-0-2] MUST watchdog against denial of service attacks from the Android framework or third-party apps. This guards against malicious software flooding the vehicle network with traffic, which may lead to malfunctioning vehicle subsystems.

CDD 9.14절은 보호 기능을 둘 수 있는 위치도 설명한다.

> Android Automotive devices are expected to exchange data with critical vehicle subsystems by using the vehicle HAL to send and receive messages over vehicle networks such as CAN bus. The data exchange can be secured by implementing security features below the Android framework layers to prevent malicious or unintentional interaction with these subsystems.[^27]

Android 17 CDD가 요구하는 것은 Android 프레임워크의 차량 하위 시스템에서 나오는 메시지를 통제하고, 프레임워크나 서드파티 앱이 일으키는 DoS를 감시하는 것이다. 허용할 메시지 종류와 출처를 allowlist로 관리하는 방식은 CDD가 든 예시다. 앞에서 인용한 AAOS 보안 문서에도 VHAL 단계에서 출처 확인과 전송량 제한을 할 수 있다고 나와 있다.

> Vehicle HAL level. Allows for an additional layer of protection and assurance that messages sent to vehicle subsystems originate from a legitimate source. Can also be used to rate limit messages, preventing malicious apps from flooding the CAN bus and potentially interfering with vehicle subsystems.

참조 구현의 `setValues`에는 앱 UID별 차량 권한 검사는 없지만, 클라이언트별 대기 요청 수를 제한하는 `PendingRequestPool`은 있다. 동시에 처리 중인 요청 수를 제한하는 것과 CAN 버스에서 단위 시간당 메시지 수를 제한하거나 메시지 출처를 확인하는 것은 다르다. 제조사는 메시지 통제와 DoS 감시를 VHAL에 구현하거나 그 아래 게이트웨이, MCU에 둘 수 있다. 게이트웨이나 MCU가 Android와 독립적으로 메시지를 검사하는 구성이라면 VHAL을 지난 메시지도 그 장치의 필터를 거친다. 실험에서 공조 온도를 바꿨을 때 바뀐 것은 에뮬레이터 VHAL의 메모리 값이다. 에뮬레이터에는 그 아래가 없다.

---

## 마치며

첫 목록에서 빠진 것은 `car_service`라는 이름이었다. `com.android.car` 프로세스가 시작된 뒤에도 VHAL 연결과 내부 서비스 초기화가 끝나야 이 이름이 등록된다. `ps`는 프로세스가 떠 있는지를, Binder 서비스 목록은 어떤 이름이 등록됐는지를 보여준다.

공조 설정 온도 하나만 봐도 역할이 나뉜다. 앱이 보낸 요청은 CarService에서 권한 검사를 거치고, 참조 VHAL은 쓰기 요청에 대해 속성과 area의 접근 설정, 요청 값 등을 검사한다. 반대로 주행 상태나 전원 상태처럼 VHAL에서 올라온 값이 Android의 동작을 바꾸기도 한다.

내가 온도를 바꿨을 때 확인한 마지막 지점은 에뮬레이터 VHAL의 메모리였다. 실제 차에서 그 값이 어떤 장치를 거쳐 공조기에 전달되는지는 제조사 구현에 달려 있다.

읽어주셔서 감사합니다.

[^1]: [What is Android Automotive?](https://source.android.com/docs/automotive/start/what_automotive)
[^2]: [Vehicle system isolation](https://source.android.com/docs/automotive/security/vehicle_system_isolation)
[^3]: [Context 참조 문서](https://developer.android.com/reference/android/content/Context#CONTEXT_IGNORE_SECURITY)
[^4]: [AIDL for HALs](https://source.android.com/docs/core/architecture/aidl/aidl-hals)
[^5]: [`<service>` 매니페스트 문서](https://developer.android.com/guide/topics/manifest/service-element)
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
