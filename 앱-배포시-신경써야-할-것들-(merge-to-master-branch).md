## AWS
:heavy_check_mark: region : 시드니 -> 서울

subnet : RDS, S3가 외부의 요청에 응답해선 안 됨. 우리 EC2 subnet에만 응답하도록 수정

:heavy_check_mark: SSL 적용 + 80 포트 포워딩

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

## 찐 DB 메뉴얼 (Django 서버와 완.벽.도.킹)

1. RDS 테이블 초기화
2. location_category, spot_category 더미 데이터 생성
3. 재희: Django 서버 실행 -> 로케이션 다 넣음 -> 따로 만든 SQL로 로케이션 카테고리 연결해줌
4. 혼잡도 API 호출 -> congestion, 일간 통계, 주간 통계 적재 시작
5. 원석: 로케이션 확인

## release
release를 해보자.
이유 : 멋

컨벤션은 Wiki 참고. 
저도 처음이라 더 알아봐야하긴 합니다