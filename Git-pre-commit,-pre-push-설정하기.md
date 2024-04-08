
Git Hook으로 푸시전, 커밋전에 빌드하는 훅입니다. 커밋전, 푸시 전에 빌드 실패하시면 에러 발생해서 해결하고 올리시면 좋을 것 같습니다.
```
cd .githooks
cp ../.git/hooks/pre-commit .
cp ../.git/hooks/pre-push .    
cd .git/hooks
chmod +x pre-commit pre-push
```


모두다 설정하시길 권장합니다!