# 원하는 포즈로 이미지 만드는 도구

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hosoo74/pose-image-tool/blob/main/pose_tool.ipynb)

| 뼈대 | 무술 수련생 | 우주비행사 |
|---|---|---|
| <img src="samples/pose_01.png" width="200" alt="두 손을 옆으로 뻗은 뼈대"> | <img src="samples/output_01.png" width="200" alt="두 손을 옆으로 뻗은 무술 수련생"> | <img src="samples/output_03.png" width="200" alt="두 손을 옆으로 뻗은 우주비행사"> |
| <img src="samples/pose_02.png" width="200" alt="두 주먹을 든 뼈대"> | <img src="samples/output_02.png" width="200" alt="두 주먹을 든 무술 수련생"> | <img src="samples/output_04.png" width="200" alt="두 주먹을 든 우주비행사"> |

## 도구 설명

- 참조 사진에서 OpenPose로 관절을 뽑아 뼈대 그림을 만들고, 그 뼈대와 같은 자세의 새 인물을 그립니다.
- 이미지 생성에는 FLUX.2-klein 4B(GGUF Q4)와 ComfyUI를 씁니다. 뼈대는 ControlNet이 아니라 **참조 이미지**로 넣습니다.
- 무료 Colab의 T4 GPU에서 쓰도록 만들었습니다.

## 사용법

1. 위 배지를 눌러 `pose_tool.ipynb`를 Colab에서 열고, 런타임 유형을 **T4 GPU**로 바꿉니다.
2. **내 사진을 쓰려면** 1번 셀부터 실행하고, 안내에 따라 `input` 폴더에 사진 2장을 넣습니다.
   **예시 뼈대를 쓰려면** 2-1 셀부터 실행합니다. 뼈대는 이 저장소에서 자동으로 받습니다.
3. 순서대로 실행하면 결과 그림이 `results.zip`으로 내려받아집니다. 모델 파일이 약 11GB라 처음에는 시간이 걸립니다.

## 테스트 결과

- **포즈 1:** 두 손을 옆으로 뻗은 자세
  - 무술 수련생 → 팔과 다리의 위치가 맞고, 편 손이 주먹으로 바뀌었습니다.
  - 우주비행사 → 처음에는 팔이 3개로 나왔습니다. 시드를 43으로 바꾸자 팔이 2개가 되고 자세도 맞았습니다.
- **포즈 2:** 두 주먹을 든 자세
  - 무술 수련생 → 팔, 다리, 주먹이 모두 맞았습니다.
  - 우주비행사 → 자세는 맞고, 우주복인데 장갑이 없습니다.

프롬프트를 바꾸면 인물과 배경이, 포즈를 바꾸면 팔다리의 자세가 바뀌었습니다. 자세한 관찰은 노트의 마지막 셀에, 프롬프트 전문은 [prompts.md](prompts.md)에 있습니다.

## 한계

- 포즈 1에서는 팔이나 손이 하나 더 생기는 일이 잦았습니다(8장 중 6장). 프롬프트에 팔이 2개라고 적어도 고쳐지지 않아, 시드를 바꿔 골라야 했습니다.
- 뼈대에 손 관절을 넣지 않아 손 모양은 참조 사진과 다를 수 있습니다.
- 결과 4장은 시드와 포즈 문장이 완전히 같지 않습니다. `output_03`만 시드 43이고 나머지는 42이며, `output_01`만 팔 개수를 적지 않은 문장을 썼습니다.

## 참조 사진과 라이선스

- 참조 사진의 저작권과 초상권 때문에 원본은 올리지 않고, 관절만 남긴 뼈대 그림을 `samples/pose_01.png`와 `pose_02.png`로 올렸습니다.
- 포즈 추출에 쓴 OpenPose는 비상업적 용도로만 쓸 수 있습니다.
