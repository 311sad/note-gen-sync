登录成功时创建access和refresh token,然后放响应体中被前端存在localstrorge中,在发送请求时手动拼接为Authorization放进请求头中,在后端过滤器中被解析,验证有效后存入SecurityContext中

# JWT的概念

## 作用

在用户登录时后端发放一次，后续在用户请求时由前端携带发送（放在请求头中），用于验证用户登录状态

## 存放位置

整个jwt为一个Token（令牌），存放在请求头（Header，与后文的Header不同）的Authorization中，前面还要加上Bearer

Authorization: Bearer token

# JWT的组成

## Header

typ：令牌类型（JWT或其他）

alg：签名算法（HS256）

## Payload

，过期时间（exp）不敏感的用户信息，如用户名，标识id，用户头像连接等

## Signature

结合前面两部分与**密钥**（一般存储在环境变量或配置文件中）**，**用特定算法计算出的字符串

用于验证数据在传输过程中有没有被篡改

# 应用

## 注销与黑名单

添加一个Redis缓存专门存储退出登录或被加入黑名单的**jti**（**JWT ID**，使用UUID生成，唯一标识一个JWT，否则每次都要把整个JWT字符串存到缓存里），之后再进行二次查找即可，命中则拒绝。存入时也需要设置**过期时间**（为原本的存货时间），否则会爆满

## 公私钥（RS256）

由认证中心持有私钥，各个业务系统持有公钥

用户登录成功时，使用认证中心私钥生成签名。各个业务系统，通过公钥验证请求上的Token是否为对应的私钥生成

防止当密钥泄露时，被黑客伪装合法Token侵入系统，各个业务系统的公钥没有签发签名的能力

# 使用方式

```java
String accessToken = jwtUtil.generateAccessToken(request.getUsername());
        String refreshToken = jwtUtil.generateRefreshToken(request.getUsername());
```

在登录后使用以上函数生成,还需要在配置文件中设置密钥

## SecurityConfig

```java

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                // ① 禁用 CSRF（跨站请求伪造）防护
                // 原因：JWT + REST API 是无状态的，不依赖 Cookie/Session
                // 因此不存在 CSRF 风险，无需开启 CSRF 防护
                .csrf(csrf -> csrf.disable())

                // ② 配置 CORS（跨域资源共享）
                // 允许前端页面（不同域名/端口）调用我们的 API
                .cors(cors -> cors.configurationSource(corsConfigurationSource()))

                // ③ 配置接口访问权限
                .authorizeHttpRequests(auth -> auth
                        // 以下接口公开访问（无需 JWT）
                        .requestMatchers(
                                "/api/auth/register",   // 注册接口
                                "/api/auth/login",      // 登录接口
                                "/api/auth/refresh"     // 刷新令牌接口
                        ).permitAll()
                        // 其他所有接口都需要认证（需要有效的 JWT）
                        .anyRequest().authenticated()
                )

                // ④ 会话管理策略：STATELESS（无状态）
                // 这是 JWT 认证的关键！
                // 传统 Session 认证：服务端保存会话状态
                // JWT 认证：服务端不保存任何状态，每次请求携带 JWT 即可
                .sessionManagement(session ->
                        session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
                )

                // ⑤ 配置异常处理（未认证时返回 JSON，而不是默认的 HTML 错误页）
                .exceptionHandling(ex -> ex
                        .authenticationEntryPoint((request, response, authException) -> {
                            // 未携带 JWT 或 JWT 无效时，返回 401 JSON
                            response.setStatus(401);
                            response.setContentType("application/json;charset=UTF-8");
                            Map<String, Object> body = new HashMap<>();
                            body.put("success", false);
                            body.put("message", "未认证：请先登录获取 JWT 令牌，然后在请求头中携带 Authorization: Bearer <token>");
                            new ObjectMapper().writeValue(response.getWriter(), body);
                        })
                )

                // ⑥ 在 UsernamePasswordAuthenticationFilter 之前插入 JWT 过滤器
                // 这样每个请求在进行账号密码验证前，先尝试 JWT 认证
                .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }

```

1.authorizeHttpRequests是请求鉴权通过requestMatchers匹配规则，anyRequest兜底，像if（）else（）

