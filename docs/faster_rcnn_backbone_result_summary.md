# Faster R-CNN Backbone 비교 실험 정리

> [!summary] 실험 목적
> 본 실험에서는 **Faster R-CNN detection framework를 고정**하고, backbone만 **ConvNeXt-Tiny / EfficientNet-B0 / MobileNetV3-Large**로 교체하여 적혈구 3-class object detection task에서 backbone 구조가 성능과 효율성에 미치는 영향을 비교하였다.

---

## 1. Task Setting

| Item | Setting |
|---|---|
| Task | RBC 3-class Object Detection |
| Classes | Normal RBC / Sickle Cell Anemia / Thalassemia |
| Dataset Format | YOLO annotation |
| Input Size | 512 × 512 |
| Detector | Faster R-CNN |
| Backbone | ConvNeXt-Tiny / EfficientNet-B0 / MobileNetV3-Large |
| Pretrained | ImageNet pretrained backbone |
| Epochs | 15 |
| Batch Size | 4 |
| Optimizer | AdamW |
| Learning Rate | 0.0003 |
| Weight Decay | 0.05 |

---

## 2. Evaluation Metric

팀 기준 평가식은 다음과 같이 통일하였다.

```text
total = Precision × 0.1 + Recall × 0.1 + mAP50-95 × 0.8
```

> [!info] 평가 기준 해석
> - **mAP50-95**가 80% 비중이므로, 최종 점수는 localization과 class prediction을 종합한 detection 성능에 가장 크게 의존한다.
> - Precision과 Recall은 각각 10%씩 반영하여 false positive / false negative 경향도 함께 고려하였다.
> - Precision/Recall 계산에는 score threshold 0.25, IoU threshold 0.5를 사용하였다.

---

## 3. Model Roles

| Model | Role | Reason |
|---|---|---|
| ConvNeXt-Tiny + Faster R-CNN | Strong modern CNN backbone | 최신 ConvNet 계열의 강한 표현력 확인 |
| EfficientNet-B0 + Faster R-CNN | Balanced efficient CNN backbone | 정확도-효율 균형 확인 |
| MobileNetV3-Large + Faster R-CNN | Lightweight backbone | 작은 모델로도 충분한 detection 성능이 나오는지 확인 |

---

## 4. Result Table

| Model | Params | Best Epoch | Precision | Recall | mAP50-95 | mAP50 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| ConvNeXt-Tiny + Faster R-CNN | 45.06M | 7 | 0.3036 | **0.7583** | 0.3284 | 0.5405 | 0.3689 |
| EfficientNet-B0 + Faster R-CNN | 20.59M | 12 | 0.3717 | 0.7457 | 0.3349 | 0.5462 | 0.3796 |
| MobileNetV3-Large + Faster R-CNN | **20.13M** | 15 | **0.3860** | 0.7279 | **0.3387** | **0.5514** | **0.3824** |

---

## 5. Key Observations

> [!note] 전체 결과 요약
> 세 모델 모두 같은 Faster R-CNN framework에서 학습했을 때, **MobileNetV3-Large + Faster R-CNN**이 가장 높은 total score를 기록하였다.

### ConvNeXt-Tiny

- Recall은 **0.7583**으로 가장 높았다.
- 하지만 Precision이 **0.3036**으로 낮아 false positive가 상대적으로 많았다.
- 파라미터 수가 **45.06M**으로 가장 크지만, total score는 가장 낮았다.

> 해석: ConvNeXt-Tiny는 object를 많이 잡아내는 경향은 강했지만, 불필요한 box prediction이 많아 precision과 total score에서 손해를 본 것으로 보인다.

### EfficientNet-B0

- Precision, Recall, mAP50-95가 전반적으로 중간 수준을 보였다.
- ConvNeXt보다 훨씬 작은 **20.59M parameters**로 더 높은 total score를 기록했다.
- MobileNetV3-Large와 성능 차이는 크지 않았다.

> 해석: EfficientNet-B0는 성능과 모델 크기 사이에서 균형 잡힌 backbone으로 작동했다.

### MobileNetV3-Large

- 가장 작은 파라미터 수인 **20.13M**을 기록했다.
- Precision, mAP50-95, total score에서 가장 좋은 결과를 보였다.
- Recall은 ConvNeXt보다 낮지만, false positive를 줄이는 방향에서 더 안정적인 결과를 보였다.

