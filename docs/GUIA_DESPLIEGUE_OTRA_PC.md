# Guía de Despliegue e Instalación en Otra PC — Sistema Nexo FRS (Cabal Entidad 782)

**Proyecto:** Nexo FRS • Sistema de Gestión de Tarjetas Sociales Cabal (Entidad 782)  
**Organismo:** SeNAF Río Negro — Programa Familia Rionegrina Solidaria (FSR)  
**Fecha de Generación:** 21 de Diciembre de 2026  
**Versión de Entorno Requerida:** XAMPP 5.6.40 (Apache 2.4 + PHP 5.6.40 + MariaDB 10.1)  

---

## 1. Contenido del Paquete de Despliegue (`.zip`)

Al descomprimir el archivo `NexoFRS_CabalV3_Despliegue_2026-12-21.zip`, encontrará la siguiente estructura:

```text
NexoFRS_CabalV3/
├── LEEME_DESPLIEGUE.md                   # Esta guía de instalación paso a paso
├── base_de_datos/
│   ├── cabal_completa_con_datos.sql      # Respaldo completo actual (tablas + padrón + movimientos + usuarios)
│   └── cabal_estructura_limpia.sql       # Instalación limpia (11 tablas vacías + 3 roles + 2 usuarios admin)
└── aplicacion/                           # Código fuente completo del sistema listo para htdocs/
    ├── index.php
    ├── auth/
    ├── BD/
    ├── Bootstrap/
    ├── crud/
    ├── crud-acreditacion/
    ├── css/
    ├── docs/
    ├── img/
    ├── js/
    ├── Novcar/
    ├── phpexcel/
    ├── V2/
    ├── archivos/
    └── uploads/
```

---

## 2. Qué Instalar Antes de Comenzar (Requisitos Obligatorios)

Para que el sistema funcione exactamente igual que en el equipo de origen sin errores de compatibilidad, instale el siguiente software en la PC de destino:

| Software | Versión Requerida | Obligatorio | Para qué sirve |
| :--- | :--- | :---: | :--- |
| **XAMPP (Apache + MySQL/MariaDB + PHP + phpMyAdmin)** | **5.6.40** | **Sí** | Servidor web local, motor de base de datos MariaDB y motor PHP 5.6.40 compatible con el código y la librería `PHPExcel 1.8`. |
| **Navegador Web Moderno** | Chrome, Firefox o Edge actualizado | **Sí** | Interfaz de operación del sistema Nexo FRS. |
| **Mozilla Thunderbird** | Última versión estable | Recomendado | Abrir y enviar automáticamente los archivos de correo `.eml` generados por los módulos *Informe Alta*, *Informe Acreditación* e *Informe Padrón General*. |
| **Descompresor ZIP** | 7-Zip / WinRAR / nativo del SO | **Sí** | Extraer el paquete de despliegue. |

