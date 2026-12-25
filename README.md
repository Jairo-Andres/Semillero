# Planificación de la Producción

![Flutter](https://img.shields.io/badge/Flutter-escritorio-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.4+-0175C2?logo=dart&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-datos%20locales-003B57?logo=sqlite&logoColor=white)
![BLoC](https://img.shields.io/badge/estado-BLoC-4A3AA7)

**Aplicación de escritorio que programa las órdenes de una planta: qué trabajo va en qué máquina, en qué orden y a qué hora.**

[Proyecto original del Semillero](https://github.com/produccion-y-logistica-semillero/production-planning) · [Mi aporte](#mi-aporte) · [Correrlo en local](#correrlo-en-local) · [Límites conocidos](#límites-conocidos) · [English](#english)

> Este repositorio es mi copia de trabajo de un proyecto en equipo del Semillero de Producción y Logística de la Pontificia Universidad Javeriana. La base la construyó el equipo; en [Mi aporte](#mi-aporte) está lo que hice yo.

## Qué hace

- **Registra las máquinas** por tipo, con su capacidad continua, su descanso y sus inactividades de cada semana.
- **Define rutas de proceso**: las tareas de cada producto y cuáles dependen de otras.
- **Recibe órdenes** con varios trabajos: cantidad, prioridad, fecha de entrega y tiempos por máquina.
- **Reconoce el tipo de planta** a partir de la orden, por ejemplo una sola máquina o un *flow shop*.
- **Compara reglas de programación** sobre la misma orden y muestra sus métricas.
- **Dibuja el resultado** en un diagrama de Gantt y en una tabla con el detalle de cada tarea.
- **Cuenta los alistamientos**: preparar una máquina puede tardar más o menos según el trabajo anterior.

## Cómo funciona

```mermaid
flowchart LR
    A[Máquinas y tipos] --> C[Orden con trabajos]
    B[Rutas de proceso] --> C
    C --> D{Tipo de planta}
    D --> E[Reglas y algoritmos]
    E --> F[Métricas]
    E --> G[Diagrama de Gantt]
    E --> H[Tabla de detalle]
```

`OrdersService` revisa las rutas y las máquinas de la orden, decide el tipo de planta y llama al adaptador correspondiente. El adaptador traduce los datos al algoritmo y convierte la respuesta en tareas con hora de inicio y de fin.

## Tipos de planta y reglas

| Tipo de planta | Reglas disponibles |
| --- | --- |
| Una máquina | EDD, SPT, LPT, FIFO, WSPT y sus versiones adaptadas, MINSLACK, CR, algoritmo genético |
| Máquinas en paralelo | Las anteriores, más ATCS y MS |
| *Flow shop* | EDD, SPT, LPT, FIFO, WSPT y sus versiones adaptadas, MINSLACK, CR, ATCS, Johnson, algoritmo genético |
| *Flow shop* flexible | EDD, SPT, LPT, FIFO, WSPT y sus versiones adaptadas, CR, ATCS, MS, Johnson |
| *Job shop* flexible | EDD, SPT, LPT, FIFO, WSPT, CR, ATCS, MS |
| *Open shop* | EDD, SPT, LPT, FIFO, WSPT, CR, ATCS |

<details>
<summary>Qué significa cada sigla</summary>

| Regla | Qué trabajo va primero |
| --- | --- |
| EDD | El que se entrega antes |
| SPT / LPT | El más corto / el más largo |
| FIFO | El que llegó antes |
| WSPT | El de mayor prioridad frente a lo que dura |
| MINSLACK / MS | El que tiene menos holgura antes de su entrega |
| CR | El que tiene menos tiempo disponible frente al trabajo que le falta |
| ATCS | El que mejor equilibra prioridad, urgencia y alistamiento |
| Johnson | El orden que reduce el tiempo total entre dos máquinas |

</details>

**Métricas:** tiempo total (*makespan*), flujo total y promedio, tiempo muerto, trabajos retrasados y su porcentaje, retardo promedio, tardanza máxima y promedio, y retardo ponderado.

## Mi aporte

**En el proyecto original**, octubre de 2025 ([ver el cambio](https://github.com/produccion-y-logistica-semillero/production-planning/commit/90bc5fc9)):

- La página "Detalle de Programación", una tabla con las tareas del Gantt.
- El rediseño de la página de métricas.

**En esta copia**, diciembre de 2025, sobre el *job shop* flexible:

- Los alistamientos aparecen como bloques propios en el Gantt, en naranja.
- Los descansos de cada máquina se programan solos y se ven en gris.
- Una tarea no empieza durante una inactividad ni fuera del horario laboral.
- Las métricas se calculan con todos los bloques visibles.

El resto es trabajo del equipo: [lista de colaboradores](https://github.com/produccion-y-logistica-semillero/production-planning/graphs/contributors).

## Tecnologías

| Parte | Herramientas |
| --- | --- |
| Aplicación | Flutter y Dart |
| Estado | flutter_bloc y provider |
| Datos | SQLite con sqflite y sqflite_common_ffi |
| Gráficos | gantt_chart y gantt_view |
| Organización del código | get_it para las dependencias, dartz para manejar errores |
| Pruebas | flutter_test y mocktail |

## Correrlo en local

Necesitas [Flutter](https://docs.flutter.dev/get-started/install) con Dart 3.4 o superior y el soporte de escritorio activado. En Windows:

```bash
git clone https://github.com/Jairo-Andres/Semillero.git
cd Semillero
flutter pub get
flutter run -d windows
```

Para correr las pruebas:

```bash
flutter test
```

La aplicación lee dos archivos de la carpeta desde donde se abre, y los crea si no existen:

| Archivo | Qué guarda |
| --- | --- |
| `schedule.txt` | Hora de inicio y de fin de la jornada, una por línea |
| `workspace.txt` | Espacios de trabajo. El primero es el que se abre, y cada uno tiene su propia base de datos |

## Estructura

```text
lib/
├── core/            Base de datos, errores y fábricas
├── daos/            Consultas a SQLite
├── entities/        Máquinas, tareas, rutas, órdenes y métricas
├── repositories/    Unen las consultas y entregan entidades
├── services/
│   ├── adapters/    Un adaptador por tipo de planta
│   └── algorithms/  Reglas de programación
├── presentation/    Páginas, widgets y BLoC de cada módulo
└── shared/          Funciones, tipos y widgets comunes
test/                Pruebas de máquinas
```

### Para quien vaya a cambiar el código

- **Navegación:** `main_navigator.dart` (en `lib/presentation/main_page/presentation/widgets/high_order_widgets/`) decide qué página se ve y entrega los *providers* de cada una.
- **Widgets con lógica (`high_order`):** se usan en las páginas y pueden manejar estado, eventos y dependencias.
- **Widgets visuales (`low_order`):** solo dibujan. Reciben todo desde afuera y no tienen lógica propia.

## Límites conocidos

- El *job shop* clásico se reconoce, pero todavía no se puede programar. El flexible sí.
- Algunas reglas están registradas, pero aún no tienen algoritmo: ATCS en una máquina, MINSLACK en *open shop* y el genético en *open shop* y en las dos plantas flexibles.
- En Linux no compila tal como está: `orders_service.dart` importa `flow_shop_Adapter.dart` y el archivo se llama `flow_shop_adapter.dart`. Windows no distingue mayúsculas en los nombres de archivo.
- Hay tres pruebas y solo cubren máquinas. Los algoritmos no tienen pruebas automáticas.

## Licencia

No tiene licencia abierta porque es un trabajo en equipo. Para reutilizarlo, consulta al [Semillero](https://github.com/produccion-y-logistica-semillero).

## English

Desktop app built with Flutter that schedules production orders: which job runs on which machine, in what order and when.

- **What it does:** detects the shop type of each order, applies one or more dispatching rules, and shows the metrics, a Gantt chart and a detailed table.
- **Shop types:** single machine, parallel machines, flow shop, flexible flow shop, flexible job shop and open shop.
- **Authorship:** this is my working copy of a [team project](https://github.com/produccion-y-logistica-semillero/production-planning) from a student research group at Pontificia Universidad Javeriana. I built the schedule detail table and redesigned the metrics page in the original. In this copy I added setup blocks, automatic machine rests and working hours to the flexible job shop.
- **Known limits:** the classic job shop is detected but not scheduled yet, and the scheduling algorithms have no automated tests.

---

Hecho por [Jairo Sierra](https://www.linkedin.com/in/jairo-andres31-analyst) · parte de su [portafolio](https://portafolio-jairo-sierra.vercel.app)
