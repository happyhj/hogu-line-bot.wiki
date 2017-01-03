Welcome to the hogu-line-bot wiki!

## 메시지에서 스티커 이미지 얻어오기
event.message.type 이 "sticker" 일 경우
event.message.packageId 와 event.message.stickerId 를 얻을 수 있다.
이 두 키값을 잘 조합하면 스티커 이미지를 얻어올 수 있다.

### URL 형식
아래로 하면 정지 이미지(항상 존재)
http://dl.stickershop.line.naver.jp/products/0/0/1/{packageId}/PC/stickers/{stickerId}.png

아래로 하면 움직이는 이미지(애니메이션 스티커일 경우에만 존재, 사파리에서 열면 움직이는것을 확인가능)
http://dl.stickershop.line.naver.jp/products/0/0/1/{packageId}/PC/animation/{stickerId}.png

화면 꽉차는 움직이는 스티커일 경우 정지이미지 형식으로 대표이미지만 얻어올 수 있음

이런 형식으로는 전체 스티커모두를 다운받는것도 가능
http://dl.stickershop.line.naver.jp/products/0/0/1/{packageId}/PC/stickers.zip

### example
http://dl.stickershop.line.naver.jp/products/0/0/1/1318837/PC/stickers/12865447.png
![](http://dl.stickershop.line.naver.jp/products/0/0/1/1318837/PC/stickers/12865447.png)

http://dl.stickershop.line.naver.jp/products/0/0/1/1292850/PC/animation/11859311.png
![](http://dl.stickershop.line.naver.jp/products/0/0/1/1292850/PC/animation/11859311.png)

http://dl.stickershop.line.naver.jp/products/0/0/1/6791/PC/stickers/12095840.png
![](http://dl.stickershop.line.naver.jp/products/0/0/1/6791/PC/stickers/12095840.png)

http://dl.stickershop.line.naver.jp/products/0/0/1/1321257/PC/stickers.zip