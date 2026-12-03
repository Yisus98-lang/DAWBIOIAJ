# Activitat 1.7. Indicadors i rendició de comptes

**Mòdul:** 1708 - Sostenibilitat aplicada als sectors productius  
**Grup:** DAWBIO1  
**Repte del projecte:** Reduir els residus no reciclables i millorar la recollida selectiva als barris de L'Hospitalet de Llobregat.  

---

## 1. Membres participants i rols

*(Nota: Empleneu aquest apartat amb els vostres noms reals abans de pujar-lo al repositori)*

* **[Nom Cognom 1]**: Coordinació de l'equip i definició de la taula d'indicadors (Part 1).
* **[Nom Cognom 2]**: Revisió crítica de la qualitat i privacitat de les dades (Part 1).
* **[Nom Cognom 3]**: Redacció del model d'informe de comunicació de resultats (Part 2).
* **[Nom Cognom 4]**: Anàlisi dels estàndards de sostenibilitat i bibliografia (Part 3).

---

## 2. Taula d'indicadors del projecte

Hem seleccionat quatre accions concretes que abasten l'àmbit ciutadà, l'àmbit comercial de barri i el funcionament propi de l'aplicació web/mòbil que estem desenvolupant.

| Acció | Indicador | Què mesura? | Unitat o forma de registre | Situació inicial | Valor objectiu i termini | Font de dades | Periodicitat |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. (Àmbit personal)** Ús d'envasos reutilitzables i bosses de roba per part del veïnat en compres diàries als mercats municipals (ex. Mercat de Collblanc o de la Florida). | Nombre d'evitacions d'envasos d'un sol ús registrades pels usuaris mitjançant escaneig de codi QR als comerços adherits. | La reducció real de plàstics i embolcalls d'un sol ús en les compres quotidianes del barri. | Nombre d'envasos evitats per setmana. | Pendent de mesurar. S'obtindrà durant les dues primeres setmanes de la prova pilot amb el registre base sense incentius. | Augmentar en un 25% l'ús d'envasos propis després de 3 mesos de prova pilot. | Registre anònim d'escanejos de QR a través de la nostra aplicació. | Setmanal |
| **2. (Àmbit professional/organització)** Separació en origen i lliurament correcte de la fracció orgànica i cartró per part dels petits comerços i bars del barri. | Percentatge de comerços adherits que compleixen els horaris i la separació correcta segons el control municipal o d'entitats de barri. | La millora de la qualitat de la recollida selectiva en el sector comercial, evitant impropis al contenidor gris (resta). | Percentatge (%) de comerços amb bones pràctiques sobre el total de participants. | Pendent de mesurar. Es farà una observació directa inicial abans d'implantar l'avís d'horaris de l'app. | Assolir un 80% de compliment correcte entre els comerços participants en un termini de 4 mesos. | Observació directa amb full de registre i dades obertes de recollida de l'Ajuntament de L'Hospitalet. | Mensual |
| **3. (Àmbit aplicació)** Consulta de l'assistent de reciclatge (cercador de dubtes i mapa de deixalleries mòbils) dins de l'aplicació. | Nombre de consultes resoltes al cercador de residus i avisos de deixalleria mòbil consultats pels usuaris. | L'abast i la utilitat pràctica de l'eina digital per evitar que residus dubtosos acabin al contenidor de rebuig. | Nombre de consultes totals per mes. | Pendent de mesurar (0 consultes abans del llançament). El valor base es fixarà al finalitzar el primer mes d'ús. | Arribar a 500 consultes mensuals actives als barris de prova als 3 mesos del llançament. | Logs d'activitat interna del servidor de l'aplicació (sense vincular a IP ni usuari). | Mensual |
| **4. (Impacte global de barri)** Reducció de la fracció resta (contenidor gris) a les illes de contenidors de la zona pilot de L'Hospitalet. | Volum de tones de fracció resta recollides als sectors on s'aplica el projecte respecte al total de residus. | L'impacte ambiental directe sobre el repte: menys residus no reciclables enviats a tractament finalista. | Tones de fracció resta per mes (o kg per habitant/mes). | Pendent de mesurar. Es demanaran les dades històriques dels últims 6 mesos al portal de dades obertes municipal. | Reduir un 10% la fracció resta en comparació amb el mateix trimestre de l'any anterior. | Dades públiques del servei de neteja i recollida de residus de L'Hospitalet / AMB. | Trimestral (en finalitzar la prova pilot) |

---

