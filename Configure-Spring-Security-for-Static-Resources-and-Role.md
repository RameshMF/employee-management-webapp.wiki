# 1. Give access to static resources and Role
```java
package net.javaguides.springboot.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.util.matcher.AntPathRequestMatcher;

@Configuration
@EnableWebSecurity
public class SpringSecurity {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
                .csrf()
                .disable()
                .authorizeRequests()
                .antMatchers("/resources/**").permitAll()
                .antMatchers("/register/**").permitAll()
                .antMatchers("/admin/**").hasAnyRole("ADMIN", "GUEST")
                .and()
                .formLogin(
                         form -> form
                        .loginPage("/login")
                        .loginProcessingUrl("/login")
                        .defaultSuccessUrl("/admin/posts")
                        .permitAll()
                ).logout(
                           logout -> logout
                          .logoutRequestMatcher(new AntPathRequestMatcher("/logout"))
                          .permitAll()
                );
        return http.build();
    }
}
```
# Configure Roles in application.properties file
```
spring.security.user.roles=ADMIN
```
All:
```
spring.security.user.name=ramesh
spring.security.user.password=ramesh
spring.security.user.roles=ADMIN
```
Explain both ADMIN and GUEST scenarios