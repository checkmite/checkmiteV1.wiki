# Checkmite Wiki

Checkmite는 천적응애 사육 품질 관리를 위한 로컬 실행형 AI 이미지/영상 분석 웹 애플리케이션입니다.

연구자는 사육박스를 등록하고, 이미지 또는 영상을 업로드해 객체 탐지, 밀도 분석, 활력도 분석, 증식률 분석 결과를 저장하고 비교할 수 있습니다.

## 시스템 구성

```text
Frontend       React + Vite + TypeScript       :80
Backend        Express + Node.js               :3000
Model API      FastAPI + YOLO/OpenCV/ONNX      :8000
Database       PostgreSQL                      :5432
```

## 문서 목차

- [설치 방법](설치-방법)
- [실행 방법](실행-방법)
- [환경변수 설정](환경변수-설정)
- [모델 파일 준비](모델-파일-준비)
- [주요 기능](주요-기능)
- [API 문서](API-문서)
- [DB 구조](DB-구조)
- [업로드하면 안 되는 파일](업로드하면-안-되는-파일)
- [운영 설정 메모](운영-설정-메모)

## Repo 구성

- `src/`: 프론트엔드
- `backend/`: Express 백엔드
- `api/`: Python 모델 API
- `backend/db/schema.sql`: PostgreSQL schema
- `docs/`: API/아키텍처 문서
- `프로젝트-분석문서/`: 프로젝트 분석 문서
- `model/model-card.md`: 모델 설명

실제 모델 가중치, 업로드 파일, 원본 연구 문서, `.env` 파일은 repo에 포함하지 않습니다.
