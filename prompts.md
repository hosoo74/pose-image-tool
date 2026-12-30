# 테스트에 쓴 프롬프트

각 프롬프트는 **장면 문장 + 포즈 문장**을 이어 붙여 만듭니다. 포즈 문장은 도중에 한 번 고쳤고, `output_01`만 고치기 전 문장을 썼습니다.

## 장면 A: 무술 수련생

```text
A realistic full-body photograph of a young adult male martial arts student wearing a plain white uniform with a black belt, barefoot on the wooden floor of a quiet traditional training hall. Soft morning daylight comes through paper-screen windows on the left. Eye-level camera, the whole body visible from head to toe, sharp focus, natural skin texture, calm and focused mood.
```

흰 도복에 검은 띠를 맨 젊은 남성 수련생이 조용한 나무 바닥 도장에 맨발로 서 있습니다. 왼쪽 창호지 창으로 아침 햇빛이 들어옵니다.

## 장면 B: 우주비행사

```text
A realistic full-body photograph of a young adult male astronaut wearing a slim white spacesuit with orange stripes and a clear helmet, standing on the rocky ground of a red desert planet. Low warm sunlight comes from the right under a dusty orange sky. Eye-level camera, the whole body visible from head to toe, sharp focus, detailed fabric texture, adventurous mood.
```

주황색 줄이 있는 흰 우주복과 투명한 헬멧을 쓴 젊은 남성 우주비행사가 붉은 사막 행성에 서 있습니다. 오른쪽에서 낮고 따뜻한 햇빛이 비칩니다.

## 포즈 문장 (공통)

```text
The reference image is a pose skeleton. The person copies its exact body pose: the same arm directions, elbow bends, torso lean, leg positions and knee bends. The person has exactly two arms and two legs, and both arms are the ones drawn in the skeleton. The final image is a clean photograph of one person in the scene, with the colored skeleton lines fully replaced by a natural human body.
```

참조 이미지의 뼈대와 같은 자세를 따르고, 팔과 다리는 2개씩만 그리고, 뼈대 선은 그림에 남기지 말라는 뜻입니다.

### 고친 기록

- **1차:** 팔 개수를 적지 않았습니다. `output_03`에서 뻗은 두 팔 말고도 아래로 늘어진 팔이 하나 더 생겨 팔이 3개가 되었습니다.
- **2차:** `The person has exactly two arms and two legs, and both arms are the ones drawn in the skeleton.` 문장을 더했습니다. 시드와 크기는 그대로 두고 4장을 모두 다시 만들었지만, `output_03`의 팔은 여전히 3개였습니다. 1차에서 멀쩡했던 `output_01`에도 허벅지 옆에 손이 하나 더 생겼습니다.
- **3차:** 프롬프트는 그대로 두고 `output_03`만 시드 43, 44, 45, 46으로 다시 만들었습니다. 시드 43만 팔이 2개였고, 나머지 3장은 3개였습니다.
- **최종:** 1~3차 그림 중 팔이 2개이고 자세가 맞는 것을 골랐습니다. 그래서 시드와 문장이 4장 모두 같지는 않습니다.

## 실험 조합

| 결과 파일 | 포즈 | 장면 | 시드 | 팔 개수 문장 | 고른 곳 |
|---|---|---|---|---|---|
| `output_01.png` | `pose_01.png` (두 손을 옆으로 뻗은 자세) | A 무술 수련생 | 42 | 없음 | 1차 |
| `output_02.png` | `pose_02.png` (두 주먹을 든 자세) | A 무술 수련생 | 42 | 있음 | 2차 |
| `output_03.png` | `pose_01.png` (두 손을 옆으로 뻗은 자세) | B 우주비행사 | 43 | 있음 | 3차 |
| `output_04.png` | `pose_02.png` (두 주먹을 든 자세) | B 우주비행사 | 42 | 있음 | 2차 |

"팔 개수 문장"은 2차에서 더한 `The person has exactly two arms ...` 문장입니다.

- **같은 포즈, 다른 프롬프트:** 01과 03, 02와 04를 비교합니다.
- **같은 프롬프트, 다른 포즈:** 01과 02, 03과 04를 비교합니다.
- 이미지 크기(832×1216), 스텝 수(4), `cfg`(1.0)는 4장 모두 같습니다.
- 장면 문장에는 팔다리 자세를 적지 않습니다. 자세가 글이 아니라 뼈대에서 왔는지 확인하기 위해서입니다.
