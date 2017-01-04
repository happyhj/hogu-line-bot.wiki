스티커 추출기 북마클릿 코드입니다.

### 사용법(크롬)
1. 북마크 바에 아무 북마크를 만든다 (예. 네이버)
2. 북마크 항목에 오른쪽 버튼클릭 후 수정을 누른다
3. 북마크 이름을 원하는 대로 수정하고(스티커 커맨드) URL 부분의 값을 하단의 코드로 대체한다.
4. 웹 라인스티커 엔드페이지에서 해당 북마크를 눌러본다.
5. 호구돼지가 잘 알아듣는다.

끝~
```
javascript:(function(){jQuery(".mdCMN09Li").off("click");jQuery(".mdCMN09Li .mdCMN09Image").each(function(d,c){var b=c.style.backgroundImage.split("/android/stickers/"),a=b[0],a=a.split("/"),a=a[a.length-1],b=b[1].split(".")[0];$(c).append($("<p style='font-size:14px;position:absolute;z-index:10000;color:black;padding: 5px;background-color:rgba(255,255,255,.8);border-radius:5px;'>@stickerImg "+a+" "+b+"</p>"))});})();
```
### 스크린샷
![](https://i.imgur.com/eyOc98u.png)