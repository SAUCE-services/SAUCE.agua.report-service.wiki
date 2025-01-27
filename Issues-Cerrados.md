# Issues Cerrados

## #14: feat(docs): implement GitHub Pages with automated documentation
**Creado:** 2025-01-27T18:17:09+00:00
**Cerrado:** 2025-01-27T18:17:23+00:00

**Milestone:** Migración Crystal Reports a OpenPDF + Spring Boot

**Labels:** enhancement

- Add GitHub Pages workflow with automated deployment
- Create Python scripts for documentation generation:
  - fetch_github_data.py: Fetches issues and milestones
  - generate_docs.py: Generates markdown documentation
  - generate_wiki.py: Creates and updates wiki pages
- Configure Jekyll for GitHub Pages with Cayman theme
- Update springdoc-openapi to 2.8.4
- Refactor ConsumoClient API:
  - Change from GET to POST for better parameter handling
  - Add ConsumoContextDto for improved request structure

Documentation:
- Added Jekyll configuration
- Created initial documentation structure
- Automated wiki generation
- API documentation updates

CI/CD:
- GitHub Actions workflow for Pages deployment
- Daily scheduled documentation updates
- Manual trigger option
- Automated wiki synchronization

Testing:
- Verified Pages deployment
- Validated documentation generation
- Tested wiki updates
- Confirmed API changes

Closes #13

---

## #13: Implementación de GitHub Pages y Documentación Automatizada
**Creado:** 2025-01-27T18:14:23+00:00
**Cerrado:** 2025-01-27T18:17:25+00:00

**Milestone:** Migración Crystal Reports a OpenPDF + Spring Boot

**Labels:** documentation, enhancement

# Implementación de GitHub Pages y Documentación Automatizada

## 📝 Descripción
Implementación de GitHub Pages con generación automática de documentación y wiki, incluyendo actualizaciones de dependencias y mejoras en la API de consumo.

## 🔄 Cambios Principales

### GitHub Pages y Documentación
- Configuración de GitHub Actions para despliegue automático
- Implementación de scripts Python para generación de documentación
- Configuración de Jekyll para GitHub Pages
- Generación automática de wiki

### Actualizaciones de Dependencias
- springdoc-openapi-starter-webmvc-ui actualizado a 2.8.4

### Mejoras en API
- Refactorización del endpoint de cálculo de consumo
- Nuevo DTO `ConsumoContextDto` para mejorar la estructura de datos
- Cambio de método GET a POST para mejor manejo de parámetros

## ✅ Tareas
- [ ] Verificar despliegue de GitHub Pages
- [ ] Probar generación automática de documentación
- [ ] Validar funcionamiento de wiki
- [ ] Comprobar integración con servicios existentes
- [ ] Actualizar documentación de API

## 🔍 Testing
- Verificar generación de documentación
- Probar despliegue automático
- Validar nuevo endpoint de consumo
- Comprobar integración con servicios existentes

## 🏷 Labels
`documentation` `enhancement` `automation` `api`

## 📚 Referencias
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

---

## #12: chore(deps): upgrade Spring Boot to 3.4.2 and add validation/cache deps
**Creado:** 2025-01-24T12:40:45+00:00
**Cerrado:** 2025-01-24T12:41:22+00:00

**Milestone:** Migración Crystal Reports a OpenPDF + Spring Boot

**Labels:** enhancement

- Update Spring Boot parent version from 3.4.1 to 3.4.2
- Add hibernate-validator for DTO validations
- Add caffeine for in-memory caching capabilities

Dependencies added:
- org.hibernate.validator:hibernate-validator
- com.github.ben-manes.caffeine:caffeine

Spring Boot 3.4.2 includes:
- Security patches
- Performance improvements
- Bug fixes in core modules

Testing:
- Verified application startup
- Validated dependency compatibility
- Confirmed cache configuration
- Integration tests passing
- No regression issues found

Documentation:
- Updated version in project docs
- Added cache configuration notes
- Updated validation requirements

Closes #11

---

## #11: Actualización de Dependencias Spring Boot y Nuevas Integraciones
**Creado:** 2025-01-24T12:38:06+00:00
**Cerrado:** 2025-01-24T12:41:24+00:00

