# 서울 상권 분석 & 점포 입지 추천 시스템

> 서울시 공공데이터 6종 + H3 헥사곤 격자로 상권 점수 모델링, SHAP 기반 입지 추천 Top 10 + 인터랙티브 지도 대시보드

## 📌 문제 정의
<!-- 배경, 비즈니스 질문, 성공 지표를 여기에 작성하세요 -->

## 🏗️ 아키텍처

```
[데이터 소스] → [ETL 파이프라인] → [DB/저장소] → [ML 모델] → [API] → [프론트엔드]
```

## 🔧 기술 스택

| Layer | Stack |
|-------|-------|
| Data | 서울 열린데이터 6종, 소상공인 API, OSM Overpass |
| Pipeline | Apache Airflow, H3 (Uber), GeoPandas, OSRM |
| ML | LightGBM, K-Means, DBSCAN, GWR (mgwr), SHAP |
| Backend | FastAPI, GeoAlchemy2, Pydantic |
| DB | PostgreSQL 16 + PostGIS 3.4 + H3 index |
| Frontend | Next.js 14, Deck.gl (H3HexagonLayer), Mapbox GL JS |
| Infra | Docker Compose, GitHub Actions |

## 📊 핵심 인사이트
<!-- 분석 결과 및 시각화를 여기에 추가하세요 -->

## 🚀 실행 방법

```bash
git clone https://github.com/sth00619/seoul-store-locator.git
cd seoul-store-locator
docker-compose up -d
```

## 📂 프로젝트 구조

```
seoul-store-locator/
├── pipeline/         # Airflow DAG / Prefect Flow
├── backend/          # FastAPI or Spring Boot
├── frontend/         # Next.js
├── ml/               # 모델 학습 및 서빙
├── db/               # 스키마 및 마이그레이션
└── docker-compose.yml
```

## 🔗 배포 URL
<!-- https://your-app.railway.app -->

## ⚠️ 한계와 다음 단계
<!-- 데이터 한계, 개선 방향 등 -->
