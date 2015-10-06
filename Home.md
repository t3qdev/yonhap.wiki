###개발환경 파일럿 시나리오
1. JIRA 
 * 프로젝트 생성: t3qdev.atlassian.net
 * 일정 및 이슈등록
 * GitHub Repository 연동
1. GitHub
 * GitHub Repository 생성
 * Protect branche
1. IDE(Eclipse) 
 * 프로젝트 생성: cms
 * Mylyn Issue 확인
 * 개발진행
 * Commit & Push
1. Git-flow
 * feature branch start / finish
     * Naming Convention: feature/{feature-name}, _ex) feature/access-control_
 * release branch start / finish  
     * Naming Convention: release/{version}, _ex) release/1.2_
 * hotfix branch start / finish  
     * Naming Convention: hotfix/{version}, _ex) hotfix/1.2.1_
1. Jenkins 빌드 및 디플로이  
 * Maven 빌드 수행: clean package cobertura:cobertura
 * WAS(JBoss)에 WAR 디플로이
 * Plug-In
     * SonarQube Plugin
     * Cobertura Plugin
     * GitHub plugin
     * GIT plugin
     * Deploy to container Plugin
1. SonarQube 품질관리  
 * 정적분석 프로파일
     * Sonar way: findBugs, PMD, CheckStyle의 룰셋 통합 지원
 * Plug-In
     * 테스트 커버리지: Cobertura
     * Java: SonarQube rule engine
     * Git: Git SCM Provider
 * Dashboard 모니터링
     * Lines of Code
     * Duplications
     * Complexity
     * Debt : 기술부채
     * Unit Tests Coverage
1. JBoss 
 * Application Test

###준비사항
티쓰리큐 관리자 계정 생성 - admin  
클라우드 서비스 신청(유료) - t3qdev
* JIRA
* GitHub