# ?? Pr ctica: Monitoreo con Grafana y Prometheus usando Docker 
 
## ?? Descripci¢n 
Configuraci¢n de un sistema b sico de monitoreo utilizando Docker Compose con Prometheus para recolecci¢n de m‚tricas y Grafana para visualizaci¢n. 
 
## ??? Arquitectura 
 
### Servicios desplegados: 
- **Prometheus**: http://localhost:9090 
- **Grafana**: http://localhost:3000 (admin/admin) 
- **Node-Exporter**: No funciona en Windows (problema conocido) 
 
## ?? Estructura del proyecto 
\`\`\` 
monitoreo-sencillo/ 
ÃÄÄ docker-compose.yml    # Configuraci¢n de contenedores 
ÃÄÄ prometheus.yml        # Configuraci¢n de Prometheus 
ÃÄÄ .gitignore           # Archivos ignorados por Git 
ÀÄÄ README.md            # Este archivo 
\`\`\` 
 
## ?? C¢mo ejecutar 
 
### Prerrequisitos 
- Docker Desktop 20.10+ 
- Docker Compose 
 
### Pasos: 
1. Clonar repositorio 
2. \`cd monitoreo-sencillo\` 
3. \`docker-compose up -d\` 
4. Acceder a los servicios 
 
## ?? Configuraci¢n 
 
### Prometheus 
- Puerto: 9090 
- Configuraci¢n: \`prometheus.yml\` 
- Scrape interval: 15s 
 
### Grafana 
- Puerto: 3000 
- Usuario: admin 
- Contrase¤a: admin 
- Data Source: Prometheus en \`http://prometheus:9090\` 
 
## ?? Resultados obtenidos 
 
### ? Funcionando correctamente: 
- Prometheus recolectando m‚tricas propias 
- Grafana visualizando datos 
- Consulta \`up\` muestra estado de servicios 
- Consultas b sicas de Prometheus funcionan 
 
### ?? Limitaciones en Windows: 
- Node-exporter no funciona (problema conocido) 
- M‚tricas \`node_cpu_seconds_total\` no disponibles 
- M‚tricas \`node_memory_Active_bytes\` no disponibles 
 
## ??? Evidencias 
 
1. **Contenedores activos**: \`docker ps\` muestra Prometheus y Grafana corriendo 
2. **Prometheus accesible**: Interfaz web en puerto 9090 
3. **Grafana configurado**: Data Source de Prometheus funcionando 
4. **Dashboard funcionando**: Consulta \`up\` muestra gr ficos 
 
## ?? Detener servicios 
\`\`\`bash 
docker-compose down 
\`\`\` 
 
## ?? Notas importantes 
- Esta pr ctica se ejecut¢ en Windows 10/11 
- Node-exporter presenta problemas de compatibilidad en Windows 
- El sistema principal (Prometheus + Grafana) funciona correctamente 
 
--- 
*Pr ctica realizada para aprendizaje de Docker, Prometheus y Grafana* 
