Welcome to the Peru_Omicron wiki!

Los datos utilizados se encuentran aqui: https://drive.google.com/drive/folders/1R2M9SemIvFx77HiwstLyy1MGpcQA9nce?usp=sharing

Las 3558 secuencias fueron descargadas el 11 junio 2022. Las muestras fueron colectadas desdel el 01 febrero 2022. La mayoría de las corresponden a la variante Omicron.

![imagen](https://user-images.githubusercontent.com/65085733/173208002-17cdbd1c-cf62-468d-bfa7-375f44fb3343.png)

ll

Código
```
#Asignar directorio
setwd('../Desktop/coronavirus/2022/omicron/')

#Cargar paquetes necesarios
library(dplyr)
library(tidyverse)
input<- read.table("metadata.tsv", header = T, sep = "\t", stringsAsFactors = FALSE)
ncol(input)


output <- input
colnames(output)
plot(table(output$pangolin_lineage))
table(output$sex)
#output$sex[output$sex== "Femenino"] <- "Female"
#output$sex[output$sex== "Masculino"] <- "Male"
```
```
plot(table(output$submitting_lab))
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de BiotecnologÃ­a y BiologÃ­a Molecular. Instituto Nacional de Salud PerÃº"] <- "INS Peru. Laboratorio de Referencia Nacional de Biotecnologia y BiologÃ­a Molecular."
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de EnteropatÃ³genos. Instituto Nacional de Salud del PerÃº"] <- "INS Peru. Laboratorio de Referencia Nacional de Enteropatogenos."
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de BiotecnologÃ­a y BiologÃ­a Molecular. Instituto Nacional de Salud Peru"] <- "INS Peru. Laboratorio de Referencia Nacional de Biotecnologia y BiologÃ­a Molecular."
output$submitting_lab[output$submitting_lab== "Laboratorio de GenÃ³mica Microbiana, Universidad Peruana Cayetano Heredia"] <- "UPCH. Laboratorio de Genomica Microbiana."
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de Biotecnologia y Biologia Molecular.Instituto Nacional de Salud.Peru"] <- "INS Peru. Laboratorio de Referencia Nacional de Biotecnologia y BiologÃ­a Molecular."
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de BiotecnologÃ­a y BiologÃ­a Molecular. Instituto Nacional de Salud."] <- "INS Peru. Laboratorio de Referencia Nacional de Biotecnologia y BiologÃ­a Molecular."
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de BiotecnologÃ­a y BiologÃ­a Molecular. Instituto Nacional de Salud.PerÃº"] <- "INS Peru. Laboratorio de Referencia Nacional de Biotecnologia y BiologÃ­a Molecular."
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de Biotecnologia y Biologia Molecular. Instituto Nacional de Salud Peru"] <- "INS Peru. Laboratorio de Referencia Nacional de Biotecnologia y BiologÃ­a Molecular."
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de BiotecnologÃ­a y BiologÃ­a Molecular. Instituto Nacional de Salud PerÃº."] <- "INS Peru. Laboratorio de Referencia Nacional de Biotecnologia y BiologÃ­a Molecular."
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de Biotecnologia y Biologia Molecular.Instituto Nacional de Salud.PerÃº"] <- "INS Peru. Laboratorio de Referencia Nacional de Biotecnologia y BiologÃ­a Molecular."
output$submitting_lab[output$submitting_lab== "Laboratorio de Infecciones Respiratorias Agudas"] <- "INS Peru. Laboratorio de Infecciones Respiratorias Agudas. Centro Nacional de Salud Publica."
output$submitting_lab[output$submitting_lab== "Laboratorio de Infecciones Respiratorias Agudas. Centro Nacional de Salud Publica,Instituto Nacional de Salud"] <- "INS Peru. Laboratorio de Infecciones Respiratorias Agudas. Centro Nacional de Salud Publica."
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de BiotecnologÃ­a y BiologÃ­a Molecular. Centro Nacional de Salud Publica. Instituto Nacional de Salud Peru."] <- "INS Peru. Laboratorio de Referencia Nacional de Biotecnologia y BiologÃ­a Molecular."
output$submitting_lab[output$submitting_lab== "LLaboratorio de Infecciones Respiratorias Agudas. Centro Nacional de Salud Publica. Instituto Nacional de Salud del Peru"] <- "INS Peru. Laboratorio de Infecciones Respiratorias Agudas. Centro Nacional de Salud Publica."
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencial Nacional de Virus Respiratorios"] <- "INS Peru. Laboratorio de Referencia Nacional de Virus Respiratorios." 
output$submitting_lab[output$submitting_lab== "Centro de Investigaciones TecnolÃ³gicas, BiomÃ©dicas y Medioambientales (CITBM)"] <- "UNMSM. Centro de Investigaciones Tecnologicas, Biomedicas y Medioambientales (CITBM)"
output$submitting_lab[output$submitting_lab== "Faculty of Veterinary Medicine, Universidad Peruana Cayetano Heredia"] <- "UPCH. Facultad de Medicina Veterinaria."
output$submitting_lab[output$submitting_lab== "Pathogen Discovery, Respiratory Viruses Branch, Division of Viral Diseases, Centers for Disease Control and Prevention"] <- "CDC. Respiratory Viruses Branch, Division of Viral Diseases."
output$submitting_lab[output$submitting_lab== "Genomics and Discovery, Respiratory Viruses Branch, Division of Viral Diseases, Centers for Disease Control and Prevention"] <- "CDC. Respiratory Viruses Branch, Division of Viral Diseases."
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de Virus Respiratorios. Centro Nacional de Salud Publica. Instituto Nacional de Salud Peru."] <- "INS Peru. Laboratorio de Referencia Nacional de Virus Respiratorios."

output$submitting_lab[output$submitting_lab== "Laboratorio de Recursos GenÃ©ticos y GenÃ©tica Molecular de la Universidad Nacional de San AgustÃ­n de Arequipa"]<- "UNSA. Laboratorio de Recursos Geneticos y Genetica Molecular."
#output$submitting_lab[output$submitting_lab== "NAMRU-7"]<- "NAMRU-6."
#output$submitting_lab[output$submitting_lab== "NAMRU-6"]<- "NAMRU-6."

#output$submitting_lab[output$submitting_lab== "CDC. Respiratory Viruses Branch, Division of Viral Diseases."]<- "CDC"
#output$submitting_lab[output$submitting_lab== "GENOMA MAYOR"]<- "HRL"
#output$submitting_lab[output$submitting_lab== "INS Peru. Laboratorio de Infecciones Respiratorias Agudas. Centro Nacional de Salud Publica."]<- "INS"
#output$submitting_lab[output$submitting_lab== "INS Peru. Laboratorio de Referencia Nacional de Biotecnologia y BiologÃ­a Molecular."]<- "INS" 
#output$submitting_lab[output$submitting_lab== "INS Peru. Laboratorio de Referencia Nacional de Enteropatogenos."]<- "INS" 
output$submitting_lab[output$submitting_lab== "INS Peru. Laboratorio de Referencia Nacional de Virus Respiratorios."]<- "INS" 
#output$submitting_lab[output$submitting_lab== "UNMSM. Centro de Investigaciones Tecnologicas, Biomedicas y Medioambientales (CITBM)"]<- "CITBM" 
output$submitting_lab[output$submitting_lab== "UNSA. Laboratorio de Recursos Geneticos y Genetica Molecular."]<- "UNSA" 
output$submitting_lab[output$submitting_lab== "UPCH. Laboratorio de Genomica Microbiana."]<- "UPCH"
output$submitting_lab[output$submitting_lab== "Instituto de Enfermedades Tropicales - UNTRM"]<- "UNTRM"
output$submitting_lab[output$submitting_lab== "Instituto de Enfermedades Tropicales UNTRM"]<- "UNTRM"
output$submitting_lab[output$submitting_lab== "Genomics Lab, Pontificia Universidad Catolica del Peru (PUCP)"]<- "PUCP"
output$submitting_lab[output$submitting_lab== "AB PRISMA"]<- "PRISMA"
output$submitting_lab[output$submitting_lab== "LABORATORIO IQUITOS,  AB PRISMA"]<- "PRISMA"
output$submitting_lab[output$submitting_lab== "LABORATORIO IQUITOS"]<- "DIRESA LORETO"
output$submitting_lab[output$submitting_lab== "Laboratorio Iquitos"]<- "DIRESA LORETO"
output$submitting_lab[output$submitting_lab== "Laboratorio de Biologia y GenÃ©tica Molecular, FMV, Universidad Nacional Mayor de San Marcos"]<- "UNMSM" 
output$division[output$division== "HuÃ¡nuco"] <- "Huanuco"
output$submitting_lab[output$submitting_lab== "UW Virology Lab"]<- "UW"

table(output$submitting_lab)
plot(table(output$submitting_lab))
table(output$division)
output$division[output$division== ""] <- "Lima"
output$division[output$division=="Metropolitan Municipality of Lima"] <- "Lima"
output$division[output$division== "Madre De Dios"] <- "Madre de Dios"
output$division[output$division== "HuancavelIca"] <- "Huancavelica"
output$division[output$division== "Cuzco"] <- "Cusco"

table(output$Nextstrain_clade)
table(output$pangolin_lineage)
output$variant=output$pangolin_lineage
output$variant[output$variant== "C.37"]<-"Lambda"
output$variant[output$variant== "C.37.1"]<-"Lambda"
output$variant[output$variant== "P.1"]<-"Gamma"
output$variant[output$variant== "P.1.1"]<-"Gamma"
output$variant[output$variant== "P.1.7.1"]<-"Gamma"
output$variant[output$variant== "P.1.12.1"]<-"Gamma"
output$variant[output$variant== "P.1.2"]<-"Gamma"
output$variant[output$variant== "P.1.3"]<-"Gamma"
output$variant[output$variant== "P.1.4"]<-"Gamma"
output$variant[output$variant== "P.1.7"]<-"Gamma"
output$variant[output$variant== "P.1.10"]<-"Gamma"
output$variant[output$variant== "P.1.11"]<-"Gamma"
output$variant[output$variant== "P.1.12"]<-"Gamma"
output$variant[output$variant== "B.1.1.7"]<-"Alpha"
output$variant[output$variant== "B.1.617.1"]<-"Kappa"
output$variant[output$variant== "B.1.617.2"]<-"Delta"
output$variant[output$variant== "AY.11"]<-"Delta"
output$variant[output$variant== "AY.12"]<-"Delta"
output$variant[output$variant== "AY.20"]<-"Delta"
output$variant[output$variant== "AY.21"]<-"Delta"
output$variant[output$variant== "AY.23"]<-"Delta"
output$variant[output$variant== "AY.25"]<-"Delta"
output$variant[output$variant== "AY.26"]<-"Delta"
output$variant[output$variant== "AY.29"]<-"Delta"
output$variant[output$variant== "AY.3"]<-"Delta"
output$variant[output$variant== "AY.3.1"]<-"Delta"
output$variant[output$variant== "AY.33"]<-"Delta"
output$variant[output$variant== "AY.9"]<-"Delta"
output$variant[output$variant== "AY.4"]<-"Delta"
output$variant[output$variant== "AY.5"]<-"Delta"
output$variant[output$variant== "AY.7.1"]<-"Delta"
output$variant[output$variant== "AY.10"]<-"Delta"
output$variant[output$variant== "AY.14"]<-"Delta"
output$variant[output$variant== "AY.24"]<-"Delta"
output$variant[output$variant== "AY.29.1"]<-"Delta"
output$variant[output$variant== "AY.34"]<-"Delta"
output$variant[output$variant== "AY.35"]<-"Delta"
output$variant[output$variant== "AY.39"]<-"Delta"
output$variant[output$variant== "AY.40"]<-"Delta"
output$variant[output$variant== "AY.42"]<-"Delta"
output$variant[output$variant== "AY.43"]<-"Delta"
output$variant[output$variant== "AY.44"]<-"Delta"
output$variant[output$variant== "AY.46"]<-"Delta"
output$variant[output$variant== "AY.46.2"]<-"Delta"
output$variant[output$variant== "AY.46.6"]<-"Delta"
output$variant[output$variant== "AY.47"]<-"Delta"

output$variant[output$variant== "B.1.621"]<-"Mu"
output$variant[output$variant== "B.1.525"]<-"Eta"
output$variant[output$variant== "B.1.526"]<-"Iota"
output$variant[output$variant== "B.1.621.1"]<-"Mu"

output$variant[output$variant== "AY.100"]<-"Delta"
output$variant[output$variant== "AY.101"]<-"Delta"
output$variant[output$variant== "AY.102"]<-"Delta"
output$variant[output$variant== "AY.103"]<-"Delta"
output$variant[output$variant== "AY.106"]<-"Delta"
output$variant[output$variant== "AY.109"]<-"Delta"
output$variant[output$variant== "AY.113"]<-"Delta"
output$variant[output$variant== "AY.114"]<-"Delta"
output$variant[output$variant== "AY.117"]<-"Delta"
output$variant[output$variant== "AY.118"]<-"Delta"
output$variant[output$variant== "AY.119"]<-"Delta"
output$variant[output$variant== "AY.122"]<-"Delta"
output$variant[output$variant== "AY.122.1"]<-"Delta"
output$variant[output$variant== "AY.124"]<-"Delta"
output$variant[output$variant== "AY.19"]<-"Delta"
output$variant[output$variant== "AY.34.1"]<-"Delta"
output$variant[output$variant== "AY.39.2"]<-"Delta"
output$variant[output$variant== "AY.43.3"]<-"Delta"
output$variant[output$variant== "AY.5.3"]<-"Delta"
output$variant[output$variant== "AY.5.4"]<-"Delta"
output$variant[output$variant== "AY.53"]<-"Delta"
output$variant[output$variant== "AY.64"]<-"Delta"
output$variant[output$variant== "AY.69"]<-"Delta"
output$variant[output$variant== "AY.75"]<-"Delta"
output$variant[output$variant== "AY.88"]<-"Delta"
output$variant[output$variant== "AY.9.1"]<-"Delta"
output$variant[output$variant== "AY.9.2"]<-"Delta"
output$variant[output$variant== "AY.98.1"]<-"Delta"
output$variant[output$variant== "AY.99.2"]<-"Delta"
output$variant[output$variant== "AY.102.1"]<-"Delta"
output$variant[output$variant== "AY.102.2"]<-"Delta"
output$variant[output$variant== "AY.112"]<-"Delta"
output$variant[output$variant== "AY.119.1"]<-"Delta"
output$variant[output$variant== "AY.121"]<-"Delta"
output$variant[output$variant== "AY.126"]<-"Delta"
output$variant[output$variant== "AY.127"]<-"Delta"
output$variant[output$variant== "AY.129"]<-"Delta"
output$variant[output$variant== "AY.25.1"]<-"Delta"
output$variant[output$variant== "AY.25.1.1"]<-"Delta"
output$variant[output$variant== "AY.26.1"]<-"Delta"
output$variant[output$variant== "AY.3.2"]<-"Delta"
output$variant[output$variant== "AY.43.1"]<-"Delta"
output$variant[output$variant== "AY.46.4"]<-"Delta"
output$variant[output$variant== "AY.58"]<-"Delta"
output$variant[output$variant== "AY.65"]<-"Delta"
output$variant[output$variant== "AY.68"]<-"Delta"
output$variant[output$variant== "AY.82"]<-"Delta"
output$variant[output$variant== "AY.84"]<-"Delta"
output$variant[output$variant== "AY.85"]<-"Delta"
output$variant[output$variant== "AY.99"]<-"Delta"
output$variant[output$variant== "AY.121"]<-"Delta"
output$variant[output$variant== "AY.126"]<-"Delta"
output$variant[output$variant== "AY.125"]<-"Delta"
output$variant[output$variant== "AY.32"]<-"Delta"
output$variant[output$variant== "AY.34.1.1"]<-"Delta"
output$variant[output$variant== "AY.39.1"]<-"Delta"
output$variant[output$variant== "AY.66"]<-"Delta"
output$variant[output$variant== "AY.122.4"]<-"Delta"
output$variant[output$variant== "AY.128"]<-"Delta"
output$variant[output$variant== "AY.132"]<-"Delta"
output$variant[output$variant== "AY.25.3"]<-"Delta"
output$variant[output$variant== "AY.45"]<-"Delta"
output$variant[output$variant== "AY.76"]<-"Delta"
output$variant[output$variant== "B.1.621.2"]<-"Mu"

output$variant[output$variant== "B.1.1.529"]<-"Omicron"
output$variant[output$variant== "BA.1"]<-"Omicron"
output$variant[output$variant== "BA.1.1"]<-"Omicron"
output$variant[output$variant== "BA.2"]<-"Omicron"

output$variant[output$variant== "BA.1.1.1"]<-"Omicron"
output$variant[output$variant== "BA.1.1.14"]<-"Omicron"
output$variant[output$variant== "BA.1.1.18"]<-"Omicron"
output$variant[output$variant== "BA.1.1.4"]<-"Omicron"
output$variant[output$variant== "BA.1.13"]<-"Omicron"
output$variant[output$variant== "BA.1.14"]<-"Omicron"
output$variant[output$variant== "BA.1.14.1"]<-"Omicron"
output$variant[output$variant== "BA.1.15"]<-"Omicron"
output$variant[output$variant== "BA.1.16"]<-"Omicron"
output$variant[output$variant== "BA.1.17"]<-"Omicron"
output$variant[output$variant== "BA.1.17.2"]<-"Omicron"
output$variant[output$variant== "BA.1.18"]<-"Omicron"
output$variant[output$variant== "BA.1.19"]<-"Omicron"
output$variant[output$variant== "BA.1.20"]<-"Omicron"
output$variant[output$variant== "BA.1.22"]<-"Omicron"

output$variant[output$variant== "BA.2.1"]<-"Omicron"
output$variant[output$variant== "BA.2.10"]<-"Omicron"
output$variant[output$variant== "BA.2.12"]<-"Omicron"
output$variant[output$variant== "BA.2.12.1"]<-"Omicron"
output$variant[output$variant== "BA.2.13"]<-"Omicron"
output$variant[output$variant== "BA.2.18"]<-"Omicron"
output$variant[output$variant== "BA.2.20"]<-"Omicron"
output$variant[output$variant== "BA.2.23"]<-"Omicron"
output$variant[output$variant== "BA.2.26"]<-"Omicron"
output$variant[output$variant== "BA.2.28"]<-"Omicron"
output$variant[output$variant== "BA.2.3"]<-"Omicron"
output$variant[output$variant== "BA.2.5"]<-"Omicron"
output$variant[output$variant== "BA.2.8"]<-"Omicron"
output$variant[output$variant== "BA.2.9"]<-"Omicron"
output$variant[output$variant== "BA.4"]<-"Omicron"
output$variant[output$variant== "BA.5"]<-"Omicron"

output$variant[output$variant== "Unassigned"]<-"Other"
#output[grepl(".",output$variant),output$variant := "Other"]
#output$variant<-gsub("[BCX]", "Other", (gsub("\\.", "", output$variant)))
#output$variant<-gsub("Other.*", "Other", output$variant)
output$variant[output$variant== "A1"]<-"Other"
output$variant[output$variant== "A2"]<-"Other"
output$variant[output$variant== "A3"]<-"Other"
output$variant[output$variant== "A5"]<-"Other"
output$variant[output$variant== "A"]<-"Other"
#output$variant[output$variant== "AY33"]<-"Delta"
output$variant[output$variant== "N4"]<-"Other"
output$variant[output$variant== "P2"]<-"Other"
output$variant[output$variant== "P115"]<-"Gamma"
#output$variant[output$variant== "P112"]<-"Gamma"
output$variant[output$variant== "AP1"]<-"Other"
output$variant[output$variant== "None"]<-"Other"

table(output$variant)
#output$submitting_lab<-factor(output$submitting_lab)
#summary(output$submitting_lab)

write.table(output, file = 'metadata.Jun11.tsv', quote = F, row.names = F, sep = "\t")
```

```
table(output$pangolin_lineage)

    AY.100   AY.122.4    AY.39.2       BA.1     BA.1.1   BA.1.1.1  BA.1.1.14  BA.1.1.18 
         2          1          5        784       1471         95          3          3 
  BA.1.1.4    BA.1.13    BA.1.14  BA.1.14.1    BA.1.15    BA.1.16    BA.1.17  BA.1.17.2 
         1          1         13         16        182          1         96         58 
   BA.1.18    BA.1.19    BA.1.20    BA.1.22       BA.2     BA.2.1    BA.2.10    BA.2.12 
        73          5          2         45        422          8          3         22 
 BA.2.12.1    BA.2.13    BA.2.18    BA.2.20    BA.2.23    BA.2.26    BA.2.28     BA.2.3 
       127          2          2          1          2          1          1         33 
    BA.2.5     BA.2.8     BA.2.9       BA.4       BA.5       C.37 Unassigned         XE 
         1          3         62          6          1          1          2          1
```
