# A3_ReporteIDE_SIMÓNPRISCILA

## 1. Selección del IDE
**IDE elegido:** Visual Studio Code (VS Code)

### - Justificación
 - **Multiplataforma:** Disponible en Windows, Linux y macOS.

- **Ligero y rápido:** No requiere tantos recursos como otros IDEs más pesados.

- **Extensible:** Gran ecosistema de extensiones para múltiples lenguajes.

- **Integración con Git y GitHub:** Herramientas integradas para control de versiones.

- **Comunidad amplia:** Documentación y soporte abundante.

---

## 2. Requisitos previos
- **Sistema operativo:** Linux/Windows/macOS.
- **Conexión a internet:** Para descargar el instalador y extensiones.
- **Cuenta en GitHub:** Para subir el proyecto.
- **Instalación de Git:** Verificar con `git --version`.

---

## 3. Instalación paso a paso de VS Code
1. Descargar el instalador desde [https://code.visualstudio.com](https://code.visualstudio.com).
2. Ejecutar el instalador y seguir el asistente.
3. Verificar instalación:
   ```bash
   code --version

---
## 4.Configuración inicial
Extensiones mínimas
Python (si se trabaja con Python): soporte de sintaxis, depuración.

C/C++ (si se trabaja con C/C++): IntelliSense, compilación.

GitLens: visualización avanzada de historial y commits.

Prettier: formateo automático de código.

- **Configuración de compilador/intérprete**

Python: instalar desde python.org o gestor de paquetes:

```bash
sudo apt install python3
```
- **Verificación real**

En Python:
```
print("Hola, VS Code está funcionando correctamente")
```
---
## 5. Configuración de Git y GitHub
- **Inicializar repositorio local**

```
bash
git init
```

- **Configurar usuario**
```
git config --global user.name "TuNombre"
git config --global user.email "tuemail@example.com"
```

- **Crear archivo de prueba**
```
echo "# Proyecto IDE" > README.md
```

-**Agregar al stage**
git add README.md
- **Crear commit**
```
git commit -m "Primer commit:
```
- **Configuración inicial**
```
Crear repositorio en GitHub
Ingresar a GitHub.
```

- **Crear nuevo repositorio:**

 ProyectoIDE.
 
 Copiar URL del repositorio remoto.

- Vincular repositorio remoto
```
git remote add origin https://github.com/usuario/ProyectoIDE.git
git branch -M main
git push -u origin main
```
---
## 6. Validación final
- IDE instalado y ejecutándose.

- Extensiones configuradas.

- Compilador/intérprete funcionando.

- Repositorio Git creado y sincronizado con GitHub.
---
## 7. Conclusión

La instalación y configuración de Visual Studio Code permiten establecer un entorno de desarrollo confiable y adaptable a distintos lenguajes de programación. Al documentar cada paso —desde la instalación del IDE hasta la integración con GitHub— se garantiza un procedimiento reproducible y claro para futuros proyectos. Esta práctica no solo facilita el trabajo técnico, sino que también fortalece la disciplina en el uso de herramientas de control de versiones y colaboración en equipo.

- SALUDOS :)
