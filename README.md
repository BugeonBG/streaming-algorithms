# Streaming Algorithms: Bloom Filter / Count-Min Sketch / Reservoir Sampling

MovieLens 1M 평점 스트림(1,000,209건)에서 세 가지 스트리밍 알고리즘을 직접 구현하고, 정확도·메모리·처리 시간을 비교한 실험입니다.

## 실행 방법
1. `streaming_algorithms.ipynb`를 Google Colab에서 엽니다.
2. 런타임 → 모두 실행 (데이터는 노트북이 GroupLens 공식 주소에서 자동으로 받습니다)

## 구현 내용
| 알고리즘 | 작업 | Ground Truth | 비교 파라미터 |
|---|---|---|---|
| Bloom Filter | (user, movie) 쌍 포함 여부 | set | bits per item, 해시 개수 k |
| Count-Min Sketch | 영화별 평점 수 | dict | width, depth |
| Reservoir Sampling (Algorithm R, L) | 균등 표본으로 평균 평점·평점 분포 추정 | 전체 데이터 통계 | sample size k |

## 사용 라이브러리
numpy, pandas, matplotlib, scipy, hashlib (해시 계산용), tracemalloc (메모리 측정)
