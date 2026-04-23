---

## ✅ VENTAJAS

### 1. Reuso de los estratos
**¿Qué significa?**
Una capa que ya construiste la podés usar en otro proyecto sin modificarla.

**Ejemplo real:**
Tu `TurnoRepository` que conecta con la base de datos lo podés reutilizar si mañana hacen otro sistema para la clínica, como un sistema de facturación. La capa de datos ya está hecha y probada.

```java
// Este Repository lo reutilizás en cualquier proyecto
// que necesite acceder a la tabla de turnos
@Repository
public class TurnoRepository {
    public List<Turno> listarTurnos() { ... }
    public Turno guardarTurno(Turno t) { ... }
}
```

---

### 2. Permite la estandarización
**¿Qué significa?**
Podés definir una interfaz estándar entre capas, igual para todos. Así cualquier desarrollador sabe cómo comunicarse con cada capa sin importar quién la hizo.

**Ejemplo real:**
En el mundo real, POSIX es un estándar que define cómo los programas hablan con el sistema operativo. En tu proyecto sería definir interfaces fijas:

```java
// Interfaz estándar que cualquier Service debe cumplir
public interface TurnoServiceInterface {
    Turno reservarTurno(TurnoDTO dto);
    List<Turno> listarTurnos(LocalDate fecha);
    void cancelarTurno(Long id);
}
```
Cualquier desarrollador nuevo sabe exactamente qué métodos existen, sin necesidad de leer toda la implementación.

---

### 3. Las dependencias quedan confinadas → portabilidad y testeabilidad
**¿Qué significa?**
Cada capa solo depende de la capa inmediata inferior. Si cambiás algo en una capa, el impacto queda contenido ahí y no se propaga a todo el sistema.

**Portabilidad:** podés cambiar la base de datos de MySQL a PostgreSQL sin tocar el `@Service` ni el `@Controller`.

**Testeabilidad:** podés probar cada capa por separado usando mocks:

```java
// Testeás el Service sin necesitar la base de datos real
@ExtendWith(MockitoExtension.class)
class TurnoServiceTest {

    @Mock
    TurnoRepository turnoRepository; // simulás la capa de abajo

    @InjectMocks
    TurnoService turnoService;

    @Test
    void deberiaReservarTurno() {
        // probás solo la lógica, sin BD real
        when(turnoRepository.guardarTurno(any())).thenReturn(new Turno());
        Turno resultado = turnoService.reservarTurno(new TurnoDTO());
        assertNotNull(resultado);
    }
}
```

---

### 4. Intercambiabilidad
**¿Qué significa?**
Podés reemplazar una capa entera por otra sin que las demás se enteren, siempre que respete la misma interfaz.

**Ejemplo real:**
Hoy guardás en MySQL, mañana querés usar MongoDB. Solo cambiás el `@Repository`, el `@Service` y el `@Controller` no se tocan:

```java
// Versión MySQL
@Repository
public class TurnoRepositoryMySQL implements TurnoRepositoryInterface {
    public Turno guardarTurno(Turno t) { /* lógica MySQL */ }
}

// Versión MongoDB — intercambiable sin tocar nada más
@Repository
public class TurnoRepositoryMongo implements TurnoRepositoryInterface {
    public Turno guardarTurno(Turno t) { /* lógica MongoDB */ }
}
```

---

### 5. Subconjuntos útiles
**¿Qué significa?**
No siempre necesitás todas las capas. Podés usar solo algunas partes del sistema de forma independiente.

**Ejemplo real:**
Si solo necesitás un script que lea turnos de la base de datos para generar un reporte, usás solo la capa de datos directamente, sin necesitar la capa de presentación ni la de lógica.

---

## ❌ DESVENTAJAS

### 1. Cascadas de cambios de comportamiento
**¿Qué significa?**
Si cambiás algo en una capa inferior, ese cambio puede obligarte a modificar todas las capas de arriba también, en cascada.

**Ejemplo real:**
Si el `@Repository` cambia el nombre del método `guardarTurno()` a `persistirTurno()`, tenés que actualizar el `@Service` que lo llama, y quizás el `@Controller` también:

```java
// Antes
turnoRepository.guardarTurno(turno);   // en Service

// Después del cambio — hay que actualizar en cascada
turnoRepository.persistirTurno(turno); // en Service
```

---

### 2. Menor eficiencia que un sistema monolítico
**¿Qué significa?**
Pasar por todas las capas una por una es más lento que ir directo al resultado. Cada llamada entre capas tiene un costo de tiempo.

**Ejemplo real:**
En un sistema monolítico sin capas, el Controller podría hablar directo con la base de datos y sería más rápido. Pero en el sistema estratificado, el request viaja así:

```
HTTP Request
    → Controller
        → Service
            → Repository
                → Base de datos
            ← Repository
        ← Service
    ← Controller
HTTP Response
```
Cada flecha es una llamada a método extra. En sistemas con millones de requests por segundo, eso suma.

---

### 3. Procesamiento innecesario
**¿Qué significa?**
Las capas inferiores a veces hacen más trabajo del que se necesita, o el mismo trabajo se repite en varias capas.

**Ejemplo real:**
Si el `@Repository` trae 1000 turnos de la base de datos, pero el `@Service` solo necesita 10 del día de hoy, hubo trabajo innecesario. O si la validación del paciente se hace tanto en el `@Controller` como en el `@Service`, se duplica el trabajo:

```java
// En Controller — valida
if (dto.getPacienteId() == null) throw new Exception(...);

// En Service — vuelve a validar lo mismo 🚫 duplicado
if (dto.getPacienteId() == null) throw new Exception(...);
```

---

### 4. Dificultad en establecer la granularidad correcta
**¿Qué significa?**
No siempre es obvio cuántas capas poner, ni qué tan grandes o pequeñas hacerlas. Si ponés pocas capas, se mezclan responsabilidades. Si ponés demasiadas, el sistema se complica sin necesidad.

**Ejemplo real:**

```
❌ Muy pocas capas (todo mezclado en una sola):
Controller hace validación + lógica + acceso a BD → imposible de mantener

❌ Demasiadas capas (complejidad innecesaria):
Controller → Facade → Service → Validator → Manager → Repository → BD
→ para un sistema simple, esto es exagerado

✅ Granularidad correcta para este proyecto:
Controller → Service → Repository → BD
```

---

> 💡 **Conclusión práctica:** las ventajas hacen que el sistema sea más fácil de mantener, testear y escalar. Las desventajas son el costo que pagás en complejidad y rendimiento. Para un sistema de turnos de clínica, las ventajas claramente superan las desventajas.