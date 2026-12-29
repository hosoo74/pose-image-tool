# 테스트에 쓴 프롬프트

각 프롬프트는 **장면 문장 + 포즈 문장**을 이어 붙여 만듭니다. 포즈 문장은 모든 이미지에 똑같이 씁니다.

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
- **2차:** `The person has exactly two arms and two legs, and both arms are the ones drawn in the skeleton.` 문장을 더했습니다. 시드와 크기는 그대로 두고 4장을 모두 다시 만들었지만, `output_03`의 팔은 여전히 3개였습니다.
- **3차:** 프롬프트는 그대로 두고 `output_03`만 시드 43, 44, 45, 46으로 다시 만듭니다.

## 실험 조합

| 결과 파일 | 포즈 | 장면 |
|---|---|---|
| `output_01.png` | `pose_01.png` (두 손을 옆으로 뻗은 자세) | A 무술 수련생 |
| `output_02.png` | `pose_02.png` (두 주먹을 든 자세) | A 무술 수련생 |
| `output_03.png` | `pose_01.png` (두 손을 옆으로 뻗은 자세) | B 우주비행사 |
| `output_04.png` | `pose_02.png` (두 주먹을 든 자세) | B 우주비행사 |

- **같은 포즈, 다른 프롬프트:** 01과 03, 02와 04를 비교합니다.
- **같은 프롬프트, 다른 포즈:** 01과 02, 03과 04를 비교합니다.
- 이미지 크기는 4장 모두 같게 둡니다. 시드는 42로 같게 두되, 다시 만든 `output_03`만 다릅니다.
- 장면 문장에는 팔다리 자세를 적지 않습니다. 자세가 글이 아니라 뼈대에서 왔는지 확인하기 위해서입니다.
