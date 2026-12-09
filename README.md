# Affirun

Give the agent a viral product reel and it does two things in your own Chrome:

- **source-video-finder**: searches TikTok, Douyin, RedNote and Instagram for the footage the reel was cut from, opens each video to check it, and grades its subtitles.
- **coupang-product-finder**: finds the Coupang product the reel sells (the caption's link number, the account's link page, or Coupang itself).
- **source-find-queue**: works through the reels you lined up in the app (벤치마킹 > 원본 찾기, "큐에 넣기"), one at a time, so a scheduled task can find them while you are away. Only for accounts that see the queue in the app.
- **daily-scenarios**: one unattended daily run, from picking about five topics in the breakout feed, through finding source videos for each, to finished AI scenarios you only have to judge. Made for a scheduled task. Only for accounts that have scenario autopilot turned on.
- **link-check**: checks every Coupang product link on your link pages for products that are sold out or no longer sold, replaces a dead link with the same product or the closest one still on sale, and leaves a notice in the app. Made for a scheduled task once a day. Only for accounts that have link check turned on.

Both save to your Affirun account (벤치마킹 > 원본 찾기), where you play the videos and start a scenario from them.

## 준비

| 필요한 것 | 비고 |
|---|---|
| Google Antigravity 앱 | [antigravity.google/download](https://antigravity.google/download) |
| 브라우저 하나 | 내 크롬(Chrome 144 이상, 원격 디버깅) 또는 Ego Lite (`ego-browser`) |
| 어피런 Business 플랜 | 두 스킬 모두 Business 전용이다. 다른 플랜이면 시작하지 않고 결제 안내만 한다 |
| 어피런 다운로더 익스텐션 | 찾은 영상을 앱으로 받는다. 쓰는 브라우저에 설치한다 |
| `git`, `node` 18+ (`npx`), `curl`, `ffmpeg` | `git` 은 설치와 업데이트에, 나머지는 스킬과 Chrome DevTools MCP 가 쓴다 |
| 그 브라우저에서 틱톡, 더우인, 레드노트, 어피런 로그인 | 더우인·레드노트는 로그아웃이면 검색 결과가 없다 |

내 크롬을 쓰려면 `chrome://inspect/#remote-debugging` 에서 "Allow remote debugging for this browser instance" 를 켠다. 에이전트가 처음 붙을 때 크롬이 묻는 창에서 Allow 를 누른다. Antigravity 앱의 내장 브라우저는 쓰지 않는다: 내 사이트 로그인과 다운로더 익스텐션이 없다.

## 설치

이 플러그인은 Antigravity 마켓에 없다. Antigravity 가 플러그인을 읽는 폴더에 받는다.

Mac (터미널):

```
git clone https://github.com/affirun/antigravity-plugin.git ~/.gemini/config/plugins/affirun
```

Windows (명령 프롬프트):

```
git clone https://github.com/affirun/antigravity-plugin.git "%USERPROFILE%\.gemini\config\plugins\affirun"
```

Antigravity 의 Customizations > Installed 에서 Plugins 에 Affirun 이 보이면 된다. 안 보이면 Antigravity 를 다시 연다.

그다음 Customizations > Installed > Affirun > Accounts 에서 `affirun` 의 Sign in 을 눌러 어피런 계정으로 로그인하고 허용한다 (권한 `read`, `content:create`). 연결되면 CONNECTED 가 보인다.

## 업데이트

Antigravity 는 이 플러그인을 저절로 업데이트하지 않는다. 가끔 받는다:

```
git -C ~/.gemini/config/plugins/affirun pull
```

Windows 는 `git -C "%USERPROFILE%\.gemini\config\plugins\affirun" pull`.

## 쓰기

```
이 릴스 원본 영상 찾아줘 https://www.instagram.com/reel/<code>/
이 릴스 쿠팡 상품 찾아줘 https://www.instagram.com/reel/<code>/
```

기본은 빠른 모드이고, "최대한 찾아줘" 라고 하면 30~60분 동안 꼼꼼히 찾는다.

새 대화의 프로젝트는 No Project 로 두고, 모델은 Gemini 4 Neon High 처럼 추론이 높은 것을 고른다. 릴스를 내려받고 Ego Lite 를 부르는 명령은 Antigravity 터미널 샌드박스 밖에서 돌아야 해서, 설정에 따라 실행해도 되는지 묻는다.

## 알아 둘 것

- 에이전트는 검색과 열람만 한다 (좋아요, 팔로우, 댓글, 메시지 없음). 캡차는 풀지 않고 사용자에게 맡긴다. 그래도 자동 검색 기록은 로그인한 계정에 남고, 플랫폼이 계정을 제한할 수 있다.
- 원격 디버깅을 켠 동안에는 이 컴퓨터의 다른 프로그램도 크롬에 붙을 수 있다. 쓰지 않을 때는 꺼 둔다.
- 모델 사용량은 본인 Antigravity 요금제에서 나간다.
