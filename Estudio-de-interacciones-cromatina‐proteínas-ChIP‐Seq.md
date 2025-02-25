## Introducción

**ChIP-sequencing** o **ChIP-seq**, es una metodología que se usa para analizar la interacción de proteinas con el ADN. Este protocolo combina la inmunoprecipitación de cromatina (ChIP) con técnicas de secuenciación masiva para identificar los sitios de unión de proteínas asociadas al ADN. Se puede usar por ejemplo para determinar desde las regiones a las que se unen los factores de transcripción hasta los sitios de unión de histonas metiladas (regulacion epigenética). Existe otra metodología similar que analiza la interacción de proteínas con moléculas de ARN a la que se conoce como RIP-Seq.


## Protocolo para la realización del ChIP 

El protocolo se basa en la capacidad que presentan algunas proteínas para reconocer regiones específicas del genoma. Una estabilización de esa unión al genoma o cross-linking permite la subsiguiente fragmentación del genoma y la recuperación por inmunoprecipitación usando anticuerpos contra la proteína de interés de esos fragmentos de ADN que son reconocidos.


[[image:chip.png||height="183" width="560"]]

extraído de [[http:~~/~~/biocluster.ucr.edu/~~~~rkaundal/workshops/R_feb2016/ChIPseq/ChIPseq.html>>http://biocluster.ucr.edu/~~rkaundal/workshops/R_feb2016/ChIPseq/ChIPseq.html]]


== Alineamiento y detección de Picos ==

Para llevar a cabo la práctica vamos a usar unas secuencias de un estudio real ([[https:~~/~~/www.ncbi.nlm.nih.gov/bioproject/PRJNA408144>>url:https://www.ncbi.nlm.nih.gov/bioproject/PRJNA408144]]).
Este estudio se centra en el el sistema de secrección tipo III (T3SS) de //Pseudomonas syringae(savastanoi//) que es usado para invadir células vegetales. El heterodímero HrpR/HrpS es clave para activar HrpL que induce todos los genes del T3SS al encontrar la 'hrp box' en los promotores. Vamos a usar las secuencias que obtuvieron en ese estudio para recrear los resultados. No obstante como tenemos tiempo limitado así como poca capacidad en la máquina he realizado previamente un submuestreo de las lecturas totales para bajarlas a 1000000, tanto para el input como para el ChIP. 

(% class="box infomessage" %)
(((
===== **Protocolo usado en el estudio** =====

ChIP was performed as previously described with slightly modified. An empty pHM2, pHM2-hrpSpsph-FLAG, pHM2-hrpRpsph-FLAG, or pHM2-hrpLpsph-FLAG plasmid was transformed into the wild-type of Psph, then cultured in KB medium until the OD600= 0.4~~0.6 before transferring to MM liquid medium with spectinomycin 50μg/ml for 6 h. The strains were treated with 1% formaldehyde for 10 min at 37℃. Subsequently, added 125 mM glycine to stop the crosslinking. After pelleting, bacterial were washed twice by Tris buffer (20-mM Tris-HCl pH 7.5, 150-mM NaCl), and then resuspended in 500 μl IP buffer (50mM Hepes-KOH pH 7.5, 150mM NaCl, 1mM EDTA, 1% Triton X-100, 0.1% sodium deoxycholate, 0.1% SDS, mini-protease inhibitor cocktail (Roche). Next the DNA was sonicated into fragments ranged from100 to 300 bp. The cellular debris was removed, and the supernatant was saved as the input sample in the IP experiments. Both the control and IP samples were washed by protein A beads (General Electric). Then in the IP buffer, the samples were mixed with 50 μl agarose conjugated anti-FLAG antibodies (Sigma). The subsequent washing, crosslink reversal and purification of ChIP-DNA was following by previously reported protocols. DNA fragments (150 to 250 bp) were selected for library construction and sequencing the libraries using the NEXTflexTM ChIP-Seq Kit (Bio Scientific). The libraries were sequenced using the HiSeq 2000 system (Illumina). ChIP-seq results were mapped to the Psph genome using TopHat (version 2.0.0) with two mismatches allowed. The binding peaks were detected by MACS software (version 2.0.0) and nearly all of them were performed in two experiments and the reported peaks are found in both experiments. NEXTflex™ ChIP-Seq Kit (Bioo Scientific)
)))

==== Análisis y limpieza de las lecturas ====

Antes de limpiar visualizamos la calidad de las lecturas

(% class="box" %)
(((
##fastqc *fastq##
)))

Comenzamos con las lecturas correspondientes al input:

(% class="box" %)
(((
##trimmomatic SE -phred33 inputsamp.fastq inputtrim.fastq ILLUMINACLIP:TruSeq3-SE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:80##
)))

Como siempre hay que revisar las lecturas que se han perdido tras la limpieza

(% class="box" %)
(((
#Input Reads: 500000 Surviving: 398899 (79.78%) Dropped: 101101 (20.22%)
)))

Y lo mismo hacemos para las lecturas del ChIP

(% class="box" %)
(((
##trimmomatic SE -phred33 hrplsamp.fastq hrpltrim.fastq ILLUMINACLIP:TruSeq3-SE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:80##
)))

(% class="box" %)
(((
###Input Reads: 500000 Surviving: 324629 (64.93%) Dropped: 175371 (35.07%)##
)))

Revisamos la calidad de las secuencias una vez limpiadas

(% class="box" %)
(((
##fastqc *trim.fastq##
)))

==== Alineamiento de las lecturas al genoma de referencia ====

Antes de alinear hay que crear un índice de las secuencias del cromosoma y de los plásmidos de //Pseudomonas savastanoi pv. phaseolicola //1448A

(% class="box" %)
(((
##bowtie2-build -f phaseolicola1448A.fna phaseolicola1448##
)))

Una vez hecho el índice podemos alinear tanto el input como las secuencias del ChIP


(% class="box" %)
(((
##bowtie2 -x phaseolicola1448 -U inputtrim.fastq ~-~-sensitive-local ~-~-no-unal -S inputal.sam##
)))


(% class="box" %)
(((
###398899 reads; of these:
#  398899 (100.00%) were unpaired; of these:
#    10508 (2.63%) aligned 0 times
#    354034 (88.75%) aligned exactly 1 time
#    34357 (8.61%) aligned >1 times
#97.37% overall alignment rate##
)))


(% class="box" %)
(((
##bowtie2 -x phaseolicola1448 -U hrpltrim.fastq ~-~-sensitive-local ~-~-no-unal -S hrplal.sam##
)))

(% class="box" %)
(((
###324629 reads; of these:##

###  324629 (100.00%) were unpaired; of these:
#    6667 (2.05%) aligned 0 times
#    287729 (88.63%) aligned exactly 1 time
#    30233 (9.31%) aligned >1 times
#97.95% overall alignment rate##
)))

(((
 
)))

==== Visualización de los alineamientos ====

Gracias a la suite SAMTOOLS podemos convertir la tabla con la información del alineamiento a formatos que nos hagan más fácil la visualización del resultado. Primero vamos a comprimir la tabla de texto (SAM) en un archivo binario (BAM)

(% class="box" %)
(((
##samtools view -Sb inputal.sam > inputal.bam##

##samtools view -Sb hrplal.sam > hrplal.bam##
)))

A continuación ordenamos las lecturas según su posición en el genoma de referencia

(% class="box" %)
(((
##samtools sort -o inputalsort.bam -O BAM inputal.bam##

##samtools sort -o hrplalsort.bam -O BAM hrplal.bam##
)))

Y por último construimos un índice de las lecturas para acelerar el acceso a las mismas

(% class="box" %)
(((
##samtools index -b inputalsort.bam inputalsort.bai##

##samtools index -b hrplalsort.bam hrplalsort.bai##
)))

A continuación podemos abrir el programa IGV para visualizar cómo han alineado las lecturas en el genoma.

== Detección de picos con MACS2 ==

Para la detección de picos vamos a usar el software MACS2 que es capaz de distinguir regiones con una acumulación de lecturas con una estructura específica

[[image:macs.png||height="376" width="399"]]
extraído de [[http:~~/~~/biocluster.ucr.edu/~~~~rkaundal/workshops/R_feb2016/ChIPseq/ChIPseq.html>>http://biocluster.ucr.edu/~~rkaundal/workshops/R_feb2016/ChIPseq/ChIPseq.html]]

El programa es capaz de detectar la distribución binomial que generan las lecturas a ambos lados del sitio de unión de la proteína y con ello construye un modelo de union sobre el que asignará el summit o pico. Para ello ha de tener en cuenta el ruido que genera el procesamiento del genoma y por ello tenemos que suministrar el input para que la detección sea más fiable. En nuestro caso además tenemos una limitación, al haber reducido el número de lecturas no tenemos la profundidad suficiente para generar el modelo de unión, por lo que los resultados habrá que tomarlos con cierta precaución.

(% class="box" %)
(((
##macs2 callpeak -t hrplal.sam -c inputal.sam -f SAM -g 6.1e6 -n resultsnomodel -B -q 0.01 ~-~-nomodel##
)))

Como resultado tendremos los siguientes archivos:

* resultsnomodel_peaks.xls: archivo en formato Excel con información de los picos detectados. Dentro se puede encontrar información sobre:
** chromosome name
** start position of peak
** end position of peak
** length of peak region
** absolute peak summit position
** pileup height at peak summit, -log10(pvalue) for the peak summit (e.g. pvalue =1e-10, then this value should be 10)
** fold enrichment for this peak summit against random Poisson distribution with local lambda, -log10(qvalue) at peak summit 
* resultsnomodel_peaks.narrowPeak es un archivo en formato BED6+4 que contiene la información de los picos junto al máximo (peak summit), pvalue y qvalue. Ejemplos de algunas columnas:
** 1st: chromosome id
** 2nd: start coordinate
** 3rd: end coordinate
** 4th: name
** 5th: score 
** 6th: strand
** 7h: signalValue or measurement of overall enrichment for the region
** 8th: -log10pvalue
** 9th: -log10qvalue
** 10th: relative summit position to peak start 
* resultsnomodel_summits.bed: está en formato BED que contiene las ubicaciones de picos para cada pico. La quinta columna de este archivo es -log10pvalue igual que NAME_peaks.bed. Si se desea encontrar los motivos de unión, se recomienda este archivo. El archivo se puede cargar directamente en el navegador del genoma UCSC. Elimine la línea de seguimiento inicial si desea analizarla con otras herramientas.
* resultsnomodel_peaks.broadPeak está en formato BED6 + 3, y es similar a narrowPeak, a excepción de que falta la décima columna para anotar los máximos de los picos.
* resultsnomodel_peaks.gappedPeak está en formato BED12 + 3 y contiene tanto broadPeak como narrowPeak. La quinta columna es 10 * -log10qvalue. La séptima es el comienzo del primer narrowPeak en la región, y la octava columna es el final. La novena columna se usa comor clave de color RGB, sin embargo, se mantiene en 0 aquí para usar el color predeterminado. La décima columna indica cuántos bloques incluyen el nucleótido inicial y el nucleótido final 1 de broadPeak. La 11ª columna muestra la longitud de cada bloque y la 12ª para los comienzos de cada bloque.  13ª: fold-change. 14º: -log10pvalue, 15º: -log10qvalue. El archivo se puede cargar directamente en el navegador del genoma UCSC.

Coordenadas en el archivo Excel son de formato 1 (primer nucleótido es el nucleótido 1), pero en los archivos BED el primer nucleótido tiene la posición 0.

== Determinación de motivos ==

Una vez que tenemos los archivos de resultados de MACS podemos recortar del genoma las regiones que nos interesan para poder hacer la búsqueda de dominios. Para facilitarnos la vida he diseñado y script en python (slice_macs2.py) que abrirá la tabla de narrowPeak para recortar las secuencias deseadas

(% class="box" %)
(((
##python slice_macs2.py -i resultsnomodel_peaks.narrowPeak -f phaseolicola1448A.fna -o slicedgenomenarrowpeak.fas -s slicedsummitpeak.fas##
)))

Como resultado obtendremos el archivo slicedgenomenarrowpeak.fas en el que tendremos las secuencias delimitadas por MACS2 y el archivo slicedsummitpeak.fas en el que tomando como centro el summit recortará una región de 100 nucleótidos del genoma. 

A continuación usaremos el software MEME para determinar los motivos que aparecen en estas secuencias.

(% class="box" %)
(((
##meme slicedsummitpeak.fas -o memesummit -dna -minsites 9 -nmotifs 3 -mod zoops -minw 6 -maxw 20##
)))

Donde:

* -o : ubicación de la salida
* -dna: el input es una secuencia de ADN (usaríamos -proteins para secuencias peptídicas)
* -minsites 9: número mínimo esperado de  apariciones del motivo
* -nmotifs 3: número de motivos distintos a encontrar
* -mod zoops: asume que el motivo pueda aparecer al menos una vez en una de las secuencias. Admite más modalidades
** oops: el motivo aparece en todas las secuencias del input
** zoops: el motivo aparece cero o una vez en cada secuencia del input
** anr: el motivo puede aparecer más de una vez en cada secuencia. Asumimos repeticiones de los motivos
* -minw 6: tamaño mínimo del motivo
* -maxw 20: tamaño máximo del motivo