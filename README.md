# autoturret

FTC BIOBUZZ용 터렛 자동조준 + 슈터 RPM 학습 코드입니다. 파일은 `AutoShooter.java` 하나이고, 블록 TeleOp과 Pedro 오토 둘 다에서 씁니다.

- 웹캠이 하이브 CELL 밑의 AprilTag를 보고 터렛을 돌려 조준합니다.
- CELL까지 거리에 맞는 RPM으로 플라이휠을 돌리고, 짧았음/길었음 버튼을 누를 때마다 그 거리의 RPM을 고쳐 기억합니다.
- Pinpoint로 로봇 방향을 읽어, 로봇이 돌거나 태그가 잠깐 가려져도 터렛이 CELL 쪽을 계속 봅니다.

자세한 설명(원리, 튜닝 이유)은 [가이드 문서](https://claude.ai/artifact/P7SaBrGMZd8Vh3Z5rEi1NF#2d2c5e92-694c)에 있습니다.

처음 세팅은 아래 순서대로 한 번씩 하면 됩니다. **순서를 건너뛰면 뒤 단계가 다 틀어지니** 위에서부터 차례로 해 주세요. 전부 하는 데 2~3시간 정도 걸립니다.

---

## 0. 준비물

- FTC SDK **12.0 이상** (BIOBUZZ AprilTag 라이브러리가 12.0부터 들어 있음)
- Android Studio로 TeamCode를 빌드할 수 있는 컴퓨터
- 터렛 모터 1개 (엔코더 연결), 슈터 모터 1개 (엔코더 연결), USB 웹캠, 피더 모터나 CR 서보
- goBILDA Pinpoint (Pedro에서 이미 쓰고 있으면 그대로 씀)
- 줄자, 각도기 (또는 휴대폰 각도 앱), 완충된 배터리

## 1. 배선과 Robot Configuration

Driver Station → Configure Robot에서 아래 이름으로 저장하세요. **이름은 대소문자, 띄어쓰기까지 똑같아야** 합니다. 다르게 쓰고 싶으면 블록에 넣는 이름도 같이 바꾸면 됩니다.

| 장치 | 꽂는 곳 | Configuration 타입 | 이름 |
|---|---|---|---|
| 터렛 모터 | 모터 포트 + **같은 번호** 엔코더 포트 | 쓰는 모터 (예: goBILDA 5203) | `turret` |
| 슈터 모터 | 모터 포트 + **같은 번호** 엔코더 포트 | 쓰는 모터 | `shooter` |
| 웹캠 | Control Hub USB | Webcam | `Webcam 1` |
| Pinpoint | I2C 포트 | goBILDA Pinpoint Odometry Computer | `pinpoint1` |
| 피더 | 모터 포트 또는 서보 포트 | 모터 또는 Continuous Rotation Servo | 팀에서 쓰는 이름 |

> 엔코더 선이 다른 번호에 꽂혀 있으면 엉뚱한 모터의 속도를 읽어서 슈터가 미친 듯이 돌거나 터렛이 안 멈춥니다. 제일 흔한 실수예요.

## 2. 코드 넣기

1. `AutoShooter.java`를 `TeamCode/src/main/java/org/firstinspires/ftc/teamcode/`에 복사합니다.
2. OnBot Java에 예전에 올린 `AutoShooter`가 남아 있으면 **지웁니다.** 두 곳에 있으면 충돌합니다.
3. Android Studio에서 ▶ Run으로 Control Hub에 설치합니다.
4. 노트북을 로봇 Wi-Fi에 연결하고 `192.168.43.1:8080` → **Blocks** 탭을 새로고침합니다.
5. 왼쪽 목록 **Java Classes → AutoShooter**에 블록들이 보이면 성공입니다.

안 보이면: 빌드가 실제로 설치됐는지(Android Studio 아래 Run 창에 에러가 없는지), Blocks 페이지를 새로고침했는지 확인하세요.

## 3. 로봇에 맞게 상수 고치기

`AutoShooter.java` 맨 위 `// ===== 로봇에 맞게 수정 =====` 아래 값들입니다. 고친 뒤에는 다시 빌드해야 적용됩니다.

| 상수 | 기본값 | 어떻게 정하나 |
|---|---|---|
| `TURRET_TICKS_PER_DEG` | `537.7 * 5.0 / 360.0` | (터렛 모터 1바퀴 tick 수) × (터렛이 1바퀴 돌 때 모터가 도는 바퀴 수) / 360. 예: 5203 19.2:1 모터(537.7 tick)에 기어 5:1이면 기본값 그대로 |
| `TURRET_MIN_DEG`, `TURRET_MAX_DEG` | −170, 170 | 케이블이 꼬이기 직전 각도보다 10° 안쪽 |
| `TURRET_SIGN` | 1 | 5단계에서 확인. 터렛이 태그 반대쪽으로 돌면 −1 |
| `CAMERA_PITCH_DEG` | 30 | 웹캠이 위로 들린 각도. 각도기로 잽니다 |
| `SHOOTER_TICKS_PER_REV` | 28 | 슈터 모터 엔코더 1바퀴 tick 수 (5203 1:1이면 28) |
| `FALLBACK_DIST` | 48 | 태그를 한 번도 못 봤을 때 쓸 거리(inch). 제일 자주 쏘는 거리로 |
| `DEFAULT_RPM` | 2600~3800 | 6단계에서 채웁니다 |

`kS`, `kV`, `kP`는 6단계에서 측정해서 바꿉니다.

## 4. 블록 TeleOp 만들기

지금 쓰는 TeleOp에 아래 블록을 **추가**하면 됩니다. 주행 블록은 그대로 두세요.

**init 부분 (waitForStart 위)**

1. `AutoShooter 초기화` ("turret", "shooter", "Webcam 1", "red" 또는 "blue", **false**)
   - 마지막 칸 false = 터렛 영점을 새로 잡지 않고 오토가 끝난 각도를 이어받음
2. `AutoShooter Pinpoint로 로봇 방향 읽기` ("pinpoint1")

**repeat while opModeIsActive 안**

1. 주행 블록 (그대로)
2. `AutoShooter 터렛 조준`
3. `AutoShooter 슈터 제어` (켜기 = gamepad2.right_bumper)
4. if `AutoShooter 연사 피드 허용?` (발사 버튼 = gamepad2.a) → 피더 power 1, else → 피더 power 0
5. `AutoShooter 명중 피드백` (짧았음 = gamepad2.dpad_down, 길었음 = gamepad2.dpad_up)
6. if gamepad2.left_bumper → `AutoShooter 마지막 피드백 취소`
7. if gamepad2.x → `AutoShooter 터렛 자동조준 긴급정지`
8. if gamepad2.y → `AutoShooter 터렛 위치 초기화`
9. if gamepad2.b → `AutoShooter 터렛 자동조준 다시 켜기`
10. `AutoShooter 상태 표시` → `telemetry.update`

**루프 끝난 뒤**: `AutoShooter 종료`

> 루프 안에 `sleep` 블록을 넣지 마세요. 슈터 출력을 매 루프 다시 계산하기 때문에 루프가 느리면 속도가 흔들립니다.

**운영수(gamepad2) 조작 정리**

| 버튼 | 하는 일 |
|---|---|
| RB 누르고 있기 | 플라이휠 회전. 거리에 맞춰 RPM이 실시간으로 바뀜 |
| A 누르고 있기 | RPM이 맞고 조준되면 4발 연사. 속도가 떨어지거나 조준이 벗어나면 잠깐 멈췄다 이어감 |
| dpad ↓ / ↑ | 첫 공이 짧았음 / 길었음 → 그 거리 RPM 수정 |
| LB | 방금 누른 피드백 취소 (한 번만) |
| X | 터렛 긴급정지 (그 자리에 멈춤, RPM만 맞으면 발사됨) |
| Y | 터렛을 정면(0°)으로 돌려 멈춤 |
| B | 자동조준 다시 켜기 |

## 5. 처음 켜서 확인하기

**전원 켜기 전에 터렛을 정면으로 맞춰 두세요.** TeleOp은 영점을 새로 잡지 않아서, 허브가 켜질 때의 위치가 0°가 됩니다.

1. **터렛 방향**: TeleOp을 init → start 하고, 태그를 카메라 **왼쪽**에 보여 줍니다. 터렛이 태그 쪽(왼쪽)으로 돌면 정상. 반대로 달아나면 `TURRET_SIGN = -1`로 바꾸고 다시 빌드합니다.
2. **터렛 각도**: 터렛을 90° 돌렸을 때 텔레메트리 `turret` 줄의 각도도 90 근처인지 봅니다. 크게 다르면 `TURRET_TICKS_PER_DEG`의 감속비가 틀린 겁니다.
3. **거리**: CELL에서 줄자로 24, 48, 72 inch 떨어져서 `range (in)` 값과 비교합니다. 가까울 때와 멀 때 오차 방향이 다르면 `CAMERA_PITCH_DEG`를 다시 재세요.
4. **로봇이 돌 때**: 태그를 보고 조준된 상태에서 로봇을 손으로 천천히 돌립니다. 터렛이 반대로 돌아 CELL 쪽을 계속 보면 Pinpoint가 제대로 연결된 겁니다. 로봇과 같이 돌아가 버리면 Pinpoint 이름이나 init 블록을 확인하세요.
5. **비상 버튼**: X(정지) → B(다시 켜기), Y(정면) → B 가 잘 되는지 눌러 봅니다.

## 6. 슈터 튜닝

**① kS/kV 측정** (공을 빼고, 손 멀리, 배터리 12.5V 이상)

블록 OpMode를 하나 새로 만듭니다:
`AutoShooter 초기화` → `waitForStart` → `AutoShooter kS/kV 측정` → `sleep 10000`

실행하면 약 13초 동안 플라이휠이 단계별로 빨라집니다. 끝나면 텔레메트리에 나온 `kS`, `kV` 값을 코드 상수에 옮겨 적고 다시 빌드합니다. (재부팅하면 측정값이 사라지니 꼭 적어 두세요.)

**② 확인**: `kP = 0`으로 빌드하고 RB를 눌러 봅니다. `rpm target/now`의 두 숫자가 5% 안이면 kS/kV가 맞습니다.

**③ kP**: 0.001부터 조금씩 올립니다. 한 발 쏜 뒤 RPM이 돌아오는 게 빨라지다가, 속도가 출렁이기 시작하면 그 직전 값으로 정합니다.

**④ FEED_BOOST**: 4발 연사에서 뒤쪽 공만 짧으면 0.05씩 올립니다.

**⑤ 초기 RPM 표**: 24, 36, 48, 60, 72 inch에서 들어가는 RPM을 대충 찾아 `DEFAULT_RPM`에 넣습니다. 정확할 필요는 없어요. 나머지는 학습이 맞춥니다.

## 7. 학습시키기

- 연사할 때마다 **첫 번째 공만 보고** 짧았으면 ↓, 길었으면 ↑. 들어갔으면 아무것도 안 누릅니다.
- 첫 공은 맞는데 뒤쪽 공만 짧으면 표 문제가 아니라 RPM 회복 문제입니다. 피드백 대신 kP나 FEED_BOOST를 올리세요.
- 처음엔 한 번 누를 때 60 RPM씩 움직이고, 그 거리에서 많이 쏠수록 조금씩만 움직입니다 (10발이면 30, 최소 10).
- 학습표는 Control Hub의 `/sdcard/FIRST/settings/shots.csv`에 바로 저장됩니다. 앱을 다시 설치해도 남습니다.
- 처음부터 다시 하려면 `초기화` → `학습표 초기화`를 한 번 실행하는 OpMode를 돌리세요.
- 태그를 못 본 상태에서 쏜 공, 오토에서 쏜 공은 학습에 안 들어갑니다.

## 8. 오토 (Pedro Visualizer)

[autopedro Visualizer](https://github.com/kth2494/Visualizer)의 Robot actions에서 설정합니다. 한 번 넣으면 모든 오토에 같이 들어갑니다.

**하드웨어 초기화 코드 (imports)**

```java
import org.firstinspires.ftc.teamcode.AutoShooter;
import static com.pedropathing.ivy.Scheduler.schedule;
import static com.pedropathing.ivy.commands.Commands.infinite;
```

**하드웨어 초기화 코드 (init)**

```java
AutoShooter.autoStart("turret", "shooter", "Webcam 1", () -> alliance);
AutoShooter.usePinpoint("pinpoint1");
AutoShooter.feeder = on -> { intake.setPower(on ? 1 : 0); ballmove.setPower(on ? 0.78 : 0); };
schedule(infinite(AutoShooter::autoUpdate));
```

**액션**

- "예열" (during): 시작에 `AutoShooter.autoSpin(true);`
- "발사" (timed 3000ms): 0ms에 `AutoShooter.autoFire(true);`, 3000ms에 `AutoShooter.autoFire(false);`

**동맹**: Robot actions 창 위쪽 **Alliance for this auto**에서 오토마다 Red/Blue를 고릅니다. init하면 드라이버 허브에 `AutoShooter: RED`(또는 BLUE)가 뜨니 경기 전에 꼭 확인하세요.

오토는 시작할 때 터렛 영점을 새로 잡습니다. **오토 init 전에 터렛을 정면으로** 맞춰 두세요.

## 9. 경기 전 체크리스트

- [ ] 터렛이 정면을 보고 있다
- [ ] 오토 init 화면에 우리 동맹 색이 뜬다
- [ ] TeleOp 초기화 블록의 동맹 칸이 맞다 ("red" / "blue")
- [ ] 배터리 12.5V 이상
- [ ] 웹캠 렌즈가 깨끗하고 각도가 틀어지지 않았다

## 10. 문제가 생기면

텔레메트리 첫 줄 `shooter`가 지금 왜 안 쏘는지 알려 줍니다.

| 표시 | 뜻 / 할 일 |
|---|---|
| 꺼짐 | RB를 안 누름 |
| 대기 - 슈터 꺼짐 | A만 누르고 RB를 안 누름 |
| 대기 - 가속 2800/3200 | 플라이휠이 아직 목표 속도 ±3% 안에 안 들어옴. 계속 안 들어오면 kS/kV 다시 측정 |
| 대기 - 조준 중 | 터렛이 목표 각도로 도는 중. 한계 각도에 걸려 못 가면 계속 뜸 → 로봇 방향을 돌리거나 X로 정지 후 쏘기 |
| 잠깐 멈춤 - 속도 회복 | 연사 중 RPM이 8% 넘게 떨어짐. 자주 뜨면 FEED_BOOST, kP 올리기 |
| ... · 태그 없음 | CELL 태그가 안 보임. 마지막 거리(처음이면 48 inch) RPM으로 쏨 |

| 증상 | 확인할 것 |
|---|---|
| 블록이 안 보임 | 2단계: 빌드 설치, OnBot Java 중복, Blocks 새로고침 |
| init에서 바로 에러 | Configuration 이름 오타 (`turret`, `shooter`, `Webcam 1`, `pinpoint1`) |
| 터렛이 태그 반대로 감 | `TURRET_SIGN = -1` |
| 터렛이 정면이 아닌 곳을 0°로 앎 | 전원 켤 때 / 오토 init 때 터렛이 정면이 아니었음. Y로 정면에 보낸 뒤 확인 |
| 슈터 속도가 엄청 흔들림 | 엔코더 선 포트 번호, kP 너무 큼 |
| 거리 값이 이상함 | `CAMERA_PITCH_DEG`, 웹캠 해상도 640x480 보정값 유무 |
