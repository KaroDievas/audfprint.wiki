# Test Cases and Results

## Test DataBases
Stored in databases catalog
* DBallCars.pklz
* DBaudiA4.pklz
* DBaudiB4.pklz
* DBkawasakiGpx.pklz
* DBlandRover.pklz
* DBVWTransporter.pklz
* DBtruckDrivingCabin.pklz
* DBtrucDrivingSoundLoop.pklz
* DBnissanPrimera.pklz
* DBallCarsInOneTrack.pklz
* DBallCars_randomTrack.pklz - all cars + random music or some other tracks
* DBnotCarsTracks.pklz - some music or other sound but not cars engine sounds

***

## Test's
1. DBaudiA4.pklz match audiA4.mp3 - testuojant vienas prie vieno duomenų bazes ir užklausas, visada yra randama
2. Patikrinti kiekvienos atskiros mašinos duomenų bazes su tos pačios mašinos įrašu
3. Patikrinti ar nėra randamas atitikmuo jeigu toje bazėje nėra tokio garso - atitikmuo nėra randamas
4. Patikrinti ar randamas atitikmuo truckCabin vs truckSoundLoop.

5. Patikrinti ar įmanoma aptikti mašinos konkrečios mašinos garsą, duomenų bazėje, kai visos mašinos yra sumergintos į vieną takelį
6. Pabandyti pridėti noise ir patestuoti iki kokio triukšmo lygio vis dar veikia atpažinimas įprastu atveju
7. Patikrinti atvirkštinį variantą. 
8. Pamėginti įvairias šio įrankio konfigūracijas.


| Databases        | Query           | Results              |
| -------------    |:-------------:  | -----:               |
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

#################################################################################################
# Database                    ### Query                        ### Result                       #
#################################################################################################            