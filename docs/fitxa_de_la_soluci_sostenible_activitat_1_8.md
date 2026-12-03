# Activitat 1.8. Fitxa de la solució sostenible

**Mòdul:** 1708 - Sostenibilitat aplicada als sectors productius | **Grup:** DAWBIO1  
**Membres de l'equip:** Alejandro Josue Marquez Holguin, Jesús Atset Moreno, [Nom Membre 1]  
**Repte:** Reduir els residus no reciclables i millorar la recollida selectiva als barris de L'Hospitalet de Llobregat.

---

## 1. Identificació del projecte

* **Nom provisional de l'aplicació:** **L'H Recicla** (Web App progressiva / PWA).
* **Problema que vol abordar:** A L'Hospitalet de Llobregat la taxa de recollida selectiva se situa per sota del 30%, molt lluny del 55% exigit per la Unió Europea. Aquesta situació es deu principalment a la mala separació a les llars, el desconeixement de què va a cada contenidor, la saturació provocada pels residus comercials i la manca d'incentius o retorn cap al veïnat.
* **Entorn d'aplicació:** Barris de L'Hospitalet de Llobregat, començant per una prova pilot en una zona comercial i residencial amb alta densitat (per exemple, l'entorn del Mercat de Collblanc o el carrer del Progrés).
* **Persones usuàries i beneficiàries:**
  * *Usuàries directes:* Veïnat dels barris pilot i petits comerços/bars de proximitat.
  * *Beneficiàries directes i indirectes:* Tota la ciutadania de L'Hospitalet (carrers més nets, menys olors i prevenció de pujades en la taxa de brossa), el personal de neteja i l'Ajuntament / AMB (reducció de costos de tractament i sancions).
* **Proposta de valor:** Una eina web lleugera (sense necessitat d'instal·lació pesada) que resol al moment el dubte de «on va cada residu?», mostra els punts de recollida i deixalleries mòbils més propers, facilita els horaris de recollida comercial i premia l'ús d'envasos reutilitzables als mercats mitjançant codis QR anònims.

---

## 2. Funcionament i funcionalitats essencials

**Recorregut d'usuari:** Una persona obre l'enllaç web (o escaneja un QR situat als contenidors o comerços del barri), consulta sense registrar-se on ha de llençar un residu dubtós o quin dia passa la deixalleria mòbil, i opcionalment escaneja el QR del comerç quan porta la seva pròpia bossa o carmanyola per sumar punts de barri.

| Funcionalitat | Què permet fer? | A qui beneficia? | Imprescindible a la v1? |
| :--- | :--- | :--- | :---: |
| **1. Cercador ràpid «On va això?»** | Escriure o seleccionar un residu conflictiu (ex. bric, oli, càpsula de cafè) i indicar el contenidor exacte amb icones visuals clares. | Al veïnat (ataca directament la causa D1 de mala separació i I1 de falta d'informació). | **Sí** |
| **2. Mapa de contenidors i deixalleria mòbil** | Mostrar en un mapa senzill les illes de contenidors properes, els punts verds i els horaris/ubicacions de la deixalleria mòbil del barri. | Al veïnat en zones denses amb contenidors saturats o poc accessibles (causa D2). | **Sí** |
| **3. Canal de recollida comercial** | Consultar els horaris i punts de recollida porta a porta de cartró i orgànica per a bars i botigues, amb avís ràpid d'incidències. | Als comerços, mercats i al veïnat (evita que els comerços col·lapsin els contenidors públics). | **Sí** |
| **4. Registre QR d'envasos reutilitzables** | Escanejar un codi QR al mostrador del mercat o botiga quan el client porta envàs propi per comptabilitzar envasos estalviats al barri. | Als comerços, al veïnat i a l'equip per mesurar la reducció real de plàstics d'un sol ús. | **Sí** |
| **5. Tauler de transparència per barris** | Visualitzar de manera oberta l'evolució de la recollida selectiva i els objectius assolits al barri (sense dades personals). | A l'Ajuntament, AAVV i ciutadania per fomentar la implicació col·lectiva (causa I2). | **No** *(v2)* |

---

## 3. Sostenibilitat i viabilitat

| Dimensió | Anàlisi del projecte |
| :--- | :--- |
| **Ambiental** | **Impacte positiu:** Reducció de la fracció resta enviada a abocador/incineradora, disminució d'emissions de $CO_2$ i foment de la reutilització d'envasos als mercats. <br>**Consum de recursos:** Mínim. En ser una PWA lleugera sense imatges pesades ni processos en segon pla, el consum energètic del servidor i dels dispositius mòbils és molt baix (aspecte A2). |
| **Social** | **Beneficiaris i accessibilitat:** Beneficia tots els veïns amb carrers més nets i saludables. Per combatre el risc prioritari de **bretxa digital (S1)**, la interfície farà servir pictogrames universals, lectura fàcil, suport multiidioma i es complementarà amb cartells físics als mercats i xerrades a les AAVV perquè la gent gran o sense smartphone no quedi exclosa. |
| **Econòmica** | **Costos inicials i manteniment:** El desenvolupament de la primera versió té cost 0 (projecte acadèmic de DAWBIO1). El manteniment anual (domini i allotjament web bàsic) se situa al voltant dels 50 € - 100 €/any. <br>**Qui els assumeix:** L'Ajuntament de L'Hospitalet (Àrea de Serveis Urbans) o el centre educatiu durant la fase pilot, amb un retorn molt superior gràcies a l'estalvi en el cànon de rebuig de l'AMB. |
| **Tècnica** | **Viabilitat de la v1:** Totalment viable. Es pot construir amb tecnologies web estàndard (HTML5, CSS3, JavaScript, Leaflet/OpenStreetMap per als mapes i una base de dades lleugera) en un termini de 6 a 8 setmanes amb els coneixements del cicle DAWBIO i les dades obertes de l'AMB i l'Ajuntament. |

---

## 4. Relació amb les pràctiques anteriors

| Element del projecte | Síntesi de decisions preses |
| :--- | :--- |
| **ODS seleccionats i metes** | **ODS 11** (Ciutats i comunitats sostenibles - Meta 11.6: reduir l'impacte ambiental negatiu per càpita de les ciutats prestant atenció a la gestió de residus) i **ODS 12** (Producció i consum responsables - Meta 12.5: reduir considerablement la generació de residus mitjançant la prevenció, reducció, reciclatge i reutilització). |
| **Beneficis ambientals i socials** | Augment de la taxa de recollida selectiva (actualment <30%), disminució de tones de rebuig, reducció d'impropis als contenidors i millora de la neteja i convivència als barris (aspectes A1 i S2). |
| **Risc ASG prioritari i mesura** | **Risc S1 (Bretxa digital) i G1 (Privacitat):** Es mitiga amb disseny accessible, cartelleria física als punts de recollida i un sistema 100% anònim sense recollida de dades personals (compliment RGPD). |
| **Indicadors de resultats (`06_indicadors.md`)** | 1) Envasos d'un sol ús evitats/setmana via QR (objectiu: +25% en 3 mesos); 2) % de comerços que compleixen horaris de separació (objectiu: 80% en 4 mesos); 3) Consultes mensuals al cercador (objectiu: 500/mes); 4) Tones de fracció resta al barri pilot (objectiu: -10% trimestral). |
| **Grups d'interès principals** | **Ajuntament de L'Hospitalet** i **AMB** (alta influència i alta afectació: socis i proveïdors de dades) i **Veïnat i Ciutadania** (màxima afectació: protagonistes del canvi d'hàbits). |
| **Aliances existents o potencials** | *Aliança 1:* Pla de recollida comercial aprofitant el contracte «L'H més que net» (2026) i la prova pilot del carrer del Progrés (Ajuntament, AMB, comerços). <br>*Aliança 2:* Campanya de sensibilització amb el programa *Compartim un Futur* (AMB), AAVV i escoles. |

---

## 5. Accions a diferents nivells

1. **Nivell personal (Ciutadania):**
   * *Acció:* Portar bosses de roba i carmanyoles pròpies a les compres diàries i separar correctament les fraccions a casa abans de baixar les escombraries.
   * *Relació amb l'app:* L'app facilita el dubte ràpid a la cuina amb el cercador «On va això?» i incentiva l'hàbit de reutilitzar mitjançant l'escaneig de QR als comerços.
2. **Nivell professional o empresarial (Comerços i restauració):**
   * *Acció:* Separar en origen el cartró, els envasos i la matèria orgànica, i treure'ls exclusivament en els horaris i punts establerts per a la recollida comercial.
   * *Relació amb l'app:* Els comerços disposen d'un apartat específic amb recordatoris d'horaris, ubicació de contenidors tancats i el codi QR de mostrador per fidelitzar clients sostenibles.
3. **Nivell institucional (Ajuntament de L'Hospitalet i AMB):**
   * *Acció:* Integrar les dades de recollida per barris en format obert, desplegar la recollida comercial porta a porta i establir bonificacions fiscals o campanyes veïnals amb les AAVV.
   * *Relació amb l'app:* L'administració nodreix el mapa i el tauler de dades de l'aplicació amb informació oficial i utilitza els resultats de la prova pilot per prendre decisions sobre la ubicació dels contenidors.

---

## 6. Proposta de suport i inversió socialment responsable (ISR)

* **Entitat a qui demanem suport:** **Ajuntament de L'Hospitalet de Llobregat (Àrea de Serveis Urbans)** en coordinació amb el programa **Compartim un Futur de l'AMB**. Hi estan directament interessats perquè L'Hospitalet necessita superar el llindar del 30% de recollida selectiva per complir les directives europees i reduir el cost del cànon de rebuig metropolità.
* **Suport sol·licitat i enfocament ISR:** No demanem una gran inversió econòmica, sinó **recursos d'implantació**: accés a les dades obertes de recollida per sectors, autorització per col·locar codis QR informatius als contenidors i comerços d'un barri pilot, i difusió a través de les AAVV i mercats municipals. Aquest suport respon a criteris d'**Inversió Socialment Responsable (ISR)** perquè genera un retorn ambiental mesurable (reducció de residus i emissions), promou la cohesió social als barris sense excloure ningú (criteri Social) i garanteix la transparència i protecció de dades veïnals (criteri de Governança).
* **Evidències mostrades:** Estadístiques oficials de l'Agència de Residus de Catalunya (taxa de recollida selectiva <30% a L'Hospitalet), les mocions municipals de 2025-2026 sobre gestió de contenidors, l'arbre de problemes del projecte i la taula d'indicadors definits a `06_indicadors.md`.
* **Riscos i limitacions explicats amb honestedat:** 
  1. *Limitació tecnològica i social:* L'app per si sola no canvia els hàbits si no va acompanyada d'educació ambiental i contenidors ben mantinguts; a més, existeix el risc de **bretxa digital** en gent gran.
  2. *Continuïtat:* En ser un desenvolupament d'estudiants de DAWBIO, cal acordar que l'Ajuntament o una entitat local assumeixi el manteniment del servidor si la prova pilot té èxit.
* **Com comprovarem si la prova pilot funciona:** Es realitzarà una prova pilot de **3 mesos** en un barri concret (ex. Collblanc / Progrés). Es mesurarà la variació respecte a la línia base inicial mitjançant 4 indicadors: increment del 25% d'envasos reutilitzables registrats per QR, 80% de compliment comercial, 500 consultes mensuals al cercador i una reducció del 10% de les tones de fracció resta al sector pilot segons dades oficials de l'AMB.