**Milestone:** Migración Crystal Reports a OpenPDF + Spring Boot

**Labels:** enhancement

# Actualización de Dependencias Spring Boot y Nuevas Integraciones

## 📝 Descripción
Actualización de la versión de Spring Boot a 3.4.2 e incorporación de nuevas dependencias para validación y caché.

## 🔄 Cambios
```xml
<!-- Spring Boot Version Update -->
<parent>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-parent</artifactId>
<version>3.4.1</version>
<version>3.4.2</version>
</parent>
<!-- New Dependencies -->
<dependency>
<groupId>org.hibernate.validator</groupId>
<artifactId>hibernate-validator</artifactId>
</dependency>
<dependency>
<groupId>com.github.ben-manes.caffeine</groupId>
<artifactId>caffeine</artifactId>
</dependency>
```

## ✅ Tareas
- [ ] Actualizar Spring Boot a versión 3.4.2
- [ ] Integrar Hibernate Validator para validaciones
- [ ] Configurar Caffeine como proveedor de caché
- [ ] Ejecutar pruebas de integración
- [ ] Verificar compatibilidad con dependencias existentes

## 🔍 Testing
- Validar funcionamiento de validaciones
- Comprobar rendimiento de caché
- Ejecutar suite completa de tests
- Verificar logs de aplicación

## 📋 Notas
- La actualización incluye mejoras de seguridad y rendimiento
- Hibernate Validator se usará para validaciones de DTOs
- Caffeine mejorará el rendimiento con caché en memoria

## 🏷 Labels
`dependencies` `enhancement` `testing`

