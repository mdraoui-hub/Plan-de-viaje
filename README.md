# Plan-de-viaje
Plan de viaje aplicaciones web

# P5.1 – El viatge amb Google 
# 1. Eines de Google

| Eina de Google | Per a què serveix | Públic destinat |
|---|---|---|
| Gmail | Enviar i rebre correus electrònics. | Estudiants, empreses i particulars. |
| Google Drive | Guardar, organitzar i compartir fitxers. | Estudiants i treballadors. |
| Google Calendar | Organitzar esdeveniments i dates importants. | Qualsevol usuari. |
| Google Maps | Buscar llocs i crear rutes. | Viatgers i conductors. |
| Google Docs | Crear i editar documents de text. | Estudiants i treballadors. |
| Google Sheets | Crear fulls de càlcul i fer operacions. | Estudiants i empreses. |

# 2. Diferències entre IMAP i POP3

IMAP i POP3 són dos protocols que serveixen per rebre correus electrònics.

| Característica | IMAP | POP3 |
|---|---|---|
| Funcionament | Sincronitza els correus amb el servidor. | Descarrega els correus al dispositiu. |
| Dispositius | Permet consultar el correu des de diversos dispositius. | Està més pensat per utilitzar un dispositiu. |
| Sincronització | Manté els canvis sincronitzats. | No sempre sincronitza els canvis. |
| Connexió | Normalment necessita Internet per sincronitzar. | Permet consultar els correus descarregats sense Internet. |

# 3. Configuració dels servidors de Gmail

Aquests són els paràmetres habituals dels servidors de Gmail.

| Servei | Servidor | Port | Seguretat |
|---|---|---|---|
| IMAP | imap.gmail.com | 993 | SSL/TLS |
| POP3 | pop.gmail.com | 995 | SSL/TLS |
| SMTP | smtp.gmail.com | 465 | SSL/TLS |
| SMTP alternatiu | smtp.gmail.com | 587 | STARTTLS |

# 4. Configuració de Gmail

## 4.1. Etiqueta

He creat una etiqueta anomenada **institut** i li he posat el color verd per organitzar els correus del centre.

**Captura de pantalla:**  
<img width="1855" height="972" alt="image" src="https://github.com/user-attachments/assets/6dfdf538-0b85-49d1-83c2-6f4a7c6febbf" />
Aqui he tingut un problema i ho he tornat a fer i en exemples esta el del meu company William
## 4.2. Filtres

Els filtres serveixen per organitzar automàticament els correus electrònics.

| Núm. | Filtre | Acció |
|---|---|---|
| 1 | Correus que contenen "puig" | Aplicar l'etiqueta institut. |
| 2 | Correus que contenen "publicitat" | Ometre la safata d'entrada i classificar com a promocions. |
| 3 | Correu del primer professor | Marcar sempre com a important. |
| 4 | Correu del segon professor | Marcar sempre com a important. |
| 5 | Cinquè criteri de l'activitat | Configurar l'acció que demana el professor. |

**Captura de pantalla:**  
<img width="1855" height="972" alt="image" src="https://github.com/user-attachments/assets/ead262e4-7d9d-487c-8935-4477b2d95b7e" />

## 4.3. Resposta automàtica

He configurat una resposta automàtica a Gmail amb el missatge:

**Estic de vacances!**

Aquesta resposta serveix per avisar automàticament les persones que m'envien un correu quan no puc contestar.

**Captura de pantalla:**  
<<img width="1855" height="972" alt="image" src="https://github.com/user-attachments/assets/f1fd1c5c-bd5e-4e1b-81fc-3844517622f1" />


## 4.4. Activació d'IMAP

IMAP permet consultar els correus des de diferents dispositius i mantenir-los sincronitzats.

He comprovat si l'opció IMAP està activada a la configuració de Gmail.

**Resultat:**  
<!-- ESCRIURE SI ESTÀ ACTIVAT O SI ESTÀ CONTROLAT PER L'ADMINISTRADOR -->

**Captura de pantalla:**  
<img width="1855" height="972" alt="image" src="https://github.com/user-attachments/assets/d06c5301-ce54-46f6-93b6-19b1afb33050" />


# 5. Comprovació del correu electrònic

He fet una prova enviant un correu electrònic des del meu compte a un altre compte per comprovar que funciona correctament.

| Prova | Resultat |
|---|---|
| Enviar un correu | Fet |
| Rebre el correu | Fet |
| Respondre el correu | Fet |
| Rebre la resposta | Fet |

