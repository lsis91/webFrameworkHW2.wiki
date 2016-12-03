호출 방법
•HomeController.java -> home.jsp -> 

•1.모든 과목 조회 page 

CoursesController.java (/courses) -> courses.jsp

2.학기 별 이수 학점 조회 page 

CoursesController.java (/semester_grades) -> semestergrades.jsp -> 링크 클릭 -> CoursesController.java (/courselist) -> 
courses.jsp

3.이수 구분 별 학점 조회 page 

CoursesController.java (/value_grades) -> valuegrades.jsp

4.수강신청하기 page 

CoursesController.java (/createcourse) -> createcourse.jsp -> CoursesController.java (/docreate) -> home.jsp

5.수강신청조회 page 

CoursesController.java (/lookupcourse) -> courses.jsp

model - Course.java

•맴버변수 : year, name, semester, code, value, grades 

service - CoursesService.java

•CourseDAO 클래스 호출

setter, @Autowired 를 통해 CourseDAo 설정

dao - CourseDAO.java / CourseMapper.java

•JdbcTemplate 클래스 활용

•Multiple Objects - query 메소드 사용

•JdbcTemplate 가 넘겨받은 결과는 record 이므로 objet 로 맵핑이 필요

RowMapper를 구현한 CourseMapper 클래스의 mapRow 메소드 재정의

C(controller) / CoursesController.java / HomeController.java

•@RequestMapping 을 통해 특정 url 호출 시 지정 메소드 호출

•Model 에 결과값 저장

•View 호출

•CoursesService 클래스를 통해 비즈니스 로직 수행

V(view) / courses.jsp / createcourse.jsp / home.jsp / semestergrades.jsp / valuegrades.jsp

•Controller 로부터 전달된 Model 에 저장된 값을 출력

•GET / POST 방식을 통해 사용자가 입력한 파라미터 값을 컨트롤러에게 전달