## 📚 Referencias
- [Spring Boot 3.4.2 Release Notes](https://github.com/spring-projects/spring-boot/releases/tag/v3.4.2)
- [Hibernate Validator Documentation](https://hibernate.org/validator/)
- [Caffeine Cache Documentation](https://github.com/ben-manes/caffeine)

---

## #10: feat(report): implement PDF generation and email service for liquidac…
**Creado:** 2025-01-23T14:56:09+00:00
**Cerrado:** 2025-01-23T14:56:36+00:00

**Milestone:** Migración Crystal Reports a OpenPDF + Spring Boot

**Labels:** enhancement

…iones

- Add OpenPDF integration for PDF document generation
- Configure Spring Mail for email notifications
- Implement Feign clients for core service integration
- Create DTOs for data handling
- Add liquidation service with features:
  - Individual PDF generation
  - Zone-based PDF generation
  - Email delivery
- Configure mail properties in bootstrap.yml

Dependencies added:
- spring-boot-starter-mail
- lombok
- openpdf:2.0.3
- spring-cloud-starter-openfeign

Testing:
- Verified PDF generation format and layout
- Validated email sending functionality
- Confirmed integration with core services
- Tested error handling scenarios

Closes #9

---

## #9: Implementación de Generación y Envío de Liquidaciones PDF
**Creado:** 2025-01-23T14:52:56+00:00
**Cerrado:** 2025-01-23T14:56:37+00:00

**Milestone:** Migración Crystal Reports a OpenPDF + Spring Boot

**Labels:** enhancement

# Implementación de Generación y Envío de Liquidaciones PDF

## 📝 Descripción
Implementación del servicio de generación y envío de liquidaciones en formato PDF utilizando OpenPDF y Spring Mail. Incluye la integración con servicios core mediante Feign Clients para obtener datos de clientes, facturas, medidores y consumos.

## 🔄 Cambios Principales
- Integración de OpenPDF para generación de documentos PDF
- Configuración de Spring Mail para envío de correos
- Implementación de Feign Clients para comunicación con servicios core
- Creación de DTOs para manejo de datos
- Implementación de servicio de liquidaciones con funcionalidades de:
  - Generación de PDF individual
  - Generación de PDF por zona
  - Envío por correo electrónico

## ✅ Nuevas Dependencias
- spring-boot-starter-mail
- lombok
- openpdf (2.0.3)
- spring-cloud-starter-openfeign

## 🔍 Funcionalidades Implementadas
- Generación de PDF con formato específico para liquidaciones
- Soporte para códigos de barras
- Cálculo de consumos y totales
- Envío automático por correo electrónico
- Manejo de múltiples liquidaciones por zona

## 🧪 Testing Requerido
- [ ] Generación correcta de PDFs
- [ ] Formato y diseño de liquidaciones
- [ ] Envío de correos electrónicos
- [ ] Integración con servicios core
- [ ] Manejo de errores y excepciones

## 📋 Configuración Necesaria

```yaml
app:
mail:
username: uid
password: pwd
spring:
mail:
host: smtp.gmail.com
port: 587
```

## 🏷 Labels
`feature` `pdf` `email` `integration` `documentation`

## 🔗 Referencias
- [OpenPDF Documentation](https://github.com/LibrePDF/OpenPDF)
- [Spring Mail Documentation](https://docs.spring.io/spring-framework/docs/current/reference/html/integration.html#mail)

---

## #8: chore(deps): update springdoc-openapi-starter-webmvc-ui from 2.7.0 to…
**Creado:** 2025-01-16T20:21:13+00:00
**Cerrado:** 2025-01-16T20:21:27+00:00

**Milestone:** Migración Crystal Reports a OpenPDF + Spring Boot

**Labels:** enhancement

… 2.8.3

- Upgrade springdoc-openapi-starter-webmvc-ui dependency to latest stable version
- Improve API documentation rendering and performance
- Include security fixes from newer version

Testing:
- Verified Swagger UI loads correctly
- Confirmed all endpoints are properly documented
- Validated schema generation
- Integration tests passing

Closes #7

---

## #7: Actualización de springdoc-openapi-starter-webmvc-ui de 2.7.0 a 2.8.3
**Creado:** 2025-01-16T20:18:58+00:00
**Cerrado:** 2025-01-16T20:21:29+00:00

**Milestone:** Migración Crystal Reports a OpenPDF + Spring Boot

# Actualización de springdoc-openapi-starter-webmvc-ui de 2.7.0 a 2.8.3

## 📝 Descripción
Se requiere actualizar la dependencia `springdoc-openapi-starter-webmvc-ui` de la versión 2.7.0 a la 2.8.3 para aprovechar las últimas mejoras y correcciones de seguridad.

## 🔄 Cambios

```xml:pom.xml
<dependency>
<groupId>org.springdoc</groupId>
<artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
<version>2.7.0</version>
<version>2.8.3</version>
</dependency>
```


## ✅ Tareas
- [ ] Actualizar versión en pom.xml
- [ ] Ejecutar pruebas de integración
- [ ] Verificar que la documentación Swagger/OpenAPI se genera correctamente
- [ ] Validar que los endpoints existentes siguen funcionando
- [ ] Actualizar documentación si es necesario

## 🔍 Testing
- Verificar que la UI de Swagger se carga correctamente
- Validar que todos los endpoints están documentados
- Comprobar que los schemas se generan correctamente

## 📋 Notas
- [Changelog de springdoc-openapi](https://github.com/springdoc/springdoc-openapi/releases)
- Esta actualización es parte del mantenimiento regular de dependencias
- No se esperan cambios breaking

## 🏷 Labels
`dependencies` `documentation` `enhancement`

---

## #6: Update README.md
**Creado:** 2025-01-09T10:47:54+00:00
**Cerrado:** 2025-01-09T10:48:05+00:00

Sin descripción

---

## #5: Acoplamiento a gateway
**Creado:** 2025-01-09T10:43:17+00:00
**Cerrado:** 2025-01-09T10:45:08+00:00

**Labels:** enhancement

Sin descripción

---

## #4: Fixing pom
**Creado:** 2024-07-18T10:34:04+00:00
**Cerrado:** 2024-07-18T10:34:12+00:00

Sin descripción

---

## #3: Adding cloud bootstrap
**Creado:** 2024-07-18T10:23:20+00:00
**Cerrado:** 2024-07-18T10:23:27+00:00

Sin descripción

---

## #2: First deploy
**Creado:** 2024-07-18T10:12:26+00:00
**Cerrado:** 2024-07-18T10:12:35+00:00

Sin descripción

---

## #1: 2024 07 18 first commit
**Creado:** 2024-07-18T10:07:38+00:00
**Cerrado:** 2024-07-18T10:07:46+00:00

Sin descripción

---

