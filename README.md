# Análisis Integral de Datos del Registro Nacional de Personas Desaparecidas y No Localizadas (RNPDNO) con Rust y RStudio

## Descripción del Proyecto
Este repositorio contiene un flujo de trabajo de extracción y análisis de datos sobre personas desaparecidas en México, basado en el Registro Nacional de Personas Desaparecidas y No Localizadas.

El objetivo es analizar la demografía de las desapariciones por rangos de edad y sexo durante el periodo del **1 de enero de 2024 al 1 de enero de 2025**, generando visualizaciones comparativas a nivel estatal y nacional.

## Metodología Técnica

1.  **Extracción de Datos (Web Scraping con Rust):**
    Se utiliza un script desarrollado en **Rust** para iterar sobre las 32 entidades federativas y descargar los registros oficiales en formato JSON.
    * *Créditos:* Este scraper utiliza código desarrollado por **@irvingfisica**. El código presentado aquí es una adaptación para la iteración automatizada por estados y filtrado de fechas específicas.

2.  **Procesamiento y Visualización (R):**
    Se procesan los archivos JSON crudos mediante **R** para:
    * Estructurar la información anidada.
    * Clasificar por grupos etarios (Infancias, Adolescentes, Jóvenes, Adultos, Adultos Mayores).
    * Generar visualizaciones estadísticas con ggplot2 sobre la incidencia por sexo y edad.

## Estructura del Repositorio
* `scraper/`: Código fuente en Rust.
* `analisis.R`: Script principal de procesamiento y visualización.
* `output/`: (Opcional) Carpeta destino de los archivos JSON y gráficos generados.

## Autor
**Mtro. César Romero**
*Políticas Públicas y Ciencia de Datos.*

---
# -----------------------------------------------------------------------------
# // Título: Extracción Automatizada del RNPDNO por Entidad Federativa
# // Autor de la adaptación: Mtro. César Romero
# // Créditos: @irvingfisica
# -----------------------------------------------------------------------------
use reqrnpdno::{extractora, parameters::Parametros};
use std::fs;

fn main() {
    // Crear carpeta de salida si no existe para mantener el orden
    fs::create_dir_all("./datos").expect("No se pudo crear la carpeta 'datos'");

    println!("Iniciando descarga masiva del RNPDNO (2024-2025)...");

    // Iteración sobre las 32 entidades federativas de México
    for i in 1..=32 {
        
        println!(">>> Procesando entidad ID: {}", i);

        // Definición de ruta relativa. Los archivos se guardarán en una subcarpeta "datos"
        let ruta_archivo = format!("./datos/estado_{}.json", i);

        let mut parametros = Parametros::new();

        // --- CONFIGURACIÓN DE FILTROS ---

        // 1. Nacionalidad: Mexicana (id "1")
        parametros.id_nacionalidad = "1".to_string();

        // 2. Estado: Iterador actual (1 al 32)
        parametros.id_estado = i.to_string();

        // 3. Rango de Fechas: Periodo de análisis (Enero 2024 - Enero 2025)
        parametros.fecha_inicio = "2024-01-01".to_string();
        parametros.fecha_fin = "2025-01-01".to_string();

        // Nota: No filtramos por estatus (localizado/no localizado) para obtener el panorama completo.

        // --- EJECUCIÓN DE LA EXTRACCIÓN ---
        // Se utiliza pattern matching para manejo de errores sin interrumpir el flujo total
        match extractora::extraer(&parametros, &ruta_archivo) {
            Ok(_) => println!("    [OK] Archivo guardado exitosamente: {}", ruta_archivo),
            Err(e) => println!("    [ERROR] Fallo al descargar entidad {}: {:?}", i, e),
        }

        // Pausa de cortesía al servidor para evitar bloqueos
        std::thread::sleep(std::time::Duration::from_secs(2));
    }
    
    println!("Proceso finalizado.");
}


---

# -----------------------------------------------------------------------------
# Título: Análisis Integral de Tendencias de Desapariciones RNPDNO 2024
# Autor: Mtro. César Romero
# Descripción: Procesamiento de archivos JSON obtenidos vía Web Scraping con Rust
#              y generación de visualizaciones demográficas.
# -----------------------------------------------------------------------------


#---- Sección 1: Procesamiento de Datos -----

# 1. Instalación y carga de librerías 

# Nota: Las instalaciones están comentadas porque es un paso que se hace una sola vez.
# install.packages("jsonlite")
# install.packages("tidyverse")
# install.packages("scales")

library(jsonlite)  # Carga la herramienta para leer archivos formato JSON (web scraping con Rust).
library(tidyverse) # Carga herramientas para manipulación y visualización de datos.
library(scales)    # Herramientas para dar formato a los números (porcentajes, comas).

# 2. Configuración de rutas y variables

setwd("/Users/cesarromero/Documents/Proyectos/Partes/A")

# Se define la ruta donde están los 32 archivos JSON descargados.

files_path <- "/Users/cesarromero/Documents/Proyectos/Partes/A" 

