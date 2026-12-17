# Coffee Lab (안드로이드 앱)

기존 Coffee Lab Sheet에 패키지 사진 기능을 더한 앱입니다.
- 패키지 사진을 여러 장 찍거나 앨범에서 추가
- "사진 글자 읽어서 채우기": 폰 안에서 글자를 읽어(키·인터넷 불필요) 항목을 찾아 채움. 라벨이 크고 선명할수록 잘 읽음
- "Claude로 읽기": (선택) API 키가 있을 때 Claude가 사진을 읽어 원두명·로스터리·산지·품종·가공·고도·로스팅일·배전도·컵노트를 찾고, 확인한 항목만 기록에 넣음
- Claude로 읽기만 Anthropic API 키가 필요 (앱의 백업·PDF 탭 → 사진 분석 설정). 글자 읽기는 키가 필요 없음
- 촬영 버튼은 바로 카메라를 켜고, 한 장 찍을 때마다 이어서 찍을지 물어봄
- 내 원두함은 기록일·로스터리·국가·원두명·소진율 순으로 정렬하고 오름/내림 전환 가능

## APK 만들기 (GitHub Actions, 설치 프로그램 필요 없음)
1. GitHub에서 새 저장소(Private 권장)를 만들고 이 폴더의 파일을 모두 올립니다.
2. 저장소의 Actions 탭 → "Build APK" → Run workflow
3. 끝나면 실행 결과 맨 아래 Artifacts의 `coffee-lab-apk`를 내려받아 압축을 풀면 `app-debug.apk`
4. 폰으로 옮겨 설치 (설정에서 '출처를 알 수 없는 앱 설치' 허용 필요)

## 직접 빌드 (Android Studio)
```
npm install
mkdir -p www/ocr   # 글자 읽기 파일(워크플로의 'Bundle offline OCR files' 단계 참고)
npx cap add android
npx cap sync android
npx cap open android
```
AndroidManifest.xml에 `<uses-permission android:name="android.permission.CAMERA" />`를 추가한 뒤 Build → Build APK.

## 참고
- 기록은 폰 안에만 저장됩니다. 백업은 앱의 JSON 내보내기를 쓰세요(사진은 백업에 포함되지 않음).
- 사진은 폰 안에 저장되고, "사진으로 기록 채우기"를 누를 때만 Anthropic으로 전송됩니다.
