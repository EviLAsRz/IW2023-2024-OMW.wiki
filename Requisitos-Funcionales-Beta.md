```mermaid
graph TD

subgraph Usuarios
    UC1(Consultar / Cambiar Servicios)
    UC2(Consultar Uso)
    UC3(Descargar Facturas)
    UC4(Administrar Opciones)
    UC5(Realizar Consultas/Reclamaciones)
end

subgraph Sistema
    UC6(Atender Consultas/Reclamaciones)
end

UC1 --> Sistema
UC2 --> Sistema
UC3 --> Sistema
UC4 --> Sistema
UC5 --> Sistema
UC5 --> UC6

```