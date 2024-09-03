### @SpringBootApplication

`@SpringBootConfiguration`(스프링 부트 관련 설정) + `@ComponentScan`(사용자가 등록한 빈을 읽고 등록) + `@EnableAutoConfiguration`(자동 설정으로 등록되는 빈을 읽고 등록)


### @Component

@Component 애너테이션이 있는 클래스는 **빈**으로 등록되며, `@Controller` `@RestController` `@Configuration` `@Repository` `@Service` 모두 `@Component` 애너테이션을 가지고 있다. 

따라서 스프링 프레임워크에서 컴포넌트 스캔을 수행할 때 빈으로 등록된다.

때에 따라 알맞는 애너테이션을 선택하자