# Se crea una lista con la ubicación de cada archivo .json en esa carpeta.
json_files <- list.files(path = files_path, pattern = "*.json", full.names = TRUE) 

# Vector de Nombres de Estados 
# El orden respeta el orden oficial del INEGI.
state_names <- c(
  "Aguascalientes", "Baja California", "Baja California Sur", "Campeche", 
  "Coahuila", "Colima", "Chiapas", "Chihuahua", "Ciudad de México", 
  "Durango", "Guanajuato", "Guerrero", "Hidalgo", "Jalisco", 
  "México", "Michoacán", "Morelos", "Nayarit", "Nuevo León", 
  "Oaxaca", "Puebla", "Querétaro", "Quintana Roo", "San Luis Potosí", 
  "Sinaloa", "Sonora", "Tabasco", "Tamaulipas", "Tlaxcala", 
  "Veracruz", "Yucatán", "Zacatecas"
)

# Se crea una lista vacía para guardar la tabla procesada.
final_list <- list()

# 3. Se procesa cada archivo JSON con un bucle for

for (file in json_files) { 
  
  # Se identifica el Estado extrayendo los dígitos del nombre del archivo
  state_number <- as.numeric(str_extract(basename(file), "\\d+"))
  
  # Se usa ese número para buscar el nombre real en nuestro vector state_names.
  state_name <- state_names[state_number]
  
  message(paste("Procesando:", state_name)) 
  
  # Leer y Extraer Datos 
  json_data <- fromJSON(file) 
  age_section <- json_data$por_edad 
  
  # Función Auxiliar de Limpieza
  process_sex <- function(age_list, sex_label) {
    if (is.null(age_list)) return(NULL) 
    
    df <- enframe(unlist(age_list), name = "Edad_Raw", value = "Total")
    
    df %>%
      mutate(
        Sexo = sex_label, 
        Total = as.numeric(Total), 
        # Convierte la edad (texto) a número. "Sin edad" pasa a NA automáticamente.
        Age_Num = suppressWarnings(as.numeric(Edad_Raw)) 
      ) %>%
      filter(!is.na(Age_Num)) 
  }
  
  # Se aplica la función a la sub-sección de Hombres y de Mujeres del JSON.
  df_men <- process_sex(age_section$Hombres, "Hombre")
  df_women <- process_sex(age_section$Mujeres, "Mujer")
  
  # Se unen las filas.
  df_state_temp <- bind_rows(df_men, df_women)
  
  # Clasificación por Grupos de Edad
  if (nrow(df_state_temp) > 0) {
    df_state_temp <- df_state_temp %>%
      mutate(
        Grupo_Edad = case_when(
          Age_Num >= 0 & Age_Num <= 9   ~ "Infancias (0-9)",
          Age_Num >= 10 & Age_Num <= 19 ~ "Adolescentes (10-19)",
          Age_Num >= 20 & Age_Num <= 35 ~ "Jóvenes (20-35)",
          Age_Num >= 36 & Age_Num <= 59 ~ "Adultos (36-59)",
          Age_Num >= 60                 ~ "Adultos mayores (60+)",
          TRUE                          ~ "Otro" 
        ),
        Entidad = state_name 
      ) %>%
      group_by(Entidad, Sexo, Grupo_Edad) %>%
      summarise(Total_Desaparecidos = sum(Total), .groups = 'drop')
    
    final_list[[state_name]] <- df_state_temp
  }
}

# 4. Generación de agregados y totales

# Se une la lista de 32 estados en una sola tabla.
df_base <- bind_rows(final_list)

# Totales por Estado y Sexo 
df_state_sex_total <- df_base %>%
  group_by(Entidad, Sexo) %>%
  summarise(Total_Desaparecidos = sum(Total_Desaparecidos), .groups = 'drop') %>%
  mutate(Grupo_Edad = "TOTAL (Todas las edades)")

# Totales por Estado Globales 
df_state_grand_total <- df_base %>%
  group_by(Entidad) %>%
  summarise(Total_Desaparecidos = sum(Total_Desaparecidos), .groups = 'drop') %>%
  mutate(Sexo = "AMBOS SEXOS", Grupo_Edad = "TOTAL (Todas las edades)")

# Totales Nacionales por Sexo 
df_national_sex_total <- df_base %>%
  group_by(Sexo) %>%
  summarise(Total_Desaparecidos = sum(Total_Desaparecidos), .groups = 'drop') %>%
  mutate(Entidad = "TOTAL NACIONAL", Grupo_Edad = "TOTAL (Todas las edades)")

# Gran Total Nacional 
df_national_grand_total <- df_base %>%
  summarise(Total_Desaparecidos = sum(Total_Desaparecidos)) %>%
  mutate(Entidad = "TOTAL NACIONAL", Sexo = "AMBOS SEXOS", Grupo_Edad = "TOTAL (Todas las edades)")

# Nacional por Grupo de Edad y Sexo 
df_national_age_sex <- df_base %>%
  group_by(Sexo, Grupo_Edad) %>%
  summarise(Total_Desaparecidos = sum(Total_Desaparecidos), .groups = 'drop') %>%
  mutate(Entidad = "TOTAL NACIONAL")

