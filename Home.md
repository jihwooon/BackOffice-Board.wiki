# 백오피스 개발 프로젝트  
# 목차
- [개발 환경](#개발-환경)
- [사용 기술](#사용-기술)
    * [백엔드](#백엔드)
    * [기타 주요 라이브러리](#주요-라이브러리)
    * [프론트](#프론트)
- [프로젝트 목적](#프로젝트-목적)
- [요구사항](#요구사항)
- [핵심 기능](#핵심-기능)
    * [헥사고날 아키텍처로 리아키텍처링](#헥사고날-아키텍처로-리아키텍처링)
    * [테스트 코드를 세분화하기](#테스트-코드를-세분화하기)
- [프로젝트를 통해 느낀점](#프로젝트를-통해-느낀점)
- [프로젝트 관련 추가 포스팅](#프로젝트-관련-추가-포스팅)
## 개발 환경
- IntelliJ
- Postman
- GitHub
- DataGrip
- WebStorm

## 사용 기술
### 백엔드
- Java 11 openjdk
- SpringBoot 2.6.7
- SpringBoot Security
- Spring Data JPA
- QueryDSL 5.0
- Gradle
- MariaDB

### 주요 라이브러리
- Lombok
- Mockito
- Restdoc
- AssertJ
- Restdoc
- p6spy

### 프론트(추후 개발 예정)
- TypeScript
- React 18

## 프로젝트 목적
### 백오피스 프로젝트를 기획한 이유?
회사 채용공고 중 백오피스를 개발하는 부서가 있다는 것을 알게 되었습니다.  
이전 백오피스가 어떤 일을 하고 있는지 머릿속에 떠오르지 않아서 백오피스를 알고 싶어 기획하게 되었습니다.  
앞으로 프로그래밍 공부를 하면 새롭게 배운 기술 접목을 시키고 포트폴리오를 위한 프로젝트가 아닌 지속해서 운영해가면서 개발할 예정입니다.

## 요구사항
* 관리자 페이지 CRUD API 설계
* 카테고리 이름 검색 색인 기능 구현
* QueryDsl 페이징 기능 구현
* Clean 아키텍처

## E-R 다이어그램
<img src="https://user-images.githubusercontent.com/68071599/214483854-0314334b-1286-435a-bd2b-0af71f8f07d8.png" width="50%" height="50%"/>  

## 시스템 아키텍쳐

## WAS 아키텍처

### 패키징 구조 예시
<img src="https://user-images.githubusercontent.com/68071599/215277127-ee460bbd-5412-40b8-9157-253da2c4b1a7.jpg" width="30%" height="30%"/>  

## 기능 구현

### 헥사고날 아키텍처로 리아키텍처링

최근 [만들면서 배우는 클린 아키텍처 책 스터디](https://codesoom.github.io/wiki/get-your-hands-dirty-on-clean-architecture/) 스터디를 진행했었습니다. 현재 프로젝트는 계층형 아키텍처로 기존 아키텍처는 레이어드 아키텍처 기반에 어설프게 DDD를 적용한 난잡한 구조였습니다. 유지관리에 용이하고 확장에 유연한 보다 꺠끗한 아키텍처 구축을 위해 헥사고날 아키텍처와 클린 아키텍처의 개념을 공부하고 프로젝트 구조를 개선하는 작업을 진행했습니다.
<img src="https://user-images.githubusercontent.com/68071599/215652157-f9525306-388a-449f-ac60-6bdbef729963.png" width="50%" height="50%"/>  
[출처: [헥사고날(Hexagonal) 아키텍처 in 메쉬코리아](https://mesh.dev/20210910-dev-notes-007-hexagonal-architecture/)]

### 테스트 코드를 세분화하기

기존 테스트 코드는 SpringBoot 통합 테스트로만 이루어져 있었습니다. 테스트의 기본 전제는 만드는 비용이 적고 유지보수하기 쉽고, 빨리 실행되고, 안정적인 작은 크기의 테스트들에 대해 높은 커버리지를 유지해야 합니다. 통합테스트는 비용이 많이 들고 실행이 느려 테스트의 커버리지에 부합하지 않습니다. 따라서 비용이 적고 실행이 빠른 테스트를 위해 단위 테스트를 적용하기 위해서 테스트 코드 세분화 작업을 진행했습니다.  
<img src="https://martinfowler.com/articles/practical-test-pyramid/testPyramid.png" width="50%" height="50%"/>  

[출처: [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)]


## 프로젝트를 통해 느낀점

1인 프로젝트로 진행하다보니 제가 짠 코드가 정말 괜찮은 코드인지, 설계를 이렇게 하는게 과연 맞는건지, 더 좋은 구현방법은 없는지 정말 많은 고민을 하였습니다.

비전공이고 프로그래밍 공부를 시작한지 6개월도 채 안되어 모든것이 처음이고 낯설게 느껴졌으며 프로젝트 기간동안 깜깜한 미궁속을 헤메는 느낌도 받았습니다. 

하지만 프로젝트를 진행하는 기간동안 정말 하루하루가 빠르게 지나갔고, 어려운 문제를 맞닥뜨릴때 이를 해결하기위해 18시간동안 자리에 내리 앉아 골머리를 싸매며 코딩하거나

배포를 하기위해 10시간동안 40번씩 커밋하며 문제를 해결하려는 제 모습을 발견하면서 

**나는 개발에 몰입할 수 있다, 어떤 문제라도 해결할수 있다**는 자신감을 갖게 되었습니다.

또한 아직 부족한 것이 너무 많고, 공부를 하면 할수록 새로운 공부거리가 몇배로 새로 나오고 있지만 그 모든 공부 과정이 힘들고 고통스럽기 보다는 할만하다, 재밌다는 느낌을 살면서 처음 받았습니다.

이번 프로젝트로 정말 많은것을 공부하고 배웠고, 문제에 직면했을때 이를 해결했던 크고 작은 경험들이 저에게 큰 자산이 되었다고 확신합니다.


## 프로젝트 관련 추가 포스팅

- [만들면서 배우는 클린 아키텍처 책 스터디](https://codesoom.github.io/wiki/get-your-hands-dirty-on-clean-architecture/)
- [실용적인 테스트 피라미드](https://martinfowler.com/articles/practical-test-pyramid.html)

