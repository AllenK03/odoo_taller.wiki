# Arquitectura de Despliegue Local (Offline) para Clientes

Para que el cliente no tenga que ver una consola de comandos, un `docker-compose` ni un puerto `8069` en su vida, la clave está en **crear un empaque totalmente invisible para él**.

Para ti como desarrollador, el sistema se ejecuta en Docker, pero para el cliente tiene que ser tan fácil como **hacer doble clic en un ícono en su escritorio** que le abra el navegador directamente con el sistema listo para usar.

Aquí tienes la arquitectura paso a paso de cómo se despliega esto en la PC del cliente de forma local (*offline*) y profesional:

---

## 1. El entorno por debajo (La infraestructura oculta)

En la computadora del cliente (que generalmente tendrá Windows 10 u 11), tienes dos formas de dejar corriendo el entorno sin que ellos se enteren:

### Opción A: Docker Desktop / Docker Engine para Windows *(Recomendado para PCs decentes)*
* Instalas Docker en la máquina del cliente durante tu proceso de configuración.
* Copias tu carpeta de proyecto con el `docker-compose.yml`, la base de datos con los módulos instalados (`taller_mecanico` o `barber_shop`) y los volúmenes persistentes de PostgreSQL.
* Configuras el servicio de Docker para que inicie automáticamente al encender la PC (en segundo plano).

### Opción B: Instalador Nativo de Odoo Community para Windows *(Para PCs más viejas o de gama baja)*
* Si la PC del cliente no soporta virtualización o Docker le consume mucha memoria RAM, descargas e instalas el ejecutable `.exe` oficial de **Odoo 17 Community Edition** para Windows (que ya viene empaquetado con PostgreSQL).
* Pegas la carpeta de tu módulo personalizado (`barber_shop` o `taller_mecanico`) dentro de la carpeta `custom_addons` de la instalación de Odoo.
* Odoo se registra como un **Servicio de Windows** que arranca solo en segundo plano cuando la computadora enciende.

---

## 2. El truco del "Acceso Directo" (Lo que el cliente ve)

Para que el cliente no tenga que escribir `http://localhost:8069` en un navegador, le creas una ilusión de **"Aplicación de Escritorio"**:

1. **Creas un acceso directo personalizado:**
   * En el escritorio de Windows, creas un acceso directo cuyo destino sea el navegador en modo aplicación (*App Mode*).
   * **Ejemplo de comando para el acceso directo:**
     ```bash
     "C:\Program Files\Google\Chrome\Application\chrome.exe" --app=http://localhost:8069
     ```

2. **Le cambias el ícono:**
   * En las propiedades del acceso directo, cambias el ícono predeterminado por el **logo oficial del taller o barbería** del cliente.

3. **El resultado:**
   * Cuando el dueño o el cajero hace doble clic en el ícono de su negocio en el escritorio, Google Chrome se abre en pantalla completa **sin barra de direcciones, sin pestañas y sin botones de navegación**, luciendo exactamente como un programa nativo de Windows (como un punto de venta o un sistema contable tradicional).

---

## 3. Automatizar la "Puesta a Punto" (Para no perder tiempo)

Como vas a comercializar esto en varios negocios comunes, no te conviene hacer este proceso a mano a cada rato. Lo ideal es que te armes tu propio **script de despliegue**:

* Te creas un script ejecutable (un `.bat` o `.ps1` en PowerShell) dentro de un pendrive.
* El script automáticamente instala el entorno, levanta la base de datos plantilla que ya tiene tus módulos preseteados (con los formatos de impresión, tablas de servicios y vistas listas) y crea el acceso directo en el escritorio.

Así, cuando llegues al local del cliente a hacer la "Fase de Instalación", metes tu pendrive, ejecutas tu script, esperas unos minutos y le dices al cliente: *"Listo, hermano, aquí tienes el botón de tu sistema en el escritorio, dale doble clic para empezar a enseñarte a usarlo"*.