> 해석: 현재 RBC detection task에서는 큰 backbone보다 경량 backbone인 MobileNetV3-Large가 더 효율적인 성능을 보였다.

---

## 6. Discussion

이번 실험의 핵심은 **Faster R-CNN 자체를 비교한 것이 아니라**, 동일한 detection framework에서 **backbone의 차이**를 비교했다는 점이다.

```text
Input image
→ Backbone
→ FPN
→ RPN
→ ROI Head
→ bbox + class + confidence
```

즉, Faster R-CNN은 공통 detection framework로 고정하고, feature extractor 역할을 하는 backbone만 교체하였다.

> [!important] 발표 방어 포인트
> “왜 Faster R-CNN을 썼는가?”에 대한 답은 **backbone 비교를 통제된 조건에서 수행하기 위해서**이다.  
> YOLO는 detector 전체 구조가 통합되어 있어 backbone만 바꿔 비교하기 어렵지만, Faster R-CNN은 backbone / FPN / RPN / ROI head가 분리되어 있어 서로 다른 CNN backbone의 feature extraction 성능을 비교하기 적합하다.

---

## 7. Conclusion

> [!success] 최종 결론
> 같은 Faster R-CNN framework와 동일한 학습 조건에서 비교했을 때, **MobileNetV3-Large + Faster R-CNN**이 가장 높은 total score와 가장 작은 parameter 수를 동시에 기록했다.

따라서 현재 실험 기준에서는 다음과 같이 해석할 수 있다.

```text
MobileNetV3-Large:
가장 효율적인 backbone

EfficientNet-B0:
성능-효율 균형형 backbone

ConvNeXt-Tiny:
높은 recall을 보였지만 false positive가 많고 모델 크기가 큼
```

최종적으로 본 task에서는 단순히 큰 backbone을 사용하는 것보다, **작고 효율적인 backbone이 더 안정적인 detection 성능을 보일 수 있음**을 확인하였다.

---

## 8. Report Sentence

> 본 실험에서는 Faster R-CNN detection framework를 고정하고, backbone만 ConvNeXt-Tiny, EfficientNet-B0, MobileNetV3-Large로 교체하여 RBC 3-class object detection 성능을 비교하였다. 모든 모델은 동일한 입력 크기, optimizer, epoch, 평가식을 사용하였으며, 최종 평가는 `total = Precision×0.1 + Recall×0.1 + mAP50-95×0.8` 기준으로 수행하였다. 실험 결과 MobileNetV3-Large가 가장 작은 파라미터 수와 가장 높은 total score를 기록하여, 본 데이터셋에서는 경량 backbone이 성능과 효율성 측면에서 가장 적합한 선택으로 나타났다.

---

## 9. 발표 질문 대비

### Q. 왜 굳이 Faster R-CNN을 사용했는가?

> Faster R-CNN을 선택한 이유는 최고 성능 detector라고 주장하기 위해서가 아니라, **backbone 비교를 공정하게 하기 위해서**이다. Faster R-CNN은 backbone, FPN, RPN, ROI head가 명확히 분리되어 있어 서로 다른 feature extractor를 같은 detection head 조건에서 비교할 수 있다.

### Q. 그냥 Faster R-CNN만 쓰면 되는 것 아닌가?

> Faster R-CNN은 detection framework이고, 실제 이미지 feature를 추출하는 부분은 backbone이다. 따라서 기본 ResNet50-FPN만 사용하는 것보다, ConvNeXt / EfficientNet / MobileNet backbone을 비교하면 feature extractor의 표현력과 효율성이 mAP50-95, precision, recall에 어떤 영향을 주는지 확인할 수 있다.

### Q. MobileNet이 가장 좋게 나온 이유는?

> 이 데이터셋에서는 큰 backbone의 표현력보다 false positive를 줄이고 안정적으로 detection하는 능력이 더 중요했을 가능성이 있다. MobileNetV3-Large는 가장 작은 parameter 수에도 불구하고 precision과 mAP50-95에서 가장 높은 값을 보여 현재 task에서는 경량 backbone이 더 적합한 선택일 수 있음을 보여준다.