## 3. Revisió crítica de la qualitat dels indicadors

Després d'analitzar la taula en grup, hem avaluat els punts següents per assegurar que les mètriques siguin realistes i ètiques:

1. **Relació amb el repte i els ODS:** Sí, tots els indicadors ataquen directament el problema de L'Hospitalet: l'excés de residus a la fracció resta i els errors en la separació. Estan alineats principalment amb l'**ODS 11** (Ciutats i comunitats sostenibles, millorant la gestió de residus municipals) i l'**ODS 12** (Producció i consum responsables, fomentant la prevenció i la reutilització).
2. **Privacitat i protecció de dades:** És totalment viable obtenir aquestes dades sense envair la privacitat del veïnat. Per als registres de l'aplicació (escanejos de QR i consultes al cercador), farem servir identificadors de sessió aleatoris i agregats per barri o codi postal, sense demanar el DNI, l'adreça exacta ni geolocalització en temps real.
3. **Comprovació del canvi respecte a la situació inicial:** Els indicadors permeten veure l'evolució perquè comparem un punt de partida (dades històriques de l'AMB o les dues primeres setmanes de test sense campanya) amb els resultats posteriors. Això evita que donem xifres aïllades que no volen dir res.
4. **Resultats importants no recollits (limitacions):** Els indicadors quantitatius ens diuen *quants* envasos s'estalvien o *quantes* tones baixen, però no mesuren la qualitat real del que hi ha dins dels contenidors (els "impropis", com per exemple plàstics barrejats amb l'orgànica). Tampoc no recullen la percepció ciutadana sobre si els contenidors del barri estan bruts o desbordats, fet que pot desmotivar la gent a reciclar encara que tinguin l'aplicació.
5. **Honestedat en cas de no assolir els objectius:** Sí, podem explicar els resultats amb transparència. Com que hem definit un termini curt (3 mesos) i dependrem de factors externs —com la participació voluntària dels comerços o les campanyes pròpies de l'Ajuntament—, si no arribem al 10% de reducció de fracció resta, podrem argumentar quines barreres hem trobat (per exemple, manca de difusió al barri o dificultats tècniques dels comerciants en hores punta).

---

## 4. Model breu de comunicació dels resultats

A continuació presentem la plantilla d'informe que publicarem un cop finalitzada la prova pilot de tres mesos als barris de L'Hospitalet:

> ### Informe de seguiment trimestral: Projecte de Millora de la Recollida Selectiva a L'Hospitalet
> 
> **Què publiquem i amb quina freqüència?**  
> Aquest informe es publicarà amb periodicitat **trimestral** (coincidint amb el tancament de cada fase pilot) i recollirà l'evolució de quatre indicadors clau: el nombre d'envasos d'un sol ús evitats als comerços, el grau de compliment de la separació en origen dels locals adherits, l'ús del cercador de dubtes de l'aplicació i l'evolució de la fracció resta al barri.
> 
> **A qui va dirigit?**  
> Les dades es faran públiques de manera oberta i entenedora per a:
> * Les persones usuàries de l'aplicació i el veïnat dels barris participants (mitjançant un apartat de transparència dins la mateixa app).
> * Els comerços locals, mercats municipals i associacions de veïns col·laboradores.
> * L'Ajuntament de L'Hospitalet de Llobregat (Àrea de Sostenibilitat i Medi Ambient) i l'INS Provençana com a centre promotor.
> 
> **Resum de resultats del període [Data inici - Data fi]**  
> Després de tres mesos de prova pilot al barri de **[Nom del barri]**, el registre d'envasos reutilitzables utilitzats als comerços adherits ha passat de **[valor inicial]** a **[valor final]** a la setmana, fet que suposa una variació del **[percentatge]%**. Pel que fa a les consultes de dubtes sobre reciclatge a l'aplicació, s'han registrat **[número]** cerques mensuals.  
> 
> D'altra banda, segons les dades públiques de recollida municipal, la fracció resta a la zona d'estudi ha passat de **[tones inicials]** a **[tones finals]** (una variació del **[percentatge]%**). Aquestes dades s'han obtingut mitjançant **[mètode: recompte de logs anònims de l'app / portal de dades obertes de l'AMB]**.
> 
> **Valoració de limitacions i objectius no assolits**  
> Els resultats s'han de valorar tenint en compte **[limitació: per exemple, que la mostra de comerços participants encara és reduïda respecte al total del barri o l'estacionalitat del consum]**. En l'indicador de **[nom de l'indicador no assolit, si s'escau]**, no s'ha arribat a l'objectiu fixat del **[valor objectiu]** a causa de **[motiu real detectat, ex. baixa participació en franges horàries de tarda]**. Per al següent trimestre, ajustarem l'acció mitjançant **[proposta de millora]**.
> 
> **Verificació i control de qualitat de les dades**  
> Per evitar errors o manipulacions, l'equip de desenvolupament de **DAWBIO1** s'encarregarà de validar la integritat dels registres informàtics de l'aplicació, mentre que un representant de les **associacions de comerciants / tutoria del projecte** contrastarà les dades amb les estadístiques oficials publicades per l'Ajuntament de L'Hospitalet abans de fer públic l'informe.

