# 좁은 창고의 다중 로봇, 시각이 아니라 통행 순서를 지킨다

물류시설설계및시뮬레이션 기말 과제입니다. NAVER LABS의 다중 로봇 경로 계획 논문을 본문만 보고 다시 구현해 검증하고, 이동이 늦어져도 통행 순서를 지키는 실행 규칙을 더했습니다.

- **보고서** : [https://bt-ethan.github.io/warehouse-robot-pass-order/](https://bt-ethan.github.io/warehouse-robot-pass-order/)
- **3D 관제 시뮬레이터** : [https://bt-ethan.github.io/warehouse-robot-pass-order/시뮬레이터_v4.html](https://bt-ethan.github.io/warehouse-robot-pass-order/%EC%8B%9C%EB%AE%AC%EB%A0%88%EC%9D%B4%ED%84%B0_v4.html)
- **시연 동영상 (3분)** : [영상/3D_시뮬레이터_시연_v4.mp4](https://bt-ethan.github.io/warehouse-robot-pass-order/%EC%98%81%EC%83%81/3D_%EC%8B%9C%EB%AE%AC%EB%A0%88%EC%9D%B4%ED%84%B0_%EC%8B%9C%EC%97%B0_v4.mp4)

대상 논문: Lehoux-Lebacque 외, *Multi-Agent Path Finding with Real Robot Dynamics and Interdependent Tasks for Automated Warehouses* (ECAI 2024 확장판, [arXiv 2408.14527](https://arxiv.org/abs/2408.14527))

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 보고서 87장. 체험 화면까지 들어 있고 외부 파일 없이 열립니다 |
| `시뮬레이터_v4.html` | 3D 관제 시뮬레이터의 전체 기능 (배치 5종, 2D 관제, 4분할 비교, 시공간 3D, 사건 로그) |
| `영상/3D_시뮬레이터_시연_v4.mp4` | 시연 동영상. 웹에 올리려고 화질을 조금 낮춘 사본입니다 |

보고서는 `←` `→` 키로 넘기고, `T`는 목차, `F`는 전체 화면입니다.
