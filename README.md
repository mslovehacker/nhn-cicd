# NHN Cloud NKS & NCR 실습 가이드

이 리포지토리는 **NHN Cloud Kubernetes Service(NKS)**와 **NHN Cloud Container Registry(NCR)**를 활용하여
컨테이너 이미지 빌드, 배포, 업데이트, 롤백까지 실습하는 전체 Lab 자료를 포함합니다.  
교육 및 CI/CD 테스트 환경에서 재현 가능하도록 설계되었습니다.

---

## 📋 시나리오 개요

1. **Docker 이미지 빌드 및 컨테이너 구동**
   - getting-started:nhn-v1
   - Enechen Bakery App
   - 포트 포워딩을 통한 브라우저 접근

2. **NCR 인증 환경 구성**
   - `regcred` Docker Registry Secret 생성
   - Default ServiceAccount에 `imagePullSecrets` 적용

3. **멀티 서비스 앱 구동**
   - Enechen Bakery의 cafe, bakery 서비스 구동
   - Shell 접근 후 환경 확인

4. **Pod 배포**
   - `cafe-pod`, `bakery-pod` 작성 및 배포
   - Private 이미지 풀(Pull) 테스트

5. **Pod 네트워크 테스트**
   - `kubectl exec`를 통한 컨테이너 내부 접근
   - 서비스 접근 curl 테스트

6. **Deployment 생성 및 업데이트**
   - cafe-deploy, bakery-deploy 생성
   - 이미지 버전 v1 → v2 업데이트
   - 서비스 정상 동작 확인
   - 필요 시 Rollback 수행

---

## 📂 디렉토리 구조

