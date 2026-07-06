# Taller 16 - Encapsulación y Métodos Privados en Go
## Estudiante

**Nombre:** Willy Matias Mendoza Ollague

**Materia:** Programación Orientada a Objetos

**Taller:** 16

---

# Objetivo

Implementar y probar la encapsulación en Go mediante el uso de métodos privados y pruebas unitarias sobre la estructura `Cuenta`.

---

# Archivos modificados

Se modificaron los siguientes archivos del proyecto:

- `banco/cuenta.go`
- `banco/cuenta_test.go`

---

# Métodos implementados

## Métodos privados

- `calcularInteres(tasa float64)`
- `nuevaCuentaPrivada(nombre string)`

## Métodos públicos utilizados

- `NuevaCuenta()`
- `Depositar()`
- `ObtenerSaldo()`

---

# Pruebas ejecutadas

Se ejecutó el siguiente comando:

```bash
go test ./banco -v
```

Resultado obtenido:

```text
=== RUN   TestDepositarYSaldo
--- PASS: TestDepositarYSaldo (0.00s)

=== RUN   TestDepositarMontoNegativo
--- PASS: TestDepositarMontoNegativo (0.00s)

=== RUN   TestMultiplesDepositos
--- PASS: TestMultiplesDepositos (0.00s)

=== RUN   TestAccesoPrivado
--- PASS: TestAccesoPrivado (0.00s)

=== RUN   TestCalcularInteres
--- PASS: TestCalcularInteres (0.00s)

=== RUN   TestModificarSaldoPrivado
--- PASS: TestModificarSaldoPrivado (0.00s)

=== RUN   TestDepositarPublico
--- PASS: TestDepositarPublico (0.00s)

PASS
ok      poo_taller16/banco
```

Todas las pruebas finalizaron correctamente.

---

# Comparación entre la ejecución anterior y la nueva

Antes de implementar los nuevos métodos privados únicamente se ejecutaban las pruebas básicas del proyecto:

- TestDepositarYSaldo
- TestDepositarMontoNegativo
- TestMultiplesDepositos

Después de realizar las modificaciones aparecieron cuatro nuevas pruebas:

- TestAccesoPrivado
- TestCalcularInteres
- TestModificarSaldoPrivado
- TestDepositarPublico

Estas nuevas pruebas verifican tanto los métodos privados como el correcto funcionamiento de los métodos públicos relacionados.

---

# Análisis

## ¿Qué nuevas pruebas aparecen en la ejecución?

Las nuevas pruebas son:

- TestAccesoPrivado
- TestCalcularInteres
- TestModificarSaldoPrivado
- TestDepositarPublico

Estas pruebas fueron agregadas para validar los métodos privados implementados y comprobar que los métodos públicos continúan funcionando correctamente.

---

## ¿Qué métodos o funcionalidades adicionales se están probando?

Se probaron los métodos privados `calcularInteres()` y `nuevaCuentaPrivada()`, además del comportamiento del método público `Depositar()` y la modificación del saldo dentro del paquete.

---

## ¿Cómo se refleja en los resultados el hecho de que los nuevos métodos son privados?

Los métodos privados únicamente pueden utilizarse desde el mismo paquete. Esto permite realizar pruebas internas sin exponer la implementación a otros paquetes. Los resultados muestran que estos métodos funcionan correctamente y mantienen la encapsulación del código.

---

## ¿Qué diferencias observas en la cobertura de pruebas entre ambas ejecuciones?

En la segunda ejecución se probaron más métodos que en la primera, por lo que aumentó la cantidad de funcionalidades verificadas. Además de los métodos públicos, ahora también se comprueba el comportamiento interno de la estructura `Cuenta`.

---

## ¿Qué aprendizaje obtienes sobre la encapsulación en Go?

La encapsulación permite proteger los datos y las operaciones internas de una estructura mediante métodos privados. Esto evita que otros paquetes modifiquen directamente el estado interno del objeto y obliga a utilizar métodos públicos controlados. Además, Go permite probar esos métodos privados mediante pruebas internas dentro del mismo paquete.

---

# Reflexión personal

Durante este taller comprendí mejor cómo funciona la encapsulación en Go y la diferencia entre métodos públicos y privados. También aprendí que los métodos privados pueden ser probados mediante pruebas internas, mientras que desde otros paquetes solo se tiene acceso a los métodos públicos. Las pruebas unitarias ayudan a verificar que cada método funcione correctamente y facilitan detectar errores durante el desarrollo.

El uso de inteligencia artificial fue una herramienta de apoyo para comprender los conceptos, organizar el proyecto y resolver dudas durante la implementación. Todo el código fue revisado y comprendido antes de ser utilizado.

---

# Conclusión

Se implementaron correctamente los métodos privados solicitados, se realizaron las pruebas unitarias correspondientes y todas finalizaron exitosamente con estado **PASS**, demostrando el correcto funcionamiento del proyecto.