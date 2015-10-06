###개발환경 파일럿 서버구성
1. 프로젝트관리: JIRA 
 * https://t3qdev.atlassian.net
 * 이슈 및 일정등록
 * GitHub Repository 연동
 * Gant Chart Plug-in
1. 분산형상관리: GitHub
 * https://github.com/t3qdev/yonhap
1. 로컬개발환경: IDE(Eclipse) 
 * Dynamic Web Project: yonhap
 * Task Repository: https://t3qdev.atlassian.net
 * Task List
1. 브랜칭 모델: Git-flow
 * feature branch start / finish
     * Naming Convention: feature/{feature-name}, _ex) feature/access-control_
 * release branch start / finish  
     * Naming Convention: release/{version}, _ex) release/1.2_
 * hotfix branch start / finish  
     * Naming Convention: hotfix/{version}, _ex) hotfix/1.2.1_
1. Continuous Integration: Jenkins
 * http://192.168.0.112:5000/
 * Plug-In
     * Maven Plugin     
     * SonarQube Plugin
     * Cobertura Plugin
     * GitHub plugin
     * GIT plugin
     * Deploy to container Plugin
1. 품질관리: SonarQube
 * http://192.168.0.112:9000/dashboard/index/13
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
1. 개발(테스트)서버: JBoss 
 * http://192.168.0.237:8080/yna/
 * Application Test

###개발환경 파일럿 시나리오
1. JIRA 
 * System Dashboard 보기
 * 이슈목록 조회
 * 이슈등록: 기사작성
1. GitHub
 * GitHub Repository: yonhap
 * Protect branche: master
1. IDE(Eclipse) 
 * Clone 프로젝트: yonhap
 * Add Task Repository 
 * Task List: "Assigned to me" JIRA Query 추가
 * 개발진행
 * Commit & Push
1. Git-flow
 * Init Git Flow
 * feature branch start / finish
     * Naming Convention: feature/{feature-name}, _ex) feature/access-control_
 * release branch start / finish  
     * Naming Convention: release/{version}, _ex) release/1.2_
 * hotfix branch start / finish  
     * Naming Convention: hotfix/{version}, _ex) hotfix/1.2.1_
1. Jenkins  
 * Maven 빌드 수행: clean package cobertura:cobertura
 * WAS(JBoss)에 WAR 디플로이
1. SonarQube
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
