## AWS
region : 시드니 -> 서울

subnet : RDS, S3가 외부의 요청에 응답해선 안 됨. 우리 EC2 subnet에만 응답하도록 수정

## CICD
:exclamation: develop 브랜치와 master 브랜치의 내용이 다른게 편함.

develop쪽에서 바로 master로 머지하지 말고, develop으로부터 새 브랜치를 만들어서 아래의 내용에 대해 따로 master에 PR 하면 될듯

`application-prod.yml` 파일 생성: JWT 만료기간 확인

`Dockerfile` : -dev -> -prod

`.github/deploy-prod.yml` 생성:
```
on:
  push:
    branches: [ "master" ]

# Set up yml file
 YAML_SECRET: ${{ secrets.APPLICATION_PROD_YML }}
          YAML_DIR: src/main/resources
          YAML_FILE_NAME: application-prod.yml
```

## release
release를 해보자.
이유 : 멋

컨벤션은 Wiki 참고. 
저도 처음이라 더 알아봐야하긴 합니다