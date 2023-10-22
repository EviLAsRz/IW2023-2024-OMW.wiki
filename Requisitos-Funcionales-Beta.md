```mermaid

graph LR
    A[Usuarios] -- "Gestión de Servicios" --> B[Sistema]
    A -- "Mostrar volumen mensual" --> B
    A -- "Mostrar desglose de llamadas" --> B
    A -- "Mostrar sms" --> B
    A -- "Mostrar consumo de datos" --> B
    A -- "Imprimir facturas" --> B
    A -- "Gestión de Opciones" --> B
    B -- "Gestión consultas" --> C[Empleados]
    B -- "Gestión reclamaciones" --> C[Empleados]
```

```mermaid

graph LR
    A[Departamento de Ventas y Marketing] -- "Gestionar características y tarifas de los servicios" --> B[Sistema]
    C[Departamento de Atención al Cliente] -- "Gestionar contratos y atender consultas/reclamaciones" --> B
    D[Departamento de Finanzas] -- "Generar y enviar facturas" --> B
```
