# **Configuración de Autenticación JWT en el Proyecto**

## _Este documento describe los pasos para implementar y configurar la autenticación basada en JWT (JSON Web Tokens) en un proyecto con backend en Spring Boot y frontend en Angular, incluyendo la resolución de errores comunes._
***
### Backend (Spring Boot)
1. Controlador de Usuarios (UsuariosController)
Registro Público: Endpoint POST /usuarios/register para registrar usuarios sin autenticación, encriptando contraseñas con PasswordEncoder.
CRUD Restringido: Métodos POST /usuarios/new, PUT /usuarios/update, DELETE /usuarios/delete/{id} restringidos a ROLE_ADMIN con @PreAuthorize("hasRole('ADMIN')"). Interfaz: Ajustada a GenericController<UsuarioDTO, Void, Long> para consistencia de tipos.

2. Servicio de Usuarios (UsuariosServiceImpl)
Implementa operaciones CRUD (get, post, put, delete) basadas en MovilesServiceImpl.
Encripta contraseñas y maneja relaciones JPA (anuncios, solicitudesEnviadas).

3. Configuración de Seguridad (SecurityConfig)
Spring Security: CSRF deshabilitado, autenticación sin estado (SessionCreationPolicy.STATELESS), filtros JWT añadidos.
Rutas Públicas: /login y /usuarios/register permitidos con .permitAll().
CORS: Configuración global para permitir solicitudes desde http://localhost:4200 con métodos GET, POST, PUT, DELETE, OPTIONS.

```
@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("http://localhost:4200"));
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
    config.setAllowedHeaders(List.of("*"));
    config.setAllowCredentials(true);
    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/**", config);
    return source;
}
```

4. Filtro de Autenticación (JwtAuthenticationFilter)
Endpoint: POST /login lee credenciales (email, password) del cuerpo JSON, autentica con AuthenticationManager, y devuelve access_token y refresh_token.
OPTIONS: Ignora solicitudes preflight para compatibilidad CORS.
Respuesta: JSON con access_token, refresh_token, message, y usuario.

```
{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "message": "Autenticación correcta",
    "usuario": "juan@example.com"
}
```

5. Utilidad JWT (JwtUtils)
Tokens: generateAccessToken (15 minutos) y generateRefreshToken (7 días).
Validación: Métodos isTokenValid y getUserNameFromToken.
Clave: Requiere jwt.secret.key de 256 bits (32 bytes), configurada en application.properties.

```
jwt.secret.key=HyMLzm68JydlmFYywDL0uGY5NSItrJUAtlDN73zug34=
jwt.time.expiration=15
```

6. Filtro de Autorización (JwtAuthorizationFilter)
Valida el encabezado Authorization: Bearer <token> en solicitudes protegidas, establece el contexto de seguridad si el token es válido.
***
### Frontend (Angular)
1. Servicio de Autenticación (AuthService)
Login: POST /login envía credenciales y recibe AuthResponse.
Almacenamiento: Guarda access_token y refresh_token en localStorage.

```
export interface AuthResponse {
    access_token: string;
    refresh_token: string;
    message: string;
    usuario: string;
}

login(email: string, password: string): Observable<AuthResponse> {
    return this.http.post<AuthResponse>('http://localhost:8080/login', { email, password });
}

saveToken(response: AuthResponse): void {
    localStorage.setItem('access_token', response.access_token);
    localStorage.setItem('refresh_token', response.refresh_token);
    localStorage.setItem('usuario', response.usuario);
}
```

2. Componente de Login (LoginComponent)
Envía credenciales, guarda el token, y redirige al usuario.

```
onSubmit(): void {
    this.authService.login(this.email, this.password).subscribe({
        next: (response) => {
            this.authService.saveToken(response);
            this.router.navigate(['/home']);
        },
        error: (err) => {
            this.errorMessage = 'Error al iniciar sesión: ' + (err.error?.error || 'Credenciales inválidas');
        }
    });
}
```

3. Interceptor HTTP (AuthInterceptor)
Añade Authorization: Bearer <token> a solicitudes protegidas.
Registrado en app.module.ts con HTTP_INTERCEPTORS.

```
intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const token = this.authService.getToken();
    if (token) {
        const authReq = req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
        return next.handle(authReq);
    }
    return next.handle(req);
}
```