# Nacional por Grupo de Edad 
df_national_age_total <- df_base %>%
  group_by(Grupo_Edad) %>%
  summarise(Total_Desaparecidos = sum(Total_Desaparecidos), .groups = 'drop') %>%
  mutate(Entidad = "TOTAL NACIONAL", Sexo = "AMBOS SEXOS")

# 5. Unificación, Ordenamiento y Exportación

df_final_completo <- bind_rows(
  df_base,                 # Datos detallados por estado
  df_state_sex_total,      # Sumatorias estatales por sexo
  df_state_grand_total,    # Sumatorias estatales totales
  df_national_sex_total,   # Sumatorias nacionales por sexo
  df_national_grand_total, # Gran total nacional
  df_national_age_sex,     # Desglose nacional por edad/sexo
  df_national_age_total    # Desglose nacional por edad
) %>%
  # Creación de factor para ordenarlos correctamente
  mutate(Grupo_Edad = factor(Grupo_Edad, levels = c(
    "Infancias (0-9)",
    "Adolescentes (10-19)",
    "Jóvenes (20-35)",
    "Adultos (36-59)",
    "Adultos mayores (60+)",
    "Otro",
    "TOTAL (Todas las edades)"
  ))) %>%
  # Ordenamiento de filas 
  arrange(
    desc(Entidad == "TOTAL NACIONAL"), 
    Entidad,                           
    match(Sexo, c("AMBOS SEXOS", "Mujer", "Hombre")), 
    Grupo_Edad                         
  )

# Guardamos el resultado en la carpeta actual de trabajo
write_csv(df_final_completo, "df_desaparecidos_completo.csv")

message("CSV guardado exitosamente.")

#---- Sección 2: Visualización de Datos -----

# 1. Definición de Identidad Visual 
colores_dc <- c("Mujer" = "#BF459F", "Hombre" = "#03A61C")

# 2. Preparación y Limpieza para Graficar 
df_clean <- df_final_completo %>%
  filter(!is.na(Entidad), !is.na(Sexo), !is.na(Grupo_Edad)) %>%  
  filter(Grupo_Edad != "TOTAL (Todas las edades)") %>%           
  filter(Grupo_Edad != "Otro") %>%                               
  filter(Sexo != "AMBOS SEXOS")                                  

# Ordenamiento de Factores
df_clean$Sexo <- factor(df_clean$Sexo, levels = c("Mujer", "Hombre"))

niveles_edad <- c("Infancias (0-9)", "Adolescentes (10-19)", "Jóvenes (20-35)", 
                  "Adultos (36-59)", "Adultos mayores (60+)")

df_clean$Grupo_Edad <- factor(df_clean$Grupo_Edad, levels = niveles_edad)

# Gráfica 1: Comparativa Estatal

estados_interes <- c("México", "Jalisco", "Puebla", "Yucatán", "Sinaloa") 

# Se filtra la base limpia para quedarnos solo con esos 5 estados.
df_estados <- df_clean %>% filter(Entidad %in% estados_interes)

# Creación de la Gráfica con ggplot2 
plot_estados <- ggplot(df_estados, aes(x = Grupo_Edad, y = Total_Desaparecidos, fill = Sexo)) +
  geom_col(position = "dodge", width = 0.8) +
  facet_wrap(~ Entidad, scales = "free_y", ncol = 3) + 
  coord_flip() +
  theme_minimal(base_family = "sans") +    
  scale_fill_manual(values = colores_dc) +  
  labs(
    title = "COMPARATIVA ESTATAL",
    subtitle = "Personas desaparecidas por edad y sexo (2024)",
    x = "", 
    y = "Total de Personas",
    caption = "Fuente: Datos del RNPDNO | Elaboración: Github @CesarRomero10",
    fill = "" 
  ) +
  theme(
    legend.position = "top", 
    strip.text = element_text(face = "bold", size = 11, color = "#333333"), 
    plot.title = element_text(face = "bold", size = 16, color = "#222222"), 
    plot.subtitle = element_text(size = 12, color = "#555555", margin = margin(b = 10)), 
    axis.text = element_text(color = "#444444"), 
    plot.caption = element_text(face = "italic", size = 9, color = "#666666", margin = margin(t = 15))
  )

print(plot_estados)

# Gráfica 2: Panorama Nacional por Edad y Sexo
df_nacional <- df_clean %>% filter(Entidad == "TOTAL NACIONAL")

# Creación de la Gráfica Nacional 
plot_nacional <- ggplot(df_nacional, aes(x = Grupo_Edad, y = Total_Desaparecidos, fill = Sexo)) +
  geom_col(position = "dodge", width = 0.8) +
  geom_text(aes(label = scales::comma(Total_Desaparecidos)), 
            position = position_dodge(width = 0.8), 
            hjust = -0.1, 
            size = 3.5, fontface = "bold", color = "#222222") +
  coord_flip() + 
  theme_minimal(base_family = "sans") +
  scale_fill_manual(values = colores_dc) +
  scale_y_continuous(labels = scales::comma, expand