> [!IMPORTANT]
> **¿Por qué DEBE instalar XAMPP 5.6.40 y NO PHP 8.x?**  
> El sistema utiliza la librería `PHPExcel 1.8` y sintaxis desarrollada sobre **PHP 5.6.40**. Si instala un XAMPP moderno con PHP 8.x, las lecturas y exportaciones de planillas `.xlsx` y varios módulos legados arrojarán errores fatales.  
> **Descarga oficial de XAMPP 5.6.40:**  
> - **Windows:** [SourceForge — XAMPP Windows 5.6.40](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/5.6.40/) (`xampp-win32-5.6.40-1-VC11-installer.exe`)  
> - **Linux (64 bits):** [SourceForge — XAMPP Linux 5.6.40](https://sourceforge.net/projects/xampp/files/XAMPP%20Linux/5.6.40/) (`xampp-linux-x64-5.6.40-1-installer.run`)

### Extensiones PHP Necesarias (vienen incluidas en XAMPP 5.6.40)
`pdo_mysql`, `mysqli`, `mbstring`, `zip`, `xml`, `gd`, `fileinfo`, `json`, `openssl`.

---

## 3. Cómo Instalar Paso a Paso en Windows

### Paso 1: Instalar XAMPP 5.6.40
1. Ejecute el instalador `xampp-win32-5.6.40-1-VC11-installer.exe` como **Administrador**.
2. En la selección de componentes, deje marcados como mínimo: **Apache**, **MySQL**, **PHP** y **phpMyAdmin**.
3. Instale en la ruta por defecto: `C:\xampp`.
4. Finalice la instalación y abra el **XAMPP Control Panel**.

### Paso 2: Copiar los Archivos de la Aplicación
1. Descomprima `NexoFRS_CabalV3_Despliegue_2026-12-21.zip`.
2. Cree la carpeta `C:\xampp\htdocs\cabal\`.
3. Copie **todo el contenido** que se encuentra dentro de `NexoFRS_CabalV3\aplicacion\` hacia `C:\xampp\htdocs\cabal\`.
   - Verifique que quede `C:\xampp\htdocs\cabal\index.php`.
4. Verifique que existan y tengan permisos de escritura las carpetas:
   - `C:\xampp\htdocs\cabal\archivos\`
   - `C:\xampp\htdocs\cabal\uploads\`
   - `C:\xampp\htdocs\cabal\Novcar\`

### Paso 3: Ajustar `php.ini` (Recomendado)
1. En el **XAMPP Control Panel**, junto a **Apache**, haga clic en **Config -> PHP (php.ini)**.
2. Busque y asegure los siguientes valores (necesarios para planillas Excel grandes e importación SQL):
   ```ini
   upload_max_filesize = 64M
   post_max_size = 64M
   memory_limit = 512M
   max_execution_time = 300
   date.timezone = America/Argentina/Buenos_Aires
   ```
3. Verifique que las siguientes líneas **no** tengan punto y coma (`;`) al inicio:
   ```ini
   extension=php_mbstring.dll
   extension=php_mysqli.dll
   extension=php_pdo_mysql.dll
   extension=php_gd2.dll
   extension=php_fileinfo.dll
   ```
4. Guarde el archivo.

### Paso 4: Iniciar los Servicios
1. En el **XAMPP Control Panel**, presione **Start** en **Apache** y luego **Start** en **MySQL**.
2. Ambos módulos deben mostrarse resaltados en **verde** (puertos `80`/`443` y `3306`).

---

## 4. Cómo Instalar Paso a Paso en Linux (Ubuntu / Debian)

### Paso 1: Instalar XAMPP 5.6.40
```bash
chmod +x xampp-linux-x64-5.6.40-1-installer.run
sudo ./xampp-linux-x64-5.6.40-1-installer.run
```
Siga el asistente gráfico (se instalará en `/opt/lampp`).

### Paso 2: Desplegar los Archivos del Sistema
```bash
# Descomprimir el paquete
unzip NexoFRS_CabalV3_Despliegue_2026-12-21.zip -d /tmp/despliegue_nexo

# Crear carpeta destino en htdocs y copiar la aplicación
sudo mkdir -p /opt/lampp/htdocs/cabal
sudo cp -a /tmp/despliegue_nexo/NexoFRS_CabalV3/aplicacion/. /opt/lampp/htdocs/cabal/

# Asegurar carpetas operativas y permisos de escritura para Apache (usuario daemon)
cd /opt/lampp/htdocs/cabal
sudo mkdir -p archivos uploads Novcar
sudo chown -R daemon:daemon archivos uploads Novcar
sudo chmod -R 775 archivos uploads Novcar
```

### Paso 3: Ajustar `php.ini` y Levantar Servicios
1. Edite `/opt/lampp/etc/php.ini` para confirmar:
   ```ini
   upload_max_filesize = 64M
   post_max_size = 64M
   memory_limit = 512M
   max_execution_time = 300
   date.timezone = America/Argentina/Buenos_Aires
   ```
2. Inicie Apache y MySQL/MariaDB:
   ```bash
   sudo /opt/lampp/lampp start
   ```

> [!NOTE]
> Si en el equipo Linux ya existe otro PHP instalado en `/usr/bin/php` (ej. PHP 8.x), recuerde que la aplicación web corre bajo `/opt/lampp/bin/php` (PHP 5.6.40). Cualquier comando manual de PHP o MySQL debe invocar los binarios dentro de `/opt/lampp/bin/`.

---

## 5. Configuración e Importación de la Base de Datos (`cabal`)

### 5.1. Elegir qué Archivo SQL Importar

Dentro de `NexoFRS_CabalV3/base_de_datos/` dispone de **dos opciones**:

1. **`cabal_completa_con_datos.sql` (Migración / Clonación Completa):**  
   Contiene las 11 tablas con **todos los datos actuales** de la PC de origen (padrón de beneficiarios, histórico de movimientos, maestro de plásticos, lotes, roles y usuarios). Úselo si desea continuar trabajando exactamente donde quedó en la otra PC.
2. **`cabal_estructura_limpia.sql` (Instalación Desde Cero):**  
   Contiene las 11 tablas vacías (sin beneficiarios ni consumos), el catálogo de 3 roles (`ADMIN`, `OPERADOR`, `AUDITOR`) y únicamente las **2 cuentas administradoras** (`dgarcia` y `pucho`). Úselo para pruebas o un despliegue limpio.

### 5.2. Crear la Base de Datos y el Usuario de Conexión

Abra **phpMyAdmin** en `http://localhost/phpmyadmin`, vaya a la pestaña **SQL** y ejecute las siguientes sentencias (reemplazando `[CLAVE_BD_CONFIGURADA]` por la clave configurada actualmente en los conectores PHP del proyecto, visible en `BD/UsarGestion.php` y `auth/funciones_auth.php`):

```sql
CREATE DATABASE IF NOT EXISTS `cabal`
    DEFAULT CHARACTER SET utf8
    COLLATE utf8_general_ci;

CREATE USER IF NOT EXISTS 'pucho'@'localhost' IDENTIFIED BY '[CLAVE_BD_CONFIGURADA]';
GRANT ALL PRIVILEGES ON `cabal`.* TO 'pucho'@'localhost';
FLUSH PRIVILEGES;
```

> [!TIP]
> Si desea utilizar un usuario o contraseña distinta en la nueva PC, deberá actualizar las credenciales en los archivos conectores del proyecto:
> - `auth/funciones_auth.php`
> - `BD/UsarGestion.php` y `BD/BD.php`
> - `crud/conexion.php`
> - `index.php`, `InformePadronGeneral.php`, `reporte_tarjetas.php`, `cereo_upload.php`, `generar_novdes.php`, `consultaBeneficiario.php`, `ReporteAltaBeneficiarios.php` y `crud-acreditacion/grabar_beneficiario.php`.

### 5.3. Importar el Archivo `.sql`

#### Opción A — Desde phpMyAdmin (Interfaz Gráfica)
1. En el panel izquierdo de `http://localhost/phpmyadmin`, haga clic sobre la base de datos **`cabal`**.
2. Vaya a la pestaña superior **Importar**.
3. Haga clic en **Seleccionar archivo** y elija el archivo SQL deseado (`cabal_completa_con_datos.sql` o `cabal_estructura_limpia.sql`).
4. Deje el formato en **SQL** y el conjunto de caracteres en **utf-8**.
5. Presione **Continuar** en la parte inferior y aguarde el mensaje de importación exitosa.

#### Opción B — Desde Consola / Terminal (Más rápido para backups grandes)

- **En Windows (CMD):**
  ```bat
  C:\xampp\mysql\bin\mysql.exe -u root cabal < C:\ruta\a\NexoFRS_CabalV3\base_de_datos\cabal_completa_con_datos.sql
  ```
- **En Linux (Bash):**
  ```bash
  /opt/lampp/bin/mysql -u root cabal < /tmp/despliegue_nexo/NexoFRS_CabalV3/base_de_datos/cabal_completa_con_datos.sql
  ```

---

## 6. Primer Acceso y Lista de Verificación

1. Abra el navegador e ingrese a:
   ```text
   http://localhost/cabal/
   ```
2. Será redirigido automáticamente a la pantalla de inicio de sesión **Nexo FRS** (`auth/login.php`).
3. Ingrese con alguna de las dos cuentas de **Administrador General** migradas:
   - Usuario `dgarcia` (`dgarcia@senaf.rionegro.gov.ar`)
   - Usuario `pucho` (`diegohernangarcia@gmail.com`)
4. Verifique los siguientes puntos de control en el Tablero Principal:
   - [ ] El indicador superior muestra en verde **"Base de Datos Conectada"**.
   - [ ] Los contadores del tablero (Beneficiarios Activos / Lote Acreditación) reflejan los registros importados.
   - [ ] Puede ingresar a **Beneficiarios -> Administración Beneficiarios (CRUD)** sin errores.
   - [ ] Puede ingresar a **Usuarios** (`admin_usuarios.php`) y visualizar los perfiles activos.
   - [ ] Al subir un archivo en **SubirArchivo.html**, se guarda correctamente dentro de `archivos/`.

---

## 7. Solución de Problemas Frecuentes

| Síntoma / Error | Causa Probable | Solución |
| :--- | :--- | :--- |
| **Apache no inicia (Puerto 80 ocupado)** | Otro servicio (IIS, Skype, Apache nativo de Linux) usa el puerto 80. | Detenga el otro servicio (`sudo systemctl stop apache2` en Linux) o cambie `Listen 80` a `Listen 8080` en `httpd.conf` y acceda vía `http://localhost:8080/cabal/`. |
| **MySQL no inicia (Puerto 3306 ocupado)** | Hay otro servidor MySQL/MariaDB corriendo en el sistema. | Detenga el servicio del sistema (`sudo systemctl stop mysql` o servicio MySQL en `services.msc` de Windows) antes de iniciar XAMPP. |
| **Error `Access denied for user 'pucho'@'localhost'`** | No se creó el usuario en MySQL o la contraseña no coincide con `BD/UsarGestion.php`. | Ejecute el Paso 5.2 verificando la contraseña configurada en `BD/UsarGestion.php`. |
| **Errores de sintaxis o fallos en `PHPExcel`** | Se instaló XAMPP con PHP 7.x u 8.x en lugar de PHP 5.6.40. | Desinstale XAMPP 8.x e instale **XAMPP 5.6.40**. |
| **Error al subir archivos o escribir `novcar.782`** | Falta permiso de escritura en `archivos/`, `uploads/` o `Novcar/`. | En Linux ejecute `sudo chmod -R 775 archivos uploads Novcar` y `sudo chown -R daemon:daemon archivos uploads Novcar`. En Windows verifique que la carpeta no esté en modo "Solo lectura". |
| **phpMyAdmin corta la importación del SQL** | Límite de subida bajo en `php.ini`. | Aplique los valores del Paso 3 (`upload_max_filesize = 64M`, `post_max_size = 64M`) y reinicie Apache, o importe por consola (Opción B). |
