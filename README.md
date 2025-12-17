# 💱 Conversor de Monedas

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![Status](https://img.shields.io/badge/Status-Activo-success?style=for-the-badge)

## 📋 Descripción

Aplicación de consola desarrollada en **Java** que permite realizar conversiones entre diferentes monedas latinoamericanas y el dólar estadounidense, utilizando tasas de cambio en tiempo real mediante una API REST.

Este proyecto fue desarrollado como parte del curso de **Java con Spring Boot de Oracle ONE**.

---

## ✨ Características

- 🌎 Conversión entre **6 pares de monedas** principales de Latinoamérica
- 💹 Tasas de cambio **actualizadas en tiempo real** vía API
- 🎨 Interfaz de consola **elegante y fácil de usar**
- ⚡ Validación de entradas del usuario
- 🔄 Operación continua hasta que el usuario decida salir
- 🛡️ Manejo robusto de errores

---

## 💰 Monedas Soportadas

| Moneda | Código | País |
|--------|--------|------|
| Dólar Estadounidense | USD 🇺🇸 | Estados Unidos |
| Peso Chileno | CLP 🇨🇱 | Chile |
| Peso Argentino | ARS 🇦🇷 | Argentina |
| Real Brasileño | BRL 🇧🇷 | Brasil |

### Conversiones Disponibles:
- USD ↔️ CLP (Dólar ↔️ Peso Chileno)
- USD ↔️ ARS (Dólar ↔️ Peso Argentino)  
- USD ↔️ BRL (Dólar ↔️ Real Brasileño)

---

## 🛠️ Tecnologías Utilizadas

- **Java 17+** - Lenguaje de programación
- **ExchangeRate-API** - API para obtener tasas de cambio
- **Gson** - Librería para procesamiento de JSON
- **HttpClient** - Cliente HTTP de Java para consumir la API

---

## 📁 Estructura del Proyecto

```
Conversor_monedas/
│
├── src/
│   ├── Principal.java              # Clase principal con el menú
│   ├── servicios/
│   │   ├── ServicioConversor.java  # Lógica de conversión
│   │   └── ConsultaAPI.java        # Consulta a la API
│   └── modelos/
│       └── RespuestaAPI.java       # Modelo de datos
│
└── README.md
```

---

## 🚀 Cómo Ejecutar el Proyecto

### Prerrequisitos

- Java JDK 17 o superior instalado
- Conexión a Internet (para consultar la API)

### Pasos de Instalación

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/Gonzalo8787/Conversor_monedas.git
   ```

2. **Navegar al directorio del proyecto**
   ```bash
   cd Conversor_monedas
   ```

3. **Compilar el proyecto**
   ```bash
   javac -d bin src/**/*.java
   ```

4. **Ejecutar la aplicación**
   ```bash
   java -cp bin Principal
   ```

---

## 💻 Uso de la Aplicación

Al ejecutar el programa, verás un menú interactivo como este:

```
╔════════════════════════════════════════╗
║    CONVERSOR DE MONEDAS - GONZALO      ║
╚════════════════════════════════════════╝

═══════════════════════════════════════
   SELECCIONE UNA CONVERSIÓN:
═══════════════════════════════════════
1) USD → CLP (Dólar → Peso Chileno)
2) CLP → USD (Peso Chileno → Dólar)
3) USD → ARS (Dólar → Peso Argentino)
4) ARS → USD (Peso Argentino → Dólar)
5) USD → BRL (Dólar → Real Brasileño)
6) BRL → USD (Real Brasileño → Dólar)
7) Salir
═══════════════════════════════════════
> Opción:
```

### Ejemplo de Conversión

```
> Opción: 1
Ingrese la cantidad a convertir: 100

✓ 100.00 USD = 92,500.00 CLP
  Tasa de cambio: 1 USD = 925.00 CLP
```

---

## 🎯 Funcionalidades Principales

### Validaciones Implementadas:
- ✅ Validación de opciones del menú (1-7)
- ✅ Validación de entrada numérica
- ✅ Verificación de cantidades positivas
- ✅ Manejo de errores de conexión a la API
- ✅ Limpieza automática del buffer de entrada

---

## 🔧 Configuración de la API

El proyecto utiliza la API de [ExchangeRate-API](https://www.exchangerate-api.com/) para obtener las tasas de cambio en tiempo real.

Para usar tu propia API key:
1. Regístrate en [ExchangeRate-API](https://www.exchangerate-api.com/)
2. Obtén tu API key gratuita
3. Reemplaza la key en la clase `ConsultaAPI.java`

---

## 📚 Aprendizajes del Proyecto

Este proyecto me permitió practicar y consolidar conocimientos en:

- ✨ Consumo de APIs REST con Java
- 🎨 Diseño de interfaces de consola
- 🏗️ Arquitectura de software (separación por capas)
- 🔍 Manejo de excepciones y validaciones
- 📦 Uso de librerías externas (Gson)
- 🧪 Buenas prácticas de programación en Java

---

## 🚧 Próximas Mejoras

- [ ] Agregar más monedas internacionales
- [ ] Implementar historial de conversiones
- [ ] Guardar conversiones en archivo JSON
- [ ] Agregar conversión personalizada (selección libre de monedas)
- [ ] Implementar interfaz gráfica (GUI)
- [ ] Agregar tests unitarios

---

## 👨‍💻 Autor

**Gonzalo**  
🎓 Estudiante de Java y Spring Boot - Oracle Nex Education & Alura Latam 
💼 Pasante en Analytics & ETL en Ocean Analitics  
📊 Científico de Datos

[![GitHub](https://img.shields.io/badge/GitHub-Gonzalo8787-181717?style=for-the-badge&logo=github)](https://github.com/Gonzalo8787)

---

## 📄 Licencia

Este proyecto fue creado con fines educativos como parte del programa **Oracle Next Education (ONE)**.

---

## 🙏 Agradecimientos

- [Oracle Next Education](https://www.oracle.com/education/) por el curso de Java
- [ExchangeRate-API](https://www.exchangerate-api.com/) por proporcionar la API gratuita
- La comunidad de desarrolladores Java

---

<div align="center">

### ⭐ Si te gustó este proyecto, no olvides darle una estrella

**Hecho con ❤️ y ☕ en Chile**

</div>
