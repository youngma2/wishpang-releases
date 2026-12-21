# WishPang (위시팡) — 공개 릴리즈 · 자동 업데이트 저장소

위시팡(WishPang) 안드로이드 APK 배포와 앱 내 자동 업데이트가 읽는 `version.json` **전용 공개 저장소**입니다.

- **소스코드는 비공개 저장소** `youngma2/wishpang` (`pickle/init-screens` 브랜치)에서 관리합니다. 이 저장소에는 소스코드를 두지 않습니다.
- 앱은 아래 주소의 `version.json`을 읽어 원격 `versionCode`가 현재 앱보다 크면 업데이트 안내를 띄웁니다.
  - `https://raw.githubusercontent.com/youngma2/wishpang-releases/main/version.json`
- 앱의 **[업데이트 받기]** 버튼은 `version.json`의 `url`을 기본 브라우저로 엽니다. `url`은 로그인 없이 바로 받아지는 GitHub Release 자산 직통 링크입니다.
  - `https://github.com/youngma2/wishpang-releases/releases/download/v0.4/WishPang_v0.4-debug.apk`

## `version.json` 형식

```json
{
  "versionCode": 4,
  "versionName": "0.4",
  "notes": ["변경 내역 1", "변경 내역 2"],
  "file": "WishPang_v0.4-debug.apk",
  "url": "https://github.com/youngma2/wishpang-releases/releases/download/v0.4/WishPang_v0.4-debug.apk",
  "size": 5195090
}
```

- `versionCode` — 앱 `build.gradle`의 `versionCode`와 같은 정수. 원격 값이 앱보다 크면 업데이트 안내.
- `versionName` — 화면에 보이는 버전 이름.
- `notes` — 업데이트 모달에 보여 줄 변경 내역 줄 목록.
- `file` — APK 파일 이름.
- `url` — APK 다운로드 주소(공개 GitHub Release 자산 직통 링크).
- `size` — 실제 APK 파일 바이트 크기(`stat -c%s`).

## 새 버전 배포 방법

1. 비공개 소스 저장소 `youngma2/wishpang` (`pickle/init-screens`)에서 `android/app/build.gradle`의 `versionCode`·`versionName`과 `src/lib/update.ts`의 `APP_VERSION_CODE`·`APP_VERSION_NAME`을 함께 올리고 APK를 빌드합니다.
2. 이 저장소에 GitHub Release를 만들고 APK를 자산으로 올립니다.
   ```bash
   gh release create v0.5 /workspace/wishpang/downloads/WishPang_v0.5-debug.apk \
     -R youngma2/wishpang-releases --title "WishPang v0.5" --notes "변경 요약"
   ```
3. 이 저장소의 `version.json`을 새 `versionCode`·`versionName`·`notes`·`file`·`url`·`size`로 갱신해 `main`에 push합니다.
4. 비공개 소스 저장소의 `public/version.json`도 같은 내용으로 맞춥니다.
5. 확인:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/youngma2/wishpang-releases/main/version.json
   curl -sI -L https://github.com/youngma2/wishpang-releases/releases/download/v0.5/WishPang_v0.5-debug.apk | head -n 20
   ```