---

## 5. Relació dels estàndards de sostenibilitat amb el projecte

| Estàndard | S'aplicaria directament al nostre projecte? | Ens pot servir d'orientació? Com? (Justificació) |
| :--- | :--- | :--- |
| **GRI** *(Global Reporting Initiative)* | **No** | Tot i que és un estàndard pensat per a grans organitzacions i empreses que publiquen memòries de sostenibilitat complexes, **sí que ens orienta**. Ens serveix de guia per estructurar la nostra rendició de comptes: ens ensenya a triar només els temes realment rellevants per al barri (materialitat) i a presentar dades comparables (abans i després) sense maquillar els resultats negatius. |
| **ESRS** *(European Sustainability Reporting Standards)* | **No** | Aquests estàndards europeus són obligatoris per a grans empreses sota la directiva CSRD, no per a un projecte educatiu o una aplicació local en fase pilot. Tanmateix, **ens orienten** a l'hora d'entendre el concepte de "doble materialitat": com afecta l'entorn urbà de L'Hospitalet al nostre projecte (riscos, manca d'infraestructura) i quin impacte ambiental positiu o negatiu genera la nostra app sobre el territori (especialment en l'estàndard temàtic **ESRS E5** sobre ús de recursos i economia circular). |
| **ISO 14001** *(Sistemes de gestió ambiental)* | **No** | Certificar-se sota la norma ISO 14001 té un cost econòmic i burocràtic inviable per al nostre projecte acadèmic, i no tindria sentit afirmar que el complim formalment. Ara bé, **ens serveix molt d'orientació** per aplicar la metodologia de millora contínua (*Planificar-Fer-Verificar-Actuar* o cicle PDCA): fixem uns objectius de reducció de residus, mesurem amb indicadors si funcionen i corregim el rumb si la prova pilot falla. |
| **ISO 26000** *(Responsabilitat social)* | **Encara no ho podem determinar** *(no és certificable)* | A diferència de l'ISO 14001, aquesta norma no és certificable, sinó una guia de recomanacions. Si el projecte arribés a escalar-se com a servei municipal real, la podríem adoptar com a marc de treball. De moment, **ens orienta directament** en la relació amb els grups d'interès (*stakeholders*): ens recorda que l'aplicació ha de ser inclusiva (fàcil d'utilitzar per a gent gran o persones amb bretxa digital als barris de L'Hospitalet) i respectuosa amb la privacitat de les dades veïnals. |

---

## 6. Fonts consultades

* **Ajuntament de L'Hospitalet de Llobregat.** *Servei de recollida de residus i neteja viària / Portal de Dades Obertes.* Consultat per contextualitzar la problemàtica dels residus als barris del municipi. Disponible a: [https://www.l-h.cat/](https://www.l-h.cat/)
* **Àrea Metropolitana de Barcelona (AMB).** *Dades de recollida selectiva municipal i prevenció de residus.* Consultat per identificar les unitats de mesura habituals (kg/hab/dia i percentatge de fracció resta). Disponible a: [https://www.amb.cat/](https://www.amb.cat/)
* **Global Reporting Initiative (GRI).** *Estàndards GRI per a l'elaboració d'informes de sostenibilitat (GRI 306: Residus).* Disponible a: [https://www.globalreporting.org/](https://www.globalreporting.org/)
* **EFRAG (European Financial Reporting Advisory Group).** *Estàndards Europeus d'Informació sobre Sostenibilitat (ESRS).* Disponible a: [https://www.efrag.org/](https://www.efrag.org/)
* **Organització Internacional per a l'Estandardització (ISO).** *Informació general sobre la família ISO 14000 (Gestió Ambiental) i ISO 26000 (Responsabilitat Social).* Disponible a: [https://www.iso.org/](https://www.iso.org/)
