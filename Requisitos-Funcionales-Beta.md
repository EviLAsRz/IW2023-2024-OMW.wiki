```plantuml
@startuml
!define UserSystem <<User, Orchid>> 
!define SystemEntity <<System, SkyBlue>> 

UserSystem "Usuario" as User

rectangle "Sistema de Servicios" {
    SystemEntity "Contratar/Modificar Servicios" as ContratarModificar
    SystemEntity "Consultar Volumen Mensual y Desglose" as ConsultarVolumen
    SystemEntity "Descargar Facturas en PDF" as DescargarFacturas
    SystemEntity "Activar Opciones" as ActivarOpciones
    SystemEntity "Canalizar Consultas/Reclamaciones" as CanalizarConsultas
}

User --> ContratarModificar : Contratar/Modificar Servicios
User --> ConsultarVolumen : Consultar Volumen Mensual y Desglose
User --> DescargarFacturas : Descargar Facturas en PDF
User --> ActivarOpciones : Activar Opciones
User --> CanalizarConsultas : Canalizar Consultas/Reclamaciones
@enduml
```
