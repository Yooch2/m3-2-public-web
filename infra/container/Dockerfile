# 포트폴리오 사이트를 담은 이미지
# 베이스를 alpine 판으로 고른 이유는 정적 파일만 내보내면 되어서
# 이미지가 작을수록 받고 띄우는 시간이 짧기 때문이다.
FROM nginx:1.27-alpine

# 사이트 설정. 기본 설정을 덮어쓴다.
COPY default.conf /etc/nginx/conf.d/default.conf

# 사이트 파일
COPY site/ /usr/share/nginx/html/

EXPOSE 80

# 이미지 안에서 자기 상태를 확인한다. docker ps 의 STATUS 에 healthy 로 나온다.
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -q -O- http://127.0.0.1/health || exit 1
