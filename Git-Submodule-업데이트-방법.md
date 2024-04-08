1. Submodule 디렉토리로 이동
```
 cd MealBuddy_Backend_Private
```
2. Submodule 푸시 
```
git add .
git commit -am "Fix: ~~~~" # 커밋 메시지 작성
git push
```
3. Submodule remote에서 가져오기
```
git submodule update --remote
```
4. 메인에서도 푸시하기
```
git add MealBuddy_Backend_Private
git commit -am "Fix: Submodule"
git push origin 브랜치 이름
```


