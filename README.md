# 🐜 El Hormiguero - Ant Studios

¡Bienvenido a **El Hormiguero**! Un juego arcade desarrollado en Python con **Pygame** y adaptado para jugarse directamente desde el navegador en celulares y computadoras gracias a **Pygbag** y **GitHub Pages**.

## 🎮 ¡Juégalo ahora en línea!

No necesitas instalar nada. Haz clic en el siguiente enlace desde tu celular o computadora para empezar a jugar al instante:

👉 [**Jugar El Hormiguero**](https://antstudios2026.github.io/el-hormiguero-para-celular/)

## 📖 ¿De qué trata el juego?

Controlas a una pequeña hormiga obrera en busca de alimento mientras evitas peligros en el terreno:

* **Objetivo:** Recolecta la mayor cantidad de **hojitas** posible para sumar puntos y desbloquear nuevas apariencias.

* **Peligro:** ¡Cuidado con la araña! Te perseguirá constantemente por el mapa. Tienes **3 vidas** (corazones) antes del *Game Over*.

* **Potenciador de Imán 🧲:** De vez en cuando aparecerá un imán en el mapa. Al recogerlo:

  * Atraerá automáticamente todas las hojitas cercanas hacia ti.

  * ¡Congelará y enjaulará temporalmente a la araña durante 5 segundos!

* **Controles táctiles y ratón:** Incluye un joystick virtual en pantalla optimizado para pantallas táctiles de celulares, pero también funciona perfectamente haciendo clic y arrastrando con el ratón en PC.

## 🏆 Tienda de Logros y Skins

Tu historial total de hojitas recolectadas se guarda automáticamente (`progreso.json`), permitiéndote desbloquear y equipar **8 skins exclusivas** en la Tienda de Logros:

| Skin | Requisito para desbloquear | 
| ----- | ----- | 
| 🐜 **Obrera** | Desbloqueada por defecto | 
| 💧 **Agua** | 1 hojita total | 
| 🔥 **Fuego** | 50 hojitas totales | 
| 💚 **Esmeralda** | 100 hojitas totales | 
| 🪨 **Piedra** | 150 hojitas totales | 
| 🔮 **Amatista** | 200 hojitas totales | 
| 🌈 **Arcoíris** | 500 hojitas totales | 
| 👑 **Princesa** | 1,000 hojitas totales | 

## 🛠️ Tecnologías utilizadas

* **Lenguaje:** Python 3

* **Motor de juego:** Pygame

* **Compilación Web / WebAssembly:** Pygbag (`asyncio`)

* **Alojamiento:** GitHub Pages

## 💻 Cómo ejecutarlo localmente (Desarrollo)

Si deseas probar o modificar el código fuente en tu propia computadora:

1. Asegúrate de tener instalados **Python** y **Pygbag**:

   ```
   pip install pygame pygbag
   
   ```

2. Clona o descarga este repositorio y entra en la carpeta del proyecto desde tu terminal.

3. Ejecuta el servidor local de Pygbag:

   ```
   pygbag .
   
   ```

4. Abre tu navegador y entra a `http://localhost:8000`.

## 📄 Créditos y Licencia

* **Desarrollado por:**  **Ant Studios**

* **Versión:** `2.4.0-WEB`

* **© 2026 Ant Studios.** Todos los derechos reservados.