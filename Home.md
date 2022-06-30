Welcome to the Peru_Omicron wiki!

Los datos utilizados se encuentran aqui: https://drive.google.com/drive/folders/1R2M9SemIvFx77HiwstLyy1MGpcQA9nce?usp=sharing

Las 3558 secuencias fueron descargadas el 11 junio 2022. Las muestras fueron colectadas desdel el 01 febrero 2022. La mayoría de las corresponden a la variante Omicron.

![imagen](https://user-images.githubusercontent.com/65085733/173208002-17cdbd1c-cf62-468d-bfa7-375f44fb3343.png)


Descomprimir el archivo `gisaid_auspice_input_hcov-19_2022_06_30_12.tar` (o el nombre que tenga). El archivo es generado desde GISAID con la opción `Input for the Augur pipeline`.

Cambiar el nombre de los archivos de metadata y secuencias. Comprimir el archivo de secuencias. Cambiar de nombre al archivo de secuencias

```
mv 1656592239696.metadata.tsv metadata.tsv 
mv 1656592239696.sequences.fasta sequences.fasta
xz sequences.fasta
mv sequences.fasta.xz sequences.Jun30.fasta.xz
```

Instalar Nextstrain
https://docs.nextstrain.org/projects/ncov/en/latest/tutorial/setup.html

```
mamba install -c conda-forge -c bioconda \
  epiweeks nextclade nextalign pangolin pangolearn
```

Descargar el workflow (pipeline)
```
git clone https://github.com/nextstrain/ncov.git
```

Código para RStudio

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

Para la lista completa de instituciones a modificar revisar:
https://github.com/quipupe/Peru_Omicron/wiki/Instituciones

Para la lista copleta de nombres de linajes a modificar revisar:
https://github.com/quipupe/Peru_Omicron/wiki/Linajes

```
plot(table(output$submitting_lab))

output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de BiotecnologÃ­a y BiologÃ­a Molecular. Instituto Nacional de Salud PerÃº"] <- "INS Peru. Laboratorio de Referencia Nacional de Biotecnologia y BiologÃ­a Molecular."


table(output$submitting_lab)
plot(table(output$submitting_lab))
table(output$division)

#Modificar si es necesario. El número de departamentos es 23 + Callao
output$division[output$division== ""] <- "Lima"
output$division[output$division=="Metropolitan Municipality of Lima"] <- "Lima"
output$division[output$division== "Madre De Dios"] <- "Madre de Dios"
output$division[output$division== "HuancavelIca"] <- "Huancavelica"
output$division[output$division== "Cuzco"] <- "Cusco"

table(output$Nextstrain_clade)
table(output$pangolin_lineage)
output$variant=output$pangolin_lineage
output$variant[output$variant== "C.37"]<-"Lambda"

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

En el servidor Manati, los archivos se cargan en el siguiente directorio `/home/promero/coronavirus/2022/ncov/data`.


