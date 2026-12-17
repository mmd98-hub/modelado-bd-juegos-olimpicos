# Modelado de Base de Datos – Juegos Olímpicos (Conceptual, Lógico, Físico y SQL)

Proyecto académico desarrollado que abarca el ciclo completo de diseño e implementación de una base de datos relacional para gestionar y analizar las últimas 5 ediciones de los Juegos Olímpicos (**Tokio 2020/2021, Río 2016, Londres 2012, Beijing 2008 y Atenas 2004**).

# Diagrama Lógico Interactivo
Puedes explorar el modelo relacional completo (tablas, claves primarias/foráneas y relaciones) de forma interactiva aquí:
- **https://dbdiagram.io/d/Practica3-6b042ffb4af980b2fb5c3845**

# Estructura del Repositorio
- `Marycarmen_Mauricio_Practica3_Pasos1_y_2.pdf` – Documentación del proyecto: *Brainstorming* inicial (Paso 0), Diagrama Conceptual con cardinalidades (Paso 1) y Diseño Lógico Relacional (Paso 2).
- `Marycarmen_Mauricio_Diaz_diseño_fisico.ipynb` – Notebook de **Google Colab** que crea las 10 tablas con sus restricciones 

# Modelo de Datos (10 Tablas)
1. `PAISES` – Países sede y de representación.
2. `EDICIONES` – Sedes olímpicas, fechas, año y premio del campeón.
3. `RONDA` – Fases del torneo e importe del premio para el perdedor.
4. `ARBITRO` – Jueces de silla asignados a cada partido.
5. `ENTRENADOR` – Entrenadores acreditados.
6. `JUGADOR` – Atletas participantes y cuenta bancaria.
7. `REPRESENTACION` – Relación entre jugador, edición y país/Comité Olímpico.
8. `PARTIDO` – Resultados, fechas, modalidad, sede y árbitro.
9. `DETALLE_PARTIDO` – Participación de cada jugador por partido, equipo y ganador/perdedor.
10. `DETALLE_ENTRENAMIENTO` – Historial de entrenadores por jugador y rango de fechas.

# Consultas Resueltas (SQL)
1. Jugadores, ronda y resultado de cada partido filtrado por año de los Juegos Olímpicos (ej. 2021).
2. Árbitros que fueron jueces de silla en cada torneo y en qué partido.
3. Ganancias acumuladas en premios por jugador según su última ronda y modalidad, además del total de victorias por país y modalidad.
4. Lista de entrenadores que entrenaron a cada jugador durante cada edición y en qué fechas.
5. Número de veces que dos jugadores han jugado **juntos** (mismo equipo) y **en contra** (equipos opuestos).
