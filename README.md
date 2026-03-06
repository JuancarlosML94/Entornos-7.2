# Entornos-7.2
# 7.2. Actividades-Casos-de-Uso

```mermaid
graph LR
%% Actor Principal
Usuario((Usuario))

%% Delimitamos el Sistema
subgraph "El Sistema de Iluminación"
   
    CU1([Encender luces])
    CU2([Apagar luces])
end

%% Relaciones actor con los casos de uso
Usuario --- CU1
Usuario --- CU2
```

Gestión de Tienda Online

```mermaid
graph LR
%% Defino quienes son los Actores
Cliente((Cliente))
Admin((Administrador))
subgraph "Gestión de Tienda Online"
%% Defino los Casos de Uso
CU1([Comprar Producto])
CU2([Aplicar Cupón Descuento])
CU3([Gestionar Stock])
%% Relación de Extensión
%% La flecha apunta del extensor al base
CU2 -.->|&lt;&lt;extend&gt;&gt;| CU1
end
%% Relaciones de los Actores
Cliente --- CU1
Admin --- CU3
```
 Plataforma de Streaming 

```mermaid
graph LR
%% Defino quienes son los Actores
Espectador((Espectador))
Editor((Editor de Contenido))
Pasarela((Pasarela de Pagos))

%% Defino el Sistema
subgraph "Plataforma de Streaming"
    CU1([Reproducir Película])
    CU2([Validar Suscripción])
    CU3([Activar Subtítulos])
    CU4([Subir Nuevo Video])
    CU5([Renovar Suscripción])
end

%% Relaciones entre actor y los casos de uso
Espectador --- CU1
Espectador --- CU5
Editor --- CU4

%% Include y extend
CU1 -->|&lt;&lt;include&gt;&gt;| CU2
CU1 -.->|&lt;&lt;extend&gt;&gt;| CU3
CU5 -->|&lt;&lt;include&gt;&gt;| Pasarela
```
