###1. Jenkins에서 SonarQube Runner plugin 이용
Sonar에서 기본으로 지원하는 체크항목
* Lines of Code
* Duplications
* Complexity
* Debt : 기술부채
* Unit Tests Coverage

###2. SonarQube에 분석 플러그인 연동
지원하는 플러그인
* 정적분석: FindBugs or PMD
* 코딩켄벤션: CheckStyle
* 코드커버리지 : Cobertura
* 코드복잡도: JavaNCSS

*SonarQube에 플러그인으로 지원하는 지는 검토필요*  
Sonar way : findBugs, PMD, CheckStyle 의 코딩룰을 대부분 지원  

###3. 사용자 통합 방안  

###결론
* Jenkins에 SonarQube Runner 플러그인을 설정
* SonarQube Runner에 분석 플러그인을 연동해서 품질 자동화를 수행
* 결과는 SonarQube 서버에서 모니터링  
(레포팅은 어떤방식으로 받을 수 있는지도 검토 필요할듯)