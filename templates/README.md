# 제작 원본

- cards_template.html: 카드 6장(1080x1350). 폰트는 npm `pretendard` 설치 후 node_modules 경로로 불러옴
- reel_template.html: 인스타 유튜브 공용 영상(1080x1920, 17.6초). `render(t)` 를 30fps로 호출해 프레임 캡처 후 ffmpeg로 mp4
- youtube_banner.html: 유튜브 배너(2560x1440)

렌더 예시
```
npm i pretendard
python3 render.py   # Playwright로 #c1..#c6 스크린샷, 영상은 render(i/30) 반복 캡처
ffmpeg -framerate 30 -i fr/%04d.png -c:v libx264 -preset veryfast -crf 20 -pix_fmt yuv420p out.mp4
```