```
http.authorizeHttpRequests(auth -> auth
    // 规则1
    .requestMatchers(匹配规则).权限表达式()
    // 规则2
    .requestMatchers(匹配规则).权限表达式()
    // 兜底
    .anyRequest().xxx()
);
```


| 方法                               | 含义                          |
| -------------------------------- | --------------------------- |
| `.permitAll()`                   | 完全放行，无需认证、无需权限              |
| `.authenticated()`               | **必须登录认证成功**（不限制角色）         |
| `.denyAll()`                     | 直接拒绝访问，返回 403               |
| `.anonymous()`                   | 只能**未登录匿名用户**访问（极少用）        |
| `.hasRole("ADMIN")`              | 拥有角色 ROLE_ADMIN（自动前缀 ROLE_） |
| `.hasAuthority("sys:user:list")` | 指定权限标识，不带前缀                 |
| `.hasAnyRole("ADMIN","MANAGER")` | 满足任意一个角色                    |
| `.hasAnyAuthority("p1","p2")`    | 满足任意权限                      |
| `.access(AuthorizationManager)`  | 自定义复杂权限逻辑（高级）               |


2. `HttpSecurity` 是 **Spring Security 用于构建 Web 安全过滤器链的**

HTTP Request  
↓  
Tomcat Filter 入口 → FilterChainProxy（安全总入口）  
    ↓  
【SecurityFilterChain】安全过滤器链  
        ↓  
