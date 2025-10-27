ESERCIZIO:
Modellizzare la struttura di un database per memorizzare tutti i dati riguardanti una università:
-sono presenti diversi ## Dipartimenti (es.: Lettere e Filosofia, Matematica, Ingegneria ecc.);
-ogni Dipartimento offre più ## Corsi di Laurea (es.: Civiltà e Letterature Classiche, Informatica, Ingegneria Elettronica ecc..)
-ogni Corso di Laurea prevede diversi ## Corsi (es.: Letteratura Latina, Sistemi Operativi 1, Analisi Matematica 2 ecc.);
-ogni Corso può essere tenuto da diversi ## Insegnanti;
-ogni Corso prevede più ## appelli d'Esame;
-ogni ## Studente è iscritto ad un solo Corso di Laurea;
-ogni Studente può iscriversi a più appelli di Esame;
-per ogni appello d'Esame a cui lo Studente ha partecipato, è necessario memorizzare il ## voto ottenuto, anche se non sufficiente.
Pensiamo a quali entità (tabelle) creare per il nostro database e cerchiamo poi di stabilirne le relazioni. Infine, andiamo a definire le colonne e i tipi di dato di ogni tabella.

## Table: students 
id: PK AUTO INCREMENT NOTNULL UNIQUE INT UNSIGNED 
name: VARCHAR (20) NOTNULL
surname:VARCHAR (20) NOTNULL
identification_number: CHAR(8) NULL
## Table: departments
id: PK 
department: VARCHAR(80)

## Table: Degree courses
id: PK AUTO INCREMENT NOTNULL UNIQUE INT UNSIGNED
degree_courses: VARCHAR (80)

## Table: classes 
id: PK 
class: VARCHAR (80)

## Table: professors
id: PK 
name: VARCHAR (20) NOTNULL
surname: VARCHAR (20) NOTNULL
identification_number: CHAR(8) NULL

## Table: exam sessions
id: PK 
date_1: DATE
date_2:DATE
date_3:DATE

## Table: marks 
id: PK 
mark: TINYINT 


RELATIONS:
departments ONE TO MANY degree courses
Degree courses ONE TO MANY classes 
Classes MANY TO MANY  professors (1 corso da più insegnanti MA ANCHE 1 insegnante più corsi)
classes MANY TO MANY  exam sessions (x 1 esame più date MA ANCHE x 1 data più esami)
students ONE TO ONE degree courses 
tabella ponte Marks che prende id_studente e id_data_esame 