**Captures de pantalla:**  
Enviar un correu <img width="1855" height="972" alt="image" src="https://github.com/user-attachments/assets/f3996053-5968-4285-8323-ac5dca93eaff" />
Rebre el correu <img width="1855" height="972" alt="image" src="https://github.com/user-attachments/assets/620d1aea-b2b7-4a32-9e68-a617aabcddec" />
Respondre el correu <img width="1855" height="972" alt="image" src="https://github.com/user-attachments/assets/9c286a22-293f-4729-aa9c-7391942b6e0c" />
Rebre la resposta <img width="1855" height="972" alt="image" src="https://github.com/user-attachments/assets/17ae21ad-ba1e-4901-94f3-942bb78cea9a" />

# 6. SPF, DKIM i DMARC

Aquests tres sistemes serveixen per millorar la seguretat del correu electrònic.

| Sistema | Funció |
|---|---|
| SPF | Comprova si el servidor que envia el correu està autoritzat pel domini. |
| DKIM | Utilitza una signatura digital per comprovar que el missatge no s'ha modificat. |
| DMARC | Indica què s'ha de fer amb els correus que no superen les comprovacions SPF o DKIM. |

He revisat els resultats de les comprovacions a l'opció «Mostrar original» de Gmail.

| Comprovació | Resultat |
|---|---|
| SPF | Correcte|
| DKIM | Correcte |
| DMARC | Correcte |

**Captura de pantalla:**  
<img width="1855" height="972" alt="image" src="https://github.com/user-attachments/assets/5d80dcb7-f369-42de-bb1e-4be70b55904d" />

# 7. Organització del viatge

He preparat un viatge de set dies per Portugal. La ruta inclou diferents ciutats i activitats turístiques.

## 7.1. Itinerari

| Dia | Destinació | Activitat |
|---|---|---|
| 1 | Lisboa | Arribada i visita pel centre. |
| 2 | Lisboa | Visitar els llocs més importants de la ciutat. |
| 3 | Sintra | Excursió i visita dels monuments. |
| 4 | Coïmbra | Visitar la ciutat i els seus carrers. |
| 5 | Porto | Viatge fins a Porto i passeig pel centre. |
| 6 | Porto | Visitar els llocs turístics. |
| 7 | Tornada | Tornar al lloc de sortida. |

## 7.2. Ruta amb Google Maps

He utilitzat Google Maps per organitzar els desplaçaments i consultar les distàncies entre les ciutats.

**Enllaç de Google Maps:**  
https://maps.app.goo.gl/fRMgEUANT5H1NE9u9
**Captura de pantalla:**  <img width="1851" height="1008" alt="image" src="https://github.com/user-attachments/assets/5eb0a95e-db81-4331-9551-ddf3bfcac90b" />


# 8. Pressupost del viatge

He preparat un pressupost amb les despeses principals del viatge. El pressupost màxim és de 1.500 €.

| Concepte | Preu (€) |
|---|---:|
| Transport | 350 € |
| Allotjament | 600 € |
| Menjar | 385 € |
| **TOTAL** | **1.335 €** |
| Pressupost màxim | 1.500 € |
| Diners restants | 165 € |

El pressupost total és de 1.335 €, per tant, no supera el límit de 1.500 €.

A Google Sheets he utilitzat fórmules per calcular les despeses.

**Fórmula per calcular el total:**

`=SUMA(B2:B4)`

**Fórmula per comprovar el pressupost:**

`=SI(B5<=1500;"Dins del pressupost";"T'has passat")`

**Enllaç de Google Sheets:**  
https://docs.google.com/spreadsheets/d/1Wt6Ysp19ObgkQrSYDcHOs8NunhXDc3TmKjBdPLtJDyQ/edit?usp=sharing
**Captura de pantalla:**  <img width="1851" height="902" alt="image" src="https://github.com/user-attachments/assets/d4e6fe01-471d-49da-83c5-10992e7fa3b4" />

# 9. Compartir el pressupost

He revisat els permisos de Google Sheets per compartir el pressupost amb el professor.

| Tipus de compartició | Funcionament | Avantatge |
|---|---|---|
| Qualsevol persona amb l'enllaç | Pot accedir al document qui tingui l'enllaç. | És fàcil de compartir. |
| Persones concretes | Només poden accedir les persones convidades. | És més privat i segur. |

He escollit compartir el document amb persones concretes perquè és més privat i segur.

**Captura de pantalla:**  
<img width="1855" height="972" alt="image" src="https://github.com/user-attachments/assets/ef2bba9b-d39a-4edc-9af5-89dbe7165a86" />

# 10. Calendari de Google

He creat un calendari amb el nom:

**CALENDARI_NOM_COGNOMS**

Aquest calendari serveix per organitzar les activitats de cada dia del viatge.

## 10.1. Activitats del calendari

