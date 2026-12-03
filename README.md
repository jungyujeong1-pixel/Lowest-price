# 최저가 검색 (PWA 웹앱)

## 1. 무료 웹 호스팅 배포 방법 (Render 기준, 약 3분)
1. 이 폴더의 파일들을 GitHub 새 저장소(Repository)에 올립니다.
2. [Render](https://render.com)에 GitHub로 로그인 → **New +** → **Web Service** → 해당 저장소 선택
3. 설정 확인:
   - **Runtime**: Python 3
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn app:app --bind 0.0.0.0:$PORT --workers 2 --timeout 30`
   - **Instance Type**: Free
4. **Create Web Service** 누르면 `https://...onrender.com` 주소가 생성됩니다. (다른 사람에게도 이 링크를 그대로 공유하면 됩니다.)

## 2. 안드로이드 폰 홈 화면에 앱으로 설치하기
1. 크롬(Chrome) 브라우저로 배포된 주소에 접속합니다.
2. 오른쪽 상단 **⋮ (메뉴)** → **홈 화면에 추가** (또는 **앱 설치**) 선택
3. 홈 화면에 `최저가` 아이콘이 생성되고 일반 앱처럼 전체 화면으로 실행됩니다.
