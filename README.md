# 영화 추천 시스템

영화 추천에서 협업 필터링과 콘텐츠 기반 방식을 함께 활용한 학부 팀 프로젝트입니다.
세 가지 기법을 독립적으로 적용한 뒤, MF의 추천 결과를 나머지 두 기법의 유사 집합으로
필터링해 정확도와 다양성을 함께 높이는 것을 목표로 했습니다.

- **Matrix Factorization (MF)** — 사용자·아이템 잠재 요인으로 평점 예측, 1차 추천 목록 생성
- **Locality-Sensitive Hashing (LSH)** — 메타데이터(장르·제작사·줄거리 등) 유사도로 비슷한 영화 군집화
- **Apriori** — 영화 속성의 빈발 패턴(연관 규칙) 추출

MF가 만든 Top-N 추천을, 사용자가 높게 평가한(4점 이상) 영화의 LSH·Apriori 유사 집합으로
필터링해 최종 추천을 구성합니다. 데이터(Kaggle "The Movies Dataset")는 2024년 개봉작 정보가
없어, 외부 크롤링으로 보강했습니다.

## 구성

```
notebooks/
  data_visualize.ipynb              # EDA — 평점·메타데이터 분포 분석
  locality_sensitive_hashing.ipynb  # LSH — 전처리 + MinHash 유사도
  matrix_factorization.ipynb        # MF — 평점 예측 (RMSE ≈ 1.26)
  apriori.ipynb                     # Apriori — 연관 규칙
docs/
  A_Synergistic_Multi-Method_Movie_Recommendation_System.pdf   # 상세 보고서
```

자세한 방법·실험·결과는 `docs/`의 보고서를 참고하세요.

## Contributors

데이터마이닝 수업 3인 팀 프로젝트입니다.

- 허준영 (Junyoung Hur)
- 이희수 (Huisu Lee)
- 김성민 (Seongmin Kim)