由 [HttpSecurity.build](http://HttpSecurity.build)() 生成一条过滤器链实例

项目中的执行顺序（过滤器粗略顺序）：先原生的过滤器再Security定义的过滤链,过滤链中的过滤器按先后顺序

1. 自定义 `JwtAuthenticationFilter`
2. `UsernamePasswordAuthenticationFilter`
3. `AuthorizationFilter`（执行 authorizeHttpRequests 定义的规则）
4. `SessionManagementFilter`

### 3.authenticationEntryPoin

手写的当服务「无有效登录身份」场景的回调处理器,不写则默认Http401AuthenticationEntryPoint,它是没有响应体的

## ProtectedController

&nbsp;

```
@GetMapping("/user-info")
    public ResponseEntity<ApiResponse<Map<String, Object>>> getUserInfo() {
        // 从 SecurityContext 获取当前认证用户
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        String username = (String) auth.getPrincipal();  // principal 就是用户名    
    User user = userService.findByUsername(username);

    Map<String, Object> userInfo = new HashMap<>();
    userInfo.put("username", username);
    userInfo.put("email", user != null ? user.getEmail() : "未知");
    userInfo.put("createdAt", user != null ? user.getCreatedAt() : 0);
    userInfo.put("message", "🎉 你成功访问了受保护的接口！这说明你的 JWT 令牌是有效的。");

    return ResponseEntity.ok(ApiResponse.success("获取用户信息成功", userInfo));
}

/**
 * 模拟受保护的机密数据接口
 */
@GetMapping("/secret")
public ResponseEntity<ApiResponse<Map<String, Object>>> getSecretData() {
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
    String username = (String) auth.getPrincipal();

    Map<String, Object> secret = new HashMap<>();
    secret.put("content", "这是只有持有有效 JWT 的用户才能看到的机密内容！");
    secret.put("accessedBy", username);
    secret.put("timestamp", System.currentTimeMillis());
    secret.put("tip", "在真实项目中，这里可能是订单数据、个人财务信息等敏感资源。");

    return ResponseEntity.ok(ApiResponse.success("机密数据获取成功", secret));
}
```

请求进来

  ↓

JwtAuthFilter（过滤器）          ← 在这里"存"

  解析 JWT → 验证通过

  → SecurityContextHolder.getContext()

      .setAuthentication(authToken)   ← 把用户名存进 SecurityContext

  ↓

ProtectedController（控制器）    ← 在这里"取"

  → SecurityContextHolder.getContext()

      .getAuthentication()            ← 取出来

  → auth.getPrincipal()              ← 拿到用户名

过滤器已经帮你把请求头中的Authorization处理后提取出其中的用户名存放再SecurityContext中,这里只需要去取就行

@Component
public class JwtAuthFilter extends OncePerRequestFilter {

```
private static final Logger log = LoggerFactory.getLogger(JwtAuthFilter.class);

private final JwtUtil jwtUtil;
private final TokenBlacklistService blacklistService;

public JwtAuthFilter(JwtUtil jwtUtil, TokenBlacklistService blacklistService) {
    this.jwtUtil = jwtUtil;
    this.blacklistService = blacklistService;
}

/**
 * 核心过滤方法：每个 HTTP 请求都会经过这里
 *
 * JWT 认证流程：
 *   1. 从请求头 "Authorization" 中提取 Bearer Token
 *   2. 检查令牌是否在黑名单中（已登出）
 *   3. 解析令牌，获取用户名
 *   4. 验证令牌有效性
 *   5. 将认证信息存入 SecurityContext
 *   6. 放行请求到下一个过滤器 / Controller
 */
@Override
protected void doFilterInternal(
        HttpServletRequest request,
        HttpServletResponse response,
        FilterChain filterChain) throws ServletException, IOException {

    String requestPath = request.getRequestURI();
    log.debug("收到请求: {} {}", request.getMethod(), requestPath);

    // ① 从请求头提取 Authorization 字段
    // 标准格式："Authorization: Bearer eyJhbGciOiJIUzI1NiJ9..."
    String authHeader = request.getHeader("Authorization");

    // 如果没有 Authorization 头，或不是 Bearer 格式，直接跳过（由后续过滤器决定是否放行）
    if (authHeader == null || !authHeader.startsWith("Bearer ")) {
        log.debug("请求无 JWT 令牌，跳过认证: {}", requestPath);
        filterChain.doFilter(request, response);
        return;
    }

    // ② 提取 JWT 字符串（去掉 "Bearer " 前缀，共 7 个字符）
    String jwt = authHeader.substring(7);

    // ③ 检查令牌是否已被加入黑名单（已登出的令牌）
    if (blacklistService.isBlacklisted(jwt)) {
        log.warn("拒绝访问：令牌已在黑名单中（用户已登出）");
        filterChain.doFilter(request, response);
        return;
    }

    try {
        // ④ 解析令牌，获取用户名
        String username = jwtUtil.extractUsername(jwt);

        // ⑤ 验证令牌有效性，并且当前 SecurityContext 中还没有认证信息
        // （避免重复设置）
        if (username != null &&
                SecurityContextHolder.getContext().getAuthentication() == null) {

            if (jwtUtil.isTokenValid(jwt, username)) {
                // ⑥ 创建认证对象，存入 SecurityContext
                // 这样 Controller 中就能知道"当前用户是谁，有什么权限"
                UsernamePasswordAuthenticationToken authToken =
                        new UsernamePasswordAuthenticationToken(
                                username,           // principal（用户标识）
                                null,               // credentials（密码，认证后不需要保存）
                                List.of(new SimpleGrantedAuthority("ROLE_USER"))  // 权限列表
                        );

                // 将认证信息存入 SecurityContext（线程本地存储）
                SecurityContextHolder.getContext().setAuthentication(authToken);
                log.debug("JWT 验证成功，用户 '{}' 已认证", username);
            } else {
                log.warn("JWT 验证失败：令牌无效或已过期");
            }
        }
    } catch (Exception e) {
        // JWT 解析异常（格式错误、签名无效等）
        log.error("JWT 处理异常: {}", e.getMessage());
        // 不做处理，让请求继续，后续权限控制会拒绝未认证的请求
    }

    // 放行到下一个过滤器
    filterChain.doFilter(request, response);
}
```

## 令牌生成

```java
private String buildToken(Map<String, Object> extraClaims, String subject, long expiration) {
        Date now = new Date();                                    // 当前时间（iat）
        Date expiryDate = new Date(now.getTime() + expiration);  // 过期时间（exp）

        String token = Jwts.builder()
                // 设置额外声明（自定义字段，放在 Payload 中）
                .claims(extraClaims)
                // 设置主题（sub），通常是用户名
                .subject(subject)
                // 设置签发时间（iat）
                .issuedAt(now)
                // 设置过期时间（exp）
                .expiration(expiryDate)
                // 用密钥对整个 header.payload 进行 HMAC-SHA256 签名
                // 这步生成的签名确保令牌不可篡改！
                .signWith(getSigningKey())
                // 将所有部分 Base64Url 编码后用"."拼接，生成最终字符串
                .compact();

        log.debug("生成 JWT 令牌 - 用户: {}, 过期时间: {}", subject, expiryDate);
        return token;
    }

```

&nbsp;