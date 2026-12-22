# PHYSICS RUN — 넛지로 달리는 물리학

2022 개정 교육과정 '물리학' 개념을 팩맨 스타일로 익히는 웹 학습 프로그램입니다.
행동경제학의 넛지(기본값, 마찰 줄이기, 손실 회피, 즉시 피드백, 보상)와
습관 형성 연구(Lally 2010 / Singh 2024 / Silva 2015)를 설계에 반영했습니다.

## 배포 방법 (Vercel)
1. 이 저장소를 GitHub에 올립니다. index.html 은 반드시 저장소 루트에 있어야 합니다.
2. Vercel - Add New - Project - 이 저장소 선택
3. Framework Preset: Other / Build Command 비움 / Output Directory 비움
4. Deploy

## 구성
- index.html : 프로그램 전체 (HTML + CSS + JS 한 파일)
- vercel.json : 정적 배포 설정

## 기록 저장
로그인과 학습 기록은 브라우저의 localStorage에 저장됩니다. 서버가 없으므로
기기나 브라우저를 바꾸면 기록이 이어지지 않습니다.