| Dia | Esdeveniment | Lloc |
|---|---|---|
| 1 | Arribada i allotjament | Lisboa |
| 2 | Visita turística | Lisboa |
| 3 | Excursió | Sintra |
| 4 | Visita cultural | Coïmbra |
| 5 | Viatge a Porto | Porto |
| 6 | Visita turística | Porto |
| 7 | Tornada a casa | Lloc de sortida |

## 10.2. Funcions del calendari

| Funció | Explicació |
|---|---|
| Esdeveniment repetit | Permet repetir una activitat cada dia, setmana o mes. |
| Data final | Permet indicar fins a quin dia es repeteix l'esdeveniment. |
| Invitació | Permet convidar altres persones a un esdeveniment. |
| Recordatori | Envia un avís abans que comenci una activitat. |

**Enllaç de Google Calendar:**  
https://calendar.google.com/calendar/u/0?cid=Y19lYTk5MTUzZjA3MTQ0NDBiYWZiMDE4MmE5MWQ0MjZmNjgzMTFhMDY4ZGFiZmNkZjk0MWM3ZTVkZjYxMmRlYWFlQGdyb3VwLmNhbGVuZGFyLmdvb2dsZS5jb20
**Captura de pantalla:**  
<img width="1853" height="990" alt="image" src="https://github.com/user-attachments/assets/2cc0c71d-1c1b-47f4-94d4-df61c8c648bd" />
<img width="1853" height="990" alt="image" src="https://github.com/user-attachments/assets/2a904be7-2fd2-4229-b466-3599789270b1" />


# 11. Llista de tasques

He creat una llista de tasques per preparar el viatge i no oblidar cap cosa important.

| Tasca | Data límit |
|---|---|
| Buscar transport | Abans del viatge |
| Reservar allotjament | Abans del viatge |
| Preparar la documentació | Abans de sortir |
| Preparar la maleta | El dia abans |
| Comprovar la ruta | El dia abans |

# 12. Compartir el calendari

He compartit el calendari amb un company perquè pugui veure les activitats i els detalls del viatge.

| Permís | Què permet fer |
|---|---|
| Veure només lliure/ocupat | Veure quan hi ha activitats, sense veure'n tots els detalls. |
| Veure tots els detalls | Consultar els esdeveniments i la seva informació. |
| Fer canvis als esdeveniments | Modificar els esdeveniments del calendari. |
| Fer canvis i gestionar la compartició | Modificar el calendari i els permisos. |

**Captura de pantalla:**  
<!-- AFEGIR CAPTURA DE LA COMPARTICIÓ -->

# 13. Verificació en dos passos

La verificació en dos passos és una mesura de seguretat que demana una segona comprovació quan iniciem sessió al compte de Google.

Serveix per protegir el compte encara que algú conegui la contrasenya.



**Captura de pantalla:**  
<img width="1853" height="908" alt="image" src="https://github.com/user-attachments/assets/01436faa-9aa2-485b-945d-8d7639b62f11" />


# 14. Proves de Gmail

| Núm. | Prova | Resultat |
|---:|---|---|
| 1 | Crear l'etiqueta institut. | Fet |
| 2 | Posar color verd a l'etiqueta. | Fet |
| 3 | Comprovar el filtre puig. | Fet |
| 4 | Comprovar el filtre publicitat. | Fet |
| 5 | Comprovar els filtres dels professors. | Fet |
| 6 | Activar la resposta automàtica. | Fet |
| 7 | Comprovar IMAP. | Fet |
| 8 | Enviar un correu de prova. | Fet |
| 9 | Rebre una resposta. | Fet |
| 10 | Revisar SPF, DKIM i DMARC. | Fet |

# 15. Proves de Google Calendar

| Núm. | Prova | Resultat |
|---:|---|---|
| 1 | Crear el calendari amb el nom correcte. | Fet |
| 2 | Configurar la data d'inici i final. | Fet |
| 3 | Crear un esdeveniment per cada dia. | Fet |
| 4 | Afegir els llocs i les activitats. | Fet |
| 5 | Crear un esdeveniment repetit. | Fet |
| 6 | Posar una data final a la repetició. | Fet |
| 7 | Convidar un company. | Pendent |
| 8 | Comprovar la resposta a la invitació. | Pendent |
| 9 | Afegir un recordatori. | Pendent |
| 10 | Comprovar les tasques i els permisos. | Pendent |

# 16. Conclusió

Amb aquesta pràctica he après a utilitzar diferents eines de Google, com Gmail, Google Maps, Google Sheets i Google Calendar.

També he après a crear etiquetes i filtres, configurar el correu electrònic, compartir documents, preparar un pressupost i organitzar un viatge.

Finalment, he comprovat que aquestes eines poden ajudar a organitzar millor la informació i treballar en equip.
